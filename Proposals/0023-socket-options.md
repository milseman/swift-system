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

We propose adding socket options to Swift System, allowing systems-level Swift programs to read and set socket options through Swift types, on Darwin, Linux, Android, FreeBSD, OpenBSD and Windows.

This proposal is the fifth in the sockets series, after [SYS-0019](0019-socket-descriptor.md) to [SYS-0022](0022-socket-messages.md). It adds the calls that read and write socket options: for each option level, `Bool` and integer forms that convert to each option's C width, and bytes forms for everything else; a raw form for any level; and typed accessors for timeouts, linger, the pending error, peer credentials and multicast.

The option levels and names (`OptionLevel`, `SocketOption`, `TCPOption`, `UDPOption`, `IPOption`, `IPv6Option` and `LocalOption`) come from [SYS-0019](0019-socket-descriptor.md).

## Motivation

In C, every option goes through `setsockopt` and `getsockopt`, which take a `void *` and a length. The caller has to know each option's C type and width on each platform, and the platforms disagree. Most integer options are `int`, but OpenBSD takes a single byte for multicast TTL and loop. Timeouts are a `timeval` on Unix and a `DWORD` of milliseconds on Windows. `SO_LINGER` counts seconds on most platforms and ticks on Darwin. And Unix platforms report a peer's credentials with two different options and three different structs.

### Option widths

