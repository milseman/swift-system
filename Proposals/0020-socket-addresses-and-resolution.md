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

We propose adding socket addresses and name resolution to Swift System, allowing systems-level Swift programs to build, inspect and print the addresses that socket calls take and return, and to resolve host names, on Darwin, Linux, Android, FreeBSD, OpenBSD and Windows.

This proposal is the second in the sockets series, after [SYS-0019](0019-socket-descriptor.md) (Socket Descriptors). It adds `SocketAddress` and its IPv4, IPv6 and Unix-domain views, parsing and printing of IP address text, name resolution with `getaddrinfo` and `getnameinfo`, and lookup of network interfaces by name and index.

Socket operations that take these addresses, such as `bind`, `connect` and `accept`, come next, in [SYS-0021](0021-socket-operations.md).

## Motivation

Socket addresses are C structs, `sockaddr_in`, `sockaddr_in6` and `sockaddr_un`, passed to calls such as `bind`, `connect` and `sendto` as a pointer and a length. Currently, Swift code works with these structs field by field: it converts ports and addresses to network byte order, deals with the length field that Darwin and the BSDs have, and frees the results of `getaddrinfo` by hand. The structs and functions mean the same thing on every platform, but they don't look the same from Swift. Windows reaches the address fields through unions and resolves names with `GetAddrInfoW` and wide strings.

This proposal gives these structs and functions Swift types and names. Where the platforms really differ, such as which resolution flags exist, or Darwin giving an empty set of flags its own defaults, the differences stay visible.

### Name resolution

[swift-nio's `getaddrinfo` resolver](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/GetaddrinfoResolver.swift#L138-L196) has one code path for Windows and one for everything else. They do the same thing, but on Windows the host and port are converted to wide strings, the results come back as an `ADDRINFOW` list freed with `FreeAddrInfoW`, and the error text comes from `gai_strerrorA`, which formats every message into one static buffer shared by all threads, so Microsoft documents it as not thread-safe:

```swift
private func resolveBlocking(host: String, port: Int) {
    #if os(Windows)
    host.withCString(encodedAs: UTF16.self) { wszHost in
        String(port).withCString(encodedAs: UTF16.self) { wszPort in
            var pResult: UnsafeMutablePointer<ADDRINFOW>?

            var aiHints: ADDRINFOW = ADDRINFOW()
            aiHints.ai_socktype = self.aiSocktype.rawValue
            aiHints.ai_protocol = self.aiProtocol.rawValue

            let iResult = GetAddrInfoW(wszHost, wszPort, &aiHints, &pResult)
            guard iResult == 0 else {
                self.fail(
                    SocketAddressError.UnknownHost(
                        host: host,
                        port: port,
                        errorCode: Int(iResult),
                        errorDescription: String(cString: gai_strerrorA(iResult))
                    )
                )
                return
            }

            if let pResult = pResult {
                self.parseAndPublishResults(pResult, host: host)
                FreeAddrInfoW(pResult)
            } else {
                self.fail(SocketAddressError.unsupported)
            }
        }
    }
    #else
    var info: UnsafeMutablePointer<addrinfo>?

    var hint = addrinfo()
    hint.ai_socktype = self.aiSocktype.rawValue
    hint.ai_protocol = self.aiProtocol.rawValue
    let rc = getaddrinfo(host, String(port), &hint, &info)
    guard rc == 0 else {
        self.fail(
            SocketAddressError.UnknownHost(
                host: host,
                port: port,
                errorCode: Int(rc),
                errorDescription: String(cString: gai_strerror(rc))
            )
        )
        return
    }

    if let info = info {
        self.parseAndPublishResults(info, host: host)
        freeaddrinfo(info)
    } else {
        // this is odd, getaddrinfo returned NULL
        self.fail(SocketAddressError.unsupported)
    }
    #endif
}
```

With this proposal, there's one path:

```swift
private func resolveBlocking(host: String, port: Int) {
    let hints = SystemPackage.SocketAddress.ResolutionHints(
        socketType: SocketDescriptor.ConnectionType(rawValue: self.aiSocktype.rawValue),
        protocol: SocketDescriptor.ProtocolID(rawValue: self.aiProtocol.rawValue)
    )
    let results: [SystemPackage.SocketAddress.ResolvedAddress]
    do throws(AddressResolutionError) {
        results = try SystemPackage.SocketAddress.resolve(
            hostname: host, service: String(port), hints: hints)
    } catch {
        self.fail(
            SocketAddressError.UnknownHost(
                host: host,
                port: port,
                errorCode: Int(error.rawValue),
                errorDescription: error.description
            )
        )
        return
    }

    if results.isEmpty {
        self.fail(SocketAddressError.unsupported)
    } else {
        self.parseAndPublishResults(results, host: host)
    }
}
```

`resolve` copies the results into an array and frees the C list itself, so `parseAndPublishResults` loops over the array instead of walking an `addrinfo` or `ADDRINFOW` list, and its `CAddrInfo` typealias goes away, as do the file's Windows imports of `GetAddrInfoW`, `FreeAddrInfoW`, `gai_strerrorA` and `ADDRINFOW`. The error code NIO reports is unchanged; its text now comes from `AddressResolutionError.description`. (swift-nio has its own `SocketAddress`, so the module name qualifies System's here.)

### Address text

