# Socket Options for Swift System

* Proposal: [SYS-0023](0023-socket-options.md)
* Author: [Michael Ilseman](https://github.com/milseman)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: TBD
* Depends on: [SYS-0019](0019-socket-descriptor.md), [SYS-0020](0020-socket-addresses-and-resolution.md)

> Skeleton: API listings and tables are complete; sections marked TODO are outlines, with spec citations ("spec §N") that go away when the prose is written. [sockets-spec.md](sockets-spec.md) is the source of truth for this proposal.

> TODO (header): confirm co-authors ([SYS-0019](0019-socket-descriptor.md) lists Karoy Lorentey and Franz Busch).

#### Revision history

* **v1** Initial version

## Introduction

> TODO (prose): 2 to 4 sentences. Fifth pitch in the sockets series, split from socket operations ([SYS-0021](0021-socket-operations.md)) and reviewed in parallel with it. Getting and setting socket options: `Bool` and integer get/set per option level, a bytes escape hatch, a raw form, and typed accessors where the C value type is a trap and a real package uses the option.

> TODO (prose): the option levels and names themselves (`OptionLevel`, `SocketOption`, `TCPOption`, `UDPOption`, `IPOption`, `IPv6Option`, `LocalOption`, `MPTCPOption`) are [SYS-0019](0019-socket-descriptor.md) types, carried in [SYS-0019](0019-socket-descriptor.md) v2; this pitch adds the calls that read and write them. Reviewed in parallel with [SYS-0021](0021-socket-operations.md).

## Motivation

> TODO (prose): getting and setting options means `setsockopt`/`getsockopt` with a `void *` and a length, so the caller has to know each option's C type and width per platform: `timeval` on Unix but `DWORD` milliseconds on Windows, `int` on most platforms but one byte on OpenBSD for multicast TTL and loop, ticks rather than seconds for `SO_LINGER` on Darwin, and a different credentials struct on each Unix. The examples below are real adopter code at pinned commits, each followed by the same code with this pitch.

### Timeouts

> TODO (prose): BlueSocket converts milliseconds to a `timeval` by hand, with a `#if` for the width of `tv_usec`, and this code doesn't build on Windows, where the option takes a `DWORD` of milliseconds. `setReceiveTimeout(_:)` takes a `Duration?` and converts per platform; `nil` (C's zero) means no timeout. swift-nio works around the 32-bit glibc timeout values Swift can't import ([`BSDSocketAPI.swift:123-135`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/BSDSocketAPI.swift#L123-L135)), and swift-corelibs-foundation passes a `timeval` on every platform including Windows ([`CFSocket.c:2342`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L2342)).

