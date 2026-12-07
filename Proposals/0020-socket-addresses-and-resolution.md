# Socket Addresses and Name Resolution for Swift System

* Proposal: [SYS-0020](0020-socket-addresses-and-resolution.md)
* Authors: [Michael Ilseman](https://github.com/milseman), [Karoy Lorentey](https://github.com/lorentey)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: TBD

#### Revision history

* **v1** Initial version

## Introduction

This proposal is the second in the sockets series, after [SYS-0019](0019-socket-descriptor.md) (Socket Descriptors). It adds `SocketAddress`, with IPv4, IPv6 and Unix-domain views; host-address types, with System's own text parsing and printing; name resolution (`getaddrinfo` and `getnameinfo`) with its own error type; and interface index and name lookup. Everything here ships on Darwin, Linux, Android, FreeBSD, OpenBSD and Windows.

## Motivation

Working with socket addresses today means working with the C structs directly: `sockaddr_in`, `sockaddr_in6` and `in_addr`, `sin_len` on Darwin and the BSDs, byte order, `inet_pton`/`inet_ntop`, and `getaddrinfo`, which Windows spells `GetAddrInfoW`, with wide-character strings. Adopters write each of these once per platform.

### Name resolution

swift-corelibs-foundation's `Host` resolves names with two separate implementations: `GetAddrInfoW`/`GetNameInfoW` with wide-character buffers on Windows, and `getaddrinfo`/`getnameinfo` elsewhere, with one `#if` inside the Unix path for how the socket type imports and another for the type of `getnameinfo`'s buffer length.

[swift-corelibs-foundation's `Host._resolve()`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/Foundation/Host.swift#L215-L345):

```swift
internal func _resolve() {
    guard _resolved == false else { return }
#if os(Windows)
    if let info = _info {
      if _type == .current { return _resolveCurrent(withInfo: info) }

      var hints: ADDRINFOW = ADDRINFOW()
      memset(&hints, 0, MemoryLayout<ADDRINFOW>.size)

      switch (_type) {
      case .name:
        hints.ai_flags = AI_PASSIVE | AI_CANONNAME
      case .address:
        hints.ai_flags = AI_PASSIVE | AI_CANONNAME | AI_NUMERICHOST
      case .current:
        break
      }
      hints.ai_family = AF_UNSPEC
      hints.ai_socktype = SOCK_STREAM
      hints.ai_protocol = IPPROTO_TCP.rawValue

      var aiResult: UnsafeMutablePointer<ADDRINFOW>?
      var bSucceeded: Bool = false
      info.withCString(encodedAs: UTF16.self) {
        if GetAddrInfoW($0, nil, &hints, &aiResult) == 0 {
          bSucceeded = true
        }
      }
      guard bSucceeded == true else { return }
      defer { FreeAddrInfoW(aiResult) }

      var wszHostName: [WCHAR] = Array<WCHAR>(repeating: 0, count: Int(NI_MAXHOST))

      while aiResult != nil {
        let aiInfo: ADDRINFOW = aiResult!.pointee
        var sa_len: socklen_t = 0

        switch aiInfo.ai_family {
        case AF_INET:
          sa_len = socklen_t(MemoryLayout<sockaddr_in>.size)
        case AF_INET6:
          sa_len = socklen_t(MemoryLayout<sockaddr_in6>.size)
        default:
          aiResult = aiInfo.ai_next
          continue
        }

        let lookup = { (content: inout [String], flags: Int32) in
          if GetNameInfoW(aiInfo.ai_addr, sa_len, &wszHostName,
                          NI_MAXHOST, nil, 0, flags) == 0 {
            content.append(String(decodingCString: &wszHostName,
                                  as: UTF16.self))
          }
        }

        lookup(&_addresses, NI_NUMERICHOST)
        lookup(&_names, NI_NAMEREQD)
        lookup(&_names, NI_NOFQDN | NI_NAMEREQD)

        aiResult = aiInfo.ai_next
      }

      _resolved = true
    }
#elseif os(WASI) // WASI does not have getaddrinfo
    if let info = _info {
        _names = [info]
        _resolved = true
    }
#else
    if let info = _info {
        var flags: Int32 = 0
        switch (_type) {
        case .name:
            flags = AI_PASSIVE | AI_CANONNAME
        case .address:
            flags = AI_PASSIVE | AI_CANONNAME | AI_NUMERICHOST
        case .current:
            _resolveCurrent(withInfo: info)
            return
        }
        var hints = addrinfo()
        hints.ai_family = PF_UNSPEC
#if os(macOS) || os(iOS) || os(Android) || os(OpenBSD) || canImport(Musl) || os(FreeBSD)
        hints.ai_socktype = SOCK_STREAM
#else
        hints.ai_socktype = Int32(SOCK_STREAM.rawValue)
#endif

        hints.ai_flags = flags

        var res0: UnsafeMutablePointer<addrinfo>? = nil
        let r = getaddrinfo(info, nil, &hints, &res0)
        defer {
            freeaddrinfo(res0)
        }
        if r != 0 {
            return
        }
        var res: UnsafeMutablePointer<addrinfo>? = res0
        let host = UnsafeMutablePointer<Int8>.allocate(capacity: Int(NI_MAXHOST))
        defer {
            host.deallocate()
        }
        while res != nil {
            let info = res!.pointee
            let family = info.ai_family
            if family != AF_INET && family != AF_INET6 {
                res = info.ai_next
                continue
            }
            let sa_len: socklen_t = socklen_t((family == AF_INET6) ? MemoryLayout<sockaddr_in6>.size : MemoryLayout<sockaddr_in>.size)
            let lookupInfo = { (content: inout [String], flags: Int32) in
#if os(OpenBSD) || os(FreeBSD)
                let hostlen = size_t(NI_MAXHOST)
#else
                let hostlen = socklen_t(NI_MAXHOST)
#endif
                if getnameinfo(info.ai_addr, sa_len, host, hostlen, nil, 0, flags) == 0 {
                    content.append(String(cString: host))
                }
            }
            lookupInfo(&_addresses, NI_NUMERICHOST)
            lookupInfo(&_names, NI_NAMEREQD)
            lookupInfo(&_names, NI_NOFQDN|NI_NAMEREQD)
            res = info.ai_next
        }
        _resolved = true
    }
#endif
}
```

With this proposal:

```swift
internal func _resolve() {
    guard _resolved == false else { return }
#if os(WASI) // WASI does not have getaddrinfo
    if let info = _info {
        _names = [info]
        _resolved = true
    }
#else
    if let info = _info {
        let flags: SocketAddress.ResolutionFlags
        switch (_type) {
        case .name:
            flags = [.passive, .canonicalName]
        case .address:
            flags = [.passive, .canonicalName, .numericHost]
        case .current:
            _resolveCurrent(withInfo: info)
            return
        }
        let hints = SocketAddress.ResolutionHints(socketType: .stream, flags: flags)
        guard let results = try? SocketAddress.resolve(hostname: info, hints: hints) else { return }
        for result in results where result.family == .ipv4 || result.family == .ipv6 {
            let address = result.address
            if let numeric = try? address.reverseLookup(flags: .numericHost) {
                _addresses.append(numeric.hostname)
            }
            if let name = try? address.reverseLookup(flags: .nameRequired) {
                _names.append(name.hostname)
            }
            if let name = try? address.reverseLookup(flags: [.noFullyQualified, .nameRequired]) {
                _names.append(name.hostname)
            }
        }
        _resolved = true
    }
#endif
}
```

With `resolve` and `reverseLookup`, there's one code path on every platform: the results are copied out (no `freeaddrinfo`), and failures throw a typed error. The WASI branch stays, because WASI is out of scope for this series. swift-nio's resolver has the same split ([`GetaddrinfoResolver.swift:138-246`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/GetaddrinfoResolver.swift#L138-L246), with its WinSDK imports at [39-49](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/GetaddrinfoResolver.swift#L39-L49)), as does its [`makeAddressResolvingHost`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L539-L613), which also calls `gai_strerrorA` on Windows.

### Addresses as values

Adopters reach into the C structs to compare or classify addresses, and the field names differ on Windows (`sin_addr.S_un.S_addr` rather than `sin_addr.s_addr`), so each access is wrapped in `#if`. With this proposal, addresses are values with their own equality and classification, the same on every platform.

[swift-nio's `isMulticast`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L722-L746) (excerpt):

```swift
case .v4(let v4Addr):
    // For IPv4 a multicast address is in the range 224.0.0.0/4.
    // The easy way to check if this is the case is to just mask off
    // the address.
    #if os(Windows)
    let v4WireAddress = v4Addr.address.sin_addr.S_un.S_addr
    let mask = UInt32(0xF000_0000).bigEndian
    let subnet = UInt32(0xE000_0000).bigEndian
    #else
    let v4WireAddress = v4Addr.address.sin_addr.s_addr
    let mask = in_addr_t(0xF000_0000 as UInt32).bigEndian
    let subnet = in_addr_t(0xE000_0000 as UInt32).bigEndian
    #endif
    return v4WireAddress & mask == subnet
case .v6(let v6Addr):
    // For IPv6 a multicast address is in the range ff00::/8.
    // Here we don't need a bitmask, as all the top bits are set,
    // so we can just ask for equality on the top byte.
    var v6WireAddress = v6Addr.address.sin6_addr
    return withUnsafeBytes(of: &v6WireAddress) { $0[0] == 0xff }
```

With this proposal:

```swift
case .v4(let v4Addr):
    return SystemPackage.SocketAddress.IPv4(rawValue: v4Addr.address).address.isMulticast
case .v6(let v6Addr):
    return SystemPackage.SocketAddress.IPv6(rawValue: v6Addr.address).address.isMulticast
```

(swift-nio has its own `SocketAddress`, which shadows System's inside NIO, so the module name qualifies it here.) NIO's [`==`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L618-L717) has the same `#if os(Windows)` at every `s_addr` access; `IPv4` and `IPv6` equality in this proposal compare the same fields NIO does.

### Constants and builders

The same goes for constants and builders:

- swift-corelibs-foundation defines `INADDR_ANY` and `INADDR_LOOPBACK` itself where its modules don't import them ([`Port.swift:103-134`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/Foundation/Port.swift#L103-L134), shown in [SYS-0019](0019-socket-descriptor.md)). They become `SocketAddress.IPv4.Address.any` and `.loopback`.
- Its `fileprivate` `sockaddr_in`/`sockaddr_in6` builders ([`Port.swift:185-304`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/Foundation/Port.swift#L185-L304)) become `IPv4(address:port:)` and the Swift-named members on the C structs, and its `inet_pton` calls ([`Port.swift:570`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/Foundation/Port.swift#L570), [`583`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/Foundation/Port.swift#L583)) become `IPv4.Address(_:)` and `IPv6.Address(_:)`.
- swift-nio's [`init(ipAddress:port:)`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L375-L455) becomes `IPv4(_:port:)`/`IPv6(_:port:)`, and IPv6 zones work on Windows too (NIO [throws there](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L395-L399)).
- swift-nio's [`init(unixDomainSocketPath:)`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L344-L363) becomes `Unix(FilePath(path))`.
- swift-nio's [`if_nametoindex`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/Interfaces.swift#L179) calls become `NetworkInterface(named:)`.

## Proposed solution

We introduce `SocketAddress`, which holds any socket address (a `sockaddr_storage` plus its length), and three views of it, `SocketAddress.IPv4`, `IPv6` and `Unix`, each of which stores exactly its C struct. The host types `IPv4.Address` and `IPv6.Address` hold an address without a port; System parses and prints them itself, the same on every platform. `NetworkInterface` names a network interface by its index. `SocketAddress.resolve` and `reverseLookup` wrap `getaddrinfo` and `getnameinfo`, and throw `AddressResolutionError`.

Socket operations that take addresses come in [SYS-0021](0021-socket-operations.md).

## Detailed design

See the **Appendix** for a table of Swift API to C mappings.

All types are `Sendable`. All API is `@_alwaysEmitIntoClient` over `@usableFromInline` internals, except the `description` and `debugDescription` properties, as in [SYS-0019](0019-socket-descriptor.md). New API is `@available(System 199, *)` until a release is assigned. Nothing in this pitch uses spans, so it sets no OS availability floor of its own.

Entries with an unsafe type in their signature are written `@unsafe`. `withUnsafe*` methods and `init(unsafeUninitializedCapacity:)`, which hand out initialized, bounds-correct memory, are `@safe`.

### `CInterop` typealiases

| Alias | Unix | Windows |
|---|---|---|
| `CInterop.SockAddr` | `sockaddr` | `sockaddr` (`SOCKADDR`) |
| `CInterop.SocketLength` | `socklen_t` | `socklen_t` (`int`) |
| `CInterop.SockAddrStorage` | `sockaddr_storage` | `sockaddr_storage` |
| `CInterop.SockAddrIn` | `sockaddr_in` | `sockaddr_in` |
| `CInterop.SockAddrIn6` | `sockaddr_in6` | `sockaddr_in6` |
| `CInterop.SockAddrUn` | `sockaddr_un` | `sockaddr_un` (`afunix.h`) |
| `CInterop.AddressFamily` | `sa_family_t` | `ADDRESS_FAMILY` |
| `CInterop.InAddr` | `in_addr` | `IN_ADDR` |
| `CInterop.In6Addr` | `in6_addr` | `IN6_ADDR` |

`addrinfo`/`ADDRINFOW` stay internal: resolution copies its results out.

The scalar aliases (`SocketLength`, `AddressFamily`) follow released `CInterop`'s descriptive names, such as `DeviceID` for `dev_t`; the struct aliases, such as `SockAddr`, follow `CInterop.Stat`.

### `SocketAddress`

```swift
/// A socket address of any family: `sockaddr_storage` plus a length.
@frozen
public struct SocketAddress: Sendable, Hashable, CustomStringConvertible {
  // Stored (internal): the storage (`CInterop.SockAddrStorage`), then the length (`CInterop.SocketLength`).

  /// An empty address: length 0, family `.unspecified`.
  public init()

  /// Copies `length` bytes from `address`; zero-fills the rest of the storage.
  /// Doesn't validate the family or rewrite `sa_len`.
  /// Precondition: `0 <= length <= capacity`.
  @unsafe
  public init(address: UnsafePointer<CInterop.SockAddr>, length: CInterop.SocketLength)

  /// The storage size: `MemoryLayout<CInterop.SockAddrStorage>.size`
  /// (128, or 256 on OpenBSD).
  public static var capacity: Int { get }

  /// The address family; `.unspecified` when empty.
  public var family: SocketDescriptor.Domain { get }

  /// The address length in bytes.
  public var length: Int { get }

  /// Whether the length is 0.
  public var isEmpty: Bool { get }

  /// Calls `body` with a pointer to the address and its length.
  @safe
  public func withUnsafePointer<R, E: Error>(
    _ body: (UnsafePointer<CInterop.SockAddr>, CInterop.SocketLength) throws(E) -> R
  ) throws(E) -> R

  /// Fills a new address from a C call. The storage is zeroed and `capacity`
  /// is passed as the length; afterward the length is clamped to `0...capacity`.
  /// A failed C call must throw.
  @safe
  public init<E: Error>(
    unsafeUninitializedCapacity body: (UnsafeMutablePointer<CInterop.SockAddr>, inout CInterop.SocketLength) throws(E) -> Void
  ) throws(E)

  /// Edits the address in place: passes the current contents and length;
  /// afterward the length is clamped to `0...capacity`. To receive an address
  /// from a C call, use `init(unsafeUninitializedCapacity:)` instead: an empty
  /// address passes length 0.
  @safe
  public mutating func withUnsafeMutablePointer<R, E: Error>(
    _ body: (UnsafeMutablePointer<CInterop.SockAddr>, inout CInterop.SocketLength) throws(E) -> R
  ) throws(E) -> R

  /// Resets the address to empty.
  public mutating func clear()

  /// `192.0.2.1:80`, `[2001:db8::1]:443`, a Unix path, `(unnamed)`, `(empty)`,
  /// or `SocketAddress(family: 18, length: 20)`. Never performs I/O.
  public var description: String { get }
}
```

Notes:

- **Layout:** `@frozen`, storage first, then the length, so a pointer to the storage is a valid `sockaddr *` of `capacity` bytes. Larger on OpenBSD.
- **Lengths:** `init(address:length:)` traps on a length outside `0...capacity`; `init(unsafeUninitializedCapacity:)` and `withUnsafeMutablePointer` clamp the length to `0...capacity`.
- **`@safe` despite the label:** `init(unsafeUninitializedCapacity:)` zeroes the storage before calling `body` and clamps the length afterward, so nothing `body` does can leave the address holding uninitialized memory or a bad length. Writes through the pointer inside `body` still need `unsafe`. The standard library marks `String.init(unsafeUninitializedCapacity:initializingUTF8With:)` `@safe` for the same reason; `Array`'s counterpart stays unsafe because it can't check the count it's given.
- **Equality and hashing:** `ipv4`, `ipv6` and `unix` families compare through their views' equality, so a kernel-returned address equals a user-built one even when `sin_zero`, `sa_len` or the stored length differ. Other families, and IP or Unix addresses whose view is `nil`, compare length and bytes in `0..<length`, skipping `sa_len`. Empty addresses are equal. `hash(into:)` hashes the same components.
- **`description`:** IPv6 shows a numeric zone when the scope ID is nonzero (`[fe80::1%4]:80`). Linux abstract names print as `@name`, with non-printable bytes as `\xHH`.

### `SocketAddress.IPv4`

```swift
extension SocketAddress {
  /// An IPv4 socket address.
  ///
  /// Stores exactly a `sockaddr_in`.
  @frozen
  public struct IPv4: RawRepresentable, Sendable, Hashable, BitwiseCopyable, CustomStringConvertible {
    // BitwiseCopyable on Unix only (#if !os(Windows))
    /// The C struct, stored as given (not validated).
    public var rawValue: CInterop.SockAddrIn
    public init(rawValue: CInterop.SockAddrIn)

    /// Sets the family (and `sin_len` on Darwin and the BSDs) and zeroes `sin_zero`.
    public init(address: Address, port: UInt16)

    /// The host address (`sin_addr`).
    public var address: Address { get set }

    /// The port, in host byte order (stored in network order in `sin_port`).
    public var port: UInt16 { get set }

    /// `0.0.0.0` with the given port.
    ///
    /// The corresponding C constant is `INADDR_ANY`.
    public static func any(port: UInt16) -> IPv4

    /// `127.0.0.1` with the given port.
    ///
    /// The corresponding C constant is `INADDR_LOOPBACK`.
    public static func loopback(port: UInt16) -> IPv4

    /// Parses an `IPv4.Address` string (see **Text forms**).
    public init?(_ address: String, port: UInt16)

    /// `192.0.2.1:80`.
    public var description: String { get }

    /// An IPv4 host address.
    ///
    /// Stores exactly an `in_addr`.
    @frozen
    public struct Address: RawRepresentable, Sendable, Hashable, BitwiseCopyable,  // BitwiseCopyable: Unix only
                           LosslessStringConvertible {
      public let rawValue: CInterop.InAddr
      public init(rawValue: CInterop.InAddr)

      /// `Address(127, 0, 0, 1)`.
      public init(_ a: UInt8, _ b: UInt8, _ c: UInt8, _ d: UInt8)

      /// Host byte order: `0x7F00_0001` is `127.0.0.1`.
      public init(bits: UInt32)
      public var bits: UInt32 { get }

      /// `nil` unless exactly 4 bytes, in network order.
      public init?(bytes: some Collection<UInt8>)

      /// `0.0.0.0`.
      ///
      /// The corresponding C constant is `INADDR_ANY`.
      public static var any: Address { get }

      /// `127.0.0.1`.
      ///
      /// The corresponding C constant is `INADDR_LOOPBACK`.
      public static var loopback: Address { get }

      /// `255.255.255.255`.
      ///
      /// The corresponding C constant is `INADDR_BROADCAST`.
      public static var broadcast: Address { get }

      /// `0.0.0.0`.
      public var isUnspecified: Bool { get }

      /// `127.0.0.0/8`.
      public var isLoopback: Bool { get }

      /// `224.0.0.0/4`.
      public var isMulticast: Bool { get }

      /// Parses dotted decimal (see **Text forms**).
      public init?(_ description: String)

      /// Dotted decimal, no leading zeros.
      public var description: String { get }
    }
  }
}
```

### `SocketAddress.IPv6`

```swift
extension SocketAddress {
  /// An IPv6 socket address.
  ///
  /// Stores exactly a `sockaddr_in6`.
  @frozen
  public struct IPv6: RawRepresentable, Sendable, Hashable, CustomStringConvertible {
    public var rawValue: CInterop.SockAddrIn6
    public init(rawValue: CInterop.SockAddrIn6)

    public init(address: Address, port: UInt16, flowLabel: UInt32 = 0, scopeID: UInt32 = 0)

    /// The host address (`sin6_addr`).
    public var address: Address { get set }

    /// The port, in host byte order.
    public var port: UInt16 { get set }

    /// The low 20 bits of `sin6_flowinfo` (network order in the struct).
    /// The setter keeps the other bits. Precondition: `value < 1 << 20`.
    public var flowLabel: UInt32 { get set }

    /// `sin6_scope_id`: an interface index for link-local scope.
    public var scopeID: UInt32 { get set }

    /// `::` with the given port.
    ///
    /// The corresponding C constant is `in6addr_any`.
    public static func any(port: UInt16) -> IPv6

    /// `::1` with the given port.
    ///
    /// The corresponding C constant is `in6addr_loopback`.
    public static func loopback(port: UInt16) -> IPv6

    /// Parses an `IPv6.Address` string, optionally followed by `%zone`
    /// (see **Text forms**).
    public init?(_ address: String, port: UInt16)

    /// `[2001:db8::1]:443`, `[fe80::1%4]:80`.
    public var description: String { get }

    /// An IPv6 host address.
    ///
    /// Stores exactly an `in6_addr`.
    @frozen
    public struct Address: RawRepresentable, Sendable, Hashable,
                           LosslessStringConvertible {
      public let rawValue: CInterop.In6Addr
      public init(rawValue: CInterop.In6Addr)

      /// Eight groups, each in host byte order.
      public init(_ g0: UInt16, _ g1: UInt16, _ g2: UInt16, _ g3: UInt16,
                  _ g4: UInt16, _ g5: UInt16, _ g6: UInt16, _ g7: UInt16)

      /// `nil` unless exactly 16 bytes.
      public init?(bytes: some Collection<UInt8>)

      /// Calls `body` with the 16 address bytes.
      @safe
      public func withUnsafeBytes<R, E: Error>(
        _ body: (UnsafeRawBufferPointer) throws(E) -> R
      ) throws(E) -> R

      /// `::`.
      ///
      /// The corresponding C constant is `in6addr_any`.
      public static var any: Address { get }

      /// `::1`.
      ///
      /// The corresponding C constant is `in6addr_loopback`.
      public static var loopback: Address { get }

      /// `::ffff:a.b.c.d`.
      public init(ipv4Mapped: IPv4.Address)

      /// Non-nil only for `::ffff:0:0/96`.
      public var ipv4Mapped: IPv4.Address? { get }

      /// `::`.
      public var isUnspecified: Bool { get }

      /// `::1`.
      public var isLoopback: Bool { get }

      /// `ff00::/8`.
      public var isMulticast: Bool { get }

      /// `fe80::/10`.
      public var isLinkLocal: Bool { get }

      /// Parses RFC 4291 text; rejects a zone (see **Text forms**).
      public init?(_ description: String)

      /// RFC 5952 text.
      public var description: String { get }
    }
  }
}
```

Notes:

- **Layout equivalence:** each type stores exactly its C struct, so `MemoryLayout<SocketAddress.IPv4>.size == MemoryLayout<sockaddr_in>.size`, and so on.
- **`BitwiseCopyable`:** `IPv4` and `IPv4.Address` (on Unix) and `Unix` declare it, so they work with [SYS-0022](0022-socket-messages.md)'s `unsafeValue(as:)` and `appendMessage(_:value:)`. `IPv6` and `IPv6.Address` don't: `in6_addr`'s only field is a C union on every platform, and Swift doesn't infer `BitwiseCopyable` for imported unions or for structs that contain one. Windows `IN_ADDR` holds its address in a union too, so on Windows `IPv4` doesn't declare it either.
- **`rawValue`:** on the socket address types (`IPv4`, `IPv6`, `Unix`) it follows `Stat`: public, mutable, not validated, so fields such as the port can be edited in place. The host `Address` types are plain values, and declare it with `let`.
- **Ports** are in host byte order everywhere.
- **Equality:** `IPv4` compares family, port and address, ignoring `sin_zero` and `sin_len`. `IPv6` is strict: family, port, the whole `sin6_flowinfo`, address and scope ID. The host `Address` types compare their bits. swift-nio uses the same semantics.

### Swift-named members on the C structs

```swift
extension CInterop.SockAddrIn {
  public init(address: SocketAddress.IPv4.Address, port: UInt16)
  public var address: SocketAddress.IPv4.Address { get set }
  public var port: UInt16 { get set }
}

extension CInterop.SockAddrIn6 {
  public init(address: SocketAddress.IPv6.Address, port: UInt16,
              flowLabel: UInt32 = 0, scopeID: UInt32 = 0)
  public var address: SocketAddress.IPv6.Address { get set }
  public var port: UInt16 { get set }
  public var flowLabel: UInt32 { get set }
  public var scopeID: UInt32 { get set }
}

extension CInterop.SockAddrUn {
  public var path: FilePath { get }
}

extension CInterop.SockAddr {
  /// Traps if the value doesn't fit `CInterop.AddressFamily` (8 bits on Darwin and the BSDs).
  public var family: SocketDescriptor.Domain { get set }
}

extension CInterop.SockAddrStorage {
  /// Traps if the value doesn't fit `CInterop.AddressFamily`.
  public var family: SocketDescriptor.Domain { get set }
}
```

- Each member has the same name, type and semantics as the wrapper's member, and the wrapper's member is implemented by it.
- Not added: members on `in_addr`/`in6_addr` (use `IPv4.Address(rawValue:)`), and a settable `path` on `sockaddr_un` (setting can fail; use `SocketAddress.Unix`).

### `SocketAddress.Unix`

```swift
extension SocketAddress {
  /// A Unix-domain socket address.
  ///
  /// Stores exactly a `sockaddr_un`.
  @frozen
  public struct Unix: RawRepresentable, Sendable, Hashable, BitwiseCopyable, CustomStringConvertible {
    public var rawValue: CInterop.SockAddrUn
    public init(rawValue: CInterop.SockAddrUn)

    /// `nil` if the path's byte count exceeds `maxPathLength`, or on Windows
    /// if the path can't be encoded as UTF-8;
    /// an empty path gives `.unnamed`.
    public init?(_ path: FilePath)

    /// The `sun_path` capacity minus one: 103 on Darwin and the BSDs,
    /// 107 on Linux, Android and Windows.
    public static var maxPathLength: Int { get }

    /// An address with an empty path.
    public static var unnamed: Unix { get }

    /// The `sun_path` bytes up to the first NUL or the capacity.
    public var path: FilePath { get }

    /// Whether the path is empty.
    public var isUnnamed: Bool { get }

    /// The path, or `(unnamed)`.
    public var description: String { get }
  }
}
```

Notes:

- **`maxPathLength`:** every address System builds is NUL-terminated inside `sun_path`. OpenBSD rejects a full 104-byte path, and FreeBSD rejects one when the length counts the NUL, as System's lengths do. swift-nio's limit is 103 on every platform. Reading accepts longer, unterminated kernel-returned paths.
- **Unnamed:** binding `.unnamed` autobinds to an abstract name on Linux and Android, and fails with `EINVAL` on Darwin and FreeBSD. An unnamed peer reads back as `isUnnamed` on Darwin, Linux, Android, FreeBSD and OpenBSD (Windows doesn't autobind; see **Windows**).
- **Linux abstract names:** not representable by `Unix`; `SocketAddress` holds them losslessly and `SocketAddress.unix` returns `nil` for them (see **Future directions**).
- **Equality:** `sun_family` plus the `sun_path` bytes up to the first NUL or the capacity; `sun_len` and bytes after the NUL are ignored (swift-nio's rule; Darwin's `getsockname` returns the bytes the binder passed).
- **Path encoding:** on Unix, `FilePath`'s bytes are copied unchanged. On Windows, `sun_path` holds UTF-8, so `init?(_:)` returns `nil` for a path that can't be encoded as UTF-8, such as one with an unpaired surrogate. Reading `path` decodes `sun_path` as UTF-8, replacing invalid bytes with U+FFFD.

### Conversions

```swift
extension SocketAddress {
  /// Sets the length to `sizeof(sockaddr_in)` and, on Darwin and the BSDs, `sa_len`.
  public init(ipv4: IPv4)

  /// `nil` unless the family is `.ipv4` and the length is at least `sizeof(sockaddr_in)`.
  public var ipv4: IPv4? { get }

  /// Sets the length to `sizeof(sockaddr_in6)` and, on Darwin and the BSDs, `sa_len`.
  public init(ipv6: IPv6)

  /// `nil` unless the family is `.ipv6` and the length is at least `sizeof(sockaddr_in6)`.
  public var ipv6: IPv6? { get }

  /// Length `offsetof(sun_path) + pathBytes + 1` for a path,
  /// `offsetof(sun_path)` for an unnamed address.
  public init(unix: Unix)

  /// `nil` unless the family is `.unix`; `nil` for Linux abstract names.
  public var unix: Unix? { get }
}
```

- Abstract names (`length > offsetof(sun_path)` and `sun_path[0] == 0`) are detected on Linux and Android only. The BSDs and Darwin return a 16-byte `sun_noname` (family `AF_UNIX`, empty path) that reads as unnamed.
- `unix` copies `MemoryLayout<sockaddr_un>.size` bytes, never `length` bytes (Linux reports 111 for a 108-byte path).

### Text forms

System parses and prints addresses itself, in Swift, without `inet_pton`, `inet_ntop` or `getaddrinfo(AI_NUMERICHOST)`. The output is identical on every platform, needs no `WSAStartup`, and doesn't vary with locale or C library.

| API | Accepts / produces | Closest C |
|---|---|---|
| `IPv4.Address.init?(_:)` | Exactly four decimal parts, each 0 to 255, separated by `.`. No leading zeros (`0` is allowed; `01` is not), no shorthand (`127.1`), no hex or octal, no surrounding space. | `inet_pton(AF_INET)` as glibc, musl and FreeBSD implement it |
| `IPv4.Address.description` | Dotted decimal, no leading zeros | `inet_ntop(AF_INET)` |
| `IPv6.Address.init?(_:)` | RFC 4291 section 2.2: 1 to 4 hex digits per group, case-insensitive, at most one `::` (which may stand for a single group), optional trailing dotted IPv4 under the IPv4 rules. Rejects `%`. | `inet_pton(AF_INET6)` |
| `IPv6.Address.description` | RFC 5952 section 4: lowercase, no leading zeros, `::` for the longest run of two or more zero groups (the first on ties), never for a single group. Dotted form (section 5) only for IPv4-mapped `::ffff:0:0/96`. | `inet_ntop(AF_INET6)`, minus platform variations |
| `IPv4.init?(_:port:)` | an `IPv4.Address` string | |
| `IPv6.init?(_:port:)` | an `IPv6.Address` string, optionally followed by `%zone` (RFC 4007 section 11). A decimal zone is the scope ID (at most `UInt32.max`). Any other zone is an interface name, looked up with `NetworkInterface(named:)`; `nil` if not found. An empty zone is rejected. | `getaddrinfo(AI_NUMERICHOST)` with a zone |
| `IPv4.description`, `IPv6.description`, `SocketAddress.description` | as in **`SocketAddress`** (zone always numeric) | |


There's no `ExpressibleByStringLiteral` in this proposal; see **Future directions**.

### `NetworkInterface`

```swift
/// A network interface, identified by its index.
@frozen
public struct NetworkInterface: RawRepresentable, Sendable, Hashable, Codable, CustomStringConvertible {
  /// The interface index; 0 means "none".
  public let rawValue: UInt32
  public init(rawValue: UInt32)

  /// Looks up an interface by its name, a C string passed unchanged.
  /// `nil` when the lookup returns 0, or without a lookup when the name is
  /// `IF_NAMESIZE` bytes or longer.
  ///
  /// The corresponding C function is `if_nametoindex`.
  public init?(named name: UnsafePointer<CChar>)

  /// Looks up an interface by its name.
  /// `nil` when the lookup fails, or without a lookup when the name contains a
  /// NUL or, on Unix, its UTF-8 count is at least `IF_NAMESIZE`.
  ///
  /// The corresponding C function is `if_nametoindex` (Windows:
  /// `ConvertInterfaceNameToLuidW`, then `ConvertInterfaceLuidToIndex`).
  public init?(named name: String)

  /// Calls `body` with the interface's name as a C string; `nil` when the
  /// lookup fails.
  ///
  /// The corresponding C function is `if_indextoname`.
  public func withName<Result, E: Error>(
    _ body: (UnsafePointer<CChar>) throws(E) -> Result
  ) throws(E) -> Result?

  /// The interface's name; `nil` when the lookup fails or the name isn't
  /// valid UTF-8 (on Windows, valid UTF-16).
  ///
  /// The corresponding C function is `if_indextoname` (Windows:
  /// `ConvertInterfaceIndexToLuid`, then `ConvertInterfaceLuidToNameW`).
  public func name() -> String?

  /// The index as decimal; performs no lookup.
  public var description: String { get }
}
```

- **Why it's here:** IPv6 zone text needs it, and the socket options pitch's multicast accessors ([SYS-0023](0023-socket-options.md)) take it. IPv4 multicast uses interface indices too, so it isn't a method on `IPv6`.
- **Optional, not throwing:** Windows `if_nametoindex` documents that "it is not possible to determine an error code". On Linux, glibc and musl open a socket for `ioctl(SIOCGIFINDEX)`, so 0 can mean `EMFILE` as well as "no such interface". The doc says so. The Windows `String` forms could report errors, but return `nil` like the other forms.
- **Names:** the C-string forms pass bytes unchanged, as `FilePath(platformString:)` does; the `String` forms are conveniences over them. On Windows the C-string forms take the active code page, so the `String` forms call the wide-character functions `ConvertInterfaceNameToLuidW` and `ConvertInterfaceLuidToNameW` instead; Microsoft says the ConvertInterface functions are preferred over `if_nametoindex` and `if_indextoname`. `name()` returns `nil` rather than repairing invalid text, because a repaired name wouldn't find the same interface again.
- **Name check:** musl copies the name with an unterminated `strncpy` and the kernel cuts it at 15 bytes, so a long name could match a different interface. glibc already rejects it. On Windows, `ConvertInterfaceNameToLuidW` rejects overlong names itself, so the `String` form checks only for a NUL there.
- **Android:** available at every API level.


### Name resolution

```swift
extension SocketAddress {
  /// Hints for `resolve`.
  @frozen
  public struct ResolutionHints: Sendable, Hashable {
    /// `nil`: `AF_UNSPEC`.
    public var family: SocketDescriptor.Domain?
    /// `nil`: 0 (any).
    public var socketType: SocketDescriptor.ConnectionType?
    /// `nil`: 0 (any).
    public var `protocol`: SocketDescriptor.ProtocolID?
    public var flags: ResolutionFlags

    public init(family: SocketDescriptor.Domain? = nil,
                socketType: SocketDescriptor.ConnectionType? = nil,
                protocol: SocketDescriptor.ProtocolID? = nil,
                flags: ResolutionFlags = [])
  }

  /// Flags for `resolve`.
  @frozen
  public struct ResolutionFlags: OptionSet, Sendable, Hashable, Codable, CustomStringConvertible {
    public let rawValue: CInt
    public init(rawValue: CInt)

    /// The corresponding C constant is `AI_PASSIVE`.
    public static var passive: ResolutionFlags { get }

    /// The corresponding C constant is `AI_CANONNAME`.
    public static var canonicalName: ResolutionFlags { get }

    /// The corresponding C constant is `AI_NUMERICHOST`.
    public static var numericHost: ResolutionFlags { get }

    #if !os(Windows)
    /// The corresponding C constant is `AI_NUMERICSERV`.
    public static var numericService: ResolutionFlags { get }
    #endif

    #if !os(Android) && !os(OpenBSD)
    /// The corresponding C constant is `AI_V4MAPPED`.
    public static var v4Mapped: ResolutionFlags { get }

    /// The corresponding C constant is `AI_ALL`.
    public static var all: ResolutionFlags { get }
    #endif

    /// The corresponding C constant is `AI_ADDRCONFIG`.
    public static var addressConfigured: ResolutionFlags { get }
  }

  /// One result of `resolve`.
  @frozen
  public struct ResolvedAddress: Sendable, Hashable {
    /// `ai_family`.
    public let family: SocketDescriptor.Domain
    /// `ai_socktype`.
    public let socketType: SocketDescriptor.ConnectionType
    /// `ai_protocol`.
    public let `protocol`: SocketDescriptor.ProtocolID
    /// Copied from `ai_addr`/`ai_addrlen`.
    public let address: SocketAddress
    /// `ai_canonname`; only on the first element.
    public let canonicalName: String?

    /// For tests and mock resolvers; no invariant ties the fields together.
    public init(family: SocketDescriptor.Domain, socketType: SocketDescriptor.ConnectionType,
                protocol: SocketDescriptor.ProtocolID, address: SocketAddress,
                canonicalName: String? = nil)
  }

  /// Resolves a host name and service. Blocks the calling thread.
  ///
  /// The corresponding C function is `getaddrinfo`.
  public static func resolve(hostname: String? = nil, service: String? = nil,
                             hints: ResolutionHints = ResolutionHints())
    throws(AddressResolutionError) -> [ResolvedAddress]

  /// Passes the port as a numeric service, adding `.numericService` where it is
  /// available. Blocks the calling thread.
  ///
  /// The corresponding C function is `getaddrinfo`.
  public static func resolve(hostname: String?, port: UInt16,
                             hints: ResolutionHints = ResolutionHints())
    throws(AddressResolutionError) -> [ResolvedAddress]

  /// Flags for `reverseLookup`.
  @frozen
  public struct ReverseResolutionFlags: OptionSet, Sendable, Hashable, Codable, CustomStringConvertible {
    public let rawValue: CInt
    public init(rawValue: CInt)

    /// The corresponding C constant is `NI_NUMERICHOST`.
    public static var numericHost: ReverseResolutionFlags { get }

    /// The corresponding C constant is `NI_NUMERICSERV`.
    public static var numericService: ReverseResolutionFlags { get }

    /// The corresponding C constant is `NI_DGRAM`.
    public static var datagram: ReverseResolutionFlags { get }

    /// The corresponding C constant is `NI_NOFQDN`.
    public static var noFullyQualified: ReverseResolutionFlags { get }

    /// The corresponding C constant is `NI_NAMEREQD`.
    public static var nameRequired: ReverseResolutionFlags { get }
  }

  /// The result of `reverseLookup`.
  @frozen
  public struct ReverseLookupResult: Sendable, Hashable {
    public let hostname: String
    public let service: String

    /// For tests and mock resolvers.
    public init(hostname: String, service: String)
  }

  /// Looks up the host and service names for this address. Blocks the calling thread.
  ///
  /// The corresponding C function is `getnameinfo`.
  public func reverseLookup(flags: ReverseResolutionFlags = [])
    throws(AddressResolutionError) -> ReverseLookupResult
}
```

Notes:

- **Results are an owning array.** System copies each `addrinfo` entry into a `ResolvedAddress`, then calls `freeaddrinfo` (`FreeAddrInfoW`) before returning, on success and failure alike. No C memory escapes.
- **Strings:** Unix passes `hostname` and `service` as UTF-8 C strings, with no IDN encoding. A `hostname` or `service` containing a NUL throws `.unknownName` before any lookup.
- **Buffers:** `reverseLookup` always requests both host and service, into 1025- and 32-byte buffers (`NI_MAXHOST`, `NI_MAXSERV`; musl and OpenBSD define smaller maxima). The `size_t` buffer lengths of bionic, FreeBSD and OpenBSD are hidden. `reverseLookup` returns non-optional strings: without `NI_NAMEREQD`, `getnameinfo` falls back to the numeric form.
- **Text out:** `hostname`, `service` and `canonicalName` are decoded from the C library's bytes as UTF-8 (on Windows, from wide strings), and invalid text is replaced with U+FFFD, as swift-corelibs-foundation's `Host` does today. `NetworkInterface.name()` is the exception, for the reason given there.
- **Length:** for `.ipv4` and `.ipv6`, `reverseLookup` passes `sizeof(sockaddr_in)` or `sizeof(sockaddr_in6)`, not `length`, because OpenBSD's `getnameinfo` fails with `EAI_FAIL` for any other length.
- **Empty flags differ on Darwin:** Darwin treats `ai_flags == 0` as `AI_DEFAULT` (`AI_V4MAPPED_CFG | AI_ADDRCONFIG`), so `family: .ipv6, flags: []` returns IPv4-mapped addresses for a name that has no IPv6 address, on Darwin only. glibc, musl, Android, the BSDs and Windows treat it as no flags. `resolve(hostname:service:hints:)` passes `flags.rawValue` unchanged and documents the difference. On Darwin, a caller who wants no defaults passes Darwin's `AI_UNUSABLE` through `ResolutionFlags(rawValue:)`. `resolve(hostname:port:)` sends `AI_DEFAULT | AI_NUMERICSERV` on Darwin when `hints.flags` is empty, so both forms get the same defaults.
- **Blocking:** both calls block, possibly for seconds, and can't be cancelled. They're thread-safe. They take no `retryOnInterrupt`, because they don't fail with `EINTR`. Run them off latency-sensitive threads (swift-nio offloads to a dispatch queue).

`ReverseResolutionFlags` pairs with `ResolutionFlags`, so the two flag sets read as one family.

### `AddressResolutionError`

```swift
#if os(Windows)
/// `GetAddrInfoW` and `GetNameInfoW` return Winsock codes.
public typealias AddressResolutionError = Win32.SocketError
#else
/// An error from `getaddrinfo` or `getnameinfo`.
@frozen
public struct AddressResolutionError: RawRepresentable, Error, Sendable, Hashable, Codable,
                                      CustomStringConvertible, CustomDebugStringConvertible {
  /// The `EAI_*` value returned, unchanged.
  public let rawValue: CInt

  /// Non-nil only for `.system`: `errno`, read immediately after the call.
  public let systemError: Errno?

  /// `systemError` is `nil`.
  public init(rawValue: CInt)

  /// `rawValue` is `EAI_SYSTEM`.
  public init(systemError: Errno)

  /// `gai_strerror`; for `.system`, followed by the `Errno`'s description.
  public var description: String { get }

  /// For example, `EAI_NONAME (8)`.
  public var debugDescription: String { get }

  /// Matches `rawValue` only.
  public static func ~= (lhs: Self, rhs: any Error) -> Bool

  /// Compares `rawValue` and `systemError`.
  public static func == (lhs: Self, rhs: Self) -> Bool

  /// Hashes `rawValue` and `systemError`.
  public func hash(into hasher: inout Hasher)

  /// Decodes `rawValue` and `systemError` (keyed).
  public init(from decoder: any Decoder) throws

  /// Encodes `rawValue` and `systemError` (keyed).
  public func encode(to encoder: any Encoder) throws

  /// The corresponding C constant is `EAI_AGAIN`.
  public static var temporaryFailure: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_BADFLAGS`.
  public static var invalidFlags: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_FAIL`.
  public static var nonRecoverableFailure: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_FAMILY`.
  public static var addressFamilyNotSupported: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_MEMORY`.
  public static var noMemory: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_NODATA`.
  public static var noAddress: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_NONAME`.
  public static var unknownName: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_SERVICE`.
  public static var serviceNotSupported: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_SOCKTYPE`.
  public static var socketTypeNotSupported: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_SYSTEM`.
  public static var system: AddressResolutionError { get }

  /// The corresponding C constant is `EAI_OVERFLOW`.
  public static var bufferOverflow: AddressResolutionError { get }
}
#endif
```

On Windows, `Win32.SocketError` ([SYS-0019](0019-socket-descriptor.md)) has the lookup codes, so `catch AddressResolutionError.unknownName` compiles and matches on every platform: `addressFamilyNotSupported`, `socketTypeNotSupported`, `temporaryFailure` (`WSATRY_AGAIN`), `invalidFlags` (`WSAEINVAL`), `nonRecoverableFailure` (`WSANO_RECOVERY`), `noMemory` (`WSA_NOT_ENOUGH_MEMORY`), `noAddress` (`WSANO_DATA`), `unknownName` (`WSAHOST_NOT_FOUND`), `serviceNotSupported` (`WSATYPE_NOT_FOUND`).

Notes:

- **Separate types:** `AddressResolutionError` is its own type, separate from `Errno`. System sets `errno` to 0 before the call, so an `EAI_SYSTEM` that leaves it at 0 keeps `systemError == nil`.
- **Equality, hashing and coding** use `rawValue` and `systemError`, and are written explicitly: the standard library's `RawRepresentable` defaults would use `rawValue` alone. `catch AddressResolutionError.system` still matches any `EAI_SYSTEM`, because `~=` compares `rawValue` only.
- **Darwin:** the synchronous `getaddrinfo` maps errno-class failures to `EAI_FAIL` and returns `EAI_SYSTEM` only from its asynchronous entry points. It reports an unsupported socket type or protocol as `EAI_BADHINTS` (12), and never returns `EAI_BADFLAGS` (unknown flags are ignored). Darwin's and FreeBSD's resolvers never return `EAI_NODATA`.
- **`description`:** `gai_strerror` on Unix.

### Descriptions

`ResolutionFlags` and `ReverseResolutionFlags` print as a list, like [SYS-0019](0019-socket-descriptor.md)'s option sets. `SocketAddress`, `IPv4`, `IPv6`, `Unix`, the host `Address` types and `NetworkInterface` print the text forms above. `AddressResolutionError` prints the system's message: `gai_strerror` on Unix, `FormatMessageW` on Windows, with invalid text replaced with U+FFFD.

### Platform availability

Per-platform availability is in the [Appendix](#platform-availability-1).

## Windows

Windows ships with the same API as Unix in this proposal. The differences are underneath it.

Addresses:

- Every type maps one-to-one onto a Winsock struct. `SocketAddress` stores `SOCKADDR_STORAGE` (128 bytes); the family is a 16-bit `ADDRESS_FAMILY`; there's no `sa_len`.
- `in_addr` holds its address in a union (`S_un.S_addr`), `in6_addr` in `u.Byte`/`u.Word`, and `sin6_scope_id` is in an anonymous union with `SCOPE_ID`. The members in this pitch hide all of it; swift-nio needs `#if os(Windows)` at every `s_addr` access today.
- `sockaddr_un` comes from `afunix.h`. `AF_UNIX` needs Windows 10 version 1803 or later, stream sockets only. Same 108-byte `sun_path`, no `sun_len`.
- `AF_UNIX` on Windows doesn't autobind. Microsoft says it accepts abstract addresses; System detects abstract names only on Linux and Android, so on Windows `SocketAddress.unix` reads one as unnamed.

Text forms:

- The same Swift code runs: no `InetPtonW`, no `ws2_32`, no `WSAStartup`.
- An interface-name zone is looked up with `NetworkInterface(named:)`, which takes the NDIS interface name (such as `ethernet_32768`), not the friendly name. Windows displays numeric zones (`fe80::1%12`); System prints and accepts them.

Interfaces:

- The C-string forms call `if_nametoindex`/`if_indextoname`, which take names in the active code page, not UTF-8.
- The `String` forms call the wide-character functions: `ConvertInterfaceNameToLuidW` then `ConvertInterfaceLuidToIndex`, and `ConvertInterfaceIndexToLuid` then `ConvertInterfaceLuidToNameW`. They accept the same names as the C-string forms.
- `withName(_:)` uses a 257-byte buffer and `name()` a 257-character wide one: `IF_NAMESIZE` is 256, "without the terminating NULL". Unix uses 16.

Resolution:

- `resolve` and `reverseLookup` call the wide-character `GetAddrInfoW` and `GetNameInfoW`. swift-nio calls `GetAddrInfoW`, and swift-corelibs-foundation calls both. The ANSI `getaddrinfo` would use the active code page.
- On Windows 8 and later, `GetAddrInfoW` encodes a non-ASCII `hostname` with IDN (Punycode) by default; on Unix the UTF-8 bytes are passed unchanged.
- Both calls first run System's lazy, once-per-process `WSAStartup` ([SYS-0019](0019-socket-descriptor.md)), since `GetAddrInfoW` otherwise fails with `WSANOTINITIALISED`. System never calls `WSACleanup`. A startup failure throws from the call.
- `numericService` is unavailable: Microsoft providers don't support `AI_NUMERICSERV`, and a numeric service string works without it.

Errors:

- `AddressResolutionError` is `Win32.SocketError`: the `EAI_*` codes are Winsock codes, and the calls' other failures (`WSANOTINITIALISED`, a `WSAStartup` failure) are too.
- `description` uses `FormatMessageW`, never `gai_strerrorA`, which Microsoft documents as not thread-safe.
- `.system`, `.bufferOverflow`, `systemError` and `init(systemError:)` are Unix only.

## Source compatibility

This proposal is additive and source-compatible with existing code. It adds three top-level names, `SocketAddress`, `NetworkInterface` and `AddressResolutionError`, plus `CInterop` aliases and members on the imported C structs (`sockaddr_in`, `sockaddr_in6`, `sockaddr_un`, `sockaddr`, `sockaddr_storage`). A file that imports both System and NIOCore and uses the unqualified name `SocketAddress` becomes ambiguous and has to qualify it (`NIOCore.SocketAddress`); none of the adopter code cited here does.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility.

Some resolution flags exist only on some platforms (see **Platform availability** in the Appendix), so cross-platform code guards those uses with `#if`. `resolve` blocks, so adopters keep their offload threads. One visible difference: for IPv4-compatible IPv6 addresses, `description` follows RFC 5952, which differs from the `inet_ntop` of Darwin, glibc and the BSDs.

## Future directions

- **String literals for IP addresses:** `let a: SocketAddress.IPv4 = "127.0.0.1:8080"`, trapping on bad text as released `FilePath.Component` and `FilePath.Root` literals do. One constraint: an IPv6 literal accepts only a numeric zone, so a literal never looks up an interface. Adding the conformance later is compatible.
- **Linux abstract Unix names:** `SocketAddress` already holds them losslessly; a later addition such as `SocketAddress(unixAbstractName:)` or `isUnixAbstract` is purely additive.
- **Network interfaces and host name:** enumeration (`getifaddrs`, `GetAdaptersAddresses`), interface flags, link-layer addresses and `gethostname`. Windows models enumeration differently (adapters with address lists), Android gates `getifaddrs` at API 24, and `gethostname` has three Windows mappings with different results.
- **`Codable`** on the address types: adding it later is compatible (`Stat` isn't `Codable` either).
- **Skipping the host or service in `reverseLookup`** (saves an `/etc/services` lookup): additive later.
- **vsock and Hyper-V addresses:** not planned for now.

## Alternatives considered

Address design:

- **An enum `SocketAddress` (`.ipv4`, `.ipv6`, `.unix`):** lost because a struct wraps `sockaddr_storage` directly and handles platform-specific and unknown families.
- **Separate top-level types per family:** lost because every operation taking an address would need overloads, and `accept` returns an address of unknown family.
- **Exposing the C structs only:** lost because it keeps byte order, structure initialization and lengths in user code.
- **Typealiasing the views to the C structs:** lost because it needs retroactive conformances on imported types, and `IPv4()` would zero-initialize with the wrong family.
- **Views only, with no Swift-named members on the C structs:** lost because adopters that keep C structs (swift-nio, swift-corelibs-foundation) want the same vocabulary on them.
- **A separate `SocketAddress.Family` type over `sa_family_t`:** lost because it duplicates `Domain`'s values, needs conversions at every resolve-then-open, and has a per-platform width.
- **A different top-level name:** `NIOCore.SocketAddress` is also public, so a file importing both has to qualify the name. Kept, as the plain name for the concept.
- **Host types named `Host`, or top-level `IPv4Address`:** `Host` reads like a host name and the `Foundation` module has a `Host` class; `IPv4Address` clashes with Network.framework.
- **`IPv6` equality on address and port only:** lost because the scope ID matters for link-local routing.
- **`Unix.maxPathLength` of 104 or 108:** lost because OpenBSD rejects a path that fills `sun_path`, and FreeBSD rejects one when the length counts the NUL, as System's lengths do.
- **Adding Linux abstract names to `Unix` now:** lost because `Unix` would need a stored length (breaking layout equivalence with `sockaddr_un`) or a non-`FilePath` representation.
- **`withUnsafePointer` only:** lost; a mutable twin allows in-place edits, and `init(unsafeUninitializedCapacity:)` fills from a C call.
- **`Codable` address types:** left out, as `Stat` isn't; adding it later is compatible.

Text forms:

- **Wrapping `inet_pton`/`inet_ntop`:** lost because results differ by platform (leading zeros, dotted forms, zone handling).
- **Accepting `inet_aton` forms (`127.1`, hex, octal):** lost because it's a known hazard and not what `inet_pton` accepts.
- **Accepting leading zeros (`010.1.1.1`):** lost; Darwin, OpenBSD and Android accept it while glibc, musl and FreeBSD reject it, so System rejects it and every accepted string means the same address everywhere.
- **Printing interface names for zones in `description`:** lost because `description` would do I/O and differ by host.
- **An `addressString` property:** lost to `address.description`, printed by System per RFC 5952.
- **`ExpressibleByStringLiteral` now:** deferred to **Future directions**.

Interfaces:

- **Throwing interface lookups:** lost because Windows `if_nametoindex` can't report an error and a Linux 0 can mean `EMFILE`.
- **Passing long names to `if_nametoindex`:** lost; musl copies with an unterminated `strncpy` and the kernel cuts at 15 bytes, so a long name can match a different interface. `init?(named:)` returns `nil` first.
- **ANSI or ASCII-only `String` forms on Windows:** lost to the wide-character functions. The ANSI functions use the active code page. ASCII only would rely on Windows' generated interface names staying ASCII, which nothing documents.
- **Interface enumeration (`getifaddrs`) in this pitch:** deferred; Android gates `getifaddrs` at API 24 and Windows needs `GetAdaptersAddresses`.

Resolution:

- **A noncopyable sequence over the C list, or exposing `UnsafePointer<addrinfo>`:** lost because of complexity with no measured need, and the C lifetime returns (`ADDRINFOW` also differs on Windows).
- **Returning `(addresses, canonicalName)`:** lost; `canonicalName` on the first result, where POSIX puts it, stands.
- **Optional `hostname`/`service` in `ReverseLookupResult`:** non-optional, because `getnameinfo` always fills both.
- **`nil` or an error for invalid text in `hostname`, `service` or `canonicalName`:** lost; callers repair it today (`String(cString:)`, `String(decodingCString:as:)`), and a failure would make the common case harder for text that is rarely invalid.
- **`NI_NUMERICSCOPE`:** left out; glibc, bionic, OpenBSD and Windows don't define it, Darwin ignores it, and System's own text forms already print numeric zones.
- **Sending `AI_UNUSABLE` on Darwin to unify empty flags:** lost; the raw `resolve` keeps each platform's C behavior.
- **Passing a hostname with an embedded NUL to `getaddrinfo`:** lost; C would cut it at the NUL and resolve a different name, so it throws `.unknownName` first.
- **ANSI `getaddrinfo` on Windows:** lost to `GetAddrInfoW`; the ANSI form uses the active code page, so non-ASCII names depend on the system locale.
- **`ReverseLookupFlags`:** names the flags after the call, so one call uses one word. Lost to `ReverseResolutionFlags`, which pairs with `ResolutionFlags` and helps discovery; at call sites the type name is inferred.
- **`reverseResolve` and `ReverseResolutionResult`:** renaming the call to match the flags. Lost; it changes more names for the same consistency.
- **`ResolutionFlags.ipv4Mapped`,** matching `IPv6.Address.ipv4Mapped`: lost to `v4Mapped`, after `AI_V4MAPPED`.
- **No public initializers on the result types:** lost; tests and mock resolvers need to build results.

Errors:

- **A struct with `code` and `message`:** lost to a per-platform typealias following `SocketError` and `Errno`'s `rawValue` shape.
- **One struct on all platforms:** lost because on Windows it would duplicate `Win32.SocketError` for values that are Winsock codes.
- **Throwing `Errno` for `EAI_SYSTEM`:** lost because typed throws needs one type, and converting would mix error domains.
- **An enum with an associated `Errno`:** lost because it isn't `RawRepresentable` and can't hold unknown codes without a catch-all case.
- **C-like member names (`noName`, `noData`, `badFlags`):** lost; two names already match `Errno` on Windows, and `noData` would collide with `Errno.noData`.
- **A `badHints` member:** not POSIX; `EAI_BADHINTS` is reachable through `rawValue`.

Names:

- **`CInterop.SockLen` and `CInterop.SAFamily`:** lost to `SocketLength` and `AddressFamily`, released `CInterop`'s descriptive style.
- **A `get` prefix (`NetworkInterface.getName()`):** lost; released System has none.

## Appendix

### Swift API to C mappings

| Swift | C |
|---|---|
| `SocketAddress` | `sockaddr_storage` plus `socklen_t` |
| `SocketAddress.init(address:length:)`, `withUnsafePointer`, `withUnsafeMutablePointer`, `init(unsafeUninitializedCapacity:)` | `const struct sockaddr *`, `socklen_t` |
| `SocketAddress.family` | `ss_family` |
| `SocketAddress.IPv4` | `sockaddr_in` |
| `SocketAddress.IPv4.Address` | `in_addr` |
| `IPv4.Address.any`, `.loopback`, `.broadcast` | `INADDR_ANY`, `INADDR_LOOPBACK`, `INADDR_BROADCAST` |
| `SocketAddress.IPv6` | `sockaddr_in6` |
| `SocketAddress.IPv6.Address` | `in6_addr` |
| `IPv6.Address.any`, `.loopback` | `in6addr_any`, `in6addr_loopback` |
| `IPv4.port`, `IPv6.port` | `sin_port`, `sin6_port` (`htons`/`ntohs`) |
| `IPv6.flowLabel`, `IPv6.scopeID` | `sin6_flowinfo`, `sin6_scope_id` |
| `SocketAddress.Unix` | `sockaddr_un` |
| `Unix.path` | `sun_path` |
| `IPv4.Address.init?(_:)`, `IPv6.Address.init?(_:)` | `inet_pton` (System's own parser) |
| `IPv4.Address.description`, `IPv6.Address.description` | `inet_ntop` (System's own printer) |
| `NetworkInterface.init?(named:)` | `if_nametoindex` (Windows `String` form: `ConvertInterfaceNameToLuidW`, `ConvertInterfaceLuidToIndex`) |
| `NetworkInterface.withName(_:)`, `name()` | `if_indextoname` (Windows `name()`: `ConvertInterfaceIndexToLuid`, `ConvertInterfaceLuidToNameW`) |
| `SocketAddress.resolve(hostname:service:hints:)` | `getaddrinfo`, `freeaddrinfo` (Windows: `GetAddrInfoW`, `FreeAddrInfoW`) |
| `SocketAddress.ResolutionHints` | `struct addrinfo` hints |
| `SocketAddress.ResolutionFlags` | `AI_*` |
| `SocketAddress.ResolvedAddress` | `struct addrinfo` result |
| `SocketAddress.reverseLookup(flags:)` | `getnameinfo` (Windows: `GetNameInfoW`) |
| `SocketAddress.ReverseResolutionFlags` | `NI_*` |
| `AddressResolutionError` | `EAI_*` (Windows: `WSA*` codes) |
| `AddressResolutionError.description` | `gai_strerror` (Windows: `FormatMessageW`) |

### Platform availability

| Entry | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| `SocketAddress`, `IPv4`, `IPv6` (all members), text forms | yes | yes | yes | yes | yes | yes | yes |
| `SocketAddress.Unix` | yes | yes | yes | yes | yes | yes | 10 version 1803+, stream only |
| `NetworkInterface` | yes | yes | yes | yes | yes | yes | Vista+ |
| Swift-named members on C structs | yes | yes | yes | yes | yes | yes | yes |
| `resolve`, `reverseLookup`, hints, results | yes | yes | yes | yes | yes | yes | yes (`GetAddrInfoW`/`GetNameInfoW`) |
| `AddressResolutionError` | yes (struct) | yes | yes | yes | yes | yes | yes (typealias) |

Flag values per platform (**D**: defined, but rejected or ignored, so left out):

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|---|
| `passive` | `AI_PASSIVE` | 0x1 | 0x1 | 0x1 | 0x1 | 0x1 | 1 | 1 |
| `canonicalName` | `AI_CANONNAME` | 0x2 | 0x2 | 0x2 | 0x2 | 0x2 | 2 | 2 |
| `numericHost` | `AI_NUMERICHOST` | 0x4 | 0x4 | 0x4 | 0x4 | 0x4 | 4 | 4 |
| `numericService` | `AI_NUMERICSERV` | 0x1000 | 0x400 | 0x400 | 0x8 | 0x8 | 16 | **D** 8 ("not supported by Microsoft providers") |
| `v4Mapped` | `AI_V4MAPPED` | 0x800 | 0x8 | 0x8 | **D** 0x800 (`EAI_BADFLAGS`) | 0x800 | not defined | 0x800 (Vista+) |
| `all` | `AI_ALL` | 0x100 | 0x10 | 0x10 | **D** 0x100 (`EAI_BADFLAGS`) | 0x100 | not defined | 0x100 (Vista+) |
| `addressConfigured` | `AI_ADDRCONFIG` | 0x400 | 0x20 | 0x20 | 0x400 | 0x400 | 64 | 0x400 (Vista+) |
| `numericHost` (reverse) | `NI_NUMERICHOST` | 0x2 | 1 | 0x1 | 0x2 | 0x2 | 1 | 2 |
| `numericService` (reverse) | `NI_NUMERICSERV` | 0x8 | 2 | 0x2 | 0x8 | 0x8 | 2 | 8 |
| `noFullyQualified` | `NI_NOFQDN` | 0x1 | 4 | 0x4 | 0x1 | 0x1 | 4 | 1 |
| `nameRequired` | `NI_NAMEREQD` | 0x4 | 8 | 0x8 | 0x4 | 0x4 | 8 | 4 |
| `datagram` | `NI_DGRAM` | 0x10 | 16 | 0x10 | 0x10 | 0x10 | 16 | 0x10 |

Darwin's `AI_MASK` omits `AI_V4MAPPED` and `AI_ALL`, but its resolver never checks it and honors both.

Resolution error codes:

| Member | C | Darwin, Android, FreeBSD | glibc, musl | OpenBSD | Windows |
|---|---|---|---|---|---|
| `temporaryFailure` | `EAI_AGAIN` | 2 | -3 | -3 | `WSATRY_AGAIN` 11002 |
| `invalidFlags` | `EAI_BADFLAGS` | 3 | -1 | -1 | `WSAEINVAL` 10022 |
| `nonRecoverableFailure` | `EAI_FAIL` | 4 | -4 | -4 | `WSANO_RECOVERY` 11003 |
| `addressFamilyNotSupported` | `EAI_FAMILY` | 5 | -6 | -6 | `WSAEAFNOSUPPORT` 10047 |
| `noMemory` | `EAI_MEMORY` | 6 | -10 | -10 | `WSA_NOT_ENOUGH_MEMORY` 8 |
| `noAddress` | `EAI_NODATA` | 7 (Darwin and FreeBSD: visible only in non-strict POSIX modes) | -5 (glibc: `__USE_GNU`) | -5 | `WSANO_DATA` 11004 (the Windows SDK defines `EAI_NODATA` as `EAI_NONAME`) |
| `unknownName` | `EAI_NONAME` | 8 | -2 | -2 | `WSAHOST_NOT_FOUND` 11001 |
| `serviceNotSupported` | `EAI_SERVICE` | 9 | -8 | -8 | `WSATYPE_NOT_FOUND` 10109 |
| `socketTypeNotSupported` | `EAI_SOCKTYPE` | 10 | -7 | -7 | `WSAESOCKTNOSUPPORT` 10044 |
| `system` | `EAI_SYSTEM` | 11 | -11 | -11 | not available |
| `bufferOverflow` | `EAI_OVERFLOW` | 14 (FreeBSD: `__BSD_VISIBLE`) | -12 | -14 | not available |


Platform facts the types rest on:

| Fact | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| `sa_family_t` | 8-bit | `unsigned short` | `unsigned short` | `unsigned short` | 8-bit | 8-bit | `ADDRESS_FAMILY` (`u_short`) |
| `sa_len`/`sin_len`/`sun_len` byte | yes | no | no | no | yes | yes | no |
| `socklen_t` | `__uint32_t` | `unsigned int` | `unsigned` | `int32_t` on 32-bit, `uint32_t` on LP64 | `__uint32_t` | `__uint32_t` | `int` |
| `sizeof(sockaddr_storage)` | 128 | 128 | 128 | 128 | 128 | **256** | 128 |
| `sun_path` capacity | 104 | 108 | 108 | 108 | 104 | 104 | 108 |
| `sin6_flowinfo` byte order | network | network | network | network | network | network | network |
| `IF_NAMESIZE` | 16 | 16 | 16 | 16 | 16 | 16 | 256 (`NDIS_IF_MAX_STRING_SIZE`) |
| `INET_ADDRSTRLEN` / `INET6_ADDRSTRLEN` | 16 / 46 | 16 / 46 | 16 / 46 | 16 / 46 | 16 / 46 | 16 / 46 | **22 / 65** |