Platforms also disagree about address text. [swift-nio's `init(ipAddress:port:)`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L375-L456) tries `inet_pton` for IPv4 and then for IPv6. `inet_pton` doesn't accept a zone, such as the `%eth0` in `fe80::1%eth0`, so for a scoped address NIO calls `getaddrinfo` with `AI_NUMERICHOST` instead, and checks for two macOS behaviors described in its comments. On Windows, it rejects scoped addresses:

```swift
public init(ipAddress: String, port: Int) throws {
    self = try ipAddress.withCString {
        do {
            var ipv4Addr = in_addr()
            try NIOBSDSocket.inet_pton(addressFamily: .inet, addressDescription: $0, address: &ipv4Addr)

            var addr = sockaddr_in()
            addr.sin_family = sa_family_t(NIOBSDSocket.AddressFamily.inet.rawValue)
            addr.sin_port = in_port_t(port).bigEndian
            addr.sin_addr = ipv4Addr

            return .v4(.init(address: addr, host: ""))
        } catch {
            // If `inet_pton` fails as an IPv4 address, we will try as an
            // IPv6 address.
        }

        // IPv6 addresses with scope IDs (e.g. "fe80::1%eth0") are not supported by
        // inet_pton. Use getaddrinfo with AI_NUMERICHOST which handles %scope and
        // properly sets sin6_scope_id.
        if ipAddress.utf8.contains(UInt8(ascii: "%")) {
            #if !os(Windows) && !os(WASI)
            return try Self._parseScopedIPv6(ipAddress, port: port)
            #else
            throw SocketAddressError.failedToParseIPString(ipAddress)
            #endif
        }

        do {
            var ipv6Addr = in6_addr()
            try NIOBSDSocket.inet_pton(addressFamily: .inet6, addressDescription: $0, address: &ipv6Addr)

            var addr = sockaddr_in6()
            addr.sin6_family = sa_family_t(NIOBSDSocket.AddressFamily.inet6.rawValue)
            addr.sin6_port = in_port_t(port).bigEndian
            addr.sin6_flowinfo = 0
            addr.sin6_addr = ipv6Addr
            addr.sin6_scope_id = 0
            return .v6(.init(address: addr, host: ""))
        } catch {
            // If `inet_pton` fails as an IPv6 address (and has failed as an
            // IPv4 address above), we will throw an error below.
        }

        throw SocketAddressError.failedToParseIPString(ipAddress)
    }
}

#if !os(Windows) && !os(WASI)
/// Parse a scoped IPv6 address (containing `%scope`) using `getaddrinfo` with `AI_NUMERICHOST`.
private static func _parseScopedIPv6(_ ipAddress: String, port: Int) throws -> SocketAddress {
    // Reject empty scope (e.g. "fe80::1%") before calling getaddrinfo, because
    // some platforms (macOS) silently accept it with scope_id == 0.
    guard let percentIndex = ipAddress.firstIndex(of: "%"),
        ipAddress[ipAddress.index(after: percentIndex)...].isEmpty == false
    else {
        throw SocketAddressError.failedToParseIPString(ipAddress)
    }

    var hints = addrinfo()
    hints.ai_family = AF_INET6
    hints.ai_flags = AI_NUMERICHOST
    var result: UnsafeMutablePointer<addrinfo>?
    let status = getaddrinfo(ipAddress, String(port), &hints, &result)
    defer { if result != nil { freeaddrinfo(result) } }
    guard status == 0, let addrInfo = result, let ai_addr = addrInfo.pointee.ai_addr,
        ai_addr.pointee.sa_family == sa_family_t(AF_INET6)
    else {
        throw SocketAddressError.failedToParseIPString(ipAddress)
    }
    let sockaddr = ai_addr.withMemoryRebound(to: sockaddr_in6.self, capacity: 1) { $0.pointee }

    // On macOS, getaddrinfo can succeed even for nonexistent interface names,
    // silently returning scope_id == 0. A valid scoped address must have a
    // nonzero scope_id.
    guard sockaddr.sin6_scope_id != 0 else {
        throw SocketAddressError.failedToParseIPString(ipAddress)
    }

    return .v6(.init(address: sockaddr, host: ipAddress))
}
#endif
```

With this proposal, System parses the text, zone included, the same way on every platform:

```swift
public init(ipAddress: String, port: Int) throws {
    if var v4 = SystemPackage.SocketAddress.IPv4(ipAddress, port: 0) {
        v4.port = UInt16(port)
        self = .v4(.init(address: v4.rawValue, host: ""))
    } else if var v6 = SystemPackage.SocketAddress.IPv6(ipAddress, port: 0) {
        v6.port = UInt16(port)
        let isScoped = ipAddress.utf8.contains(UInt8(ascii: "%"))
        self = .v6(.init(address: v6.rawValue, host: isScoped ? ipAddress : ""))
    } else {
        throw SocketAddressError.failedToParseIPString(ipAddress)
    }
}
```

Unlike NIO's code, this version accepts scoped addresses on Windows. Otherwise, the result differs from NIO's in three cases: System rejects leading zeros (`010.1.1.1`), which `inet_pton` accepts on Darwin, OpenBSD and Android; it accepts the zone `%0`, which NIO rejects; and it accepts an interface-name zone on an address that isn't link-local, such as `2001:db8::1%eth0`, which NIO rejects on Linux and Android (see **Text forms**).

### Address fields

Reading an address's fields from Swift depends on how each platform's C struct imports. On Windows, `in_addr` holds the address in a union, so the field is `sin_addr.S_un.S_addr` rather than `sin_addr.s_addr`, and [swift-nio's `isMulticast`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L722-L746) has an `#if` around its IPv4 access (excerpt):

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

With this proposal, NIO can read the address through System's view of the C struct:

```swift
case .v4(let v4Addr):
    return SystemPackage.SocketAddress.IPv4(rawValue: v4Addr.address).address.isMulticast
case .v6(let v6Addr):
    return SystemPackage.SocketAddress.IPv6(rawValue: v6Addr.address).address.isMulticast
```

Here `v4Addr.address` is the `sockaddr_in` NIO stores. `IPv4(rawValue:)` wraps it as it is, and the view's `address` reads its `sin_addr` field as an `IPv4.Address`. [NIO's `==` and `hash(into:)`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketAddresses.swift#L618-L717) have the same `#if` around their `s_addr` accesses, and the views remove it there too.

## Proposed solution

We introduce `SocketAddress`, which holds a socket address of any family, and three views of it: `SocketAddress.IPv4`, `IPv6` and `Unix`, which wrap `sockaddr_in`, `sockaddr_in6` and `sockaddr_un`. The host types `IPv4.Address` and `IPv6.Address` hold an address without a port. System parses and prints address text itself, so a string means the same address on every platform.

`SocketAddress.resolve` and `reverseLookup` call `getaddrinfo` and `getnameinfo`, copy the results into Swift values, and throw `AddressResolutionError`. `NetworkInterface` identifies a network interface by its index and looks up interfaces by name.

## Detailed design

See the **Appendix** for a table of Swift API to C mappings.

All types are `Sendable`. All API is `@_alwaysEmitIntoClient` over `@usableFromInline` internals, except the `description` and `debugDescription` properties, as in [SYS-0019](0019-socket-descriptor.md). New API is `@available(System 199, *)` until a release is assigned.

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

The aliases give each C type one spelling on every platform, so System's signatures, and code that passes these structs to System, need no `#if`. Reading a struct's fields still needs the platform's C module; the views below give access to them without it.

`addrinfo` and `ADDRINFOW` get no alias, because resolution copies its results into Swift values.

### `SocketAddress`

```swift
/// A socket address of any family: `sockaddr_storage` plus a length.
public struct SocketAddress: Sendable, Hashable, CustomStringConvertible {
  // Stored (internal): the storage (`CInterop.SockAddrStorage`), then the length (`CInterop.SocketLength`).

  /// An empty address: length 0, family `.unspecified`.
  public init()

  /// Creates an address by copying `length` bytes from `address`.
  ///
  /// The rest of the storage is zero-filled. The family and `sa_len` are
  /// neither checked nor rewritten. `length` must be in `0...capacity`.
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

  /// Creates an address filled in by a C call.
  ///
  /// `body` receives zeroed storage and `capacity` as the length. Afterward,
  /// the length is clamped to `0...capacity`. If the C call fails, `body` must throw.
  @safe
  public init<E: Error>(
    unsafeUninitializedCapacity body: (UnsafeMutablePointer<CInterop.SockAddr>, inout CInterop.SocketLength) throws(E) -> Void
  ) throws(E)

  /// Calls `body` to edit the address in place.
  ///
  /// `body` receives the current contents and length. Afterward, the length is
  /// clamped to `0...capacity`. To receive an address from a C call, use
  /// `init(unsafeUninitializedCapacity:)` instead, because an empty address
  /// passes a length of 0.
  @safe
  public mutating func withUnsafeMutablePointer<R, E: Error>(
    _ body: (UnsafeMutablePointer<CInterop.SockAddr>, inout CInterop.SocketLength) throws(E) -> R
  ) throws(E) -> R

  /// Resets the address to empty.
  public mutating func clear()

  /// The address as text: `192.0.2.1:80`, `[2001:db8::1]:443`, a Unix path,
  /// `(unnamed)`, `(empty)`, or `SocketAddress(family: 18, length: 20)`.
  ///
  /// Never performs I/O.
  public var description: String { get }
}
```

`SocketAddress` stores a `sockaddr_storage` and the length, so `withUnsafePointer` passes a valid `sockaddr *` within `capacity` bytes. It isn't `@frozen`, so its layout isn't part of the ABI. It's larger on OpenBSD, where `sockaddr_storage` is 256 bytes.

`init(address:length:)` traps on a length outside `0...capacity`. `init(unsafeUninitializedCapacity:)` and `withUnsafeMutablePointer` clamp the length to `0...capacity` instead.

`init(unsafeUninitializedCapacity:)` is `@safe` despite the `unsafe` in its label. It zeroes the storage before calling `body` and clamps the length afterward, so nothing `body` does can leave the address holding uninitialized memory or a bad length. Writes through the pointer inside `body` still need `unsafe`. The standard library marks `String.init(unsafeUninitializedCapacity:initializingUTF8With:)` `@safe` for the same reason, while `Array`'s counterpart stays unsafe because it can't check the count it's given.

Addresses of the `ipv4`, `ipv6` and `unix` families compare through their views' equality, so an address returned by the kernel equals one built in Swift even when `sin_zero`, `sa_len` or the stored length differ. Other families, and IP or Unix addresses whose view is `nil`, compare their length and the bytes in `0..<length`, skipping `sa_len`. Empty addresses are equal, and `hash(into:)` hashes the same components.

In `description`, an IPv6 address shows a numeric zone when its scope ID is nonzero (`[fe80::1%4]:80`), and a Linux abstract name prints as `@name`, with non-printable bytes as `\xHH`.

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

    /// The flow label: the low 20 bits of `sin6_flowinfo`.
    ///
    /// The struct stores it in network byte order. Setting it keeps the other
    /// bits of `sin6_flowinfo`. The value must be less than `1 << 20`; a larger value traps.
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
    ///
    /// A zone that isn't a number is looked up as an interface name with
    /// `NetworkInterface(named:)`.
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

Each view stores only its C struct, so it has the struct's size and layout: `MemoryLayout<SocketAddress.IPv4>.size == MemoryLayout<sockaddr_in>.size`, and so on.

On Unix, `IPv4` and `IPv4.Address` are `BitwiseCopyable`, and `Unix` is on every platform, so they work with [SYS-0022](0022-socket-messages.md)'s `unsafeValue(as:)` and `appendMessage(_:value:)`. `IPv6` and `IPv6.Address` aren't: `in6_addr`'s only field is a C union on every platform, and Swift doesn't infer `BitwiseCopyable` for imported unions or for structs that contain one. Windows `IN_ADDR` holds its address in a union too, so on Windows `IPv4` and `IPv4.Address` aren't `BitwiseCopyable` either.

On the socket address types (`IPv4`, `IPv6` and `Unix`), `rawValue` follows `Stat`: it's public, mutable and not validated, so fields such as the port can be edited in place. The host `Address` types are plain values, and declare it with `let`.

Ports are in host byte order everywhere.

`IPv4` equality compares the family, port and address, and ignores `sin_zero` and `sin_len`. `IPv6` equality is strict: it compares the family, port, the whole `sin6_flowinfo`, the address and the scope ID. The host `Address` types compare their bits. swift-nio's equality compares the same fields.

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

    /// Creates an address for `path`.
    ///
    /// Returns `nil` if the path's byte count exceeds `maxPathLength`, or, on
    /// Windows, if the path can't be encoded as UTF-8. An empty path gives `.unnamed`.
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

`maxPathLength` leaves room for a NUL, so every address System builds is NUL-terminated inside `sun_path`. OpenBSD rejects a full 104-byte path, and FreeBSD rejects one when the length counts the NUL, as System's lengths do. swift-nio's limit is 103 on every platform. Reading accepts longer, unterminated paths returned by the kernel.

Binding `.unnamed` autobinds to an abstract name on Linux and Android, and fails with `EINVAL` on Darwin and FreeBSD and with `ENOENT` on OpenBSD. An unnamed peer reads back as `isUnnamed` on Darwin, Linux, Android, FreeBSD and OpenBSD. Windows doesn't autobind (see **Windows**).

`Unix` can't represent a Linux abstract name. `SocketAddress` holds one losslessly, and its `unix` property returns `nil` for it (see **Future directions**). Code that holds an abstract name in a C `sockaddr_un` wraps it with `SocketAddress(address:length:)`, which keeps the length, not `Unix(rawValue:)`, which reads it as `.unnamed`.

Two `Unix` addresses are equal when their `sun_family` and their `sun_path` bytes up to the first NUL or the capacity match; `sun_len` and any bytes after the NUL are ignored. This is swift-nio's rule. It matters on Darwin and FreeBSD, where `getsockname` returns the bytes the binder passed, including any after the NUL.

On Unix, the path's bytes are copied unchanged. On Windows, `sun_path` holds UTF-8, so `init?(_:)` returns `nil` for a path that can't be encoded as UTF-8, such as one with an unpaired surrogate, and reading `path` decodes `sun_path` as UTF-8, replacing invalid bytes with U+FFFD.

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

Abstract names (a length beyond `offsetof(sun_path)` and a `sun_path` that starts with a NUL) are detected only on Linux and Android. For an unnamed peer, Darwin and the BSDs return a 16-byte `sun_noname`, with family `AF_UNIX` and an empty path, and it reads as unnamed.

`unix` copies `MemoryLayout<sockaddr_un>.size` bytes, never `length` bytes, because Linux reports a length of 111 for a 108-byte path.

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
  ///
  /// Returns `nil` when the lookup returns 0. A name of `IF_NAMESIZE` bytes or
  /// longer returns `nil` without a lookup.
  ///
  /// The corresponding C function is `if_nametoindex`.
  @unsafe
  public init?(named name: UnsafePointer<CChar>)

  /// Looks up an interface by its name.
  ///
  /// Returns `nil` when the lookup fails. A name that contains a NUL, or on Unix
  /// a name whose UTF-8 count is at least `IF_NAMESIZE`, returns `nil` without a lookup.
  ///
  /// The corresponding C function is `if_nametoindex` (Windows:
  /// `ConvertInterfaceNameToLuidW`, then `ConvertInterfaceLuidToIndex`).
  public init?(named name: String)

  /// Calls `body` with the interface's name as a C string.
  ///
  /// Returns `nil` when the lookup fails.
  ///
  /// The corresponding C function is `if_indextoname`.
  @safe
  public func withName<Result, E: Error>(
    _ body: (UnsafePointer<CChar>) throws(E) -> Result
  ) throws(E) -> Result?

  /// The interface's name.
  ///
  /// Returns `nil` when the lookup fails or the name isn't valid UTF-8 (on
  /// Windows, valid UTF-16).
  ///
  /// The corresponding C function is `if_indextoname` (Windows:
  /// `ConvertInterfaceIndexToLuid`, then `ConvertInterfaceLuidToNameW`).
  public func name() -> String?

  /// The index as decimal; performs no lookup.
  public var description: String { get }
}
```

`NetworkInterface` is in this proposal because IPv6 zone text needs it, and [SYS-0023](0023-socket-options.md)'s multicast accessors take it. IPv4 multicast uses interface indices too, so it's a type of its own rather than a method on `IPv6`.

The lookups return optionals instead of throwing, because the C functions can't reliably say why they failed. Windows `if_nametoindex` documents that "it is not possible to determine an error code", and on Linux and Android, glibc, musl and bionic open a socket for `ioctl(SIOCGIFINDEX)`, so 0 can mean `EMFILE` as well as "no such interface". The Windows `String` forms could report errors, but return `nil` like the other forms.

The C-string forms pass bytes unchanged, as `FilePath(platformString:)` does, and the `String` forms are conveniences over them. On Windows the C-string forms take the active code page, so the `String` forms call the wide-character `ConvertInterfaceNameToLuidW` and `ConvertInterfaceLuidToNameW` instead, which Microsoft says are preferred over `if_nametoindex` and `if_indextoname`. `name()` returns `nil` rather than repairing invalid text, because a repaired name wouldn't find the same interface again.

`init?(named:)` checks the name's length before calling `if_nametoindex`. musl copies the name with an unterminated `strncpy`, and the kernel cuts it at 15 bytes; bionic cuts it at 15 bytes itself. Either way, a long name could match a different interface. glibc already rejects it. On Windows, `ConvertInterfaceNameToLuidW` rejects overlong names itself, so the `String` form checks only for a NUL there.

### Name resolution

```swift
extension SocketAddress {
  /// Hints for `resolve`.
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

    /// With no host name, returns the wildcard address for binding instead of the loopback address.
    ///
    /// Ignored when a host name is given.
    ///
    /// The corresponding C constant is `AI_PASSIVE`.
    public static var passive: ResolutionFlags { get }

    /// Asks for the host's canonical name, in the first result's `canonicalName`.
    ///
    /// The corresponding C constant is `AI_CANONNAME`.
    public static var canonicalName: ResolutionFlags { get }

    /// Requires the host name to be a numeric address, so no name lookup is made.
    ///
    /// The corresponding C constant is `AI_NUMERICHOST`.
    public static var numericHost: ResolutionFlags { get }

    #if !os(Windows)
    /// Requires the service to be a numeric port, so no service lookup is made.
    ///
    /// The corresponding C constant is `AI_NUMERICSERV`.
    public static var numericService: ResolutionFlags { get }
    #endif

    #if !os(Android) && !os(OpenBSD)
    /// With family `.ipv6`, returns IPv4-mapped IPv6 addresses when no IPv6 addresses are found.
    ///
    /// The corresponding C constant is `AI_V4MAPPED`.
    public static var v4Mapped: ResolutionFlags { get }

    /// With `v4Mapped` and family `.ipv6`, returns both IPv6 addresses and IPv4-mapped IPv6 addresses.
    ///
    /// The corresponding C constant is `AI_ALL`.
    public static var all: ResolutionFlags { get }
    #endif

    /// Asks for addresses only of families configured on this host.
    ///
    /// The corresponding C constant is `AI_ADDRCONFIG`.
    public static var addressConfigured: ResolutionFlags { get }
  }

  /// One result of `resolve`.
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

  /// Resolves a host name and service.
  ///
  /// Blocks the calling thread. On Darwin, empty `hints.flags` means `AI_DEFAULT`
  /// (`AI_V4MAPPED_CFG | AI_ADDRCONFIG`), as in C.
  ///
  /// The corresponding C function is `getaddrinfo`.
  public static func resolve(hostname: String?, service: String? = nil,
                             hints: ResolutionHints = ResolutionHints())
    throws(AddressResolutionError) -> [ResolvedAddress]

  /// Resolves a host name and port.
  ///
  /// Passes the port as a numeric service, adding `.numericService` where it's
  /// available. Blocks the calling thread. On Darwin, empty `hints.flags` means
  /// `AI_DEFAULT`, as in `resolve(hostname:service:hints:)`.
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

    /// Returns the host as a numeric address instead of looking up its name.
    ///
    /// The corresponding C constant is `NI_NUMERICHOST`.
    public static var numericHost: ReverseResolutionFlags { get }

    /// Returns the service as a port number instead of looking up its name.
    ///
    /// The corresponding C constant is `NI_NUMERICSERV`.
    public static var numericService: ReverseResolutionFlags { get }

    /// Asks for the service name of a datagram port rather than a stream port.
    ///
    /// The corresponding C constant is `NI_DGRAM`.
    public static var datagram: ReverseResolutionFlags { get }

    /// Asks for only the host's name, without its domain, for a host in the local domain.
    ///
    /// The corresponding C constant is `NI_NOFQDN`.
    public static var noFullyQualified: ReverseResolutionFlags { get }

    /// Throws `.unknownName` if the host's name can't be found, instead of returning its numeric address.
    ///
    /// The corresponding C constant is `NI_NAMEREQD`.
    public static var nameRequired: ReverseResolutionFlags { get }
  }

  /// The result of `reverseLookup`.
  public struct ReverseLookupResult: Sendable, Hashable {
    public let hostname: String
    public let service: String

    /// For tests and mock resolvers.
    public init(hostname: String, service: String)
  }

  /// Looks up the host and service names for this address.
  ///
  /// Blocks the calling thread.
  ///
  /// The corresponding C function is `getnameinfo`.
  public func reverseLookup(flags: ReverseResolutionFlags = [])
    throws(AddressResolutionError) -> ReverseLookupResult
}
```

`resolve` returns an owning array. System copies each `addrinfo` entry into a `ResolvedAddress`, then calls `freeaddrinfo` (`FreeAddrInfoW` on Windows) before returning, whether the lookup succeeded or failed, so no C memory escapes.

On Unix, `hostname` and `service` are passed as UTF-8 C strings, with no IDN encoding. A `hostname` or `service` that contains a NUL throws `.unknownName` before any lookup.

`reverseLookup` always asks for both the host and the service, into buffers of 1025 and 32 bytes (`NI_MAXHOST` and `NI_MAXSERV`; musl and OpenBSD define a smaller `NI_MAXHOST`), and hides the `size_t` buffer lengths of bionic, FreeBSD and OpenBSD. Its strings are non-optional, because without `NI_NAMEREQD`, `getnameinfo` falls back to the numeric form.

`hostname`, `service` and `canonicalName` are decoded from the C library's bytes as UTF-8 (on Windows, from wide strings), and invalid text is replaced with U+FFFD, as swift-corelibs-foundation's `Host` does today. `NetworkInterface.name()` is the exception, for the reason given there.

For `.ipv4` and `.ipv6`, `reverseLookup` passes `sizeof(sockaddr_in)` or `sizeof(sockaddr_in6)` rather than `length`, because OpenBSD's `getnameinfo` fails with `EAI_FAIL` for any other length.

Empty flags mean something different on Darwin. Darwin treats `ai_flags == 0` as `AI_DEFAULT` (`AI_V4MAPPED_CFG | AI_ADDRCONFIG`), so `family: .ipv6, flags: []` returns IPv4-mapped addresses for a name that has no IPv6 address, on Darwin only. glibc, musl, Android, the BSDs and Windows treat it as no flags. `resolve(hostname:service:hints:)` passes `flags.rawValue` unchanged and documents the difference. On Darwin, a caller who wants no defaults passes Darwin's `AI_UNUSABLE` through `ResolutionFlags(rawValue:)`. `resolve(hostname:port:)` sends `AI_DEFAULT | AI_NUMERICSERV` on Darwin when `hints.flags` is empty, so both forms get the same defaults.

Both calls block, possibly for seconds, and can't be cancelled. They're thread-safe, and they take no `retryOnInterrupt`, because they don't fail with `EINTR`. Callers should run them off latency-sensitive threads; swift-nio offloads them to a dispatch queue.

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

  /// The name couldn't be resolved now; a later attempt may succeed.
  ///
  /// The corresponding C constant is `EAI_AGAIN`.
  public static var temporaryFailure: AddressResolutionError { get }

  /// The flags have an invalid value.
  ///
  /// The corresponding C constant is `EAI_BADFLAGS`.
  public static var invalidFlags: AddressResolutionError { get }

  /// A nonrecoverable error occurred during resolution.
  ///
  /// The corresponding C constant is `EAI_FAIL`.
  public static var nonRecoverableFailure: AddressResolutionError { get }

  /// The address family isn't supported.
  ///
  /// The corresponding C constant is `EAI_FAMILY`.
  public static var addressFamilyNotSupported: AddressResolutionError { get }

  /// Memory allocation failed.
  ///
  /// The corresponding C constant is `EAI_MEMORY`.
  public static var noMemory: AddressResolutionError { get }

  /// No address was found for the host name.
  ///
  /// The corresponding C constant is `EAI_NODATA`.
  public static var noAddress: AddressResolutionError { get }

  /// The name doesn't resolve with the given flags and hints, or neither a host name nor a service was given.
  ///
  /// The corresponding C constant is `EAI_NONAME`.
  public static var unknownName: AddressResolutionError { get }

  /// The service isn't known for the requested socket type.
  ///
  /// The corresponding C constant is `EAI_SERVICE`.
  public static var serviceNotSupported: AddressResolutionError { get }

  /// The requested socket type isn't supported.
  ///
  /// The corresponding C constant is `EAI_SOCKTYPE`.
  public static var socketTypeNotSupported: AddressResolutionError { get }

  /// A system error occurred; `systemError` holds `errno`, if it was set.
  ///
  /// The corresponding C constant is `EAI_SYSTEM`.
  public static var system: AddressResolutionError { get }

  /// A result was too long for its buffer.
  ///
  /// The corresponding C constant is `EAI_OVERFLOW`.
  public static var bufferOverflow: AddressResolutionError { get }
}
#endif
```