[BlueSocket's `setReadTimeout(value:)`](https://github.com/Kitura/BlueSocket/blob/7b23a867008e0027bfd6f4d398d44720707bc8ca/Sources/Socket/Socket.swift#L3360-L3392):

```swift
public func setReadTimeout(value: UInt = 0) throws {

    // Default timeout of zero (i.e. don't wait)...
    var timer = timeval()

    // But honor callers desires...
    if value > 0 {

        // First get seconds...
        let secs = Int(Double(value / 1000))
        timer.tv_sec = secs

        // Now get the leftover millisecs...
        let msecs = Int32(Double(value % 1000))

        // Note: timeval expects microseconds, convert now...
        let uSecs = msecs * 1000

        // Now the leftover microseconds...
        #if os(Linux)
            timer.tv_usec = Int(uSecs)
        #else
            timer.tv_usec = Int32(uSecs)
        #endif
    }

    let result = setsockopt(self.socketfd, SOL_SOCKET, SO_RCVTIMEO, &timer, socklen_t(MemoryLayout<timeval>.stride))

    if result < 0 {

        throw Error(code: Socket.SOCKET_ERR_SET_RECV_TIMEOUT_FAILED, reason: self.lastError())
    }
}
```

With this proposal:

```swift
public func setReadTimeout(value: UInt = 0) throws {
    do {
        try SocketDescriptor(rawValue: self.socketfd)
            .setReceiveTimeout(value > 0 ? .milliseconds(Int64(value)) : nil)
    } catch {
        throw Error(code: Socket.SOCKET_ERR_SET_RECV_TIMEOUT_FAILED, reason: "\(error)")
    }
}
```

### Peer credentials

> TODO (prose): grpc-swift-nio-transport reads the peer credentials of a Unix-domain socket with a different option and struct on each platform: `LOCAL_PEEREPID` plus `LOCAL_PEERCRED` (`xucred`) on Darwin, `SO_PEERCRED` (`ucred`) on Linux, and nothing elsewhere, plus checks for "no credentials", which each platform reports differently. `peerCredentials()` is one call on Darwin, Linux, FreeBSD and OpenBSD. Whether it returns an optional for "no credentials" is an open question; `try?` below reads the same either way.

[grpc-swift-nio-transport's `unixDomainSocketPeerCredentials()`](https://github.com/grpc/grpc-swift-nio-transport/blob/ab9fd93b1352f0cb720573ac03acf3ba997df017/Sources/GRPCNIOTransportHTTP2Posix/Channel%2BUnixDomainSocketCredentials.swift#L30-L91):

```swift
  /// Reads kernel-validated peer credentials from this channel's underlying socket.
  ///
  /// Returns `nil` when UDS peer credentials aren't available.
  internal func unixDomainSocketPeerCredentials() async -> UnixDomainSocketCredentials? {
    // `SO_PEERCRED` and `LOCAL_PEERCRED` don't fail for other socket types: Linux reports a zero
    // process ID with `(uid_t)-1`, and Darwin succeeds without writing anything.
    guard case .unixDomainSocket? = self.localAddress else { return nil }
    guard let provider = self as? any SocketOptionProvider else { return nil }

    #if canImport(Darwin)
    do {
      // Darwin reports the peer's effective PID and its credentials through two separate options.
      let peerProcessID: pid_t = try await provider.unsafeGetSocketOption(
        level: SocketOptionLevel(SOL_LOCAL),
        name: SocketOptionName(LOCAL_PEEREPID)
      ).get()
      let credentials: xucred = try await provider.unsafeGetSocketOption(
        level: SocketOptionLevel(SOL_LOCAL),
        name: SocketOptionName(LOCAL_PEERCRED)
      ).get()

      // `cr_groups` is only laid out as this version of `xucred` describes if the versions match,
      // and only its first `cr_ngroups` entries are populated. The kernel puts the effective group
      // first, so bail out rather than report an unset group. A zeroed `xucred` matches the version
      // too, since `XUCRED_VERSION` is zero and NIO zeroes the buffer before the read, so
      // `cr_ngroups` is what rejects it.
      guard credentials.cr_version == UInt32(XUCRED_VERSION), credentials.cr_ngroups > 0 else {
        return nil
      }

      return UnixDomainSocketCredentials(
        processID: UnixDomainSocketCredentials.ProcessID(rawValue: peerProcessID),
        userID: UnixDomainSocketCredentials.UserID(rawValue: credentials.cr_uid),
        groupID: UnixDomainSocketCredentials.GroupID(rawValue: credentials.cr_groups.0)
      )
    } catch {
      return nil
    }
    #elseif canImport(Glibc) || canImport(Musl)
    do {
      let credentials: ucred = try await provider.unsafeGetSocketOption(
        level: SocketOptionLevel(SOL_SOCKET),
        name: SocketOptionName(SO_PEERCRED)
      ).get()

      // The kernel reports `(uid_t)-1` when it recorded no credentials. The process ID doesn't say
      // the same thing: `pid_vnr` reports zero for a peer this process' PID namespace can't number,
      // whose user and group are still valid.
      guard credentials.uid != UInt32.max, credentials.gid != UInt32.max else { return nil }

      return UnixDomainSocketCredentials(
        processID: UnixDomainSocketCredentials.ProcessID(rawValue: credentials.pid),
        userID: UnixDomainSocketCredentials.UserID(rawValue: credentials.uid),
        groupID: UnixDomainSocketCredentials.GroupID(rawValue: credentials.gid)
      )
    } catch {
      return nil
    }
    #else
    return nil
    #endif
  }
```

With this proposal, given the channel's socket:

```swift
guard let credentials = try? socket.peerCredentials() else { return nil }
return UnixDomainSocketCredentials(
    processID: credentials.processID.map { UnixDomainSocketCredentials.ProcessID(rawValue: $0) },
    userID: UnixDomainSocketCredentials.UserID(rawValue: credentials.userID.rawValue),
    groupID: UnixDomainSocketCredentials.GroupID(rawValue: credentials.groupID.rawValue)
)
```

> TODO (prose): NIO channels don't hand out their socket, so this assumes access to it as a `SocketDescriptor`; the point is what the body becomes. grpc's `processID` is shown as optional, since System's `processID` is `nil` when the system reports none.

### More candidates

> TODO (prose): pick from these if a section needs another example.
> - Integer options passed as an 8-byte `Int` where C expects `int`: swift-nio's `SocketOptionValue` is `Int` on glibc Linux and Android ([`ChannelOption.swift:21-28`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/ChannelOption.swift#L21-L28)), which works only on little-endian machines. The `Bool` and integer forms send each option's C width.
> - Multicast TTL and loop widths per platform: swift-nio [`SocketOptionProvider.swift:237-317`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketOptionProvider.swift#L237-L317).
> - `SO_LINGER` takes C's `linger` ([`SocketOptionProvider.swift:201`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketOptionProvider.swift#L201), [`209`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketOptionProvider.swift#L209)), which counts ticks on Darwin; `setLinger(_:)` takes a `Duration?`.
> - Reading the pending error: swift-nio [`BaseSocketChannel.swift:1146`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocketChannel.swift#L1146), [`SocketChannel.swift:944`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/SocketChannel.swift#L944); BlueSocket [`Socket.swift:1838`](https://github.com/Kitura/BlueSocket/blob/7b23a867008e0027bfd6f4d398d44720707bc8ca/Sources/Socket/Socket.swift#L1838); swift-corelibs-foundation [`CFSocket.c:425`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L425), [`664`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L664), [`2458`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L2458). Becomes `pendingError()`.
> - `SO_REUSEADDR` means takeover on Windows: FlyingFox swaps to `SO_EXCLUSIVEADDRUSE` there ([`HTTPServer.swift:161-163`](https://github.com/swhitty/FlyingFox/blob/e845dc0a8ed9f0bac42ecc5d218ef6c4e8a8a02b/FlyingFox/Sources/HTTPServer.swift#L161-L163)).
> - `IPV6_V6ONLY`: swift-nio sets 0 on every IPv6 socket ([`BaseSocket.swift:203-218`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocket.swift#L203-L218)); OpenBSD rejects 0.
> - `TCP_NODELAY` and `SO_REUSEADDR` through a C `int` in nearly every server package (swift-nio [`Bootstrap.swift:157`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/Bootstrap.swift#L157), [`862`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/Bootstrap.swift#L862); hummingbird [`Server.swift:295`](https://github.com/hummingbird-project/hummingbird/blob/f8cf4fece7a4cc797f14f82ab86131f427ed9213/Sources/HummingbirdCore/Server/Server.swift#L295)): plain `setTCPOption(.noDelay, to: true)`.

## Proposed solution

> TODO (prose): one paragraph. One get/set family per option level (`socketOption`, `tcpOption`, `udpOption`, `ipOption`, `ipv6Option`): typed `Bool` and integer forms converted through a per-option width table, and a bytes escape hatch (`RawSpan` in, `OutputRawSpan` out, plus pointer overloads); a raw `(level, name)` form over bytes; typed accessors for timeouts, linger, pending error, peer credentials and multicast. No generic forms over arbitrary `T`; the integer forms are generic over `BinaryInteger`.

## Detailed design

> TODO (prose): all API is `@_alwaysEmitIntoClient`; every call `throws(SocketError)`. Calls are per level, not one overloaded name, because some option names exist at two levels (`.multicastLoop` is on both `IPOption` and `IPv6Option`). Struct-valued options go through the typed accessors or the bytes forms ([spec §9](sockets-spec.md#9-option-getset-p5-settled-values-that-dont-fit-trap-for-now)). New API is `@available(System 199, *)` until a release is assigned; span-taking and `Duration`-taking entries add the standard library's availability for those types. The multicast accessors take [SYS-0020](0020-socket-addresses-and-resolution.md)'s `SocketAddress.IPv4.Address`, `IPv6.Address` and `NetworkInterface`.

### Get and set per level

```swift
extension SocketDescriptor {
  // Level SOL_SOCKET

  /// Sets an integer-valued option to 0 or 1 at the option's C width. The corresponding C function is `setsockopt`.
  public func setSocketOption(_ name: SocketOption, to value: Bool) throws(SocketError)

  /// Sets an integer-valued option at the option's C width; traps if `name` is a known non-integer option or `value` doesn't fit. The corresponding C function is `setsockopt`.
  public func setSocketOption<T: BinaryInteger>(_ name: SocketOption, to value: T) throws(SocketError)

  /// Reads an integer-valued option; nonzero is `true`. The corresponding C function is `getsockopt`.
  public func socketOption(_ name: SocketOption, as: Bool.Type) throws(SocketError) -> Bool

  /// Reads an integer-valued option from the length the system reports; traps if the value doesn't fit `T`. The corresponding C function is `getsockopt`.
  public func socketOption<T: BinaryInteger>(_ name: SocketOption, as: T.Type) throws(SocketError) -> T

  /// Sets an option to `bytes`, passed unchanged. The corresponding C function is `setsockopt`.
  public func setSocketOption(_ name: SocketOption, bytes: RawSpan) throws(SocketError)

  /// Reads an option's bytes; `buffer` advances by the length the system reports. The corresponding C function is `getsockopt`.
  public func socketOption(_ name: SocketOption, into buffer: inout OutputRawSpan) throws(SocketError)

  /// Sets an option to the bytes in `bytes`. The corresponding C function is `setsockopt`.
  @unsafe public func setSocketOption(_ name: SocketOption, bytes: UnsafeRawBufferPointer) throws(SocketError)

  /// Reads an option's bytes into `buffer`; returns the length the system reports. The corresponding C function is `getsockopt`.
  @unsafe public func socketOption(_ name: SocketOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_TCP

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_TCP`. The corresponding C function is `setsockopt`.
  public func setTCPOption(_ name: TCPOption, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_TCP`. The corresponding C function is `setsockopt`.
  public func setTCPOption<T: BinaryInteger>(_ name: TCPOption, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_TCP`. The corresponding C function is `getsockopt`.
  public func tcpOption(_ name: TCPOption, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_TCP`. The corresponding C function is `getsockopt`.
  public func tcpOption<T: BinaryInteger>(_ name: TCPOption, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_TCP`. The corresponding C function is `setsockopt`.
  public func setTCPOption(_ name: TCPOption, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_TCP`. The corresponding C function is `getsockopt`.
  public func tcpOption(_ name: TCPOption, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_TCP`. The corresponding C function is `setsockopt`.
  @unsafe public func setTCPOption(_ name: TCPOption, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_TCP`. The corresponding C function is `getsockopt`.
  @unsafe public func tcpOption(_ name: TCPOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_UDP

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_UDP`. The corresponding C function is `setsockopt`.
  public func setUDPOption(_ name: UDPOption, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_UDP`. The corresponding C function is `setsockopt`.
  public func setUDPOption<T: BinaryInteger>(_ name: UDPOption, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_UDP`. The corresponding C function is `getsockopt`.
  public func udpOption(_ name: UDPOption, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_UDP`. The corresponding C function is `getsockopt`.
  public func udpOption<T: BinaryInteger>(_ name: UDPOption, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_UDP`. The corresponding C function is `setsockopt`.
  public func setUDPOption(_ name: UDPOption, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_UDP`. The corresponding C function is `getsockopt`.
  public func udpOption(_ name: UDPOption, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_UDP`. The corresponding C function is `setsockopt`.
  @unsafe public func setUDPOption(_ name: UDPOption, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_UDP`. The corresponding C function is `getsockopt`.
  @unsafe public func udpOption(_ name: UDPOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_IP

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IP`. The corresponding C function is `setsockopt`.
  public func setIPOption(_ name: IPOption, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IP`. The corresponding C function is `setsockopt`.
  public func setIPOption<T: BinaryInteger>(_ name: IPOption, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_IP`. The corresponding C function is `getsockopt`.
  public func ipOption(_ name: IPOption, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_IP`. The corresponding C function is `getsockopt`.
  public func ipOption<T: BinaryInteger>(_ name: IPOption, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IP`. The corresponding C function is `setsockopt`.
  public func setIPOption(_ name: IPOption, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IP`. The corresponding C function is `getsockopt`.
  public func ipOption(_ name: IPOption, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IP`. The corresponding C function is `setsockopt`.
  @unsafe public func setIPOption(_ name: IPOption, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IP`. The corresponding C function is `getsockopt`.
  @unsafe public func ipOption(_ name: IPOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_IPV6

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IPV6`. The corresponding C function is `setsockopt`.
  public func setIPv6Option(_ name: IPv6Option, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IPV6`. The corresponding C function is `setsockopt`.
  public func setIPv6Option<T: BinaryInteger>(_ name: IPv6Option, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_IPV6`. The corresponding C function is `getsockopt`.
  public func ipv6Option(_ name: IPv6Option, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_IPV6`. The corresponding C function is `getsockopt`.
  public func ipv6Option<T: BinaryInteger>(_ name: IPv6Option, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IPV6`. The corresponding C function is `setsockopt`.
  public func setIPv6Option(_ name: IPv6Option, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IPV6`. The corresponding C function is `getsockopt`.
  public func ipv6Option(_ name: IPv6Option, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IPV6`. The corresponding C function is `setsockopt`.
  @unsafe public func setIPv6Option(_ name: IPv6Option, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IPV6`. The corresponding C function is `getsockopt`.
  @unsafe public func ipv6Option(_ name: IPv6Option, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int
}
```

> TODO (prose): the width table ([spec §9](sockets-spec.md#9-option-getset-p5-settled-values-that-dont-fit-trap-for-now)): an internal per-name table records each option's C value kind and width per platform; the integer forms convert to that width (C `int`, or 1 byte for OpenBSD's `IP_MULTICAST_TTL`/`IP_MULTICAST_LOOP`). Known non-integer options given a number trap in all builds; values that don't fit trap; names made with `init(rawValue:)` are sent as C `int`; getters decode the length the system reports. The bytes forms pass bytes unchanged, and the pointer overloads follow [SYS-0021](0021-socket-operations.md)'s unsafe buffer overloads. No generic forms over arbitrary `T` (the integer forms are generic over `BinaryInteger`); a future safe generic getter takes the label `loading:`.

> TODO (prose): `LocalOption` and `MPTCPOption` get no per-level calls: their options are get-only structs, so callers use the raw form (or `peerCredentials()`).

What the system does with a value of the wrong width:

| Platform | Set an 8-byte value on an `int` option | Get into an 8-byte buffer |
|---|---|---|
| Linux | accepted, first 4 bytes read (wrong on big-endian) | writes 4 bytes and reports 4; the upper bytes stay unwritten |
| Darwin, FreeBSD | accepted, first 4 bytes read | |
| OpenBSD | `SOL_SOCKET` and TCP accept it; `IPPROTO_IP` and `IPPROTO_IPV6` reject it with `EINVAL`; multicast TTL and loop take exactly 1 byte | |
| Windows | fails only when the length is too small (docs); larger lengths are undocumented | |

### Raw get and set

```swift
extension SocketDescriptor {
  /// Sets an option at any level to `bytes`. The corresponding C function is `setsockopt`.
  public func setOption(level: OptionLevel, name: CInt, bytes: RawSpan) throws(SocketError)

  /// Reads an option at any level; `buffer` advances by the length the system reports. The corresponding C function is `getsockopt`.
  public func option(level: OptionLevel, name: CInt, into buffer: inout OutputRawSpan) throws(SocketError)

  /// Sets an option at any level to the bytes in `bytes`. The corresponding C function is `setsockopt`.
  @unsafe public func setOption(
    level: OptionLevel,
    name: CInt,
    bytes: UnsafeRawBufferPointer
  ) throws(SocketError)

  /// Reads an option at any level into `buffer`; returns the length the system reports. The corresponding C function is `getsockopt`.
  @unsafe public func option(
    level: OptionLevel,
    name: CInt,
    into buffer: UnsafeMutableRawBufferPointer
  ) throws(SocketError) -> Int
}
```

### Typed accessors

> TODO (prose): get and set pairs, as methods because properties can't have throwing setters. Included only where the C value type is a trap and a package uses the option ([spec §10](sockets-spec.md#10-typed-option-accessors-p5-layer-2-proposed-linger-and-multicast-settled)). Accessor names have no `get` prefix, following released System. `keepAliveIdle` has no accessor: no surveyed package uses it directly, and the integer forms send seconds on every platform. `reuseAddress` has no accessor: it uses the `Bool` form, and its doc notes the Windows takeover footgun and `exclusiveAddressUse` ([SYS-0019](0019-socket-descriptor.md)). `TCP_INFO`-style structs are deferred.

```swift
extension SocketDescriptor {
  /// Returns the receive timeout, or `nil` for none. The corresponding C constant is `SO_RCVTIMEO`.
  public func receiveTimeout() throws(SocketError) -> Duration?

  /// Sets the receive timeout, or `nil` for none; zero or negative is a precondition failure. The corresponding C constant is `SO_RCVTIMEO`.
  public func setReceiveTimeout(_ timeout: Duration?) throws(SocketError)

  /// Returns the send timeout, or `nil` for none. The corresponding C constant is `SO_SNDTIMEO`.
  public func sendTimeout() throws(SocketError) -> Duration?

  /// Sets the send timeout, or `nil` for none; zero or negative is a precondition failure. The corresponding C constant is `SO_SNDTIMEO`.
  public func setSendTimeout(_ timeout: Duration?) throws(SocketError)

  /// Returns how long `close` lingers: `nil` if lingering is off, `.zero` for an abortive close. The corresponding C constant is `SO_LINGER` (Darwin: `SO_LINGER_SEC`).
  public func linger() throws(SocketError) -> Duration?

  /// Sets how long `close` lingers: `nil` turns lingering off; `.zero` makes `close` reset the connection and discard unsent data; other values round up to whole seconds and clamp to the platform maximum; negative is a precondition failure. The corresponding C constant is `SO_LINGER` (Darwin: `SO_LINGER_SEC`).
  public func setLinger(_ duration: Duration?) throws(SocketError)

  /// Returns and clears the socket's pending error, or `nil` if there is none. The corresponding C constant is `SO_ERROR`.
  public func pendingError() throws(SocketError) -> SocketError?

  #if !os(Windows)
  /// Returns the connected peer's credentials. The corresponding C constant is `SO_PEERCRED` (Darwin, FreeBSD: `LOCAL_PEERCRED`; Darwin adds `LOCAL_PEEREPID` for the process ID).
  public func peerCredentials() throws(SocketError) -> PeerCredentials
  #endif
}

#if !os(Windows)
extension SocketDescriptor {
  /// The credentials of a connected Unix-domain peer.
  @frozen
  public struct PeerCredentials: Sendable, Hashable {
    /// The peer's effective user ID.
    public var userID: UserID
    /// The peer's effective group ID (Darwin, FreeBSD: the first of `cr_groups`).
    public var groupID: GroupID
    /// The peer's process ID (Darwin: the effective one, `LOCAL_PEEREPID`), or `nil` when the system reports none.
    public var processID: CInterop.ProcessID?

    public init(userID: UserID, groupID: GroupID, processID: CInterop.ProcessID? = nil)
  }
}
#endif

extension SocketDescriptor {
  /// Joins an IPv4 multicast group on `interface`, or on the system's choice when `nil`.
  /// The corresponding C constant is `MCAST_JOIN_GROUP` (OpenBSD: `IP_ADD_MEMBERSHIP` with `ip_mreqn`; Windows: `IP_ADD_MEMBERSHIP` with the index as 0.0.0.x).
  public func joinMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  /// Leaves an IPv4 multicast group. The corresponding C constant is `MCAST_LEAVE_GROUP` (OpenBSD, Windows: `IP_DROP_MEMBERSHIP`).
  public func leaveMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  /// Joins an IPv4 multicast group on the interface with `interfaceAddress`. The corresponding C constant is `IP_ADD_MEMBERSHIP` (`ip_mreq`).
  public func joinMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interfaceAddress: SocketAddress.IPv4.Address
  ) throws(SocketError)

  /// Leaves an IPv4 multicast group joined by interface address. The corresponding C constant is `IP_DROP_MEMBERSHIP` (`ip_mreq`).
  public func leaveMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interfaceAddress: SocketAddress.IPv4.Address
  ) throws(SocketError)

  /// Joins an IPv6 multicast group on `interface`, or on the system's choice when `nil`. The corresponding C constant is `IPV6_JOIN_GROUP`.
  public func joinMulticastGroup(
    _ group: SocketAddress.IPv6.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  /// Leaves an IPv6 multicast group. The corresponding C constant is `IPV6_LEAVE_GROUP`.
  public func leaveMulticastGroup(
    _ group: SocketAddress.IPv6.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  /// Returns the interface for outgoing IPv4 multicast, by address. The corresponding C constant is `IP_MULTICAST_IF`.
  public func ipv4MulticastInterface() throws(SocketError) -> SocketAddress.IPv4.Address
  /// Sets the interface for outgoing IPv4 multicast, by address. The corresponding C constant is `IP_MULTICAST_IF`.
  public func setIPv4MulticastInterface(_ address: SocketAddress.IPv4.Address) throws(SocketError)
  /// Sets the interface for outgoing IPv4 multicast, by index. The corresponding C constant is `IP_MULTICAST_IF` (Darwin: `IP_MULTICAST_IFINDEX`).
  public func setIPv4MulticastInterface(_ interface: NetworkInterface) throws(SocketError)

  /// Returns the interface for outgoing IPv6 multicast. The corresponding C constant is `IPV6_MULTICAST_IF`.
  public func ipv6MulticastInterface() throws(SocketError) -> NetworkInterface
  /// Sets the interface for outgoing IPv6 multicast. The corresponding C constant is `IPV6_MULTICAST_IF`.
  public func setIPv6MulticastInterface(_ interface: NetworkInterface) throws(SocketError)

  /// Returns the time to live of outgoing IPv4 multicast. The corresponding C constant is `IP_MULTICAST_TTL`.
  public func ipv4MulticastTimeToLive() throws(SocketError) -> Int
  /// Sets the time to live of outgoing IPv4 multicast; precondition: 0...255. The corresponding C constant is `IP_MULTICAST_TTL`.
  public func setIPv4MulticastTimeToLive(_ ttl: Int) throws(SocketError)

  /// Returns the hop limit of outgoing IPv6 multicast. The corresponding C constant is `IPV6_MULTICAST_HOPS`.
  public func ipv6MulticastHops() throws(SocketError) -> Int
  /// Sets the hop limit of outgoing IPv6 multicast; precondition: -1...255, where -1 means the kernel default. The corresponding C constant is `IPV6_MULTICAST_HOPS`.
  public func setIPv6MulticastHops(_ hops: Int) throws(SocketError)

  /// Returns whether outgoing IPv4 multicast loops back to this host. The corresponding C constant is `IP_MULTICAST_LOOP`.
  public func ipv4MulticastLoop() throws(SocketError) -> Bool
  /// Sets whether outgoing IPv4 multicast loops back to this host. The corresponding C constant is `IP_MULTICAST_LOOP`.
  public func setIPv4MulticastLoop(_ enabled: Bool) throws(SocketError)

  /// Returns whether outgoing IPv6 multicast loops back to this host. The corresponding C constant is `IPV6_MULTICAST_LOOP`.
  public func ipv6MulticastLoop() throws(SocketError) -> Bool
  /// Sets whether outgoing IPv6 multicast loops back to this host. The corresponding C constant is `IPV6_MULTICAST_LOOP`.
  public func setIPv6MulticastLoop(_ enabled: Bool) throws(SocketError)
}

extension CInterop {
  /// The C `linger` structure; `LINGER` on Windows (`u_short` fields).
  /// No Swift-named members: `l_linger` counts ticks on Darwin.
  public typealias Linger = linger

  #if !os(Windows)
  /// The C `pid_t` type.
  public typealias ProcessID = pid_t
  #endif
}
```

> TODO (prose): IPv4 joins take an interface index or an interface address, both forms, as .NET's `MulticastOption` offers a local address or an interface index.

> TODO (prose): `UserID` and `GroupID` are released System's types from `Stat`; `processID` is the new `CInterop.ProcessID` and is `nil` when the system reports none (Linux reports 0 for a peer in another pid namespace; on Darwin the pid is a second call that can fail). `PeerCredentials` has a public memberwise initializer, as [SYS-0020](0020-socket-addresses-and-resolution.md)'s result types do, so tests can build one. `CInterop.Linger` lets code that keeps the C struct in its own API (swift-nio's public `NIOLinger`) drop the C import. IPv6 multicast joins copy bytes internally: `ipv6_mreq` holds an `in6_addr`, a C union, so it isn't `BitwiseCopyable`.

> TODO (prose): per-accessor handling ([spec §10](sockets-spec.md#10-typed-option-accessors-p5-layer-2-proposed-linger-and-multicast-settled)): timeouts are `timeval` on Unix (`_NEW` layout on 32-bit Linux) and `DWORD` milliseconds on Windows; C's zero ("never") maps to `nil` both ways; positive values round up to the platform unit and clamp. Linger uses `SO_LINGER_SEC` on Darwin, since `SO_LINGER` counts ticks; Windows `linger` fields are `u_short` (65535 s at most). Linger clamps to about 327 s on Darwin (a 16-bit count of 1/100 s), 32767 s on FreeBSD and OpenBSD, any positive `Int32` on Linux, and 65535 s on Windows. The one linger footgun the docs note is on Windows: `close` on a non-blocking socket with a nonzero linger fails with `.wouldBlock` and the handle stays open ([SYS-0021](0021-socket-operations.md)). `pendingError()` is a method because reading `SO_ERROR` clears it; 0 is `nil`. IPv6 multicast uses `ipv6_mreq`, which takes an interface index everywhere. IPv4 joins by index use `MCAST_JOIN_GROUP` where it exists (Darwin, Linux, Android, FreeBSD), `ip_mreqn` on OpenBSD, and on Windows `ip_mreq` with the index written as 0.0.0.x (Darwin silently drops an `ip_mreqn` index); joins by address use `ip_mreq`, which every platform accepts. The IPv4 index setter uses `ip_mreqn` (Linux, FreeBSD, OpenBSD), `IP_MULTICAST_IFINDEX` (Darwin) or a `DWORD` index (Windows); the getter is address-only because Linux reports only an address. OpenBSD takes a 1-byte TTL and loop; Windows takes `DWORD`.

### Errors

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| option get and set | `ENOPROTOOPT`, `EINVAL`, `EDOM` (timeouts), `EISCONN`, `ENOBUFS` | `WSAENOPROTOOPT`, `WSAEINVAL`, `WSAEFAULT` (length too small), `WSAENOTCONN`, `WSAENETRESET` |

`getsockopt` and `setsockopt` never fail with `EINTR` on any platform.

### Platform availability

Per-platform availability is in the [Appendix](#platform-availability-1).

## Windows

> TODO (prose): what's shared, what diverges. Facts:

- Timeouts are `DWORD` milliseconds; System converts. After a receive times out, the connection is in an indeterminate state and should be closed.
- `linger` has `u_short` fields, so at most 65535 seconds.
- `pendingError()` returns a `Win32.SocketError`.
- `SO_REUSEADDR` lets a second socket bind a port already in use unless the holder set `SO_EXCLUSIVEADDRUSE` (a takeover risk). `SO_REUSEPORT` doesn't exist.
- Keepalive idle and interval need Windows 10 1709 or later; keepalive count needs 1703 or later, at most 255.
- No peer credentials.

## Source compatibility

> TODO (prose): additive; no new top-level names.

## ABI compatibility

> TODO (prose): additive and ABI-compatible; all API is `@_alwaysEmitIntoClient`.

## Implications on adoption

> TODO (prose): freely adoptable; `#if` guards for `peerCredentials` (not Windows); option names follow [SYS-0019](0019-socket-descriptor.md)'s per-platform availability.

## Future directions

> TODO (prose): pointers:

- A safe generic getter once the standard library has a protocol for types that can be loaded from any bytes, under the label `loading:` (`as:` would be ambiguous with the integer getter).
- Source-specific multicast: `MCAST_JOIN_SOURCE_GROUP`, and blocking and unblocking a source.
- A typed `keepAliveIdle` accessor, if an adopter needs one.
- Typed values for `TCP_INFO`, `TCP_CONNECTION_INFO` and `MPTCP_INFO`.
- A typed accessor for `mtuDiscover`.
- Windows `SIO_TIMESTAMPING` and other `WSAIoctl` controls.

## Alternatives considered

In the lists below, "Lost" introduces why an alternative wasn't chosen.

Option get and set:
- **The generic `T` form** (the January draft's `getOption<T>`, or `@unsafe` generic get and set): lost; a wrong `T` builds an invalid value or sends padding, and beside an `Int` overload a `CInt` or `UInt8` argument picks the generic and sends its own width, one byte to an `int` option (compile-tested).
- **`unsafeSocketOption(_:as:)` and per-level `unsafe` getters**: removed with the generic forms.
- **A `T: BinaryInteger & BitwiseCopyable` overload beside the generic setter**: lost with the generic forms; it existed only to win overload resolution against them.
- **A distinct label for a generic setter (`toBytesOf:`)**: lost; the bytes forms cover it.
- **Bytes only, no typed forms**: lost; every flag and count would need hand encoding at each platform's width (swift-nio sends an 8-byte `Int` on glibc Linux).
- **Throwing instead of trapping** for non-integer options and values that don't fit: lost; both are programming errors, as in `CInt(x)`, and `SocketError` carries only what the system reports.
- **A debug-only check for non-integer options**: lost; release builds would send an `int` where the kernel expects a struct, and Windows accepts an integer timeout, so code would work there and fail elsewhere.
- **A safe generic getter under `as:`**: lost to the reserved `loading:`; it is ambiguous with the integer getter for `Int` and `UInt8` (compile-tested).
- **The January draft's `setNoDelay(_:)` and `setReuseAddress(_:)`**: replaced by the `Bool` forms, which cover every flag option.
- **The January draft's raw generic `getOption<T>(_ level:, _ option: CInt) -> T`**: becomes the bytes-based raw form plus the typed per-level calls.
- **The January draft's `getSocketOption -> CInt`**: becomes the `Bool`, integer and bytes forms.
- **One overloaded option call for all levels**: lost; some names exist at two levels (`.multicastLoop`).
- **Passing `Int` options at Swift's width**: lost; an 8-byte value is wrong on big-endian Linux and rejected at OpenBSD's IP levels.
- **Typed calls for the `local` and `mptcp` levels**: lost; their options are get-only structs.

The integer forms' corner cases, each a cost of the typed forms:

| Case | Example | What System does | Alternative, and why it lost |
|---|---|---|---|
| A width other than `int` on one platform | OpenBSD `IP_MULTICAST_TTL`/`IP_MULTICAST_LOOP` take exactly 1 byte | the table sends 1 byte there | always `int`: OpenBSD rejects it with `EINVAL` |
| A 1-byte value elsewhere | FreeBSD `IP_TOS` as a send control message | not an option name here; [SYS-0022](0022-socket-messages.md)'s typed append picks the width | none needed in this pitch |
| Unknown name | `IPOption(rawValue: 99)` | sent as C `int`; get decodes the reported length | trap, or require bytes: `int` is the common case |
| Known non-integer option given a number | `setSocketOption(.linger, to: 1)` | traps in all builds | debug-only check: see above |
| Value too large for the option | `UInt64.max` to an `int` option; 300 to OpenBSD's TTL | traps | throw: an invented error; truncate: a different value |
| Value too large for `T` | `socketOption(.receiveBufferSize, as: UInt8.self)` | traps | clamp or truncate: a value the kernel didn't report |
| A count read as `Bool` | `socketOption(.receiveBufferSize, as: Bool.self)` | nonzero is `true`, as in C | trap for counts: the table would have to classify flags and counts everywhere |
| Linux doubles `SO_RCVBUF`/`SO_SNDBUF` | set 4096, get 8192 | passed through, documented | halve on get: the kernel also clamps, so halving doesn't recover the value |

Typed accessors:
- **Properties for typed accessors**: lost; a property can't have a throwing setter.
- **`pendingError` as a property**: lost; reading `SO_ERROR` clears it.
- **Timeouts as non-optional `Duration` with zero meaning "never"**: lost; C's zero means no timeout, so `nil` says it directly.
- **Linger: throwing on a value too large, as rustix does**: lost; clamping matches the timeouts.
- **Linger: truncating to whole seconds**: lost; 0.5 s would become an abortive close.
- **Linger: Go's `SetLinger(sec int)`** (negative for the system default, 0 for abortive): lost; `Duration?` keeps units in the type and `nil` says "off".
- **`setLinger(_ timeout:)`**: lost; lingering isn't a timeout.
- **A typed accessor for `reuseAddress`**: lost; the value is a plain flag, and the trap is semantic, so the docs carry it.
- **A `get` prefix on accessors (`getReceiveTimeout()`)**: lost; released System has no `get` prefix.
- **A typed `keepAliveIdle` accessor**: lost for now; no surveyed package uses it directly, and its option name stays in [SYS-0019](0019-socket-descriptor.md).
- **`PeerCredentials.processID` as `Int32?`**: lost; untyped beside `UserID` and `GroupID`.
- **A non-optional `processID`**: lost; Linux reports 0 for a peer in another pid namespace.
- **Throwing when Darwin's pid call fails**: lost; the user and group are still valid.
- **Darwin `LOCAL_PEERPID` instead of `LOCAL_PEEREPID`**: lost; grpc-swift's transport reads the effective pid.

Multicast:
- **Deferring multicast, as the January draft did**: lost; swift-nio joins groups, and the IPv4 join differs on every platform.
- **IPv4 joins by index only**: lost; swift-nio joins by address, and `ip_mreq` by address is the one form every platform accepts.
- **IPv4 joins by address only, as Rust's std does**: lost; an address doesn't name one interface when several share it, and IPv6 needs an index anyway.
- **`ip_mreqn` with `IP_ADD_MEMBERSHIP` everywhere**: lost; Darwin reads it as `ip_mreq` and drops the index.
- **`MCAST_JOIN_GROUP` everywhere**: lost; OpenBSD has none, and Microsoft's GROUP_REQ page lists no supported client version.
- **`interface: NetworkInterface = NetworkInterface(rawValue: 0)`**: lost; a magic value at every call site, and [SYS-0020](0020-socket-addresses-and-resolution.md) says 0 means "none".
- **A static `NetworkInterface.unspecified`**: lost; a constant whose 0 contradicts [SYS-0020](0020-socket-addresses-and-resolution.md)'s "none".
- **An IPv4 interface getter by index**: lost; Linux reports only an address.
- **`multicastTimeToLive()` and `multicastHops()`, without a family prefix**: lost to `ipv4MulticastTimeToLive()` and `ipv6MulticastHops()`, matching the family prefix the loop and interface accessors have.

Scope:
- **Keeping options in the operations pitch**: lost; options are most of the declarations and most of the memory-safety questions, so they're reviewed on their own, in parallel with [SYS-0021](0021-socket-operations.md).

Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy) is being discussed separately for all of System's descriptor types; this pitch follows `FileDescriptor`'s copyable model.

## Open questions

1. What does each multicast form do on each platform: what a `nil` interface selects, whether joins by index and by address behave the same on an interface with several addresses, and how the two IPv4 interface setters interact with the address-only getter?
2. Linger: are clamping, rounding up, and `.zero` as an abortive close right on every platform?

## Appendix

### Swift API to C mappings

| Swift | C |
|---|---|
| `socketOption`, `setSocketOption` | `getsockopt`/`setsockopt` at `SOL_SOCKET` |
| `tcpOption`, `setTCPOption` | `getsockopt`/`setsockopt` at `IPPROTO_TCP` |
| `udpOption`, `setUDPOption` | `getsockopt`/`setsockopt` at `IPPROTO_UDP` |
| `ipOption`, `setIPOption` | `getsockopt`/`setsockopt` at `IPPROTO_IP` |
| `ipv6Option`, `setIPv6Option` | `getsockopt`/`setsockopt` at `IPPROTO_IPV6` |
| `option(level:name:into:)`, `setOption(level:name:bytes:)` | `getsockopt`/`setsockopt` |
| `receiveTimeout()`, `setReceiveTimeout(_:)` | `SO_RCVTIMEO` (`struct timeval`; Windows `DWORD` ms) |
| `sendTimeout()`, `setSendTimeout(_:)` | `SO_SNDTIMEO` (as above) |
| `linger()`, `setLinger(_:)` | `SO_LINGER` with `struct linger` (Darwin: `SO_LINGER_SEC`) |
| `CInterop.Linger` | `struct linger` (Windows `LINGER`) |
| `CInterop.ProcessID` | `pid_t` |
| `pendingError()` | `SO_ERROR` |
| `peerCredentials()` | `SO_PEERCRED` (Linux, Android, OpenBSD); `LOCAL_PEERCRED` (Darwin, FreeBSD; Darwin adds `LOCAL_PEEREPID` for the process ID) |
| `joinMulticastGroup(_:interface:)`, `leaveMulticastGroup(_:interface:)` (IPv4) | `MCAST_JOIN_GROUP`/`MCAST_LEAVE_GROUP` (`group_req`); OpenBSD `IP_ADD_MEMBERSHIP`/`IP_DROP_MEMBERSHIP` (`ip_mreqn`); Windows the same with `ip_mreq`, index as 0.0.0.x |
| `joinMulticastGroup(_:interfaceAddress:)`, `leaveMulticastGroup(_:interfaceAddress:)` | `IP_ADD_MEMBERSHIP`/`IP_DROP_MEMBERSHIP` (`ip_mreq`) |
| `joinMulticastGroup`, `leaveMulticastGroup` (IPv6) | `IPV6_JOIN_GROUP`/`IPV6_LEAVE_GROUP` (`ipv6_mreq`) |
| `ipv4MulticastInterface()`, `setIPv4MulticastInterface(_:)` (address) | `IP_MULTICAST_IF` (`in_addr`) |
| `setIPv4MulticastInterface(_:)` (index) | `IP_MULTICAST_IF` with `ip_mreqn` (Linux, FreeBSD, OpenBSD); `IP_MULTICAST_IFINDEX` (Darwin); `IP_MULTICAST_IF` with a `DWORD` index (Windows) |
| `ipv4MulticastTimeToLive`, `ipv4MulticastLoop`; `ipv6MulticastInterface`, `ipv6MulticastHops`, `ipv6MulticastLoop` (and setters) | `IP_MULTICAST_TTL`, `IP_MULTICAST_LOOP`; `IPV6_MULTICAST_IF`, `IPV6_MULTICAST_HOPS`, `IPV6_MULTICAST_LOOP` |

### Platform availability

| Pitch | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| Socket options | yes | yes | yes | yes | yes | yes | yes |

Each option name's availability is [SYS-0019](0019-socket-descriptor.md)'s. Accessors not available everywhere:

| Member | Darwin | Linux | Android | FreeBSD | OpenBSD | Windows | Note |
|---|---|---|---|---|---|---|---|
| `peerCredentials()`, `PeerCredentials` | yes (`LOCAL_PEERCRED`, `LOCAL_PEEREPID`) | yes (`SO_PEERCRED`) | yes (`SO_PEERCRED`) | yes (`LOCAL_PEERCRED`) | yes (`SO_PEERCRED`) | no | Windows has no peer credentials |

> TODO (prose): option-name rules that affect these calls: Linux `sendLowWaterMark` is get-only and always 1; `mtuDiscover`'s enum numbering differs between Linux and Windows and goes through the integer forms (no typed value); Darwin's `IPV6_RECVPKTINFO`/`IPV6_DONTFRAG` values are supplied by System; 32-bit Linux and Android `SO_RCVTIMEO`/`SO_SNDTIMEO`/`SO_TIMESTAMP` are hard-coded ([spec §3](sockets-spec.md#3-option-levels-and-names-p1-proposed) per-platform rules).

> TODO (prose): the [January 2026 sockets draft](https://github.com/apple/swift-system/pull/281)'s doc comments carried platform details, which this pitch drops (doc comments describe System's interface). Some were also wrong: `TCP_KEEPALIVE` is seconds on Darwin, not milliseconds; `TCP_KEEPINTVL`/`TCP_KEEPCNT` exist on Darwin; `SO_REUSEADDR` doesn't allow two listeners on the BSDs; `SO_REUSEPORT` checks the user on BSD.
