# Socket Messages for Swift System

* Proposal: [SYS-0022](0022-socket-messages.md)
* Author: [Michael Ilseman](https://github.com/milseman)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: TBD

> TODO (header): co-authors, if any.

#### Revision history

* **v1** Initial version

## Introduction

This proposal is the fourth in the sockets series. It adds `sendmsg` and `recvmsg`, as `sendMessage` and `receiveMessage`; vectored I/O; ancillary data, as an owning buffer and an unsafe view; descriptor passing; batch send and receive where the OS has them; and typed control messages for packet info, ECN, TOS and traffic class, timestamps and UDP segmentation offload. On Windows, `sendMessage` and `receiveMessage` work on datagram and raw sockets, and there's no descriptor passing or batch call.

## Motivation

Adopters need `sendmsg`/`recvmsg` and control messages for packet info, ECN, UDP segmentation offload and descriptor passing, and each one reimplements the `CMSG_*` arithmetic, the message types and widths that differ per platform, and Windows' `WSARecvMsg`/`WSASendMsg`.

### Reading control messages

swift-nio parses received control messages by level and type, picks the received TOS message type per platform, and builds addresses from `in_pktinfo`/`in6_pktinfo` by hand.

[swift-nio's `ControlMessageParser`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/ControlMessage.swift#L199-L295):

```swift
/// Extract information from a collection of control messages.
struct ControlMessageParser {
    var ecnValue: NIOExplicitCongestionNotificationState = .transportNotCapable  // Default
    var packetInfo: NIOPacketInfo? = nil
    var segmentSize: Int? = nil

    init(parsing controlMessagesReceived: UnsafeControlMessageCollection) {
        for controlMessage in controlMessagesReceived {
            self.receiveMessage(controlMessage)
        }
    }

    #if canImport(Darwin)
    private static let ipv4TosType = IP_RECVTOS
    #else
    private static let ipv4TosType = IP_TOS  // Linux
    #endif

    static func _readCInt(data: UnsafeRawBufferPointer) -> CInt {
        assert(data.count == MemoryLayout<CInt>.size)
        precondition(data.count >= MemoryLayout<CInt>.size)
        var readValue = CInt(0)
        withUnsafeMutableBytes(of: &readValue) { valuePtr in
            valuePtr.copyMemory(from: data)
        }
        return readValue
    }

    private mutating func receiveMessage(_ controlMessage: UnsafeControlMessage) {
        if controlMessage.level == _IPPROTO_IP {
            self.receiveIPv4Message(controlMessage)
        } else if controlMessage.level == _IPPROTO_IPV6 {
            self.receiveIPv6Message(controlMessage)
        } else if controlMessage.level == Posix.SOL_UDP {
            self.receiveUDPMessage(controlMessage)
        }
    }

    private mutating func receiveIPv4Message(_ controlMessage: UnsafeControlMessage) {
        if controlMessage.type == ControlMessageParser.ipv4TosType {
            if let data = controlMessage.data {
                assert(data.count == 1)
                precondition(data.count >= 1)
                let readValue = CInt(data[0])
                self.ecnValue = .init(receivedValue: readValue)
            }
        } else if controlMessage.type == Posix.IP_PKTINFO {
            #if !os(OpenBSD)
            if let data = controlMessage.data {
                let info = data.load(as: in_pktinfo.self)
                var addr = sockaddr_in()
                addr.sin_family = sa_family_t(NIOBSDSocket.AddressFamily.inet.rawValue)
                addr.sin_port = in_port_t(0)
                addr.sin_addr = info.ipi_addr
                self.packetInfo = NIOPacketInfo(
                    destinationAddress: SocketAddress(addr, host: ""),
                    interfaceIndex: Int(info.ipi_ifindex)
                )
            }
            #endif
        }
    }

    private mutating func receiveIPv6Message(_ controlMessage: UnsafeControlMessage) {
        if controlMessage.type == IPV6_TCLASS {
            if let data = controlMessage.data {
                let readValue = ControlMessageParser._readCInt(data: data)
                self.ecnValue = .init(receivedValue: readValue)
            }
        } else if controlMessage.type == Posix.IPV6_PKTINFO {
            if let data = controlMessage.data {
                let info = data.load(as: in6_pktinfo.self)
                var addr = sockaddr_in6()
                addr.sin6_family = sa_family_t(NIOBSDSocket.AddressFamily.inet6.rawValue)
                addr.sin6_port = in_port_t(0)
                addr.sin6_flowinfo = 0
                addr.sin6_addr = info.ipi6_addr
                addr.sin6_scope_id = 0
                self.packetInfo = NIOPacketInfo(
                    destinationAddress: SocketAddress(addr, host: ""),
                    interfaceIndex: Int(info.ipi6_ifindex)
                )
            }
        }
    }

    private mutating func receiveUDPMessage(_ controlMessage: UnsafeControlMessage) {
        #if os(Linux)
        if controlMessage.type == .init(NIOBSDSocket.Option.udp_gro.rawValue) {
            if let data = controlMessage.data {
                let readValue = ControlMessageParser._readCInt(data: data)
                self.segmentSize = Int(readValue)
            }
        }
        #endif
    }
}
```

With this proposal:

```swift
/// Extract information from a collection of control messages.
struct ControlMessageParser {
    var ecnValue: NIOExplicitCongestionNotificationState = .transportNotCapable  // Default
    var packetInfo: NIOPacketInfo? = nil
    var segmentSize: Int? = nil

    init(parsing received: SocketDescriptor.UnsafeAncillaryMessages) {
        for message in received {
            if let ecn = message.explicitCongestionNotification {
                self.ecnValue = .init(ecn)
            } else if let info = message.ipv6PacketInfo {
                let address = SystemPackage.SocketAddress.IPv6(address: info.address, port: 0)
                self.packetInfo = NIOPacketInfo(
                    destinationAddress: SocketAddress(address.rawValue, host: ""),
                    interfaceIndex: Int(info.interfaceIndex.rawValue)
                )
            } else if let size = message.udpReceivedSegmentSize {
                self.segmentSize = size
            }
        }
        if let info = received.ipv4PacketInfo {
            let address = SystemPackage.SocketAddress.IPv4(address: info.destination, port: 0)
            self.packetInfo = NIOPacketInfo(
                destinationAddress: SocketAddress(address.rawValue, host: ""),
                interfaceIndex: Int(info.interfaceIndex.rawValue)
            )
        }
    }
}

extension NIOExplicitCongestionNotificationState {
    init(_ ecn: SocketDescriptor.ExplicitCongestionNotification) {
        switch ecn {
        case .capable1: self = .transportCapableFlag1
        case .capable0: self = .transportCapableFlag0
        case .congestionExperienced: self = .congestionExperienced
        default: self = .transportNotCapable
        }
    }
}
```

With this proposal, the typed decoders do the per-platform work. `explicitCongestionNotification` reads the TOS byte, the traffic class or Windows' ECN message, whichever the platform delivers. `ipv4PacketInfo` on the collection also combines the destination-address and interface messages that FreeBSD and OpenBSD deliver instead of `in_pktinfo`. The receive side's use of the `IPTOS_ECN_*` constants, `_readCInt` and the `#if os(Linux)` for UDP GRO go away; `udpReceivedSegmentSize` is `nil` where the platform has no such message. NIO's own `SocketAddress` shadows System's inside NIO, hence the module name. NIO keeps its own `recvmsg` and `recvmmsg` headers, so where it builds `UnsafeControlMessageCollection(messageHeader:)` today it builds `SocketDescriptor.UnsafeAncillaryMessages` over the same header.

### More candidates

> TODO (prose): pick from these if a section needs another example.
> - swift-nio sends the TOS byte as a 4-byte `int` ([`ControlMessage.swift:394-400`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/ControlMessage.swift#L394-L400)); FreeBSD accepts only one byte there, and `appendTypeOfService(_:)` picks the width per platform.
> - swift-nio wraps the `CMSG_*` macros in C on every platform, because Swift doesn't import function-like macros: [`CNIODarwin.h:57-62`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIODarwin/include/CNIODarwin.h#L57-L62), [`CNIOLinux.h:124-129`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIOLinux/include/CNIOLinux.h#L124-L129), [`CNIOOpenBSD.h:74-79`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIOOpenBSD/include/CNIOOpenBSD.h#L74-L79), [`CNIOWindows.h:100-107`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIOWindows/include/CNIOWindows.h#L100-L107).
> - swift-nio declares its own `mmsghdr`, `sendmmsg`/`recvmmsg` ([`CNIOLinux.h:81-99`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIOLinux/include/CNIOLinux.h#L81-L99), [`106-107`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIOLinux/include/CNIOLinux.h#L106-L107)) and `in6_pktinfo` ([`:101-104`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIOLinux/include/CNIOLinux.h#L101-L104)), because glibc hides them behind `__USE_GNU`.
> - swift-nio compiles its Darwin shim in RFC 3542 mode (the `__APPLE_USE_RFC_3542` define in [`Package.swift:186`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Package.swift#L186)) to get Darwin's IPv6 packet-info values ([`shim.c:91-92`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/CNIODarwin/shim.c#L91-L92)).
> - On Windows, swift-nio looks up `WSARecvMsg` and `WSASendMsg` through `WSAIoctl` on every call, with a TODO to cache them ([`BSDSocketAPIWindows.swift:168-173`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BSDSocketAPIWindows.swift#L168-L173), [`310-337`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BSDSocketAPIWindows.swift#L310-L337), [`367-398`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BSDSocketAPIWindows.swift#L367-L398)); System keeps the per-call `WSARecvMsg` lookup (see **Looking up `WSARecvMsg`**) and calls the exported `WSASendMsg` directly.
> - Descriptor passing (`SCM_RIGHTS`): privilege separation (a privileged process opens a file and passes it to a worker) and zero-downtime restarts (passing listening sockets to a new process).
> - The descriptor-leak story: on Darwin, a plain `recv` on a Unix-domain socket whose peer sent descriptors installs and leaks them; `receiveMessage` with a reserved ancillary buffer is the fix.

## Proposed solution

We add `sendMessage` and `receiveMessage`, which return a `ReceivedMessage`, and vectored `send(buffers:)` and `receive(intoBuffers:)`. Control messages are identified by `AncillaryMessageType`, and held in an `AncillaryMessageBuffer` (owning, copy-on-write) or read through `UnsafeAncillaryMessages`, a view over memory the caller owns. Typed decoders and appends cover the common control messages. `sendMessages` and `receiveMessages` send and receive batches on Linux, Android, FreeBSD and OpenBSD. `CInterop` aliases and Swift-named members cover the C message headers.

## Detailed design

See the **Appendix** for a table of Swift API to C mappings.

All API is `@_alwaysEmitIntoClient`, except the `description` properties, which follow [SYS-0019](0019-socket-descriptor.md)'s. Every operation throws `SocketError`. Entries with unsafe types in their signatures are marked `@unsafe`, following SE-0458. New API is `@available(System 199, *)` until a release is assigned, and entries that take spans add the standard library's span availability in package builds.

On Unix, every send in this proposal (`sendMessage`, the vectored `send` and `sendMessages`) passes `MSG_NOSIGNAL` along with the caller's flags, as [SYS-0021](0021-socket-operations.md)'s `send` does, so a broken connection throws `.brokenPipe` instead of raising `SIGPIPE`. This is an open question in SYS-0021; feedback is welcome there.

### Message operations

```swift
extension SocketDescriptor {
  /// Sends bytes with ancillary data.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a broken connection throws
  /// `Errno.brokenPipe` instead of raising `SIGPIPE`.
  ///
  /// The corresponding C function is `sendmsg`.
  public func sendMessage(
    _ bytes: RawSpan,
    ancillary: AncillaryMessageBuffer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Sends bytes with ancillary data to an address.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a broken connection throws
  /// `Errno.brokenPipe` instead of raising `SIGPIPE`.
  ///
  /// The corresponding C function is `sendmsg`.
  public func sendMessage(
    _ bytes: RawSpan,
    to address: SocketAddress,
    ancillary: AncillaryMessageBuffer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives a message, reporting its flags.
  ///
  /// Zero free capacity is allowed, unlike `receive(into:)`.
  ///
  /// The corresponding C function is `recvmsg`.
  public func receiveMessage(
    into buffer: inout OutputRawSpan,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> ReceivedMessage

  /// Receives a message and its sender's address.
  ///
  /// The corresponding C function is `recvmsg`.
  public func receiveMessage(
    into buffer: inout OutputRawSpan,
    sender: inout SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> ReceivedMessage

  /// Receives a message and its ancillary data, replacing the buffer's contents.
  ///
  /// Reserve capacity first; a buffer with zero capacity passes no control buffer.
  ///
  /// The corresponding C function is `recvmsg`.
  public func receiveMessage(
    into buffer: inout OutputRawSpan,
    ancillary: inout AncillaryMessageBuffer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> ReceivedMessage

  /// Receives a message, its sender's address and its ancillary data.
  ///
  /// The corresponding C function is `recvmsg`.
  public func receiveMessage(
    into buffer: inout OutputRawSpan,
    sender: inout SocketAddress,
    ancillary: inout AncillaryMessageBuffer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> ReceivedMessage
}

extension SocketDescriptor {
  /// The result of a message receive.
  @frozen
  public struct ReceivedMessage: Sendable, Hashable {
    /// The byte count `recvmsg` returned; with Linux `MSG_TRUNC` as an input
    /// flag, the datagram's full length.
    public var byteCount: Int

    /// The flags the kernel set on return (`msg_flags`).
    public var flags: MessageFlags

    /// The control data length on return (`msg_controllen`).
    public var ancillaryByteCount: Int

    public init(byteCount: Int, flags: MessageFlags, ancillaryByteCount: Int)
  }
}
```

Unsafe forms:

```swift
extension SocketDescriptor {
  /// Sends from several buffers, with an optional address and raw control bytes.
  ///
  /// Passing more than `maximumBufferCount` (1024) buffers throws `.messageTooLong`.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a broken connection throws
  /// `Errno.brokenPipe` instead of raising `SIGPIPE`.
  ///
  /// The corresponding C function is `sendmsg`.
  @unsafe
  public func sendMessage(
    buffers: UnsafeBufferPointer<UnsafeRawBufferPointer>,
    to address: UnsafePointer<CInterop.SockAddr>?,
    addressLength: CInterop.SocketLength,
    ancillary: UnsafeRawBufferPointer?,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives into several buffers, with an optional sender and raw control bytes.
  ///
  /// `ancillary` must be aligned for `CInterop.CMsgHdr`; `senderLength` is
  /// the capacity in and the address length out.
  ///
  /// The corresponding C function is `recvmsg`.
  @unsafe
  public func receiveMessage(
    intoBuffers buffers: UnsafeBufferPointer<UnsafeMutableRawBufferPointer>,
    sender: UnsafeMutablePointer<CInterop.SockAddr>?,
    senderLength: inout CInterop.SocketLength,
    ancillary: UnsafeMutableRawBufferPointer?,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> ReceivedMessage

  /// Sends using a caller-built message header, unchanged.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a broken connection throws
  /// `Errno.brokenPipe` instead of raising `SIGPIPE`.
  ///
  /// The corresponding C function is `sendmsg`.
  @unsafe
  public func sendMessage(
    _ header: UnsafePointer<CInterop.MsgHdr>,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives using a caller-built message header, unchanged.
  ///
  /// The corresponding C function is `recvmsg`.
  @unsafe
  public func receiveMessage(
    _ header: UnsafeMutablePointer<CInterop.MsgHdr>,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int
}
```

`receiveMessage` replaces the ancillary buffer's contents, and the buffer's `byteCount` becomes the control length the kernel returned. The span advances by the byte count, up to its free capacity. An empty control buffer is passed as no control buffer, and an empty buffer list as one zero-length buffer. For a control-only receive that works everywhere, leave at least one byte of free capacity.

```swift
extension SocketDescriptor {
  /// The most buffers one vectored call accepts: `IOV_MAX` (1024) on every
  /// Unix platform, and System's own limit (1024) on Windows. Passing more throws
  /// `.messageTooLong`.
  public static var maximumBufferCount: Int { get }
}
```

### Vectored send and receive

```swift
extension SocketDescriptor {
  /// Sends from several buffers.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a broken connection throws
  /// `Errno.brokenPipe` instead of raising `SIGPIPE`.
  ///
  /// The corresponding C function is `sendmsg` (Windows: `WSASend`).
  @unsafe
  public func send(
    buffers: UnsafeBufferPointer<UnsafeRawBufferPointer>,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Sends from several buffers to an address.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a broken connection throws
  /// `Errno.brokenPipe` instead of raising `SIGPIPE`.
  ///
  /// The corresponding C function is `sendmsg` (Windows: `WSASendTo`).
  @unsafe
  public func send(
    buffers: UnsafeBufferPointer<UnsafeRawBufferPointer>,
    to address: SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives into several buffers.
  ///
  /// The corresponding C function is `recvmsg` (Windows: `WSARecv`).
  @unsafe
  public func receive(
    intoBuffers buffers: UnsafeBufferPointer<UnsafeMutableRawBufferPointer>,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives into several buffers and reports the sender's address.
  ///
  /// The corresponding C function is `recvmsg` (Windows: `WSARecvFrom`).
  @unsafe
  public func receive(
    intoBuffers buffers: UnsafeBufferPointer<UnsafeMutableRawBufferPointer>,
    sender: inout SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int
}
```

There's no safe span form, because `RawSpan` is non-escapable and can't be an array element. `writev` and `readv` take no flags and no address, so these use `sendmsg` and `recvmsg`. On Windows, this group works on any socket type, stream included. The pointer-address forms are the unsafe `sendMessage`/`receiveMessage` with `ancillary: nil`.

### `AncillaryMessageType`

```swift
extension SocketDescriptor {
  /// The type of an ancillary message: a protocol level and a type number
  /// within that level.
  @frozen
  public struct AncillaryMessageType: Hashable, Sendable, Codable, CustomStringConvertible {
    /// The protocol level (`cmsg_level`).
    public let level: OptionLevel

    /// The type number within the level (`cmsg_type`).
    public let rawValue: CInt

    public init(level: OptionLevel, rawValue: CInt)

    #if !os(Windows)
    /// Passed file descriptors.
    ///
    /// The corresponding C constant is `SCM_RIGHTS`.
    public static var rights: AncillaryMessageType { get }

    /// A receive timestamp, as a `timeval`.
    ///
    /// The corresponding C constant is `SCM_TIMESTAMP`.
    public static var timestamp: AncillaryMessageType { get }
    #endif

    #if os(Linux) || os(Android)
    /// A receive timestamp, as a `timespec`.
    ///
    /// The corresponding C constant is `SCM_TIMESTAMPNS`.
    public static var timestampNanoseconds: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(Windows)
    /// IPv4 packet information (`in_pktinfo`).
    ///
    /// The corresponding C constant is `IP_RECVPKTINFO` on Darwin, or
    /// `IP_PKTINFO` on Linux, Android and Windows.
    public static var ipv4PacketInfo: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(FreeBSD)
    /// The IPv4 type-of-service byte to send.
    ///
    /// The corresponding C constant is `IP_TOS`.
    public static var ipv4TypeOfService: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(FreeBSD) || os(Windows)
    /// The received IPv4 type-of-service byte.
    ///
    /// The corresponding C constant is `IP_RECVTOS` on Darwin and FreeBSD,
    /// or `IP_TOS` on Linux, Android and Windows.
    public static var ipv4ReceivedTypeOfService: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD) || os(OpenBSD)
    /// The received IPv4 destination address (`in_addr`).
    ///
    /// The corresponding C constant is `IP_RECVDSTADDR`.
    public static var ipv4ReceivedDestinationAddress: AncillaryMessageType { get }

    /// The interface an IPv4 packet arrived on (`sockaddr_dl`).
    ///
    /// The corresponding C constant is `IP_RECVIF`.
    public static var ipv4ReceivedInterface: AncillaryMessageType { get }
    #endif

    #if os(FreeBSD) || os(OpenBSD)
    /// The IPv4 source address to send from (`in_addr`).
    ///
    /// The corresponding C constant is `IP_SENDSRCADDR`.
    public static var ipv4SourceAddress: AncillaryMessageType { get }
    #endif

    #if os(Windows)
    /// The received IPv4 ECN codepoint.
    ///
    /// The corresponding C constant is `IP_ECN`.
    public static var ipv4ExplicitCongestionNotification: AncillaryMessageType { get }

    /// The received IPv6 ECN codepoint.
    ///
    /// The corresponding C constant is `IPV6_ECN`.
    public static var ipv6ExplicitCongestionNotification: AncillaryMessageType { get }
    #endif

    /// IPv6 packet information (`in6_pktinfo`).
    ///
    /// The corresponding C constant is `IPV6_PKTINFO`.
    public static var ipv6PacketInfo: AncillaryMessageType { get }

    /// The IPv6 traffic class.
    ///
    /// The corresponding C constant is `IPV6_TCLASS`.
    public static var ipv6TrafficClass: AncillaryMessageType { get }

    #if os(Linux) || os(Android)
    /// The UDP segment size to send with segmentation offload.
    ///
    /// The corresponding C constant is `UDP_SEGMENT`.
    public static var udpSegmentSize: AncillaryMessageType { get }
    #endif

    #if os(Linux) || os(Android) || os(Windows)
    /// The segment size of a coalesced UDP receive.
    ///
    /// The corresponding C constant is `UDP_GRO`, or `UDP_COALESCED_INFO`
    /// on Windows.
    public static var udpReceivedSegmentSize: AncillaryMessageType { get }
    #endif
  }
}
```

A message type is a (level, type) pair rather than one `CInt`, because type numbers collide across levels: on Linux, `SCM_RIGHTS` and `IP_TOS` are both 1. One member can map to a different C constant on each platform. Where the C library doesn't export a value, System supplies it.

### `AncillaryMessageBuffer`

```swift
extension SocketDescriptor {
  /// An owning, copy-on-write buffer of ancillary messages, sent or received
  /// with `sendMessage` and `receiveMessage`.
  public struct AncillaryMessageBuffer: Sendable, Equatable, Collection {
    /// Creates an empty buffer.
    public init()

    /// Creates an empty buffer with at least the given capacity in bytes.
    public init(minimumCapacity: Int)

    /// The capacity in bytes.
    public var capacity: Int { get }

    /// The encoded byte count (what `msg_controllen` will be).
    public var byteCount: Int { get }

    /// Reserves at least the given capacity in bytes.
    public mutating func reserveCapacity(_ minimumCapacity: Int)

    /// Removes all messages.
    public mutating func removeAll(keepingCapacity: Bool = false)

    /// The bytes one message with a payload of `count` bytes occupies,
    /// including padding.
    ///
    /// The corresponding C macro is `CMSG_SPACE`.
    public static func space(forPayloadByteCount count: Int) -> Int

    /// The header-plus-payload length of one message, without trailing padding.
    ///
    /// The corresponding C macro is `CMSG_LEN`.
    public static func length(forPayloadByteCount count: Int) -> Int

    /// Appends a message with the given payload.
    public mutating func appendMessage(_ type: AncillaryMessageType, bytes: RawSpan)

    /// Appends a message, initializing up to `capacity` payload bytes with a closure.
    ///
    /// `cmsg_len` covers what `body` initialized; padding is zeroed.
    public mutating func appendMessage<E: Error>(
      _ type: AncillaryMessageType,
      capacity: Int,
      initializingWith body: (inout OutputRawSpan) throws(E) -> Void
    ) throws(E)

    /// Appends a message whose payload is the bytes of `value`, padding included.
    @unsafe
    public mutating func appendMessage<T: BitwiseCopyable>(
      _ type: AncillaryMessageType,
      value: T
    )

    /// The encoded bytes.
    public var bytes: RawSpan { get }

    /// Calls `body` with the encoded bytes.
    @safe
    public func withUnsafeBytes<R, E: Error>(
      _ body: (UnsafeRawBufferPointer) throws(E) -> R
    ) throws(E) -> R

    /// Replaces the contents: `body` gets the whole aligned capacity and sets
    /// the byte count it filled.
    @unsafe
    public mutating func withUnsafeUninitializedCapacity<R, E: Error>(
      _ body: (UnsafeMutableRawBufferPointer, inout Int) throws(E) -> R
    ) throws(E) -> R

    /// A position in the buffer.
    public struct Index: Comparable, Hashable { }

    public var startIndex: Index { get }
    public var endIndex: Index { get }
    public func index(after i: Index) -> Index
    public subscript(position: Index) -> Message { get }

    /// One message in the buffer.
    public struct Message {
      /// The message's level and type.
      public var type: AncillaryMessageType { get }

      /// The payload, clamped to the bytes present.
      public var bytes: RawSpan { get }

      /// Whether `cmsg_len` claimed more bytes than the buffer holds; set only
      /// on Darwin and OpenBSD. Test `.controlTruncated` for truncation on
      /// every platform.
      public var isTruncated: Bool { get }

      /// Calls `body` with the payload.
      @safe
      public func withUnsafeBytes<R, E: Error>(
        _ body: (UnsafeRawBufferPointer) throws(E) -> R
      ) throws(E) -> R

      /// Loads the payload as `T`, or `nil` unless the payload is exactly
      /// `MemoryLayout<T>.size` bytes. The load is unaligned.
      @unsafe
      public func unsafeValue<T: BitwiseCopyable>(as: T.Type) -> T?
    }
  }
}
```

The buffer's storage is aligned for `cmsghdr`. Each receive fills fresh storage, so copies of a buffer are unaffected, and `byteCount` never exceeds the capacity (it's 0 after an error). `==` compares `byteCount`, the bytes in `0..<byteCount` and whether the buffer was filled by a peek, not capacity. `isTruncated` is set only where the kernel keeps the full `cmsg_len` on a partial copy (Darwin and OpenBSD); Linux shortens `cmsg_len` and FreeBSD copies only whole messages, so the portable test is `.controlTruncated` on the `ReceivedMessage`.

### `UnsafeAncillaryMessages`

```swift
extension SocketDescriptor {
  /// A non-owning view of ancillary messages in memory the caller owns,
  /// such as a header-level receive, a batch receive or an `IORing` completion.
  @unsafe
  public struct UnsafeAncillaryMessages: Collection {
    /// Views a control buffer and its filled length.
    public init(_ bytes: UnsafeRawBufferPointer)

    /// Views a message header's control buffer.
    public init(_ header: UnsafePointer<CInterop.MsgHdr>)

    /// A position in the view.
    public struct Index: Comparable, Hashable { }

    public var startIndex: Index { get }
    public var endIndex: Index { get }
    public func index(after i: Index) -> Index
    public subscript(position: Index) -> Message { get }

    /// One message in the view.
    @unsafe
    public struct Message {
      /// The message's level and type.
      public var type: AncillaryMessageType { get }

      /// The payload, clamped to the bytes present.
      public var bytes: UnsafeRawBufferPointer { get }

      /// Whether `cmsg_len` claimed more bytes than the view holds; set only
      /// on Darwin and OpenBSD.
      public var isTruncated: Bool { get }

      /// Loads the payload as `T`, or `nil` unless the sizes match exactly.
      @unsafe
      public func unsafeValue<T: BitwiseCopyable>(as: T.Type) -> T?
    }
  }

  /// A non-owning writer of ancillary messages into memory the caller owns,
  /// the encoding counterpart of `UnsafeAncillaryMessages`.
  @unsafe
  public struct UnsafeMutableAncillaryMessages {
    /// Writes into `bytes`, which must be aligned for `cmsghdr`.
    public init(_ bytes: UnsafeMutableRawBufferPointer)

    /// The bytes encoded so far (what `msg_controllen` will be).
    public var byteCount: Int { get }

    /// The encoded prefix, for a message header's control buffer.
    public var encodedBytes: UnsafeMutableRawBufferPointer { get }

    /// Appends a message with the given payload; it must fit.
    public mutating func appendMessage(_ type: AncillaryMessageType, bytes: RawSpan)
  }
}
```

Both collections iterate the same way. System does the `CMSG_*` arithmetic itself and loads every header field unaligned. Iteration stops when fewer than a header's bytes remain, or when a message's length is smaller than a header; otherwise it yields the message, even a truncated one, so the descriptors in it stay reachable.

The view has no descriptor decoder: it can't know whether `.peek` was passed, and closing the numbers a Darwin or FreeBSD peek delivers would close unrelated descriptors. The writer serves pooled memory, such as swift-nio's `sendmmsg` slab of up to 1024 slots, where one owning buffer per message doesn't fit; a message that doesn't fit is a precondition failure.

### Typed control messages

```swift
// Descriptor passing
#if !os(Windows)
extension SocketDescriptor.AncillaryMessageBuffer {
  /// Appends one rights message carrying `descriptors`.
  ///
  /// The corresponding C constant is `SCM_RIGHTS`.
  public mutating func append(descriptors: some Collection<FileDescriptor>)

  /// The capacity to reserve before receiving up to `n` descriptors.
  public static func space(forDescriptorCount n: Int) -> Int

  /// Closes every descriptor in every rights message, truncated ones included,
  /// then removes those messages. Returns the count closed.
  @discardableResult
  public mutating func closeReceivedDescriptors() -> Int
}

extension SocketDescriptor.AncillaryMessageBuffer.Message {
  /// The passed descriptors, including a truncated message's complete entries;
  /// `nil` after a peek on Darwin or FreeBSD. Only on the owning buffer.
  public var descriptors: [FileDescriptor]? { get }
}
#endif

extension SocketDescriptor {
  /// IPv4 packet information.
  public struct IPv4PacketInfo: Hashable, Sendable {
    /// The packet's destination address (`ipi_addr`).
    public var destination: SocketAddress.IPv4.Address

    /// The local address (`ipi_spec_dst`); `nil` on Windows.
    public var localAddress: SocketAddress.IPv4.Address?

    /// The interface (`ipi_ifindex`).
    public var interfaceIndex: NetworkInterface

    public init(destination: SocketAddress.IPv4.Address,
                localAddress: SocketAddress.IPv4.Address? = nil,
                interfaceIndex: NetworkInterface)
  }

  /// IPv6 packet information (`in6_pktinfo`).
  public struct IPv6PacketInfo: Hashable, Sendable {
    /// The destination when received, the source when sent (`ipi6_addr`).
    public var address: SocketAddress.IPv6.Address

    /// The interface (`ipi6_ifindex`).
    public var interfaceIndex: NetworkInterface

    public init(address: SocketAddress.IPv6.Address, interfaceIndex: NetworkInterface)
  }

  /// An Explicit Congestion Notification codepoint: the low 2 bits of the
  /// TOS byte or traffic class.
  @frozen
  public struct ExplicitCongestionNotification: RawRepresentable, Sendable, Hashable, Codable, CustomStringConvertible {
    public let rawValue: CInt
    public init(rawValue: CInt)

    /// Not ECN-capable transport, Not-ECT (0b00).
    public static var notCapable: Self { get }

    /// ECN-capable transport, ECT(1) (0b01).
    public static var capable1: Self { get }

    /// ECN-capable transport, ECT(0) (0b10).
    public static var capable0: Self { get }

    /// Congestion experienced, CE (0b11).
    public static var congestionExperienced: Self { get }
  }
}

// Decoders. Each returns nil when the message is a different type or the
// wrong size. The same decoders, except `descriptors`, exist on
// UnsafeAncillaryMessages.Message.
extension SocketDescriptor.AncillaryMessageBuffer.Message {
  #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(Windows)
  /// The IPv4 packet information in this message.
  public var ipv4PacketInfo: SocketDescriptor.IPv4PacketInfo? { get }
  #endif

  #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD) || os(OpenBSD)
  /// The received IPv4 destination address in this message.
  public var ipv4ReceivedDestinationAddress: SocketAddress.IPv4.Address? { get }

  /// The interface index in this message (`sockaddr_dl.sdl_index`).
  public var ipv4ReceivedInterfaceIndex: NetworkInterface? { get }
  #endif

  /// The IPv6 packet information in this message.
  public var ipv6PacketInfo: SocketDescriptor.IPv6PacketInfo? { get }

  #if !os(OpenBSD)
  /// The received IPv4 type-of-service byte.
  public var typeOfService: UInt8? { get }
  #endif

  /// The received IPv6 traffic class.
  public var trafficClass: UInt8? { get }

  /// The ECN codepoint from a TOS byte, a traffic class, or Windows
  /// `IP_ECN`/`IPV6_ECN`.
  public var explicitCongestionNotification: SocketDescriptor.ExplicitCongestionNotification? { get }

  #if !os(Windows)
  /// The receive timestamp, from `SCM_TIMESTAMP` (widened) or Linux
  /// `SCM_TIMESTAMPNS`.
  public var rawTimestamp: timespec? { get }
  #endif

  #if os(Linux) || os(Android) || os(Windows)
  /// The segment size of a coalesced UDP receive.
  public var udpReceivedSegmentSize: Int? { get }
  #endif
}

// Buffer-level searches. The same search exists on UnsafeAncillaryMessages.
extension SocketDescriptor.AncillaryMessageBuffer {
  /// The IPv4 packet information: the packet-info message, or on FreeBSD and
  /// OpenBSD the combination of the destination-address and interface messages.
  public var ipv4PacketInfo: SocketDescriptor.IPv4PacketInfo? { get }
}

// Appends. The same appends exist on UnsafeMutableAncillaryMessages.
extension SocketDescriptor.AncillaryMessageBuffer {
  /// Appends the IPv4 source address (and interface) to send from.
  ///
  /// On FreeBSD and OpenBSD, `interfaceIndex.rawValue` must be 0.
  public mutating func appendIPv4SourceAddress(
    _ address: SocketAddress.IPv4.Address,
    interfaceIndex: NetworkInterface = NetworkInterface(rawValue: 0)
  )

  /// Appends IPv6 packet information.
  public mutating func appendIPv6PacketInfo(_ info: SocketDescriptor.IPv6PacketInfo)

  #if !os(OpenBSD) && !os(Windows)
  /// Appends the IPv4 type-of-service byte, at the width each platform requires.
  public mutating func appendTypeOfService(_ tos: UInt8)
  #endif

  #if !os(Windows)
  /// Appends the IPv6 traffic class.
  public mutating func appendTrafficClass(_ tclass: UInt8)
  #endif

  /// Appends an ECN codepoint for the given domain, with DSCP 0.
  /// Precondition: `domain` is `.ipv4` or `.ipv6`; on OpenBSD, `.ipv6` only.
  public mutating func appendExplicitCongestionNotification(
    _ ecn: SocketDescriptor.ExplicitCongestionNotification,
    for domain: SocketDescriptor.Domain
  )

  #if os(Linux) || os(Android)
  /// Appends the UDP segment size for segmentation offload.
  public mutating func appendUDPSegmentSize(_ size: UInt16)
  #endif
}
```

Both packet-info structs have public memberwise initializers, as [SYS-0020](0020-socket-addresses-and-resolution.md)'s result types do. `ExplicitCongestionNotification` covers IPv4 and IPv6 alike.

### Batches

```swift
#if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
extension SocketDescriptor {
  /// Sends several messages in one call. Returns the number sent; each
  /// message's `msg_len` is set.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a broken connection throws
  /// `Errno.brokenPipe` instead of raising `SIGPIPE`.
  ///
  /// The corresponding C function is `sendmmsg`.
  @unsafe
  public func sendMessages(
    _ messages: UnsafeMutableBufferPointer<CInterop.MMsgHdr>,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives several messages in one call. Returns the number received;
  /// each message's `msg_len` is set.
  ///
  /// The corresponding C function is `recvmmsg`.
  @unsafe
  public func receiveMessages(
    _ messages: UnsafeMutableBufferPointer<CInterop.MMsgHdr>,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int
}
#endif
```

An empty batch returns 0 without a system call. An error after the first message ends the call short: Linux's and OpenBSD's `recvmmsg` keep it as the socket's pending error, and elsewhere it's dropped. There's no timeout parameter, because on Linux and OpenBSD `recvmmsg` can't bound the wait for the first datagram; use `.waitForOne`, a receive timeout or a non-blocking socket instead.

### CInterop

```swift
extension CInterop {
  /// The C `msghdr` structure; `WSAMSG` on Windows.
  public typealias MsgHdr = msghdr

  /// The C `cmsghdr` structure; `WSACMSGHDR` on Windows.
  public typealias CMsgHdr = cmsghdr

  /// The C `iovec` structure; `WSABUF` on Windows (different field order).
  /// `MsgHdr`'s initializer and its `buffers` member take it, for callers who
  /// fill a `MsgHdr` for the header-level `sendMessage`/`receiveMessage`.
  public typealias IOVec = iovec

  #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
  /// A message header plus its length, layout-equivalent to C `mmsghdr`.
  public typealias MMsgHdr = /* System's own struct */
  #endif
}

extension CInterop.CMsgHdr {
  /// `cmsg_len`, normalized to `Int`.
  public var length: Int { get set }

  /// `cmsg_level` and `cmsg_type`.
  public var type: SocketDescriptor.AncillaryMessageType { get set }
}

extension CInterop.MsgHdr {
  /// A header with every field set; everything else, including padding, zero.
  @unsafe
  public init(
    name: UnsafeMutableRawPointer?,
    nameLength: CInterop.SocketLength,
    buffers: UnsafeMutablePointer<CInterop.IOVec>?,
    bufferCount: Int,
    ancillary: UnsafeMutableRawBufferPointer?,
    flags: SocketDescriptor.MessageFlags = []
  )

  /// `msg_name` (Windows: `name`).
  @unsafe public var name: UnsafeMutableRawPointer? { get set }

  /// `msg_namelen` (Windows: `namelen`).
  public var nameLength: CInterop.SocketLength { get set }

  /// `msg_iov` (Windows: `lpBuffers`).
  @unsafe public var buffers: UnsafeMutablePointer<CInterop.IOVec>? { get set }

  /// `msg_iovlen` (Windows: `dwBufferCount`).
  public var bufferCount: Int { get set }

  /// `msg_control` and `msg_controllen` (Windows: `Control`).
  @unsafe public var ancillary: UnsafeMutableRawBufferPointer? { get set }

  /// `msg_flags` (Windows: `dwFlags`).
  public var flags: SocketDescriptor.MessageFlags { get set }

  /// `msg_controllen` (Windows: `Control.len`).
  public var ancillaryByteCount: Int { get set }
}

extension CInterop.IOVec {
  /// An `iovec` (Windows: `WSABUF`) over `buffer`; on Windows its count must fit `UInt32`.
  @unsafe public init(_ buffer: UnsafeMutableRawBufferPointer)

  /// `iov_base` and `iov_len` (Windows: `buf` and `len`).
  @unsafe public var buffer: UnsafeMutableRawBufferPointer { get set }
}

#if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
extension CInterop.MMsgHdr {
  /// A batch entry for `header`, with length 0.
  public init(header: CInterop.MsgHdr)

  /// `msg_hdr`.
  public var header: CInterop.MsgHdr { get set }

  /// `msg_len`.
  public var length: Int { get set }
}
#endif
```

`MMsgHdr` is System's own struct, because the C library doesn't always export `struct mmsghdr`; its `msg_len` type differs per platform. The Swift-named members let callers that build headers by hand (swift-nio, under `MemberImportVisibility`) drop the C import; pointer-typed members are `@unsafe`. System doesn't redeclare `init()` on a C struct, which would be ambiguous in files that also import the C module.

### Related flags and options

Messages use these members of [SYS-0019](0019-socket-descriptor.md)'s types: `MessageFlags.waitForOne` (`MSG_WAITFORONE`); `IPOption.receiveDestinationAddress` (`IP_RECVDSTADDR`), `.receiveInterface` (`IP_RECVIF`), `.receiveExplicitCongestionNotification` (`IP_RECVECN`, Windows); `IPv6Option.receiveExplicitCongestionNotification` (`IPV6_RECVECN`, Windows). The options that turn on received control messages are set with [SYS-0023](0023-socket-options.md)'s option calls.

`SO_TIMESTAMPNS` isn't included; the `rawTimestamp` decoder still reads `SCM_TIMESTAMPNS` if a caller enables it through the raw option call.

### Descriptions

`AncillaryMessageType` and `ExplicitCongestionNotification` print like [SYS-0019](0019-socket-descriptor.md)'s constant types. Where two members share a (level, type) value, the description uses the first listed: `ipv4TypeOfService` (Linux, where both are ip 1) and `ipv4ReceivedDestinationAddress` (FreeBSD and OpenBSD, where both are ip 7).

### Errors

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| `sendMessage` | as `send`, plus: `EMSGSIZE` (over `IOV_MAX` iovecs); `EINVAL` (malformed control, wrong payload size, or Linux over 253 descriptors); FreeBSD `EMSGSIZE` (over 254 descriptors on 64-bit); `EBADF` (a bad descriptor in rights); Linux `ETOOMANYREFS` (too many in-flight descriptors); `ENXIO` (Darwin pktinfo with an unknown interface); Darwin `EINVAL` (control over 1030 bytes on 64-bit, or non-NULL control shorter than a `cmsghdr`) and `EMSGSIZE` (zero iovecs); musl 64-bit `ENOMEM` (`msg_controllen` over 1056 bytes); OpenBSD `AF_UNIX` `EINVAL` (a second control message, or one that isn't `SCM_RIGHTS`), `E2BIG` (past one mbuf cluster) and `EMFILE` (past `maxfiles / 10` in flight) | `WSAEOPNOTSUPP` (bad flags), `WSAEMSGSIZE`, `WSAEFAULT`, `WSAEINVAL`, `WSAEWOULDBLOCK`, `WSAECONNRESET`, `WSAENETRESET` |
| `receiveMessage` | as `receive`; OpenBSD `EMSGSIZE` when passed descriptors don't fit | `WSAEOPNOTSUPP` (`MSG_PEEK` on a non-datagram socket), `WSAEINVAL` (not bound), `WSAECONNRESET`, `WSAENETRESET`, `WSAEWOULDBLOCK`, `WSAETIMEDOUT`; `WSAEMSGSIZE` becomes flags |
| `sendMessages`, `receiveMessages` | as above, per message; an error after the first message ends the call short. Linux and OpenBSD `recvmmsg` keep it (except `EAGAIN`) as the socket's pending error; FreeBSD's `recvmmsg`, and every `sendmmsg`, drop it, and it recurs only if the next call hits it again | n/a |

### Platform availability

Per-platform availability is in the [Appendix](#platform-availability-1).

## Windows

Windows shares the buffer and view types, using the `WSACMSGHDR` layout, and the packet info, ECN, TOS, traffic-class and coalesced UDP size decoders. `sendMessage` and `receiveMessage` work only on datagram and raw sockets, which is Microsoft's limit; vectored `send(buffers:)` and `receive(intoBuffers:)` work on any socket type. There's no descriptor passing and no batch call.

Ships:

| API | Windows call | Notes |
|---|---|---|
| `sendMessage` (all forms) | `WSASendMsg`, linked directly | `SOCK_DGRAM` and `SOCK_RAW` only; flags limited to `doNotRoute` or `outOfBand` (Winsock also accepts `MSG_PARTIAL`, which is not included), others fail with `.notSupportedOnSocket` |
| `receiveMessage` (all forms) | `WSARecvMsg`, through an extension pointer | `SOCK_DGRAM` and `SOCK_RAW` only; the only input flag is `peek` |
| `send(buffers:)`, `receive(intoBuffers:)` | `WSASend`, `WSASendTo`, `WSARecv`, `WSARecvFrom` | any socket type |
| `AncillaryMessageBuffer`, `UnsafeAncillaryMessages`, `UnsafeMutableAncillaryMessages` | `WSACMSGHDR` layout | |
| `ipv4PacketInfo`, `ipv6PacketInfo`, `explicitCongestionNotification`, `udpReceivedSegmentSize`, `typeOfService`, `trafficClass` | `IP_PKTINFO`, `IPV6_PKTINFO`, `IP_ECN`/`IPV6_ECN`, `UDP_COALESCED_INFO`, `IP_TOS`, `IPV6_TCLASS` | |
| `appendIPv4SourceAddress`, `appendIPv6PacketInfo`, `appendExplicitCongestionNotification` | `IP_PKTINFO` (`IN_PKTINFO`), `IPV6_PKTINFO`, `IP_ECN`/`IPV6_ECN` | send control data per the `WSAMSG` remarks |

Lags or never ships:

| API | Status | Reason |
|---|---|---|
| `rights`, `append(descriptors:)`, `descriptors`, `closeReceivedDescriptors()` | unavailable | no `SCM_RIGHTS` on Windows |
| `appendTypeOfService`, `appendTrafficClass` | unavailable | Microsoft documents `IP_ECN`/`IPV6_ECN`, not `IP_TOS`/`IPV6_TCLASS`, as send control data |
| per-message segmentation on send | unavailable | Microsoft documents `UDP_SEND_MSG_SIZE` only as a socket option; not included |
| `sendMessages`, `receiveMessages` | unavailable | no batch call |
| messages on `AF_UNIX` | n/a | Windows `AF_UNIX` is stream-only and has no ancillary data |

Facts:
- Truncation is an error on Windows (`WSAEMSGSIZE`); `receiveMessage` turns it into a normal result whose flags include `.dataTruncated` and/or `.controlTruncated`, as on Unix. `receive(intoBuffers:)` keeps throwing.
- `receiveMessage` looks up `WSARecvMsg` on every call, on the socket it reads, and keeps nothing; see **Looking up `WSARecvMsg`**.
- Like every Winsock call, these run [SYS-0019](0019-socket-descriptor.md)'s once-per-process startup guard; on a socket System opened, it does nothing.

> TODO: verify `peek` works with `WSARecvMsg` on System's overlapped sockets called without an overlapped structure.
> TODO: verify that `WSARecvMsg` reports the byte count when it fails with `WSAEMSGSIZE`. If it doesn't, System zero-fills the span's free capacity before the call on Windows, so advancing by the full length never exposes uninitialized memory.

### Looking up `WSARecvMsg`

`WSARecvMsg` isn't exported: a program asks for it with `WSAIoctl` and `SIO_GET_EXTENSION_FUNCTION_POINTER` on a socket. `receiveMessage` does that on every call, on the socket it reads, and keeps nothing. A failed lookup throws its `SocketError`.

The pointer comes from the Winsock provider serving that socket, and the program calls it directly, not through `ws2_32.dll`. With a layered service provider installed, a pointer looked up on one socket and called on another can reach a provider that doesn't own the second socket. This has happened in shipping software: quinn-udp looked the pointer up once per process, on a throwaway `AF_INET` socket, and Firefox went into a crash loop at startup on machines with a third-party provider installed ([Mozilla bug 2068899](https://bugzilla.mozilla.org/show_bug.cgi?id=2068899)). quinn-udp 0.6.2 looks it up per socket instead.

The ways to keep the pointer, and why this proposal keeps none:

- **Once per process.** Unsafe, as above. Go, msquic and CPython still look up some extension functions (`WSARecvMsg`, or `AcceptEx` and `ConnectEx`) this way, on an `AF_INET` helper socket.
- **Once per family, type and protocol**, as .NET does. A socket created with an explicit `WSAPROTOCOL_INFO`, or adopted from other code, can share those values and use a different provider. `SocketDescriptor` doesn't record them either, so finding them would take a `getsockopt` per call.
- **Once per socket**, as quinn-udp now does. That needs per-socket storage, and `SocketDescriptor` is only a handle. A table keyed by handle would go wrong when Windows reuses a closed socket's handle value.
- **On every call**, as swift-nio does. It costs one `WSAIoctl` per receive, which hasn't been measured.

Whether a library like System can keep Winsock extension pointers at all, and how, is a wider question than this proposal. It also covers `AcceptEx`, `ConnectEx` and any future Windows extension function. If the per-call lookup turns out to matter, a type that owns its socket can hold the pointer (see **Future directions**), and nothing here changes.

`WSASendMsg` needs no lookup: `ws2_32.dll` exports it, and a call to the export still reaches the socket's own provider.

## Source compatibility

This proposal is additive and source-compatible with existing code. Its new types nest in `SocketDescriptor`, plus `CInterop` aliases and members on C structs.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code. Its non-inlinable pieces are the `description` properties, as in SYS-0019. On Windows, `receiveMessage` looks up `WSARecvMsg` on each call and keeps no state.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility.

Members exist only where the platform supports them (see **Platform availability** in the Appendix), so cross-platform code guards those uses with `#if`. Anyone receiving on Unix-domain sockets on Darwin should receive with `receiveMessage` and an ancillary buffer when the peer may pass descriptors (see the Appendix).

## Future directions

- A safe vectored form over spans, once the language allows non-escapable elements in a container.
- Descriptor passing on Windows through `WSADuplicateSocket`.
- Credentials messages (`SCM_CREDENTIALS` on Linux; `SCM_CREDS`/`SCM_CREDS2` on FreeBSD); raw access already works through `AncillaryMessageType(level:rawValue:)`.
- A decoder for Windows' receive timestamp counter (the `SO_TIMESTAMP` message), together with a way to enable it through System (`WSAIoctl` with `SIO_TIMESTAMPING`).
- Per-message UDP segmentation on Windows.
- Keeping the `WSARecvMsg` pointer for a socket's lifetime, in a type that owns the socket, if the per-call lookup turns out to matter.
- Help for Darwin's received-descriptor hazards, with the separate file-control effort.
- `IORing` socket requests (a separate effort), which `UnsafeAncillaryMessages` already serves.
- Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy), a separate effort covering all of System's descriptor types. This pitch follows `FileDescriptor`'s copyable model.

## Alternatives considered

- **More `send`/`receive` overloads instead of `sendMessage`/`receiveMessage`.** Lost: the receive result differs (`ReceivedMessage`, not `Int`), and on Windows the two groups reach different socket types (`WSASendMsg`/`WSARecvMsg` datagram and raw only), so distinct names keep availability honest.
- **`sendmsg`/`recvmsg` as Swift names.** Lost: released System spells out names (`FileDescriptor.duplicate` for `dup`, `seek` for `lseek`).
- **A single `CInt` raw value for the message type** ([SYS-0019](0019-socket-descriptor.md)'s constant-type shape). Lost: type numbers collide across levels (Linux `SCM_RIGHTS` and `IP_TOS` are both 1).
- **A `level: ProtocolID` and `type: CInt` pair on each message.** Lost: option names are per-level types, so the pair is one `AncillaryMessageType`.
- **Only an owning buffer, or only an unsafe view.** Lost: the owning copy-on-write buffer serves the safe calls, and the view serves memory System doesn't own (header-level calls, batches, `IORing`).
- **Calling the C `CMSG_*` macros.** Lost: Swift doesn't import them, and they disagree at the edges across libcs.
- **Stopping iteration at a truncated message.** Lost: on Darwin it would leak descriptors already installed.
- **Throwing `WSAEMSGSIZE` from Windows `receiveMessage`.** Lost: it would differ from Unix and lose the truncated datagram.
- **If Winsock reports no byte count on `WSAEMSGSIZE`: throwing `.messageTooLong`.** Lost to zero-filling first: throwing drops the datagram. Advancing by the full length without zero-filling would mark bytes initialized that Winsock may not have written.
- **`descriptors` and `closeReceivedDescriptors()` on the unsafe view, documented as the caller's responsibility.** Lost: the view can't know whether `.peek` was passed, and closing what a Darwin or FreeBSD peek delivers closes unrelated descriptors (standard input on Darwin).
- **`descriptors` on the view with a required `peeked:` argument.** Not now; it can be added later.
- **One owning buffer per message for pooled send memory.** Lost to `UnsafeMutableAncillaryMessages`: swift-nio keeps up to 1024 control slots alive in one slab.
- **Writing `CMsgHdr.type` and `.length` by hand in caller memory.** Lost: it gives up the typed appends' per-platform widths (swift-nio's 4-byte TOS is the one FreeBSD rejects).
- **Leaving the message-header structs without Swift-named members.** Lost: under `MemberImportVisibility` a `CInterop` typealias doesn't expose C fields, so callers would keep the C import.
- **An `init()` on the C structs.** Lost: it would be ambiguous beside the C module's own in files that import both.
- **`isTruncated` as the portable truncation test.** Lost: Linux and FreeBSD never set it; `.controlTruncated` is the portable test.
- **Emulating batches on Darwin and Windows.** Lost: emulation hides the per-message system call the batch exists to avoid; Darwin's own batch calls are private.
- **A timeout parameter on `receiveMessages`.** Lost: on Linux and OpenBSD, `recvmmsg` can't bound the wait for the first datagram.
- **Safe span forms of vectored I/O.** Lost: `RawSpan` can't be an array element.
- **`writev`/`readv` for vectored I/O.** Lost: they take no flags and no address.
- **Caching the `WSARecvMsg` pointer (per process, or per family, type and protocol), and looking up `WSASendMsg` at run time.** Lost: see **Looking up `WSARecvMsg`**. `WSASendMsg` is exported by `ws2_32.dll` and declared in `winsock2.h`, and a call to the export still reaches the socket's own provider, even though its reference page describes looking it up with `WSAIoctl`.
- **Merging several rights messages into one on OpenBSD.** Lost: it would silently change the caller's layout.
- **A fix-up helper for Darwin's descriptor leaks.** Lost: it needs `fcntl` (out of scope) and can't close the race.
- **Reading DSCP with `getsockopt` in the ECN append.** Lost: a system call per send; DSCP 0 matches NIO.
- **A nicer timestamp type than `timespec`, or the plain name `timestamp`.** Lost to `rawTimestamp`, which keeps the plain name free for a future clock type, as released `Stat` does by naming its `timespec` properties after C (`st_mtim`).
- **Typed credentials messages.** Deferred: Linux needs `SO_PASSCRED` and a hidden `ucred`, FreeBSD has two schemes, Darwin hides `cmsgcred`, OpenBSD has none; [SYS-0023](0023-socket-options.md)'s peer credentials cover the common need.
- **`value(as:)` with only the `@unsafe` attribute.** Lost to `unsafeValue(as:)`, following the standard library's `RawSpan.unsafeLoad(as:)`.

## Appendix

### Swift API to C mappings

| Swift | C (Unix) | Windows |
|---|---|---|
| `sendMessage(_:ancillary:...)`, `sendMessage(_:to:ancillary:...)` | `sendmsg` | `WSASendMsg` |
| `receiveMessage(into:...)` | `recvmsg` | `WSARecvMsg` |
| `sendMessage(buffers:to:addressLength:ancillary:...)` | `sendmsg` | `WSASendMsg` |
| `receiveMessage(intoBuffers:sender:senderLength:ancillary:...)` | `recvmsg` | `WSARecvMsg` |
| `sendMessage(_: UnsafePointer<MsgHdr>)`, `receiveMessage(_: UnsafeMutablePointer<MsgHdr>)` | `sendmsg`, `recvmsg` | `WSASendMsg`, `WSARecvMsg` |
| `send(buffers:)`, `send(buffers:to:)` | `sendmsg` (no control) | `WSASend`, `WSASendTo` |
| `receive(intoBuffers:)`, `receive(intoBuffers:sender:)` | `recvmsg` (no control) | `WSARecv`, `WSARecvFrom` |
| `sendMessages`, `receiveMessages` | `sendmmsg`, `recvmmsg` | n/a |
| `ReceivedMessage.flags`, `MsgHdr.flags` | `msg_flags` | `dwFlags` |
| `ReceivedMessage.ancillaryByteCount`, `MsgHdr.ancillaryByteCount` | `msg_controllen` | `Control.len` |
| `AncillaryMessageType.level`, `.rawValue` | `cmsg_level`, `cmsg_type` | same |
| `CMsgHdr.length` | `cmsg_len` | same |
| `AncillaryMessageBuffer.space(forPayloadByteCount:)` | `CMSG_SPACE` | `WSACMSGHDR` arithmetic |
| `AncillaryMessageBuffer.length(forPayloadByteCount:)` | `CMSG_LEN` | `WSACMSGHDR` arithmetic |
| iteration of both collections | `CMSG_FIRSTHDR`, `CMSG_NXTHDR`, `CMSG_DATA` (computed by System) | `WSACMSGHDR` arithmetic |
| `append(descriptors:)`, `descriptors` | `SCM_RIGHTS` | n/a |
| `IPv4PacketInfo` | `in_pktinfo`, or `IP_RECVDSTADDR` plus `IP_RECVIF` | `IN_PKTINFO` |
| `IPv6PacketInfo` | `in6_pktinfo` | `in6_pktinfo` (same layout) |
| `ExplicitCongestionNotification` | `IPTOS_ECN_*` (low 2 bits of TOS or traffic class) | `IP_ECN`, `IPV6_ECN` payload |
| `typeOfService`, `appendTypeOfService` | `IP_TOS`, `IP_RECVTOS` | `IP_TOS` (receive only) |
| `trafficClass`, `appendTrafficClass` | `IPV6_TCLASS` | `IPV6_TCLASS` (receive only) |
| `rawTimestamp` | `SCM_TIMESTAMP`, `SCM_TIMESTAMPNS` | n/a |
| `appendUDPSegmentSize`, `udpReceivedSegmentSize` | `UDP_SEGMENT`, `UDP_GRO` | `UDP_COALESCED_INFO` (receive only) |
| `CInterop.MsgHdr`, `CMsgHdr`, `IOVec` | `msghdr`, `cmsghdr`, `iovec` | `WSAMSG`, `WSACMSGHDR`, `WSABUF` |
| `CInterop.MMsgHdr` | `mmsghdr` | n/a |
| `MsgHdr.name`, `.nameLength`, `.buffers`, `.bufferCount`, `.ancillary` | `msg_name`, `msg_namelen`, `msg_iov`, `msg_iovlen`, `msg_control` and `msg_controllen` | `name`, `namelen`, `lpBuffers`, `dwBufferCount`, `Control` |
| `IOVec.buffer` | `iov_base`, `iov_len` | `buf`, `len` |
| `MMsgHdr.header`, `.length` | `msg_hdr`, `msg_len` | n/a |
| `UnsafeMutableAncillaryMessages` | writes `cmsghdr` records (computed by System) | `WSACMSGHDR` records |
| `MessageFlags.waitForOne` | `MSG_WAITFORONE` | n/a |

### Platform availability

| Pitch | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| Messages | yes | yes | yes | yes | yes | yes | `sendMessage`/`receiveMessage` on datagram and raw sockets only; vectored I/O on any socket; no descriptor passing or batches |

Per member:

| Member | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| `sendMessage`, `receiveMessage` | yes | yes | yes | yes | yes | yes | datagram and raw only |
| `send(buffers:)`, `receive(intoBuffers:)` | yes | yes | yes | yes | yes | yes | yes |
| `AncillaryMessageBuffer`, `UnsafeAncillaryMessages`, `UnsafeMutableAncillaryMessages`, `ReceivedMessage` | yes | yes | yes | yes | yes | yes | yes |
| `sendMessages`, `receiveMessages`, `CInterop.MMsgHdr` | no | yes | yes | yes | yes (11.0+) | yes (7.2+) | no |
| `rights`, `append(descriptors:)`, `descriptors`, `closeReceivedDescriptors()` | yes | yes | yes | yes | yes | yes | no |
| `ipv4PacketInfo` (message) | yes | yes | yes | yes | no | no | yes |
| `ipv4ReceivedDestinationAddress`, `ipv4ReceivedInterfaceIndex` | yes | no | no | no | yes | yes | no |
| `ipv4PacketInfo` (buffer), `appendIPv4SourceAddress` | yes | yes | yes | yes | yes | yes | yes |
| `ipv6PacketInfo`, `appendIPv6PacketInfo` | yes | yes | yes | yes | yes | yes | yes |
| `typeOfService` | yes | yes | yes | yes | yes | no | yes |
| `appendTypeOfService` | yes | yes | yes | yes | yes | no | no |
| `trafficClass` | yes | yes | yes | yes | yes | yes | yes |
| `appendTrafficClass` | yes | yes | yes | yes | yes | yes | no |
| `explicitCongestionNotification`, `appendExplicitCongestionNotification` | yes | yes | yes | yes | yes | IPv6 only | yes |
| `rawTimestamp` | yes | yes | yes | yes | yes | yes | no |
| `appendUDPSegmentSize` | no | yes | yes | yes | no | no | no |
| `udpReceivedSegmentSize` | no | yes | yes | yes | no | no | yes |
| `MessageFlags.waitForOne` | no | yes | yes | yes | yes | yes | no |

`AncillaryMessageType` members and their C constants:

| Member | Level | Darwin | Linux, Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|
| `rights` | socket | `SCM_RIGHTS` | `SCM_RIGHTS` | `SCM_RIGHTS` | `SCM_RIGHTS` | no |
| `timestamp` | socket | `SCM_TIMESTAMP` | `SCM_TIMESTAMP` | `SCM_TIMESTAMP` | `SCM_TIMESTAMP` | no |
| `timestampNanoseconds` | socket | no | `SCM_TIMESTAMPNS` | no | no | no |
| `ipv4PacketInfo` | ip | `IP_RECVPKTINFO` | `IP_PKTINFO` | no | no | `IP_PKTINFO` |
| `ipv4TypeOfService` (send) | ip | `IP_TOS` | `IP_TOS` | `IP_TOS` | no | no |
| `ipv4ReceivedTypeOfService` | ip | `IP_RECVTOS` | `IP_TOS` | `IP_RECVTOS` | no | `IP_TOS` |
| `ipv4ReceivedDestinationAddress` | ip | `IP_RECVDSTADDR` | no | `IP_RECVDSTADDR` | `IP_RECVDSTADDR` | no |
| `ipv4SourceAddress` (send) | ip | no | no | `IP_SENDSRCADDR` | `IP_SENDSRCADDR` | no |
| `ipv4ReceivedInterface` | ip | `IP_RECVIF` | no | `IP_RECVIF` | `IP_RECVIF` | no |
| `ipv4ExplicitCongestionNotification` | ip | no | no | no | no | `IP_ECN` |
| `ipv6PacketInfo` | ipv6 | 46 (RFC 3542 value) | `IPV6_PKTINFO` | `IPV6_PKTINFO` | `IPV6_PKTINFO` | `IPV6_PKTINFO` |
| `ipv6TrafficClass` | ipv6 | `IPV6_TCLASS` | `IPV6_TCLASS` | `IPV6_TCLASS` | `IPV6_TCLASS` | `IPV6_TCLASS` |
| `ipv6ExplicitCongestionNotification` | ipv6 | no | no | no | no | `IPV6_ECN` |
| `udpSegmentSize` (send) | udp | no | `UDP_SEGMENT` | no | no | no |
| `udpReceivedSegmentSize` | udp | no | `UDP_GRO` | no | no | `UDP_COALESCED_INFO` |

Batch mechanisms:

| Platform | Mechanism |
|---|---|
| Linux, Android | system calls; `sendmmsg` clamps the count to 1024, `recvmmsg` doesn't; bionic has them at every supported API level |
| musl | on 64-bit, `sendmmsg` loops over `sendmsg` and clamps to `IOV_MAX`; otherwise the system call |
| FreeBSD 11.0+ | a libc loop over `sendmsg`/`recvmsg`; `msg_len` is `ssize_t` |
| OpenBSD 7.2+ | system calls |
| Darwin | unavailable: `sendmsg_x`/`recvmsg_x` are declared only in a private header |
| Windows | unavailable: no such call |

### Descriptor footguns

Descriptor passing:
- **Darwin leaks descriptors on control truncation.** Every passed descriptor is installed in the receiver's table before the copy-out; descriptors that don't fit stay open with no number visible to the caller. A partially copied message keeps its full `cmsg_len`.
- **Darwin leaks every passed descriptor on a receive with no control buffer**: plain `receive`/`recv`/`read`, `receive(intoBuffers:)`, `receiveMessage` without `ancillary:`, and `receiveMessage` with a zero-capacity ancillary buffer.
- Linux installs only the descriptors that fit, releases the rest, sets `MSG_CTRUNC`, and rewrites `cmsg_len`. FreeBSD copies whole control messages while they fit and closes the rest. OpenBSD fails with `EMSGSIZE` and discards them.
- On `.controlTruncated`, call `closeReceivedDescriptors()`; on Darwin that still can't reach descriptors that didn't fit. Reserve with `space(forDescriptorCount:)` for the most descriptors a peer may send.
- **Darwin has no `MSG_CMSG_CLOEXEC`**: received descriptors arrive without close-on-exec, a race with fork and exec. No workaround before the separate file-control effort.
- **Peek with rights:** Darwin zeroes the payload; FreeBSD through 15.0 copies kernel pointers instead of descriptors (FreeBSD's development branch returns -1 for each); Linux duplicates real descriptors, which must be closed; OpenBSD omits the message. `descriptors` returns `nil` and `closeReceivedDescriptors()` skips rights messages after a Darwin or FreeBSD peek.
- **One owner per descriptor.** Copies of a buffer share descriptor numbers; close through one copy only, and don't call `closeReceivedDescriptors()` after adopting numbers from `descriptors`.
- **OpenBSD `AF_UNIX`** accepts exactly one control message, of type `SCM_RIGHTS`, per send; System doesn't merge rights messages, so pass every descriptor in one `append(descriptors:)` call.
- Most descriptors in one message: Darwin 254 (64-bit; more is `EINVAL`), Linux 253 (more is `EINVAL`), FreeBSD 254 (64-bit; more is `EMSGSIZE`).