On Windows, `Win32.SocketError` ([SYS-0019](0019-socket-descriptor.md)) has the lookup codes, so `catch AddressResolutionError.unknownName` compiles and matches on every platform: `addressFamilyNotSupported`, `socketTypeNotSupported`, `temporaryFailure` (`WSATRY_AGAIN`), `invalidFlags` (`WSAEINVAL`), `nonRecoverableFailure` (`WSANO_RECOVERY`), `noMemory` (`WSA_NOT_ENOUGH_MEMORY`), `noAddress` (`WSANO_DATA`), `unknownName` (`WSAHOST_NOT_FOUND`), `serviceNotSupported` (`WSATYPE_NOT_FOUND`).

`AddressResolutionError` is its own type, separate from `Errno`. System sets `errno` to 0 before the call, so an `EAI_SYSTEM` that leaves it at 0 keeps `systemError == nil`.

Equality, hashing and coding use both `rawValue` and `systemError`, and are written explicitly, because the standard library's `RawRepresentable` defaults would use `rawValue` alone. `catch AddressResolutionError.system` still matches any `EAI_SYSTEM`, because `~=` compares `rawValue` only.

On Darwin, the synchronous `getaddrinfo` maps `errno`-class failures to `EAI_FAIL`, and returns `EAI_SYSTEM` only from its asynchronous entry points. It reports an unsupported socket type or protocol as `EAI_BADHINTS` (12), and never returns `EAI_BADFLAGS`, because it ignores unknown flags. Darwin's and FreeBSD's resolvers never return `EAI_NODATA`.