swift-nio passes integer options as its `SocketOptionValue`, which is `Int` on Linux with glibc and on Android, and `CInt` elsewhere ([`ChannelOption.swift`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/ChannelOption.swift#L21-L28)). Its `setOption` sends as many bytes as the value's type has ([`BaseSocket.swift`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocket.swift#L289-L311)), so on those platforms an `int` option gets 8 bytes. Linux reads the first 4, which is the right value only on a little-endian machine.

With this proposal, the integer forms send each option's C width:

```swift
try socket.setSocketOption(.receiveBufferSize, to: 1 << 20)
let size = try socket.socketOption(.receiveBufferSize, as: Int.self)
```

### Timeouts

BlueSocket converts milliseconds to a `timeval` by hand, with an `#if` for the width of `tv_usec`. Windows would need a third path, since its option takes a `DWORD` of milliseconds. swift-nio has its own workaround for the timeout option names, which glibc defines in a way Swift can't import ([`BSDSocketAPI.swift:123-135`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/BSDSocketAPI.swift#L123-L135)).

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

`setReceiveTimeout(_:)` takes a `Duration?` and converts it for each platform, including Windows. `nil` means no timeout, which C spells as zero.

### Peer credentials

grpc-swift-nio-transport reads the credentials of a Unix-domain peer with a different option and C struct on each platform: `LOCAL_PEEREPID` and `LOCAL_PEERCRED`'s `xucred` on Darwin, `SO_PEERCRED`'s `ucred` on Linux. It then checks for "no credentials", which each platform reports in its own way. The kernels differ in what they record, not just in spelling, so System's calls differ by platform too; even so, each of grpc's branches becomes one or two System calls with no C import. The full function, before and after, is in the Appendix (see **Example: grpc's peer credentials**).

## Proposed solution

We add a family of get and set calls for each option level: `socketOption`, `tcpOption`, `udpOption`, `ipOption` and `ipv6Option`, with their setters. Each family has a `Bool` form, an integer form generic over `BinaryInteger`, and bytes forms (`RawSpan` in, `OutputRawSpan` out, plus unsafe pointer overloads). The `Bool` and integer forms convert to the option's C width on each platform. A raw form takes any level and name, over bytes. Typed accessors cover the options whose C values are easy to get wrong: timeouts, linger, the pending error, peer credentials and multicast.

```swift
try socket.setTCPOption(.noDelay, to: true)
try socket.setReceiveTimeout(.seconds(5))
try socket.setLinger(.seconds(2))
```

## Detailed design

Every call throws `SocketError` and is `@_alwaysEmitIntoClient`. New API is `@available(System 199, *)` until a release is assigned, and entries that take spans or `Duration` add the standard library's availability for those types.

The calls are per level, not one overloaded name, because some option names exist at two levels: `.multicastLoop` is on both `IPOption` and `IPv6Option`. Options whose values are structs go through the typed accessors or the bytes forms. The multicast accessors take [SYS-0020](0020-socket-addresses-and-resolution.md)'s `SocketAddress.IPv4.Address`, `IPv6.Address` and `NetworkInterface`.

### Get and set per level

```swift
extension SocketDescriptor {
  // Level SOL_SOCKET

  /// Sets an integer-valued option to 0 or 1 at the option's C width.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setSocketOption(_ name: SocketOption, to value: Bool) throws(SocketError)

  /// Sets an integer-valued option at the option's C width.
  ///
  /// Traps if `name` is an option System knows isn't an integer, or if `value` doesn't fit the option.
  ///
  /// The corresponding C function is `setsockopt`.
  public func setSocketOption<T: BinaryInteger>(_ name: SocketOption, to value: T) throws(SocketError)

  /// Reads an integer-valued option; nonzero is `true`.
  ///
  /// The corresponding C function is `getsockopt`.
  public func socketOption(_ name: SocketOption, as: Bool.Type) throws(SocketError) -> Bool

  /// Reads an integer-valued option, decoding the length the system reports.
  ///
  /// Traps if the value doesn't fit `T`.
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

System keeps an internal table of each option's C type and width on each platform, and the `Bool` and integer forms convert to that width. Passing a number for an option the table knows isn't an integer traps, in all builds, and so does a value that doesn't fit the option. A name made with `init(rawValue:)` isn't in the table, so its value is sent as a C `int`. Getters decode the length the system reports. The bytes forms pass bytes unchanged, and the pointer overloads follow [SYS-0021](0021-socket-operations.md)'s unsafe buffer overloads.

The conversion matters because the platforms handle a wrong width differently. Linux, Darwin and FreeBSD accept an 8-byte value for an `int` option and read its first 4 bytes, which is the wrong value on a big-endian machine. OpenBSD rejects it at the `IPPROTO_IP` and `IPPROTO_IPV6` levels, and takes exactly 1 byte for multicast TTL and loop. Windows documents an error only for a length that's too small.

`LocalOption` has no per-level calls, because its options are get-only. Callers use the raw form, `peerCredentials()`, or Darwin's process ID calls.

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

The typed accessors are get and set pairs. They're methods, not properties, because a property can't have a throwing setter, and they have no `get` prefix, following released System. There are accessors only for options whose C values are easy to get wrong and that packages use. `keepAliveIdle` has none, because the integer forms already send seconds on every platform that has the option. `reuseAddress` has none either: it's a plain flag, set with the `Bool` form, and its doc comment in [SYS-0019](0019-socket-descriptor.md) notes that on Windows it lets another socket take over the port unless `exclusiveAddressUse` is set. Typed values for `TCP_INFO` and similar structs are a future direction.

```swift
extension SocketDescriptor {
  /// Returns the receive timeout, or `nil` for none.
  ///
  /// The corresponding C constant is `SO_RCVTIMEO`.
  public func receiveTimeout() throws(SocketError) -> Duration?

  /// Sets the receive timeout; `nil` means none.
  ///
  /// A zero or negative timeout is a precondition failure.
  ///
  /// The corresponding C constant is `SO_RCVTIMEO`.
  public func setReceiveTimeout(_ timeout: Duration?) throws(SocketError)

  /// Returns the send timeout, or `nil` for none.
  ///
  /// The corresponding C constant is `SO_SNDTIMEO`.
  public func sendTimeout() throws(SocketError) -> Duration?

  /// Sets the send timeout; `nil` means none.
  ///
  /// A zero or negative timeout is a precondition failure.
  ///
  /// The corresponding C constant is `SO_SNDTIMEO`.
  public func setSendTimeout(_ timeout: Duration?) throws(SocketError)

  /// Returns how long `close` lingers: `nil` if lingering is off, `.zero` for an abortive close.
  ///
  /// The corresponding C constant is `SO_LINGER` (Darwin: `SO_LINGER_SEC`).
  public func linger() throws(SocketError) -> Duration?

  /// Sets how long `close` lingers.
  ///
  /// `nil` turns lingering off. `.zero` makes `close` reset the connection and discard unsent data. Other values round
  /// up to whole seconds and clamp to the platform's maximum. A negative value is a precondition failure.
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
  /// Returns an address of the interface, or `0.0.0.0` if none is set. On Linux, after the interface is set by index,
  /// it returns `0.0.0.0`.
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
  /// Returns `nil` if none is set; the system then sends on the interface its routing table picks for the
  /// destination.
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
  /// Sets the time to live of outgoing IPv4 multicast.
  ///
  /// `ttl` must be in 0...255; other values trap.
  ///
  /// The corresponding C constant is `IP_MULTICAST_TTL`.
  public func setIPv4MulticastTimeToLive(_ ttl: Int) throws(SocketError)

  /// Returns the hop limit of outgoing IPv6 multicast.
  ///
  /// The corresponding C constant is `IPV6_MULTICAST_HOPS`.
  public func ipv6MulticastHops() throws(SocketError) -> Int
  /// Sets the hop limit of outgoing IPv6 multicast.
  ///
  /// `hops` must be in -1...255, where -1 asks for the default; other values trap.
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
  ///
  /// No Swift-named members: `l_linger` counts ticks on Darwin.
  public typealias Linger = linger
}
```

Timeouts are a `timeval` on Unix (through the `_NEW` option names on 32-bit Linux with a 64-bit `time_t`) and a `DWORD` of milliseconds on Windows. C's zero, meaning no timeout, is `nil` in both directions. Other values round up to the platform's unit and clamp to its maximum.

`linger` uses `SO_LINGER_SEC` on Darwin, because `SO_LINGER` counts ticks there. Values clamp to the platform's maximum, which is as low as about 327 seconds on Darwin. `close()`'s doc comment in SYS-0021 notes one Windows behavior: `close` on a non-blocking socket with a nonzero linger fails with `.wouldBlock` if it can't finish immediately, and the handle stays open ([SYS-0021](0021-socket-operations.md)). `CInterop.Linger` lets code that keeps the C struct in its own API, such as swift-nio's public `NIOLinger`, drop its C import.

`pendingError()` is a method because reading `SO_ERROR` clears it. A pending error of 0 is `nil`.

IPv4 joins take either an interface index or an interface address, as .NET's `MulticastOption` does, and System uses whichever C form each platform accepts. The IPv4 interface getter returns an address, so it isn't available on Windows, which reports an index. Linux reports the address it was given, so after the index setter it returns 0.0.0.0.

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

## Windows

Winsock's socket options follow the BSD ones closely, and this proposal gives Windows the same API as Unix, except where noted below. The differences that matter to code using it:

- Timeouts are `DWORD` milliseconds; System converts. After a send or receive times out, the connection is in an indeterminate state and should be closed.
- `IP_MULTICAST_LOOP` takes effect on the receiving socket, not the sending one.
- `linger` has `u_short` fields, so at most 65535 seconds.
- `pendingError()` returns a `Win32.SocketError`.
- `ipv4MulticastInterface()` isn't available, because Windows reports the interface as an index.
- `SO_REUSEADDR` lets a second socket bind a port already in use unless the holder set `SO_EXCLUSIVEADDRUSE` (a takeover risk). `SO_REUSEPORT` doesn't exist.
- No peer credentials. Windows' `AF_UNIX` can report the peer's process ID (`SIO_AF_UNIX_GETPEERPID`), a future direction.

## Source compatibility

This proposal is additive and source-compatible with existing code. It adds no new top-level names.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code; all API is `@_alwaysEmitIntoClient`.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility.

`peerCredentials()` and its members differ by platform and don't exist on Windows (see **Example: grpc's peer credentials** in the Appendix), and option names follow [SYS-0019](0019-socket-descriptor.md)'s per-platform availability (see **Platform availability** in the Appendix), so cross-platform code guards those uses with `#if`.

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

### Generic and bytes-only forms

We considered a generic form over any `T`, including an `@unsafe` generic get and set. A wrong `T` builds an invalid value or sends padding bytes. Next to an `Int` overload, a `CInt` or `UInt8` argument would pick the generic form and send its own width, so a `UInt8` would send one byte to an `int` option.

We also considered offering only the bytes forms. Every flag and count would then need encoding by hand at each platform's width, which is the mistake swift-nio makes on glibc Linux (see **Option widths** under Motivation). Passing integers at Swift's width instead has the same problem: an 8-byte value is wrong on big-endian Linux and rejected at OpenBSD's IP levels.

### Trapping on misuse

Passing a number for an option that isn't an integer, or a value too large for the option, traps. We considered throwing instead, but both are programming errors, as they are in `CInt(x)`, and `SocketError` carries only what the system reports. A check only in debug builds would let release builds send an `int` where the kernel expects a struct; Windows accepts an integer timeout, so such code would work there and fail elsewhere.

The integer forms' other corner cases:

| Case | Example | What System does | Alternative, and why not |
|---|---|---|---|
| A width other than `int` on one platform | OpenBSD `IP_MULTICAST_TTL`/`IP_MULTICAST_LOOP` take exactly 1 byte | the table sends 1 byte there | always `int`: OpenBSD rejects it with `EINVAL` |
| A 1-byte value elsewhere | FreeBSD `IP_TOS` as a send control message | not an option name here; [SYS-0022](0022-socket-messages.md)'s typed append picks the width | none needed in this proposal |
| Unknown name | `IPOption(rawValue: 99)` | sent as C `int`; get decodes the reported length | trap, or require bytes: `int` is the common case |
| Known non-integer option given a number | `setSocketOption(.linger, to: 1)` | traps in all builds | debug-only check: see above |
| Value too large for the option | `UInt64.max` to an `int` option; 300 to OpenBSD's TTL | traps | throw: an error the system never reported; truncate: a value the caller didn't pass |
| Value too large for `T` | `socketOption(.receiveBufferSize, as: UInt8.self)` | traps | clamp or truncate: a value the kernel didn't report |
| A count read as `Bool` | `socketOption(.receiveBufferSize, as: Bool.self)` | nonzero is `true`, as in C | trap for counts: the table would have to classify flags and counts everywhere |
| Linux doubles `SO_RCVBUF`/`SO_SNDBUF` | set 4096, get 8192 | passed through | halve on get: the kernel also clamps, so halving doesn't recover the value |

### One call for all levels

A single overloaded call for every level can't work, because some names exist at two levels (`.multicastLoop`). The `local` level gets no per-level calls, because its options are get-only structs.

### Typed accessors

The accessors are methods because a property can't have a throwing setter, and `pendingError` in particular reads and clears `SO_ERROR`. They have no `get` prefix (`getReceiveTimeout()`), because released System has none.

We considered timeouts as a non-optional `Duration` with zero meaning "never", as in C. `nil` says it directly.

For linger, we considered throwing on a value too large, as rustix does; clamping matches the timeouts. Truncating to whole seconds would turn 0.5 seconds into an abortive close, so values round up. Go's `SetLinger(sec int)` uses a negative value for the system default and 0 for an abortive close; `Duration?` keeps the units in the type and says "off" with `nil`.

`reuseAddress` could have a typed accessor, but its value is a plain flag and the risk is in what it means on Windows, so its doc comment carries it. A typed `keepAliveIdle` accessor isn't needed now, because the integer forms already send seconds on every platform that has the option; one can be added later.

### Multicast

We considered leaving multicast to a later proposal. swift-nio joins groups, and the IPv4 join differs across platforms, so it's here.

IPv4 joins take an index or an address. Joining by index only would change what swift-nio's joins do, since they go by address, and `ip_mreq` by address is the one form every platform accepts. Joining by address only, as Rust's standard library does, can't name one interface when several share an address, and IPv6 needs an index anyway. No single C mechanism works everywhere: Darwin reads `ip_mreqn` with `IP_ADD_MEMBERSHIP` as `ip_mreq` and drops the index, OpenBSD has no `MCAST_JOIN_GROUP`, and Microsoft's `GROUP_REQ` page lists no supported client version.

For the interface parameter, a default of `NetworkInterface(rawValue: 0)` would put a magic value at every call site, and a static `NetworkInterface.unspecified` would give 0 a meaning that contradicts [SYS-0020](0020-socket-addresses-and-resolution.md)'s "none".

`setIPv6MulticastInterface(_:)` could take an optional, with `nil` restoring the routing table's choice, but Darwin rejects index 0 for `IPV6_MULTICAST_IF`. The parameter can become optional later without breaking callers. An IPv4 interface getter that returns an index can't work on Linux, whose `IP_MULTICAST_IF` reports only the address it was given.

We considered `multicastTimeToLive()` and `multicastHops()` without a family prefix. System uses `ipv4MulticastTimeToLive()` and `ipv6MulticastHops()`, matching the loop and interface accessors.

### Ownership

Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy) is a separate effort covering all of System's descriptor types; this proposal follows `FileDescriptor`'s copyable model.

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

With this proposal, given the channel's socket as a `SocketDescriptor` (NIO hands it out on the event loop through `withUnsafeTransportIfAvailable`):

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

The platform branches stay, because the platforms differ, but each is one or two System calls with no C import, and the struct decoding (`xucred`'s version and group count, the C field names) is System's. The checks that remain are grpc's own choices about what counts as "no credentials". Behavior is unchanged on Darwin and Linux, and Linux keeps pid 0.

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
