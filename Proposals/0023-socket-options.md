# Socket Options for Swift System

* Proposal: [SYS-0023](0023-socket-options.md)
* Authors: [Michael Ilseman](https://github.com/milseman), [Karoy Lorentey](https://github.com/lorentey)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: TBD
* Depends on: [SYS-0024](0024-process-id.md)

#### Revision history

* **v1** Initial version

## Introduction

This proposal is the fifth in the sockets series. It adds getting and setting socket options: `Bool` and integer forms per option level, a bytes escape hatch, a raw form, and typed accessors where the C value type is a trap and a real package uses the option.

The option levels and names themselves (`OptionLevel`, `SocketOption`, `TCPOption`, `UDPOption`, `IPOption`, `IPv6Option` and `LocalOption`) are [SYS-0019](0019-socket-descriptor.md)'s types; this proposal adds the calls that read and write them.

## Motivation

Getting and setting options means `setsockopt`/`getsockopt` with a `void *` and a length, so the caller has to know each option's C type and width per platform: `timeval` on Unix but `DWORD` milliseconds on Windows; `int` on most platforms but one byte on OpenBSD for multicast TTL and loop; ticks rather than seconds for `SO_LINGER` on Darwin; and different credentials options and structs across the Unix platforms.

### Timeouts

BlueSocket converts milliseconds to a `timeval` by hand, with a `#if` for the width of `tv_usec`; Windows would need yet another path, since there the option takes a `DWORD` of milliseconds. swift-nio works around the 32-bit glibc timeout values Swift can't import ([`BSDSocketAPI.swift:123-135`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/BSDSocketAPI.swift#L123-L135)).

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

`setReceiveTimeout(_:)` takes a `Duration?` and converts it for each platform, including Windows; `nil` (C's zero) means no timeout.

### Peer credentials

grpc-swift-nio-transport reads the credentials of a Unix-domain peer with a different option and C struct on each platform: `LOCAL_PEEREPID` and `LOCAL_PEERCRED`'s `xucred` on Darwin, `SO_PEERCRED`'s `ucred` on Linux. It then checks for "no credentials", which each platform reports in its own way. The kernels differ in what they record, not just in spelling, so System's calls differ by platform too; even so, each of grpc's branches becomes one or two System calls with no C import. The full function, before and after, is in the Appendix (see **Example: grpc's peer credentials**).

### More candidates

> TODO (prose): pick from these if a section needs another example.
> - Integer options passed as an 8-byte `Int` where C expects `int`: swift-nio's `SocketOptionValue` is `Int` on glibc Linux and Android ([`ChannelOption.swift:21-28`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/ChannelOption.swift#L21-L28)), which works only on little-endian machines. The `Bool` and integer forms send each option's C width.
> - Multicast TTL and loop widths per platform: swift-nio [`SocketOptionProvider.swift:237-317`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketOptionProvider.swift#L237-L317).
> - `SO_LINGER` takes C's `linger` ([`SocketOptionProvider.swift:201`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketOptionProvider.swift#L201), [`209`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/SocketOptionProvider.swift#L209)), which counts ticks on Darwin; `setLinger(_:)` takes a `Duration?`.
> - Reading the pending error: swift-nio [`BaseSocketChannel.swift:1146`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocketChannel.swift#L1146), [`SocketChannel.swift:944`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/SocketChannel.swift#L944); BlueSocket [`Socket.swift:1838`](https://github.com/Kitura/BlueSocket/blob/7b23a867008e0027bfd6f4d398d44720707bc8ca/Sources/Socket/Socket.swift#L1838); swift-corelibs-foundation [`CFSocket.c:425`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L425), [`664`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L664), [`2458`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L2458). Becomes `pendingError()`.
> - `SO_REUSEADDR` means takeover on Windows: FlyingFox swaps to `SO_EXCLUSIVEADDRUSE` there ([`HTTPServer.swift:161-163`](https://github.com/swhitty/FlyingFox/blob/e845dc0a8ed9f0bac42ecc5d218ef6c4e8a8a02b/FlyingFox/Sources/HTTPServer.swift#L161-L163)).
> - `IPV6_V6ONLY`: swift-nio sets 0 on every IPv6 socket ([`BaseSocket.swift:203-223`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocket.swift#L203-L223)); OpenBSD rejects 0.
> - `TCP_NODELAY` and `SO_REUSEADDR` through a C `int` in nearly every server package (swift-nio [`Bootstrap.swift:157`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/Bootstrap.swift#L157), [`862`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/Bootstrap.swift#L862); hummingbird [`Server.swift:295`](https://github.com/hummingbird-project/hummingbird/blob/f8cf4fece7a4cc797f14f82ab86131f427ed9213/Sources/HummingbirdCore/Server/Server.swift#L295)): plain `setTCPOption(.noDelay, to: true)`.

## Proposed solution

We add one get and set family per option level (`socketOption`, `tcpOption`, `udpOption`, `ipOption` and `ipv6Option`). Each has `Bool` and integer forms, which convert to the option's C width, and a bytes escape hatch (`RawSpan` in, `OutputRawSpan` out, plus pointer overloads). A raw `(level, name)` form works over bytes. Typed accessors cover timeouts, linger, the pending error, peer credentials and multicast. There are no generic forms over arbitrary `T`; the integer forms are generic over `BinaryInteger`.

## Detailed design

All API is `@_alwaysEmitIntoClient`, and every call throws `SocketError`. The calls are per level, not one overloaded name, because some option names exist at two levels (`.multicastLoop` is on both `IPOption` and `IPv6Option`). Struct-valued options go through the typed accessors or the bytes forms. New API is `@available(System 199, *)` until a release is assigned; entries that take spans or `Duration` add the standard library's availability for those types. The multicast accessors take [SYS-0020](0020-socket-addresses-and-resolution.md)'s `SocketAddress.IPv4.Address`, `IPv6.Address` and `NetworkInterface`.

### Get and set per level

```swift
extension SocketDescriptor {
  // Level SOL_SOCKET

  /// Sets an integer-valued option to 0 or 1 at the option's C width.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setSocketOption(_ name: SocketOption, to value: Bool) throws(SocketError)

  /// Sets an integer-valued option at the option's C width; traps if `name` is a known non-integer option or `value`
  /// doesn't fit.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setSocketOption<T: BinaryInteger>(_ name: SocketOption, to value: T) throws(SocketError)

  /// Reads an integer-valued option; nonzero is `true`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func socketOption(_ name: SocketOption, as: Bool.Type) throws(SocketError) -> Bool

  /// Reads an integer-valued option from the length the system reports; traps if the value doesn't fit `T`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func socketOption<T: BinaryInteger>(_ name: SocketOption, as: T.Type) throws(SocketError) -> T

  /// Sets an option to `bytes`, passed unchanged.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setSocketOption(_ name: SocketOption, bytes: RawSpan) throws(SocketError)

  /// Reads an option's bytes; `buffer` advances by the length the system reports.
  ///
  /// The corresponding C function is `getsockopt`.
  public func socketOption(_ name: SocketOption, into buffer: inout OutputRawSpan) throws(SocketError)

  /// Sets an option to the bytes in `bytes`.
  ///
  /// The corresponding C function is `setsockopt`.
  @unsafe public func setSocketOption(_ name: SocketOption, bytes: UnsafeRawBufferPointer) throws(SocketError)

  /// Reads an option's bytes into `buffer`; returns the length the system reports.
  ///
  /// The corresponding C function is `getsockopt`.
  @unsafe public func socketOption(_ name: SocketOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_TCP

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setTCPOption(_ name: TCPOption, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setTCPOption<T: BinaryInteger>(_ name: TCPOption, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func tcpOption(_ name: TCPOption, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func tcpOption<T: BinaryInteger>(_ name: TCPOption, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setTCPOption(_ name: TCPOption, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func tcpOption(_ name: TCPOption, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `setsockopt`.
  @unsafe public func setTCPOption(_ name: TCPOption, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_TCP`.
  ///
  /// The corresponding C function is `getsockopt`.
  @unsafe public func tcpOption(_ name: TCPOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_UDP

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setUDPOption(_ name: UDPOption, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setUDPOption<T: BinaryInteger>(_ name: UDPOption, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func udpOption(_ name: UDPOption, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func udpOption<T: BinaryInteger>(_ name: UDPOption, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setUDPOption(_ name: UDPOption, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func udpOption(_ name: UDPOption, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `setsockopt`.
  @unsafe public func setUDPOption(_ name: UDPOption, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_UDP`.
  ///
  /// The corresponding C function is `getsockopt`.
  @unsafe public func udpOption(_ name: UDPOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_IP

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setIPOption(_ name: IPOption, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setIPOption<T: BinaryInteger>(_ name: IPOption, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func ipOption(_ name: IPOption, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func ipOption<T: BinaryInteger>(_ name: IPOption, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setIPOption(_ name: IPOption, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func ipOption(_ name: IPOption, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `setsockopt`.
  @unsafe public func setIPOption(_ name: IPOption, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IP`.
  ///
  /// The corresponding C function is `getsockopt`.
  @unsafe public func ipOption(_ name: IPOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int

  // Level IPPROTO_IPV6

  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setIPv6Option(_ name: IPv6Option, to value: Bool) throws(SocketError)
  /// As `setSocketOption(_:to:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setIPv6Option<T: BinaryInteger>(_ name: IPv6Option, to value: T) throws(SocketError)
  /// As `socketOption(_:as:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func ipv6Option(_ name: IPv6Option, as: Bool.Type) throws(SocketError) -> Bool
  /// As `socketOption(_:as:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func ipv6Option<T: BinaryInteger>(_ name: IPv6Option, as: T.Type) throws(SocketError) -> T
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setIPv6Option(_ name: IPv6Option, bytes: RawSpan) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func ipv6Option(_ name: IPv6Option, into buffer: inout OutputRawSpan) throws(SocketError)
  /// As `setSocketOption(_:bytes:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `setsockopt`.
  @unsafe public func setIPv6Option(_ name: IPv6Option, bytes: UnsafeRawBufferPointer) throws(SocketError)
  /// As `socketOption(_:into:)`, at level `IPPROTO_IPV6`.
  ///
  /// The corresponding C function is `getsockopt`.
  @unsafe public func ipv6Option(_ name: IPv6Option, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int
}
```

System keeps an internal table of each option's C type and width on each platform, and the integer forms convert to that width. Giving a number to an option known not to be an integer traps, in all builds, as does a value that doesn't fit. Names made with `init(rawValue:)` aren't in the table, so they're sent as C `int`. Getters decode the length the system reports. The bytes forms pass bytes unchanged, and the pointer overloads follow [SYS-0021](0021-socket-operations.md)'s unsafe buffer overloads.

`LocalOption` gets no per-level calls: its options are get-only, so callers use the raw form, or `peerCredentials()` and Darwin's process ID calls.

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
  /// Sets an option at any level to `bytes`.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setOption(level: OptionLevel, name: CInt, bytes: RawSpan) throws(SocketError)

  /// Reads an option at any level; `buffer` advances by the length the system reports.
  ///
  /// The corresponding C function is `getsockopt`.
  public func option(level: OptionLevel, name: CInt, into buffer: inout OutputRawSpan) throws(SocketError)

  /// Sets an option at any level to the bytes in `bytes`.
  ///
  /// The corresponding C function is `setsockopt`.
  @unsafe public func setOption(
    level: OptionLevel,
    name: CInt,
    bytes: UnsafeRawBufferPointer
  ) throws(SocketError)

  /// Reads an option at any level into `buffer`; returns the length the system reports.
  ///
  /// The corresponding C function is `getsockopt`.
  @unsafe public func option(
    level: OptionLevel,
    name: CInt,
    into buffer: UnsafeMutableRawBufferPointer
  ) throws(SocketError) -> Int
}
```

### Typed accessors

The typed accessors are get and set pairs, and methods, because properties can't have throwing setters. They're included only where the C value type is a trap and a package uses the option. Their names have no `get` prefix, following released System. `keepAliveIdle` has no accessor: the integer forms already send seconds on every platform. `reuseAddress` has no accessor either: it uses the `Bool` form, and its doc comment notes the takeover risk on Windows and `exclusiveAddressUse` ([SYS-0019](0019-socket-descriptor.md)). `TCP_INFO`-style structs are deferred.

```swift
extension SocketDescriptor {
  /// Returns the receive timeout, or `nil` for none.
  ///
  /// The corresponding C constant is `SO_RCVTIMEO`.
  public func receiveTimeout() throws(SocketError) -> Duration?

  /// Sets the receive timeout, or `nil` for none; zero or negative is a precondition failure.
  ///
  /// The corresponding C constant is `SO_RCVTIMEO`.
  public func setReceiveTimeout(_ timeout: Duration?) throws(SocketError)

  /// Returns the send timeout, or `nil` for none.
  ///
  /// The corresponding C constant is `SO_SNDTIMEO`.
  public func sendTimeout() throws(SocketError) -> Duration?

  /// Sets the send timeout, or `nil` for none; zero or negative is a precondition failure.
  ///
  /// The corresponding C constant is `SO_SNDTIMEO`.
  public func setSendTimeout(_ timeout: Duration?) throws(SocketError)

  /// Returns how long `close` lingers: `nil` if lingering is off, `.zero` for an abortive close.
  ///
  /// The corresponding C constant is `SO_LINGER` (Darwin: `SO_LINGER_SEC`).
  public func linger() throws(SocketError) -> Duration?

  /// Sets how long `close` lingers: `nil` turns lingering off; `.zero` makes `close` reset the connection and discard
  /// unsent data; other values round up to whole seconds and clamp to the platform maximum; negative is a precondition
  /// failure.
  ///
  /// The corresponding C constant is `SO_LINGER` (Darwin: `SO_LINGER_SEC`).
  public func setLinger(_ duration: Duration?) throws(SocketError)

  /// Returns and clears the socket's pending error, or `nil` if there is none.
  ///
  /// The corresponding C constant is `SO_ERROR`.
  public func pendingError() throws(SocketError) -> SocketError?
}

extension SocketDescriptor {
  /// Joins an IPv4 multicast group on `interface`.
  ///
  /// When `interface` is `nil`, the system joins on the interface its routing table picks for `group`.
  ///
  /// The corresponding C constant is `MCAST_JOIN_GROUP` (OpenBSD: `IP_ADD_MEMBERSHIP` with `ip_mreqn`; Windows:
  /// `IP_ADD_MEMBERSHIP` with the index as 0.x.x.x, a 24-bit index).
  public func joinMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  /// Leaves an IPv4 multicast group.
  ///
  /// Pass the `interface` the group was joined on, or `nil` if it was joined with `nil`.
  ///
  /// The corresponding C constant is `MCAST_LEAVE_GROUP` (OpenBSD, Windows: `IP_DROP_MEMBERSHIP`).
  public func leaveMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  /// Joins an IPv4 multicast group on the interface with `interfaceAddress`.
  ///
  /// The corresponding C constant is `IP_ADD_MEMBERSHIP` (`ip_mreq`).
  public func joinMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interfaceAddress: SocketAddress.IPv4.Address
  ) throws(SocketError)

  /// Leaves an IPv4 multicast group joined by interface address.
  ///
  /// The corresponding C constant is `IP_DROP_MEMBERSHIP` (`ip_mreq`).
  public func leaveMulticastGroup(
    _ group: SocketAddress.IPv4.Address,
    interfaceAddress: SocketAddress.IPv4.Address
  ) throws(SocketError)

  /// Joins an IPv6 multicast group on `interface`.
  ///
  /// When `interface` is `nil`, the system joins on the interface its routing table picks for `group`.
  ///
  /// The corresponding C constant is `IPV6_JOIN_GROUP`.
  public func joinMulticastGroup(
    _ group: SocketAddress.IPv6.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  /// Leaves an IPv6 multicast group.
  ///
  /// Pass the `interface` the group was joined on, or `nil` if it was joined with `nil`.
  ///
  /// The corresponding C constant is `IPV6_LEAVE_GROUP`.
  public func leaveMulticastGroup(
    _ group: SocketAddress.IPv6.Address,
    interface: NetworkInterface? = nil
  ) throws(SocketError)

  #if !os(Windows)
  /// Returns the interface for outgoing IPv4 multicast, by address.
  ///
  /// Returns an address of the interface, or `0.0.0.0` if none is set. On Linux, after the interface is set by index, it returns `0.0.0.0`.
  ///
  /// The corresponding C constant is `IP_MULTICAST_IF`.
  public func ipv4MulticastInterface() throws(SocketError) -> SocketAddress.IPv4.Address
  #endif
  /// Sets the interface for outgoing IPv4 multicast, by address.
  ///
  /// The corresponding C constant is `IP_MULTICAST_IF`.
  public func setIPv4MulticastInterface(_ address: SocketAddress.IPv4.Address) throws(SocketError)
  /// Sets the interface for outgoing IPv4 multicast, by index.
  ///
  /// The corresponding C constant is `IP_MULTICAST_IF` (Darwin: `IP_MULTICAST_IFINDEX`).
  public func setIPv4MulticastInterface(_ interface: NetworkInterface) throws(SocketError)

  /// Returns the interface for outgoing IPv6 multicast.
  ///
  /// Returns `nil` if none is set; the system then sends on the interface its routing table picks for the destination.
  ///
  /// The corresponding C constant is `IPV6_MULTICAST_IF`.
  public func ipv6MulticastInterface() throws(SocketError) -> NetworkInterface?
  /// Sets the interface for outgoing IPv6 multicast.
  ///
  /// The corresponding C constant is `IPV6_MULTICAST_IF`.
  public func setIPv6MulticastInterface(_ interface: NetworkInterface) throws(SocketError)

  /// Returns the time to live of outgoing IPv4 multicast.
  ///
  /// The corresponding C constant is `IP_MULTICAST_TTL`.
  public func ipv4MulticastTimeToLive() throws(SocketError) -> Int
  /// Sets the time to live of outgoing IPv4 multicast; precondition: 0...255.
  ///
  /// The corresponding C constant is `IP_MULTICAST_TTL`.
  public func setIPv4MulticastTimeToLive(_ ttl: Int) throws(SocketError)

  /// Returns the hop limit of outgoing IPv6 multicast.
  ///
  /// The corresponding C constant is `IPV6_MULTICAST_HOPS`.
  public func ipv6MulticastHops() throws(SocketError) -> Int
  /// Sets the hop limit of outgoing IPv6 multicast; precondition: -1...255, where -1 means the kernel default.
  ///
  /// The corresponding C constant is `IPV6_MULTICAST_HOPS`.
  public func setIPv6MulticastHops(_ hops: Int) throws(SocketError)

  /// Returns whether outgoing IPv4 multicast loops back to this host.
  ///
  /// The corresponding C constant is `IP_MULTICAST_LOOP`.
  public func ipv4MulticastLoop() throws(SocketError) -> Bool
  /// Sets whether outgoing IPv4 multicast loops back to this host.
  ///
  /// On Windows, set this on the receiving socket instead: it controls whether that socket receives multicast sent from
  /// this host.
  ///
  /// The corresponding C constant is `IP_MULTICAST_LOOP`.
  public func setIPv4MulticastLoop(_ enabled: Bool) throws(SocketError)

  /// Returns whether outgoing IPv6 multicast loops back to this host.
  ///
  /// The corresponding C constant is `IPV6_MULTICAST_LOOP`.
  public func ipv6MulticastLoop() throws(SocketError) -> Bool
  /// Sets whether outgoing IPv6 multicast loops back to this host.
  ///
  /// The corresponding C constant is `IPV6_MULTICAST_LOOP`.
  public func setIPv6MulticastLoop(_ enabled: Bool) throws(SocketError)
}

extension CInterop {
  /// The C `linger` structure; `LINGER` on Windows (`u_short` fields).
  /// No Swift-named members: `l_linger` counts ticks on Darwin.
  public typealias Linger = linger
}
```

IPv4 joins take either an interface index or an interface address, as .NET's `MulticastOption` offers a local address or an interface index.

`CInterop.Linger` lets code that keeps the C struct in its own API (swift-nio's public `NIOLinger`) drop the C import.

Timeouts are a `timeval` on Unix (the `_NEW` layout on 32-bit Linux with a 64-bit `time_t`) and `DWORD` milliseconds on Windows. C's zero ("never time out") maps to `nil` both ways, and positive values round up to the platform's unit and clamp to its maximum.

`linger` uses `SO_LINGER_SEC` on Darwin, since `SO_LINGER` counts ticks there. Values clamp to the platform's maximum: about 327 seconds on Darwin (a 16-bit count of hundredths of a second), 32767 seconds on FreeBSD and OpenBSD, any positive `Int32` on Linux, and 65535 seconds on Windows, whose `linger` fields are `u_short`. One Windows behavior gets a doc note: `close` on a non-blocking socket with a nonzero linger fails with `.wouldBlock` if it can't finish immediately, and the handle stays open ([SYS-0021](0021-socket-operations.md)).

`pendingError()` is a method, because reading `SO_ERROR` clears it; 0 is `nil`.

Multicast joins by interface index or by interface address work on every platform; System uses whichever C form each platform accepts. The IPv4 interface getter returns an address, so it isn't available on Windows, which reports an index. Linux reports the address it was given, so after the index setter it returns 0.0.0.0.

### Peer credentials

The kernels record different things about a Unix-domain peer. Linux, Android and OpenBSD record its user, group and process when the connection is made. FreeBSD records those and the group list. Darwin records the user and group list; its process ID calls are separate and report the peer socket's most recent user at the time of the call, not the process that connected. So the calls and members differ by platform.

```swift
#if os(Linux) || os(Android)
extension SocketDescriptor {
  /// Returns the credentials the system recorded for this socket's peer.
  ///
  /// A socket with no recorded credentials reports a user and group of -1, a peer whose process the caller's pid
  /// namespace can't see reports a process ID of 0, and a listening socket reports its own credentials.
  ///
  /// The corresponding C constant is `SO_PEERCRED`.
  public func peerCredentials() throws(SocketError) -> PeerCredentials
}
#endif

#if os(OpenBSD)
extension SocketDescriptor {
  /// Returns the credentials the system recorded for this socket's peer.
  ///
  /// The corresponding C constant is `SO_PEERCRED`.
  public func peerCredentials() throws(SocketError) -> PeerCredentials
}
#endif

#if SYSTEM_PACKAGE_DARWIN || os(FreeBSD)
extension SocketDescriptor {
  /// Returns the credentials recorded when the Unix-domain connection was made, or `nil` if the reply isn't a whole
  /// `xucred`.
  ///
  /// On a socket that isn't Unix-domain, the call can reach an unrelated option and succeed with fewer bytes; that's
  /// `nil`, as is a reply with another `cr_version` or no groups.
  ///
  /// The corresponding C constant is `LOCAL_PEERCRED`.
  public func peerCredentials() throws(SocketError) -> PeerCredentials?
}
#endif

#if SYSTEM_PACKAGE_DARWIN
extension SocketDescriptor {
  /// Returns the ID of the process that most recently used the peer's socket.
  ///
  /// The corresponding C constant is `LOCAL_PEERPID`.
  public func peerProcessID() throws(SocketError) -> ProcessID

  /// Returns the ID of the process the peer's socket acts for, or of its most recent user if it acts for none.
  ///
  /// The corresponding C constant is `LOCAL_PEEREPID`.
  public func peerEffectiveProcessID() throws(SocketError) -> ProcessID
}
#endif

#if !os(Windows)
extension SocketDescriptor {
  /// The credentials the system recorded for a Unix-domain peer, as the platform's C struct.
  @frozen
  public struct PeerCredentials: RawRepresentable, Sendable {
    /// The raw C struct.
    public var rawValue: CInterop.PeerCredentials

    /// Creates a `PeerCredentials` from the raw C struct.
    public init(rawValue: CInterop.PeerCredentials)

    /// The peer's effective user ID.
    ///
    /// The corresponding C field is `uid` (Darwin, FreeBSD: `cr_uid`).
    public var userID: UserID { get }

    /// The peer's effective group ID.
    ///
    /// The corresponding C field is `gid` (Darwin, FreeBSD: `cr_groups[0]`).
    public var groupID: GroupID { get }

    #if os(Linux) || os(Android) || os(OpenBSD) || os(FreeBSD)
    /// The ID of the peer's process when the connection was made.
    ///
    /// The corresponding C field is `pid` (FreeBSD: `cr_pid`).
    public var processID: ProcessID { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD)
    /// The peer's groups, effective group first.
    ///
    /// The corresponding C fields are `cr_groups` and `cr_ngroups`.
    public var groups: [GroupID] { get }
    #endif
  }
}

extension CInterop {
  #if os(Linux) || os(Android)
  /// The C `ucred` type.
  public typealias PeerCredentials = ucred
  #elseif os(OpenBSD)
  /// The C `sockpeercred` type.
  public typealias PeerCredentials = sockpeercred
  #elseif SYSTEM_PACKAGE_DARWIN || os(FreeBSD)
  /// The C `xucred` type.
  public typealias PeerCredentials = xucred
  #endif
}
#endif
```

`PeerCredentials` follows released System's `Stat`: it wraps the platform's C struct, has Swift-named members for the fields every platform has (`userID`, `groupID`), and has `processID` and `groups` only where the struct has them. Members that would mean different things on different platforms get different names: Darwin's process ID is a call, not a `processID` member, because it isn't recorded at connect. System doesn't change what the system reports; a Linux socket with no recorded credentials reports -1, as in C. `UserID` and `GroupID` are released System's types from `Stat`, and `ProcessID` is System's process ID type, proposed in [SYS-0024](0024-process-id.md). `init(rawValue:)` lets tests build a value.

**Open question.** On Darwin and FreeBSD, `LOCAL_PEERCRED`'s level is 0, which is also `IPPROTO_IP`, and its name is 1, which is also `IP_OPTIONS`, so on an IPv4 socket the call succeeds with 0 bytes. A typed read can't build an `xucred` from that, so on those two platforms `peerCredentials()` returns an optional. The alternatives (throwing, trapping, zero-filling) are under **Alternatives considered**.

### Errors

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| option get and set | `ENOPROTOOPT`, `EINVAL`, `EDOM` (timeouts), `EISCONN`, `ENOBUFS` | `WSAENOPROTOOPT`, `WSAEINVAL`, `WSAEFAULT` (length too small), `WSAENOTCONN`, `WSAENETRESET` |

`getsockopt` and `setsockopt` don't fail with `EINTR` for the options this proposal names.

### Platform availability

Per-platform availability is in the [Appendix](#platform-availability-1).

## Windows

Windows ships with the same API as Unix. What differs:

- Timeouts are `DWORD` milliseconds; System converts. After a send or receive times out, the connection is in an indeterminate state and should be closed.
- `IP_MULTICAST_LOOP` takes effect on the receiving socket, not the sending one.
- `linger` has `u_short` fields, so at most 65535 seconds.
- `pendingError()` returns a `Win32.SocketError`.
- `SO_REUSEADDR` lets a second socket bind a port already in use unless the holder set `SO_EXCLUSIVEADDRUSE` (a takeover risk). `SO_REUSEPORT` doesn't exist.
- Keepalive idle and interval need Windows 10 1709 or later; keepalive count needs 1703 or later, at most 255.
- No peer credentials. Windows' AF_UNIX can report the peer's process ID (`SIO_AF_UNIX_GETPEERPID`), a future direction.

## Source compatibility

This proposal is additive and source-compatible with existing code. It adds no new top-level names.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code; all API is `@_alwaysEmitIntoClient`.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility.

`peerCredentials()` and its members differ by platform and don't exist on Windows (see **Example: grpc's peer credentials** in the Appendix), and option names follow [SYS-0019](0019-socket-descriptor.md)'s per-platform availability, so cross-platform code guards those uses with `#if`.

## Future directions

- A safe generic getter once the standard library has a protocol for types that can be loaded from any bytes, under the label `loading:` (`as:` would be ambiguous with the integer getter).
- Source-specific multicast: `MCAST_JOIN_SOURCE_GROUP`, and blocking and unblocking a source.
- A typed `keepAliveIdle` accessor, if an adopter needs one.
- Typed values for `TCP_INFO`, `TCP_CONNECTION_INFO` and `MPTCP_INFO`.
- A typed accessor for `mtuDiscover`.
- Windows `WSAIoctl` controls: `SIO_TIMESTAMPING`, and `SIO_UDP_CONNRESET` and `SIO_UDP_NETRESET`, which stop a UDP socket's receives from failing after an ICMP port or network unreachable.
- More peer identity: Linux `SO_PEERGROUPS` (the group list) and `SO_PEERPIDFD` (a descriptor for the peer's process, which, unlike a process ID, can't be reused), Darwin `LOCAL_PEERTOKEN` (an audit token), and Windows `SIO_AF_UNIX_GETPEERPID`.

## Alternatives considered

### Peer credentials

We'd especially like feedback on how System exposes peer credentials. The platforms record different things, so the calls and members differ by platform instead of being unified.

- **One `peerCredentials()` that behaves the same everywhere**: System would check the socket's family, type and connection first, and throw `.notSupportedOnSocket` or `.socketNotConnected` itself. It would report errors the Linux kernel doesn't (Linux reports -1 for an unconnected socket, and a listener's own credentials), reject sockets the kernels accept (a datagram `socketpair` on Linux and OpenBSD), and cost up to three more system calls, and `processID` still couldn't mean one thing, since Darwin's is the peer socket's most recent user.
- **One `PeerCredentials?`, `nil` for "no credentials"**: System would read Linux's -1 and Darwin's empty reply as `nil` and pass other errors through. Which sockets give `nil` and which throw would still differ by platform, and System would be reinterpreting Linux's answer.
- **An optional `processID` on every platform**: one member would hide that Darwin's comes from a separate, live call that fails once the peer closes, while the others are recorded at connect.
- **Throwing on a short Darwin or FreeBSD reply**: the system reported success, so any error would be one System chose.
- **Trapping on a short reply**: the same call on an IPv4 socket would crash only on Darwin and FreeBSD.
- **Zero-filling a short reply**: a zeroed `xucred` reads as user 0, root.
- **Only the bytes form, with `CInterop.PeerCredentials`**: every caller would decode the struct by hand, including Darwin's `cr_version` and `cr_ngroups` checks.
- **Leaving peer credentials to a later proposal**: grpc-swift-nio-transport would keep importing Glibc and Darwin for them.

### Other alternatives

Option get and set:
- **The generic `T` form** (including an `@unsafe` generic get and set): a wrong `T` builds an invalid value or sends padding, and beside an `Int` overload a `CInt` or `UInt8` argument picks the generic and sends its own width, one byte to an `int` option.
- **Bytes only, no typed forms**: every flag and count would need hand encoding at each platform's width (swift-nio sends an 8-byte `Int` on glibc Linux).
- **Throwing instead of trapping** for non-integer options and values that don't fit: both are programming errors, as in `CInt(x)`, and `SocketError` carries only what the system reports.
- **A debug-only check for non-integer options**: release builds would send an `int` where the kernel expects a struct, and Windows accepts an integer timeout, so code would work there and fail elsewhere.
- **One overloaded option call for all levels**: some names exist at two levels (`.multicastLoop`).
- **Passing `Int` options at Swift's width**: an 8-byte value is wrong on big-endian Linux and rejected at OpenBSD's IP levels.
- **Typed calls for the `local` level**: its options are get-only structs.

The integer forms' corner cases, each a cost of the typed forms:

| Case | Example | What System does | Alternative, and why not |
|---|---|---|---|
| A width other than `int` on one platform | OpenBSD `IP_MULTICAST_TTL`/`IP_MULTICAST_LOOP` take exactly 1 byte | the table sends 1 byte there | always `int`: OpenBSD rejects it with `EINVAL` |
| A 1-byte value elsewhere | FreeBSD `IP_TOS` as a send control message | not an option name here; [SYS-0022](0022-socket-messages.md)'s typed append picks the width | none needed in this pitch |
| Unknown name | `IPOption(rawValue: 99)` | sent as C `int`; get decodes the reported length | trap, or require bytes: `int` is the common case |
| Known non-integer option given a number | `setSocketOption(.linger, to: 1)` | traps in all builds | debug-only check: see above |
| Value too large for the option | `UInt64.max` to an `int` option; 300 to OpenBSD's TTL | traps | throw: an error the system never reported; truncate: a value the caller didn't pass |
| Value too large for `T` | `socketOption(.receiveBufferSize, as: UInt8.self)` | traps | clamp or truncate: a value the kernel didn't report |
| A count read as `Bool` | `socketOption(.receiveBufferSize, as: Bool.self)` | nonzero is `true`, as in C | trap for counts: the table would have to classify flags and counts everywhere |
| Linux doubles `SO_RCVBUF`/`SO_SNDBUF` | set 4096, get 8192 | passed through, documented | halve on get: the kernel also clamps, so halving doesn't recover the value |

Typed accessors:
- **Properties for typed accessors**: a property can't have a throwing setter.
- **`pendingError` as a property**: reading `SO_ERROR` clears it.
- **Timeouts as non-optional `Duration` with zero meaning "never"**: C's zero means no timeout, so `nil` says it directly.
- **Linger: throwing on a value too large, as rustix does**: clamping matches the timeouts.
- **Linger: truncating to whole seconds**: 0.5 s would become an abortive close.
- **Linger: Go's `SetLinger(sec int)`** (negative for the system default, 0 for abortive): `Duration?` keeps units in the type and `nil` says "off".
- **`setLinger(_ timeout:)`**: lingering isn't a timeout.
- **A typed accessor for `reuseAddress`**: the value is a plain flag, and the trap is semantic, so the docs carry it.
- **A `get` prefix on accessors (`getReceiveTimeout()`)**: released System has no `get` prefix.
- **A typed `keepAliveIdle` accessor**: the integer forms already send seconds on every platform, and its option name stays in [SYS-0019](0019-socket-descriptor.md); a typed accessor can be added later.

Multicast:
- **Deferring multicast**: swift-nio joins groups, and the IPv4 join differs on every platform.
- **IPv4 joins by index only**: swift-nio joins by address, and `ip_mreq` by address is the one form every platform accepts.
- **IPv4 joins by address only, as Rust's std does**: an address doesn't name one interface when several share it, and IPv6 needs an index anyway.
- **`ip_mreqn` with `IP_ADD_MEMBERSHIP` everywhere**: Darwin reads it as `ip_mreq` and drops the index.
- **`MCAST_JOIN_GROUP` everywhere**: OpenBSD has none, and Microsoft's GROUP_REQ page lists no supported client version.
- **`interface: NetworkInterface = NetworkInterface(rawValue: 0)`**: it puts a magic value at every call site, and [SYS-0020](0020-socket-addresses-and-resolution.md) says 0 means "none".
- **A static `NetworkInterface.unspecified`**: its 0 would contradict [SYS-0020](0020-socket-addresses-and-resolution.md)'s "none".
- **An optional parameter on `setIPv6MulticastInterface(_:)`, with `nil` restoring the system's routing-table choice**: Darwin rejects index 0 for `IPV6_MULTICAST_IF`, so `nil` couldn't work there. The parameter can become optional later without breaking callers.
- **An IPv4 interface getter that returns an index**: Linux doesn't keep the index, so it can only report an address.
- **`multicastTimeToLive()` and `multicastHops()`, without a family prefix**: System uses `ipv4MulticastTimeToLive()` and `ipv6MulticastHops()` instead, matching the family prefix the loop and interface accessors have.

Scope:

Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy) is a separate effort covering all of System's descriptor types; this pitch follows `FileDescriptor`'s copyable model.

## Appendix

### Example: grpc's peer credentials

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

With this proposal, given the channel's socket as a `SocketDescriptor` (NIO channels don't expose it):

```swift
  internal func unixDomainSocketPeerCredentials() async -> UnixDomainSocketCredentials? {
    guard case .unixDomainSocket? = self.localAddress else { return nil }

    #if canImport(Darwin)
    do {
      let peerProcessID = try socket.peerEffectiveProcessID()
      // `nil` when the reply isn't a whole `xucred` with at least one group.
      guard let credentials = try socket.peerCredentials() else { return nil }

      return UnixDomainSocketCredentials(
        processID: UnixDomainSocketCredentials.ProcessID(rawValue: peerProcessID.rawValue),
        userID: UnixDomainSocketCredentials.UserID(rawValue: credentials.userID.rawValue),
        groupID: UnixDomainSocketCredentials.GroupID(rawValue: credentials.groupID.rawValue)
      )
    } catch {
      return nil
    }
    #elseif canImport(Glibc) || canImport(Musl)
    do {
      let credentials = try socket.peerCredentials()

      // The kernel reports `(uid_t)-1` when it recorded no credentials.
      guard credentials.userID.rawValue != UInt32.max, credentials.groupID.rawValue != UInt32.max else {
        return nil
      }

      return UnixDomainSocketCredentials(
        processID: UnixDomainSocketCredentials.ProcessID(rawValue: credentials.processID.rawValue),
        userID: UnixDomainSocketCredentials.UserID(rawValue: credentials.userID.rawValue),
        groupID: UnixDomainSocketCredentials.GroupID(rawValue: credentials.groupID.rawValue)
      )
    } catch {
      return nil
    }
    #else
    return nil
    #endif
  }
```

The platform branches stay, because the platforms differ, but each is one or two System calls with no C import, and the struct decoding (`xucred`'s version and group count, the C field names) is System's. The checks that remain are grpc's own choices about what counts as "no credentials". Behavior is unchanged on every platform: Linux keeps pid 0, and FreeBSD and OpenBSD still report none.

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
| `pendingError()` | `SO_ERROR` |
| `peerCredentials()` | `SO_PEERCRED` (Linux, Android, OpenBSD); `LOCAL_PEERCRED` (Darwin, FreeBSD) |
| `peerProcessID()`, `peerEffectiveProcessID()` | `LOCAL_PEERPID`, `LOCAL_PEEREPID` (Darwin) |
| `CInterop.PeerCredentials` | `ucred` (Linux, Android), `sockpeercred` (OpenBSD), `xucred` (Darwin, FreeBSD) |
| `joinMulticastGroup(_:interface:)`, `leaveMulticastGroup(_:interface:)` (IPv4) | `MCAST_JOIN_GROUP`/`MCAST_LEAVE_GROUP` (`group_req`); OpenBSD `IP_ADD_MEMBERSHIP`/`IP_DROP_MEMBERSHIP` (`ip_mreqn`); Windows the same with `ip_mreq`, index as 0.x.x.x (24-bit) |
| `joinMulticastGroup(_:interfaceAddress:)`, `leaveMulticastGroup(_:interfaceAddress:)` | `IP_ADD_MEMBERSHIP`/`IP_DROP_MEMBERSHIP` (`ip_mreq`) |
| `joinMulticastGroup`, `leaveMulticastGroup` (IPv6) | `IPV6_JOIN_GROUP`/`IPV6_LEAVE_GROUP` (`ipv6_mreq`) |
| `ipv4MulticastInterface()`, `setIPv4MulticastInterface(_:)` (address) | `IP_MULTICAST_IF` (`in_addr`) |
| `setIPv4MulticastInterface(_:)` (index) | `IP_MULTICAST_IF` with `ip_mreqn` (Linux, FreeBSD, OpenBSD); `IP_MULTICAST_IFINDEX` (Darwin); `IP_MULTICAST_IF` with the index in network byte order, as the address 0.x.x.x (Windows) |
| `ipv4MulticastTimeToLive`, `ipv4MulticastLoop`; `ipv6MulticastInterface`, `ipv6MulticastHops`, `ipv6MulticastLoop` (and setters) | `IP_MULTICAST_TTL`, `IP_MULTICAST_LOOP`; `IPV6_MULTICAST_IF`, `IPV6_MULTICAST_HOPS`, `IPV6_MULTICAST_LOOP` |

### Platform availability

| Pitch | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| Socket options | yes | yes | yes | yes | yes | yes | yes |

Each option name's availability is [SYS-0019](0019-socket-descriptor.md)'s. Accessors not available everywhere:

| Member | Darwin | Linux | Android | FreeBSD | OpenBSD | Windows | Note |
|---|---|---|---|---|---|---|---|
| `peerCredentials()`, `PeerCredentials.userID`, `.groupID` | yes | yes | yes | yes | yes | no | an optional result on Darwin and FreeBSD |
| `PeerCredentials.processID` | no | yes | yes | yes | yes | no | Darwin: `peerEffectiveProcessID()` |
| `PeerCredentials.groups` | yes | no | no | yes | no | no | |
| `peerProcessID()`, `peerEffectiveProcessID()` | yes | no | no | no | no | no | read at the call, not recorded at connect |
| `ipv4MulticastInterface()` | yes | yes | yes | yes | yes | no | Windows reports an index |

Each option name's availability and quirks are [SYS-0019](0019-socket-descriptor.md)'s. `mtuDiscover`'s values are numbered differently on Linux and Windows, and go through the integer forms, with no typed value.