### Descriptions

`ResolutionFlags` and `ReverseResolutionFlags` print as a list, like [SYS-0019](0019-socket-descriptor.md)'s option sets. `SocketAddress`, `IPv4`, `IPv6`, `Unix`, the host `Address` types and `NetworkInterface` print the text forms above. `AddressResolutionError` prints the system's message: `gai_strerror` on Unix, `FormatMessageW` on Windows, with invalid text replaced with U+FFFD.

## Windows

Winsock's address structs and resolver functions follow the BSD ones closely, and this proposal gives Windows the same API as Unix. The differences that matter to code using it:

Addresses:

- Each type wraps the matching Winsock struct. There's no `sa_len`, and the family is a 16-bit `ADDRESS_FAMILY`.
- The address fields of `in_addr` and `in6_addr`, and `sin6_scope_id`, sit inside unions (`S_un.S_addr`, `u.Byte`, and an anonymous union with `SCOPE_ID`). The views' members read and write them without an `#if`.
- Unix-domain sockets need Windows 10 version 1803 or later, and support only stream sockets. `sun_path` holds 108 bytes, as on Linux.
- Windows doesn't autobind an unnamed Unix-domain socket. Microsoft says Windows accepts abstract addresses, but System detects them only on Linux and Android, so on Windows `SocketAddress.unix` reads one as unnamed.

Text forms:

- Parsing and printing run the same Swift code as on Unix, with no `InetPtonW` and no `WSAStartup`.
- A zone that names an interface takes its NDIS name, such as `ethernet_32768`, not its friendly name, such as "Ethernet". Windows itself shows numeric zones (`fe80::1%12`), which System prints and accepts.

Interfaces:

- The C-string forms of `NetworkInterface` call `if_nametoindex` and `if_indextoname`, which take names in the active code page, not UTF-8. The `String` forms call the wide-character functions instead, and accept the same names (see **`NetworkInterface`**).

Resolution:

- `resolve` and `reverseLookup` call the wide-character `GetAddrInfoW` and `GetNameInfoW`, as swift-nio and swift-corelibs-foundation do, because the ANSI `getaddrinfo` uses the active code page.
- `GetAddrInfoW` encodes a non-ASCII host name with IDN (Punycode) by default, while on Unix the UTF-8 bytes are passed unchanged.
- Both calls first run System's once-per-process `WSAStartup` ([SYS-0019](0019-socket-descriptor.md)), because `GetAddrInfoW` otherwise fails with `WSANOTINITIALISED`. A startup failure throws from the call.
- `numericService` is unavailable: Microsoft's providers don't support `AI_NUMERICSERV`, and a numeric service string works without it.

Errors:

- `AddressResolutionError` is `Win32.SocketError`: the `EAI_*` codes are Winsock codes, and so are the calls' other failures, such as `WSANOTINITIALISED`.
- `description` calls `FormatMessageW` with a buffer of its own, not `gai_strerrorA`, which formats into one static buffer shared by all threads (Microsoft documents it as not thread-safe).
- `.system`, `.bufferOverflow`, `systemError` and `init(systemError:)` are Unix only.

## Source compatibility

This proposal is additive. It adds three top-level names, `SocketAddress`, `NetworkInterface` and `AddressResolutionError`, plus `CInterop` aliases. One existing pattern needs a change: a file that imports System and another module that declares `SocketAddress`, such as swift-nio's NIOCore or FlyingFox's FlyingSocks, and uses the unqualified name becomes ambiguous and has to qualify it, as `NIOCore.SocketAddress` or `SystemPackage.SocketAddress`. Inside those packages' own modules, their `SocketAddress` shadows System's, so their code keeps compiling.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility.

Some resolution flags exist only on some platforms (see **Platform availability** in the Appendix), so cross-platform code guards those uses with `#if`. `resolve` blocks, so adopters keep their offload threads. One visible difference: for IPv4-compatible IPv6 addresses, `description` follows RFC 5952, which differs from the `inet_ntop` of Darwin, glibc, Android and the BSDs.

## Future directions

- **String literals for IP addresses**, such as `let a: SocketAddress.IPv4 = "127.0.0.1:8080"`, trapping on bad text as released `FilePath.Component` and `FilePath.Root` literals do. An IPv6 literal would accept only a numeric zone, so that a literal never looks up an interface. Adding the conformance later is compatible.
- **Linux abstract names** for Unix-domain sockets. `SocketAddress` already holds them losslessly, so an addition such as `SocketAddress(unixAbstractName:)` or `isUnixAbstract` would be purely additive.
- **Enumerating network interfaces** (`getifaddrs`, `GetAdaptersAddresses`), with their flags and link-layer addresses, and **the host name** (`gethostname`). Windows models enumeration differently, as adapters with address lists, and Android has `getifaddrs` only from API 24.
- **`Codable` address types.** Encoding the C struct's bytes wouldn't be portable: the layouts differ across platforms, and so do the family values (`AF_INET6` is 10 on Linux, 30 on Darwin and 23 on Windows), so an address encoded on one platform would decode as a different one on another. A portable encoding, such as the text forms, is a separate design choice, and adding the conformance later is compatible.
- **Skipping the host or the service in `reverseLookup`**, which would save a lookup in `/etc/services` when only the host name is wanted.
- **vsock and Hyper-V socket addresses**, which this proposal doesn't cover.

## Alternatives considered

### Names

We'd especially like feedback on these names:

- `ReverseResolutionFlags`, the flags for `reverseLookup`. `ReverseLookupFlags` would match the method's name. `ReverseResolutionFlags` pairs with `ResolutionFlags` instead, so the two flag types read as a family, and at call sites the type name is usually inferred. Renaming the method to `reverseResolve`, with a `ReverseResolutionResult`, would also make the names match, but changes more of them.
- `ResolutionFlags.v4Mapped`, named after `AI_V4MAPPED`. `ipv4Mapped` would match `IPv6.Address.ipv4Mapped` instead.
- `SocketAddress`. `NIOCore.SocketAddress` is also public, so a file that imports both modules has to qualify the name. This proposal keeps `SocketAddress`, because it's the plain name for the concept.

We named the host types `Address`, nested in each view (`ipv4.address`), rather than `Host`, which reads like a host name and is also a class in the `Foundation` module, or a top-level `IPv4Address`, which Network.framework already uses.

`AddressResolutionError`'s members describe the failure in words, as `Errno`'s do, rather than following C (`noName`, `noData`, `badFlags`). On Windows, `EAI_FAMILY` and `EAI_SOCKTYPE` are the same codes as `WSAEAFNOSUPPORT` and `WSAESOCKTNOSUPPORT`, which `Win32.SocketError` already names `addressFamilyNotSupported` and `socketTypeNotSupported`, and `noData` would collide with `Errno.noData`.

The scalar `CInterop` aliases are `SocketLength` and `AddressFamily`, following released `CInterop`'s descriptive names such as `DeviceID` for `dev_t`, rather than the C-style `SockLen` and `SAFamily`. The struct aliases, such as `SockAddr`, follow `CInterop.Stat`. Like the rest of released System, this proposal has no `get` prefixes (`NetworkInterface.name()`, not `getName()`).

### One `SocketAddress` with views

We considered making `SocketAddress` an enum with `.ipv4`, `.ipv6` and `.unix` cases. A struct over `sockaddr_storage` can also hold the families an enum wouldn't name: platform-specific ones, and ones System doesn't know. Separate top-level types per family would need overloads of every operation that takes an address, and `accept` returns an address whose family isn't known in advance.

We also considered exposing only the C structs, which leaves byte order, initialization and lengths in user code, and typealiasing the views to the C structs, which needs retroactive conformances on imported types and would make `IPv4()` a zero-initialized struct with the wrong family. A separate `SocketAddress.Family` type over `sa_family_t` would duplicate `Domain`'s values, need a conversion at every resolve-then-open, and have a different width on different platforms.

We also considered offering only `withUnsafePointer`. But editing an address in place needs a mutable counterpart, and receiving one from a C call needs `init(unsafeUninitializedCapacity:)`.

### Parsing and printing with `inet_pton` and `inet_ntop`

We considered wrapping `inet_pton` and `inet_ntop` instead of parsing and printing addresses in Swift. But the C functions don't agree: Darwin, OpenBSD and Android accept `010.1.1.1` while glibc, musl and FreeBSD reject it, and platforms differ in how they print some IPv6 addresses and zones. With System's own parser and printer, a string means the same address on every platform, and an address prints the same way everywhere.

The parser is strict on purpose. It rejects leading zeros and the older `inet_aton` forms such as `127.1`, because C parsers disagree about them. `inet_aton` reads `010.1.1.1` as octal, 8.1.1.1, while `inet_pton` reads it as 10.1.1.1 on Darwin, OpenBSD and Android and rejects it on glibc, musl and FreeBSD. Code that checks an address with one parser and connects with another can then reach an address it never checked. [Go](https://github.com/golang/go/issues/30999) and [Python](https://bugs.python.org/issue36384) changed their parsers to reject leading zeros for this reason (CVE-2021-29923 and CVE-2021-29921). Every string System accepts means the same address to every platform's `inet_pton` and `inet_aton`. Accepting more later would be compatible.

`description` prints zones as numbers, never as interface names. Looking up a name would make `description` do I/O, and its output would differ from host to host.

### `IPv6` equality on address and port only

We considered comparing only the address and port of `IPv6` values. But the scope ID matters for routing link-local addresses, so `IPv6` equality is strict.

### Unix-domain path limits and abstract names

We considered a `maxPathLength` of 104 or 108, the full size of `sun_path`. But OpenBSD rejects a path that fills `sun_path`, and FreeBSD rejects one when the length counts the NUL, as System's lengths do.

We also considered representing Linux abstract names in `Unix` now. `Unix` would then need a stored length, which would break its layout equivalence with `sockaddr_un`, or a representation other than `FilePath`.

### Interface lookups

We considered throwing interface lookups. But Windows `if_nametoindex` can't report an error, and on Linux a 0 can mean `EMFILE`, so a thrown error couldn't be relied on. Passing long names through to `if_nametoindex` would let musl and the kernel, or bionic, cut a name at 15 bytes and match a different interface, so `init?(named:)` returns `nil` first.

On Windows, the `String` forms could have called the ANSI functions, which use the active code page, or accepted only ASCII, but Microsoft doesn't document that the interface names Windows generates are ASCII. They call the wide-character functions instead.

### Resolution results

We considered returning a noncopyable sequence over the C list, or exposing `UnsafePointer<addrinfo>`. Either would add complexity with no measured need and bring back the C lifetime, and `ADDRINFOW` differs on Windows. Instead, `resolve` copies its results into an array.

We also considered returning `(addresses, canonicalName)`. POSIX puts the canonical name on the first result, and `ResolvedAddress` does the same.

We considered leaving the result types without public initializers, but tests and mock resolvers need to build results. We also considered optional strings in `ReverseLookupResult`, but `getnameinfo` always fills both.

We considered returning `nil`, or throwing, when `hostname`, `service` or `canonicalName` isn't valid text. Callers repair such text today (`String(cString:)`, `String(decodingCString:as:)`), and it's rarely invalid, so a failure would make the common case harder.

### Two `resolve` forms

We considered splitting `resolve` in two: one form that looks up a host name, and one that takes only a service and returns this host's addresses for it (the wildcard address with `.passive`, the loopback address without). That would make `getaddrinfo`'s one invalid call, with neither a host name nor a service, impossible to write. But each form would also need a `port:` variant, and `getaddrinfo` itself is one call with both optional. System keeps one form whose `hostname` has no default, so leaving out the host name is written as `hostname: nil`, and passing `nil` for both throws `.unknownName`, as `getaddrinfo` does.

### Strings passed to the resolver

We considered passing a host name that contains a NUL on to `getaddrinfo`. C would cut it at the NUL and resolve a different name, so `resolve` throws `.unknownName` instead.

On Windows, we considered the ANSI `getaddrinfo`. It uses the active code page, so non-ASCII names would depend on the system locale. System calls `GetAddrInfoW` instead.

### Resolution flags

We considered sending `AI_UNUSABLE` on Darwin, so that empty flags mean the same thing everywhere. But `resolve` keeps each platform's C behavior, and documents Darwin's defaults instead.

`NI_NUMERICSCOPE` is left out. glibc, bionic, OpenBSD and Windows don't define it, Darwin ignores it, and System's own text forms already print numeric zones.

### Errors

We considered a struct with a `code` and a `message`. Instead, `AddressResolutionError` follows `SocketError`: on Unix it's a struct with `Errno`'s `rawValue` shape, and on Windows it's `Win32.SocketError`, because the codes there are Winsock codes. One struct on every platform would duplicate `Win32.SocketError` on Windows.

We also considered throwing `Errno` for `EAI_SYSTEM`. Typed throws needs one type, and converting would mix two error domains, so `AddressResolutionError` carries the `Errno` in `systemError` instead. An enum with an associated `Errno` wouldn't be `RawRepresentable`, and couldn't hold unknown codes without a catch-all case.

There's no `badHints` member: `EAI_BADHINTS` isn't POSIX, and it's reachable through `rawValue`.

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
| `NetworkInterface` | yes | yes | yes | yes | yes | yes | yes |
| `resolve`, `reverseLookup`, hints, results | yes | yes | yes | yes | yes | yes | yes (`GetAddrInfoW`/`GetNameInfoW`) |
| `AddressResolutionError` | yes | yes | yes | yes | yes | yes | yes (`Win32.SocketError`) |

Flag values per platform (**D**: defined, but rejected or ignored, so left out):

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|---|
| `passive` | `AI_PASSIVE` | 0x1 | 0x1 | 0x1 | 0x1 | 0x1 | 0x1 | 0x1 |
| `canonicalName` | `AI_CANONNAME` | 0x2 | 0x2 | 0x2 | 0x2 | 0x2 | 0x2 | 0x2 |
| `numericHost` | `AI_NUMERICHOST` | 0x4 | 0x4 | 0x4 | 0x4 | 0x4 | 0x4 | 0x4 |
| `numericService` | `AI_NUMERICSERV` | 0x1000 | 0x400 | 0x400 | 0x8 | 0x8 | 0x10 | **D** 0x8 ("not supported by Microsoft providers") |
| `v4Mapped` | `AI_V4MAPPED` | 0x800 | 0x8 | 0x8 | **D** 0x800 (`EAI_BADFLAGS`) | 0x800 | not defined | 0x800 |
| `all` | `AI_ALL` | 0x100 | 0x10 | 0x10 | **D** 0x100 (`EAI_BADFLAGS`) | 0x100 | not defined | 0x100 |
| `addressConfigured` | `AI_ADDRCONFIG` | 0x400 | 0x20 | 0x20 | 0x400 | 0x400 | 0x40 | 0x400 |
| `numericHost` (reverse) | `NI_NUMERICHOST` | 0x2 | 0x1 | 0x1 | 0x2 | 0x2 | 0x1 | 0x2 |
| `numericService` (reverse) | `NI_NUMERICSERV` | 0x8 | 0x2 | 0x2 | 0x8 | 0x8 | 0x2 | 0x8 |
| `noFullyQualified` | `NI_NOFQDN` | 0x1 | 0x4 | 0x4 | 0x1 | 0x1 | 0x4 | 0x1 |
| `nameRequired` | `NI_NAMEREQD` | 0x4 | 0x8 | 0x8 | 0x4 | 0x4 | 0x8 | 0x4 |
| `datagram` | `NI_DGRAM` | 0x10 | 0x10 | 0x10 | 0x10 | 0x10 | 0x10 | 0x10 |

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
