# Socket Messages for Swift System

* Proposal: [SYS-0022](0022-socket-messages.md)
* Authors: [Michael Ilseman](https://github.com/milseman), [Karoy Lorentey](https://github.com/lorentey), [Jonathan Flat](https://github.com/jrflat)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: TBD

#### Revision history

* **v1** Initial version

## Introduction

We propose adding message-based socket I/O to Swift System: `sendmsg` and `recvmsg`, with the control messages that carry packet info, ECN, timestamps, UDP segmentation offload and passed descriptors, on Darwin, Linux, Android, FreeBSD, OpenBSD and Windows.

This proposal is the fourth in the sockets series, after [SYS-0019](0019-socket-descriptor.md), [SYS-0020](0020-socket-addresses-and-resolution.md) and [SYS-0021](0021-socket-operations.md). It adds `sendMessage` and `receiveMessage`, vectored send and receive, ancillary data as an owning buffer and an unsafe view, typed control messages, and batch send and receive where the OS has them. On Windows, messages work only on datagram and raw sockets, and there's no descriptor passing or batch call.

## Motivation

Control messages are where socket code is most platform-specific. Swift doesn't import the `CMSG_*` macros, so packages reach them through C shims; message types and value widths differ from platform to platform; and on Windows, `WSARecvMsg` has to be looked up at run time. Each package that uses `sendmsg` and `recvmsg` handles all of this itself.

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

The typed decoders do the per-platform work. `explicitCongestionNotification` reads whichever message the platform delivers: the TOS byte, the traffic class, or Windows' ECN message. On the collection, `ipv4PacketInfo` also combines the destination-address and interface messages that FreeBSD and OpenBSD deliver instead of `in_pktinfo`. `udpReceivedSegmentSize` is `nil` where the platform has no such message, so the `#if os(Linux)` for UDP GRO goes away, along with `_readCInt` and the receive side's use of the `IPTOS_ECN_*` constants. (NIO's own `SocketAddress` shadows System's inside NIO, hence the module name.)

NIO keeps building its own `recvmsg` and `recvmmsg` headers. Where it builds `UnsafeControlMessageCollection(messageHeader:)` today, it builds `SocketDescriptor.UnsafeAncillaryMessages` over the same header.

## Proposed solution

We add `sendMessage` and `receiveMessage`, which return a `ReceivedMessage`, and vectored `send(buffers:)` and `receive(intoBuffers:)`. Control messages are identified by `AncillaryMessageType`, and held in an `AncillaryMessageBuffer` (owning, copy-on-write) or read through `UnsafeAncillaryMessages`, a view over memory the caller owns. Typed decoders and appends cover the common control messages. `sendMessages` and `receiveMessages` send and receive batches on Linux, Android, FreeBSD and OpenBSD. `CInterop` aliases and Swift-named members cover the C message headers.

## Detailed design

See the **Appendix** for a table of Swift API to C mappings.

All API is `@_alwaysEmitIntoClient`, except the `description` properties, which follow [SYS-0019](0019-socket-descriptor.md)'s. Every operation throws `SocketError`. Entries with unsafe types in their signatures are marked `@unsafe`, following SE-0458. New API is `@available(System 199, *)` until a release is assigned, and entries that take spans add the standard library's span availability in package builds.

On Unix, every send in this proposal (`sendMessage`, the vectored `send` and `sendMessages`) passes `MSG_NOSIGNAL` along with the caller's flags, as [SYS-0021](0021-socket-operations.md)'s `send` does, so a send that would raise `SIGPIPE` throws `.brokenPipe` instead. This is an open question in SYS-0021; feedback is welcome there.

### Message operations

```swift
extension SocketDescriptor {
  /// Sends bytes with ancillary data.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE`
  /// throws `Errno.brokenPipe` instead.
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
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE`
  /// throws `Errno.brokenPipe` instead.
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
  /// Passing more than `maximumBufferCount` buffers throws `.messageTooLong`.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE`
  /// throws `Errno.brokenPipe` instead.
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
  /// `ancillary` must be aligned for `CInterop.CMsgHdr`, or this traps.
  /// `senderLength` is the capacity in and the address length out.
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
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE`
  /// throws `Errno.brokenPipe` instead.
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
  /// The most buffers one vectored call accepts: `IOV_MAX` on Unix, and
  /// System's own limit on Windows. Passing more throws `.messageTooLong`.
  public static var maximumBufferCount: Int { get }
}
```

### Vectored send and receive

```swift
extension SocketDescriptor {
  /// Sends from several buffers.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE`
  /// throws `Errno.brokenPipe` instead.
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
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE`
  /// throws `Errno.brokenPipe` instead.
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

    /// Creates a message type from a protocol level and a raw C type number.
    public init(level: OptionLevel, rawValue: CInt)

    #if !os(Windows)
    /// A message that passes file descriptors to the receiving process.
    ///
    /// The corresponding C constant is `SCM_RIGHTS`.
    public static var rights: AncillaryMessageType { get }

    /// A message that carries a packet's receive time, as a `timeval`.
    ///
    /// The corresponding C constant is `SCM_TIMESTAMP`.
    public static var timestamp: AncillaryMessageType { get }
    #endif

    #if os(Linux) || os(Android)
    /// A message that carries a packet's receive time, as a `timespec`.
    ///
    /// The corresponding C constant is `SCM_TIMESTAMPNS`.
    public static var timestampNanoseconds: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(Windows)
    /// A message that carries IPv4 packet information, as an `in_pktinfo`.
    ///
    /// The corresponding C constant is `IP_RECVPKTINFO` on Darwin, or
    /// `IP_PKTINFO` on Linux, Android and Windows.
    public static var ipv4PacketInfo: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(FreeBSD)
    /// A message that sets the type-of-service byte of an IPv4 packet being sent.
    ///
    /// The corresponding C constant is `IP_TOS`.
    public static var ipv4TypeOfService: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(FreeBSD) || os(Windows)
    /// A message that carries the type-of-service byte of a received IPv4 packet.
    ///
    /// The corresponding C constant is `IP_RECVTOS` on Darwin and FreeBSD,
    /// or `IP_TOS` on Linux, Android and Windows.
    public static var ipv4ReceivedTypeOfService: AncillaryMessageType { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD) || os(OpenBSD)
    /// A message that carries the destination address of a received IPv4 packet,
    /// as an `in_addr`.
    ///
    /// The corresponding C constant is `IP_RECVDSTADDR`.
    public static var ipv4ReceivedDestinationAddress: AncillaryMessageType { get }

    /// A message that carries the interface a received IPv4 packet arrived on,
    /// as a `sockaddr_dl`.
    ///
    /// The corresponding C constant is `IP_RECVIF`.
    public static var ipv4ReceivedInterface: AncillaryMessageType { get }
    #endif

    #if os(FreeBSD) || os(OpenBSD)
    /// A message that sets the source address of an IPv4 packet being sent, as
    /// an `in_addr`.
    ///
    /// The corresponding C constant is `IP_SENDSRCADDR`.
    public static var ipv4SourceAddress: AncillaryMessageType { get }
    #endif

    #if os(Windows)
    /// A message that carries the ECN codepoint of an IPv4 packet, received or
    /// to send.
    ///
    /// The corresponding C constant is `IP_ECN`.
    public static var ipv4ExplicitCongestionNotification: AncillaryMessageType { get }

    /// A message that carries the ECN codepoint of an IPv6 packet, received or
    /// to send.
    ///
    /// The corresponding C constant is `IPV6_ECN`.
    public static var ipv6ExplicitCongestionNotification: AncillaryMessageType { get }
    #endif

    /// A message that carries IPv6 packet information, as an `in6_pktinfo`.
    ///
    /// The corresponding C constant is `IPV6_PKTINFO` (Darwin: `IPV6_3542PKTINFO`).
    public static var ipv6PacketInfo: AncillaryMessageType { get }

    /// A message that carries the traffic class of an IPv6 packet.
    ///
    /// The corresponding C constant is `IPV6_TCLASS`.
    public static var ipv6TrafficClass: AncillaryMessageType { get }

    #if os(Linux) || os(Android)
    /// A message that sets the segment size for UDP segmentation offload on send.
    ///
    /// The corresponding C constant is `UDP_SEGMENT`.
    public static var udpSegmentSize: AncillaryMessageType { get }
    #endif

    #if os(Linux) || os(Android) || os(Windows)
    /// A message that carries the segment size of a coalesced UDP receive.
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

    /// The buffer's capacity, in bytes.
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

    /// Replaces the buffer's contents with bytes `body` writes.
    ///
    /// `body` receives the whole aligned capacity, and sets the byte count it filled.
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

      /// The message's payload.
      ///
      /// It's clamped to the bytes present in the buffer.
      public var bytes: RawSpan { get }

      /// Whether `cmsg_len` claimed more bytes than the buffer holds.
      ///
      /// Only Darwin and OpenBSD set it. Test `.controlTruncated` for truncation
      /// on every platform.
      public var isTruncated: Bool { get }

      /// Calls `body` with the payload.
      @safe
      public func withUnsafeBytes<R, E: Error>(
        _ body: (UnsafeRawBufferPointer) throws(E) -> R
      ) throws(E) -> R

      /// Loads the payload as `T`.
      ///
      /// Returns `nil` unless the payload is exactly `MemoryLayout<T>.size`
      /// bytes. The load is unaligned.
      @unsafe
      public func unsafeValue<T: BitwiseCopyable>(as: T.Type) -> T?
    }
  }
}
```

The buffer's storage is aligned for `cmsghdr`. Each receive fills fresh storage, so copies of a buffer are unaffected, and `byteCount` never exceeds the capacity (it's 0 after an error). `==` compares `byteCount`, the bytes in `0..<byteCount` and whether the buffer was filled by a peek, not capacity.

### `UnsafeAncillaryMessages`

```swift
extension SocketDescriptor {
  /// A non-owning view of ancillary messages in memory the caller owns,
  /// such as a header-level receive, a batch receive or an `IORing` completion.
  @unsafe
  public struct UnsafeAncillaryMessages: Collection {
    /// Creates a view of the messages in `bytes`, the filled part of a control
    /// buffer.
    public init(_ bytes: UnsafeRawBufferPointer)

    /// Creates a view of the messages in a message header's control buffer.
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

      /// The message's payload.
      ///
      /// It's clamped to the bytes present in the view.
      public var bytes: UnsafeRawBufferPointer { get }

      /// Whether `cmsg_len` claimed more bytes than the view holds.
      ///
      /// Only Darwin and OpenBSD set it.
      public var isTruncated: Bool { get }

      /// Loads the payload as `T`.
      ///
      /// Returns `nil` unless the payload is exactly `MemoryLayout<T>.size` bytes.
      @unsafe
      public func unsafeValue<T: BitwiseCopyable>(as: T.Type) -> T?
    }
  }

  /// A non-owning writer of ancillary messages into memory the caller owns,
  /// the encoding counterpart of `UnsafeAncillaryMessages`.
  @unsafe
  public struct UnsafeMutableAncillaryMessages {
    /// Creates a writer of messages into `bytes`.
    ///
    /// `bytes` must be aligned for `cmsghdr`, or this traps.
    public init(_ bytes: UnsafeMutableRawBufferPointer)

    /// The bytes encoded so far (what `msg_controllen` will be).
    public var byteCount: Int { get }

    /// The encoded prefix, for a message header's control buffer.
    public var encodedBytes: UnsafeMutableRawBufferPointer { get }

    /// Appends a message with the given payload.
    ///
    /// The message must fit in the remaining bytes, or this traps.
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
  /// The descriptors this rights message passes.
  ///
  /// It includes a truncated message's complete entries. It's `nil` after a
  /// peek on Darwin or FreeBSD, and exists only on the owning buffer.
  public var descriptors: [FileDescriptor]? { get }
}
#endif

extension SocketDescriptor {
  /// IPv4 packet information: a packet's addresses and interface.
  public struct IPv4PacketInfo: Hashable, Sendable {
    /// The packet's destination address.
    ///
    /// The corresponding C field is `ipi_addr`.
    public var destination: SocketAddress.IPv4.Address

    /// The packet's local address; `nil` on Windows.
    ///
    /// The corresponding C field is `ipi_spec_dst`.
    public var localAddress: SocketAddress.IPv4.Address?

    /// The interface the packet arrived on, or to send it on.
    ///
    /// The corresponding C field is `ipi_ifindex`.
    public var interfaceIndex: NetworkInterface

    /// Creates packet information from its parts.
    public init(destination: SocketAddress.IPv4.Address,
                localAddress: SocketAddress.IPv4.Address? = nil,
                interfaceIndex: NetworkInterface)
  }

  /// IPv6 packet information: a packet's address and interface.
  public struct IPv6PacketInfo: Hashable, Sendable {
    /// The packet's destination address when received, or its source address
    /// when sent.
    ///
    /// The corresponding C field is `ipi6_addr`.
    public var address: SocketAddress.IPv6.Address

    /// The interface the packet arrived on, or to send it on.
    ///
    /// The corresponding C field is `ipi6_ifindex`.
    public var interfaceIndex: NetworkInterface

    /// Creates packet information from its parts.
    public init(address: SocketAddress.IPv6.Address, interfaceIndex: NetworkInterface)
  }

  /// An Explicit Congestion Notification codepoint: the low 2 bits of the
  /// TOS byte or traffic class.
  @frozen
  public struct ExplicitCongestionNotification: RawRepresentable, Sendable, Hashable, Codable, CustomStringConvertible {
    /// The codepoint's raw value.
    public let rawValue: CInt

    /// Creates a codepoint from its raw value.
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
// wrong size, or where the platform never delivers it. Every decoder except
// `rawTimestamp` and `descriptors` exists on every platform. The same decoders, except
// `descriptors`, exist on UnsafeAncillaryMessages.Message.
extension SocketDescriptor.AncillaryMessageBuffer.Message {
  /// The IPv4 packet information in this message.
  ///
  /// FreeBSD and OpenBSD deliver two messages instead; use the collection's
  /// `ipv4PacketInfo` there.
  public var ipv4PacketInfo: SocketDescriptor.IPv4PacketInfo? { get }

  /// The received IPv4 destination address in this message.
  public var ipv4ReceivedDestinationAddress: SocketAddress.IPv4.Address? { get }

  /// The interface index in this received-interface message.
  ///
  /// The corresponding C field is `sockaddr_dl`'s `sdl_index`.
  public var ipv4ReceivedInterfaceIndex: NetworkInterface? { get }

  /// The IPv6 packet information in this message.
  public var ipv6PacketInfo: SocketDescriptor.IPv6PacketInfo? { get }

  /// The received IPv4 type-of-service byte.
  public var typeOfService: UInt8? { get }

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

  /// The segment size of a coalesced UDP receive.
  public var udpReceivedSegmentSize: Int? { get }
}

// Buffer-level searches. The same search exists on UnsafeAncillaryMessages.
extension SocketDescriptor.AncillaryMessageBuffer {
  /// The IPv4 packet information: the packet-info message, or on FreeBSD and
  /// OpenBSD the combination of the destination-address and interface messages.
  public var ipv4PacketInfo: SocketDescriptor.IPv4PacketInfo? { get }
}

// Appends. The same appends exist on UnsafeMutableAncillaryMessages.
extension SocketDescriptor.AncillaryMessageBuffer {
  /// Appends the IPv4 source address to send from, and optionally the interface.
  ///
  /// With `interfaceIndex` `nil`, the system sends on the interface its routing
  /// table picks for the destination, as it does without this message. On FreeBSD
  /// and OpenBSD, which take no interface, it must be `nil`, or this traps. On Darwin, when
  /// `interfaceIndex` isn't `nil`, the kernel ignores `address` and picks a source
  /// address on that interface.
  public mutating func appendIPv4SourceAddress(
    _ address: SocketAddress.IPv4.Address,
    interfaceIndex: NetworkInterface? = nil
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
  ///
  /// `domain` must be `.ipv4` or `.ipv6` (on OpenBSD, `.ipv6`), or this traps.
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

Message types and appends exist only where the platform has the message, except that `appendExplicitCongestionNotification` takes only `.ipv6` on OpenBSD and `appendIPv4SourceAddress` needs `interfaceIndex` to be `nil` on FreeBSD and OpenBSD. The decoders exist everywhere, except `descriptors`, which isn't on Windows. A decoder only reads, and `nil` is a true answer where the platform never delivers its message, so a cross-platform receive loop like swift-nio's needs no `#if`. `rawTimestamp` is the exception: Windows does deliver a receive timestamp, as a counter this decoder doesn't read (see **Future directions**), so a decoder that always returned `nil` there would mislead.

`appendIPv4SourceAddress` takes `nil` when the caller names no interface, as [SYS-0023](0023-socket-options.md)'s multicast calls do, rather than the index 0 that [SYS-0020](0020-socket-addresses-and-resolution.md)'s `NetworkInterface` reserves for "none".

### Batches

```swift
#if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
extension SocketDescriptor {
  /// Sends several messages in one call.
  ///
  /// Returns the number of messages sent, and sets each sent message's `length`.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE`
  /// throws `Errno.brokenPipe` instead.
  ///
  /// The corresponding C function is `sendmmsg`.
  @unsafe
  public func sendMessages(
    _ messages: UnsafeMutableBufferPointer<CInterop.MMsgHdr>,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives several messages in one call.
  ///
  /// Returns the number of messages received, and sets each received message's
  /// `length`.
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
  /// The message's length, header included, in bytes.
  ///
  /// The corresponding C field is `cmsg_len`.
  public var length: Int { get set }

  /// The message's level and type.
  ///
  /// The corresponding C fields are `cmsg_level` and `cmsg_type`.
  public var type: SocketDescriptor.AncillaryMessageType { get set }
}

extension CInterop.MsgHdr {
  /// Creates a message header from its fields.
  ///
  /// Every field is set from the arguments; everything else, including
  /// padding, is zero.
  @unsafe
  public init(
    name: UnsafeMutableRawPointer?,
    nameLength: CInterop.SocketLength,
    buffers: UnsafeMutablePointer<CInterop.IOVec>?,
    bufferCount: Int,
    ancillary: UnsafeMutableRawBufferPointer?,
    flags: SocketDescriptor.MessageFlags = []
  )

  /// The address to send to, or the buffer for the sender's address.
  ///
  /// The corresponding C field is `msg_name` (Windows: `name`).
  @unsafe public var name: UnsafeMutableRawPointer? { get set }

  /// The length of `name`, in bytes.
  ///
  /// The corresponding C field is `msg_namelen` (Windows: `namelen`).
  public var nameLength: CInterop.SocketLength { get set }

  /// The buffers to send from or receive into.
  ///
  /// The corresponding C field is `msg_iov` (Windows: `lpBuffers`).
  @unsafe public var buffers: UnsafeMutablePointer<CInterop.IOVec>? { get set }

  /// The number of buffers.
  ///
  /// The corresponding C field is `msg_iovlen` (Windows: `dwBufferCount`).
  public var bufferCount: Int { get set }

  /// The control buffer for ancillary messages.
  ///
  /// The corresponding C fields are `msg_control` and `msg_controllen`
  /// (Windows: `Control`).
  @unsafe public var ancillary: UnsafeMutableRawBufferPointer? { get set }

  /// The message's flags.
  ///
  /// The corresponding C field is `msg_flags` (Windows: `dwFlags`).
  public var flags: SocketDescriptor.MessageFlags { get set }

  /// The length of the ancillary data, in bytes.
  ///
  /// The corresponding C field is `msg_controllen` (Windows: `Control.len`).
  public var ancillaryByteCount: Int { get set }
}

extension CInterop.IOVec {
  /// Creates an `iovec` (Windows: `WSABUF`) over `buffer`.
  ///
  /// On Windows, `buffer`'s count must fit `UInt32`, or this traps.
  @unsafe public init(_ buffer: UnsafeMutableRawBufferPointer)

  /// The buffer.
  ///
  /// The corresponding C fields are `iov_base` and `iov_len` (Windows: `buf`
  /// and `len`).
  @unsafe public var buffer: UnsafeMutableRawBufferPointer { get set }
}

#if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
extension CInterop.MMsgHdr {
  /// Creates a batch entry for a message header, with length 0.
  public init(header: CInterop.MsgHdr)

  /// The message header.
  ///
  /// The corresponding C field is `msg_hdr`.
  public var header: CInterop.MsgHdr { get set }

  /// The number of bytes sent or received for this message, set by the batch call.
  ///
  /// The corresponding C field is `msg_len`.
  public var length: Int { get set }
}
#endif
```

`MMsgHdr` is System's own struct, because the C library doesn't always export `struct mmsghdr`; its `msg_len` type differs per platform. The Swift-named members let callers that build headers by hand (swift-nio, under `MemberImportVisibility`) drop the C import; pointer-typed members are `@unsafe`.

### Related flags and options

Messages use these members of [SYS-0019](0019-socket-descriptor.md)'s types: `MessageFlags.waitForOne` (`MSG_WAITFORONE`); `IPOption.receiveDestinationAddress` (`IP_RECVDSTADDR`), `.receiveInterface` (`IP_RECVIF`), `.receiveExplicitCongestionNotification` (`IP_RECVECN`, Windows); `IPv6Option.receiveExplicitCongestionNotification` (`IPV6_RECVECN`, Windows). The options that turn on received control messages are set with [SYS-0023](0023-socket-options.md)'s option calls.

`SO_TIMESTAMPNS` isn't included; the `rawTimestamp` decoder still reads `SCM_TIMESTAMPNS` if a caller enables it through the raw option call. Likewise, Windows' `UDP_RECV_MAX_COALESCED_SIZE`, which turns on receive coalescing, isn't included; the `udpReceivedSegmentSize` decoder reads `UDP_COALESCED_INFO` once a caller sets it through the raw option call.

### Descriptions

`AncillaryMessageType` and `ExplicitCongestionNotification` print like [SYS-0019](0019-socket-descriptor.md)'s constant types. Where two members share a (level, type) value, the description uses the first listed: `ipv4TypeOfService` (Linux, where both are ip 1) and `ipv4ReceivedDestinationAddress` (FreeBSD and OpenBSD, where both are ip 7).

### Errors

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| `sendMessage` | as `send`, plus: `EMSGSIZE` (over `IOV_MAX` iovecs); `EINVAL` (malformed control, wrong payload size, or Linux over 253 descriptors); FreeBSD `EMSGSIZE` (over 254 descriptors on 64-bit); `EBADF` (a bad descriptor in rights); Linux `ETOOMANYREFS` (too many in-flight descriptors); `ENXIO` (Darwin pktinfo with an unknown interface); Darwin `EINVAL` (control over 1030 bytes on 64-bit, or non-NULL control shorter than a `cmsghdr`) and `EMSGSIZE` (zero iovecs); musl 64-bit `ENOMEM` (`msg_controllen` over 1056 bytes); OpenBSD `AF_UNIX` `EINVAL` (a second control message, or one that isn't `SCM_RIGHTS`), `E2BIG` (past one mbuf cluster) and `EMFILE` (past `maxfiles / 10` in flight) | `WSAEOPNOTSUPP` (bad flags), `WSAEMSGSIZE`, `WSAEFAULT`, `WSAEINVAL`, `WSAEWOULDBLOCK`, `WSAECONNRESET`, `WSAENETRESET` |
| `receiveMessage` | as `receive`; OpenBSD `EMSGSIZE` when passed descriptors don't fit | `WSAEOPNOTSUPP` (`MSG_PEEK` on a non-datagram socket), `WSAEINVAL` (not bound), `WSAECONNRESET`, `WSAENETRESET`, `WSAEWOULDBLOCK`, `WSAETIMEDOUT`; `WSAEMSGSIZE` becomes flags |
| `sendMessages`, `receiveMessages` | as above, per message; an error after the first message ends the call short. Linux and OpenBSD `recvmmsg` keep it (except `EAGAIN`) as the socket's pending error; FreeBSD's `recvmmsg`, and every `sendmmsg`, drop it, and it recurs only if the next call hits it again | n/a |

## Windows

Windows shares the buffer and view types, using the `WSACMSGHDR` layout, and the packet info, ECN, TOS, traffic-class and coalesced UDP size decoders. `sendMessage` and `receiveMessage` work only on datagram and raw sockets, which is Microsoft's limit; vectored `send(buffers:)` and `receive(intoBuffers:)` work on any socket type. There's no descriptor passing and no batch call.

Available on Windows:

| API | Windows call | Notes |
|---|---|---|
| `sendMessage` (all forms) | `WSASendMsg`, linked directly | `SOCK_DGRAM` and `SOCK_RAW` only; flags limited to `doNotRoute` or `outOfBand`, others fail with `.notSupportedOnSocket` |
| `receiveMessage` (all forms) | `WSARecvMsg`, through an extension pointer | `SOCK_DGRAM` and `SOCK_RAW` only; the only input flag is `peek` |
| `send(buffers:)`, `receive(intoBuffers:)` | `WSASend`, `WSASendTo`, `WSARecv`, `WSARecvFrom` | any socket type |
| `AncillaryMessageBuffer`, `UnsafeAncillaryMessages`, `UnsafeMutableAncillaryMessages` | `WSACMSGHDR` layout | |
| `ipv4PacketInfo`, `ipv6PacketInfo`, `explicitCongestionNotification`, `udpReceivedSegmentSize`, `typeOfService`, `trafficClass` | `IP_PKTINFO`, `IPV6_PKTINFO`, `IP_ECN`/`IPV6_ECN`, `UDP_COALESCED_INFO`, `IP_TOS`, `IPV6_TCLASS` | |
| `appendIPv4SourceAddress`, `appendIPv6PacketInfo`, `appendExplicitCongestionNotification` | `IP_PKTINFO` (`IN_PKTINFO`), `IPV6_PKTINFO`, `IP_ECN`/`IPV6_ECN` | send control data per the `WSAMSG` remarks |

Not available on Windows:

| API | Status | Reason |
|---|---|---|
| `rights`, `append(descriptors:)`, `descriptors`, `closeReceivedDescriptors()` | unavailable | no `SCM_RIGHTS` on Windows |
| `appendTypeOfService`, `appendTrafficClass` | unavailable | Microsoft documents `IP_ECN`/`IPV6_ECN`, not `IP_TOS`/`IPV6_TCLASS`, as send control data |
| per-message segmentation on send | unavailable | Microsoft documents `UDP_SEND_MSG_SIZE` only as a socket option; not included |
| `sendMessages`, `receiveMessages` | unavailable | no batch call |
| messages on `AF_UNIX` | n/a | Windows `AF_UNIX` is stream-only and has no ancillary data |

Other differences:
- Truncation is an error on Windows (`WSAEMSGSIZE`); `receiveMessage` turns it into a normal result whose flags include `.dataTruncated` and/or `.controlTruncated`, as on Unix. `receive(intoBuffers:)` keeps throwing.
- `receiveMessage` looks up `WSARecvMsg` on every call, on the socket it reads, and keeps nothing; see **Looking up `WSARecvMsg`**.
- Like every Winsock call, these run [SYS-0019](0019-socket-descriptor.md)'s once-per-process startup guard; on a socket System opened, it does nothing.
- `peek` needs testing on Windows. Microsoft's `WSARecvMsg` page says `MSG_PEEK` is valid only for non-overlapped sockets, and System's sockets are overlapped; the same page treats a call without an overlapped structure, as System makes, as non-overlapped. Under that reading `peek` works, as it does for [SYS-0021](0021-socket-operations.md)'s `receive`, but it hasn't been run on Windows yet.
- On `WSAEMSGSIZE`, `receiveMessage` advances the span by the byte count Winsock reports. System sets the count to 0 before the call, so if Winsock leaves it unset the span doesn't advance and no uninitialized memory is exposed; the flags still say what was truncated. `WSARecv` and `WSARecvFrom` report the truncated count, but `WSARecvMsg` hasn't been run on Windows yet.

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

Message types, appends, descriptor passing, batches and `rawTimestamp` exist only where the platform supports them (see **Platform availability** in the Appendix), so cross-platform code guards those uses with `#if`; the other decoders exist everywhere. Anyone receiving on Unix-domain sockets on Darwin should receive with `receiveMessage` and an ancillary buffer when the peer may pass descriptors (see the Appendix).

## Future directions

- A safe vectored form over spans, once the language allows non-escapable elements in a container.
- Descriptor passing on Windows through `WSADuplicateSocket`.
- Credentials messages (`SCM_CREDENTIALS` on Linux; `SCM_CREDS`/`SCM_CREDS2` on FreeBSD); raw access already works through `AncillaryMessageType(level:rawValue:)`.
- A decoder for Windows' receive timestamp counter (the `SO_TIMESTAMP` message), together with a way to enable it through System (`WSAIoctl` with `SIO_TIMESTAMPING`).
- Per-message UDP segmentation on Windows.
- Keeping the `WSARecvMsg` pointer for a socket's lifetime, in a type that owns the socket, if the per-call lookup turns out to matter.
- Help for Darwin's received-descriptor hazards, with the separate file-control effort.
- `IORing` socket requests (a separate effort), which `UnsafeAncillaryMessages` already serves.
- Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy), a separate effort covering all of System's descriptor types. This proposal follows `FileDescriptor`'s copyable model.

## Alternatives considered

### `sendMessage` and `receiveMessage`

We considered more `send` and `receive` overloads instead of new names. But the receive result differs (`ReceivedMessage`, not `Int`), and on Windows the two groups reach different socket types: `WSASendMsg` and `WSARecvMsg` work only on datagram and raw sockets. Separate names let their availability differ. We also considered `sendmsg` and `recvmsg` as the Swift names, but released System spells names out (`FileDescriptor.duplicate` for `dup`, `seek` for `lseek`).

### Message types

We considered a single `CInt` raw value for the message type, the shape of [SYS-0019](0019-socket-descriptor.md)'s constant types. But type numbers collide across levels: on Linux, `SCM_RIGHTS` and `IP_TOS` are both 1. A separate `level: OptionLevel` and `type: CInt` on each message would work, but option names are already per-level types, so the pair is one `AncillaryMessageType`.

### Buffers and views

We considered offering only an owning buffer, or only an unsafe view. The owning copy-on-write buffer serves the safe calls, and the view serves memory System doesn't own: header-level calls, batches and `IORing`. One owning buffer per message doesn't fit pooled send memory either, since swift-nio keeps up to 1024 control slots alive in one slab, so System offers `UnsafeMutableAncillaryMessages`. Writing `CMsgHdr.type` and `.length` by hand in caller memory would give up the typed appends' per-platform widths; swift-nio's 4-byte TOS is the one FreeBSD rejects.

We considered calling the C `CMSG_*` macros, but Swift doesn't import them, and they disagree at the edges across C libraries. We also considered stopping iteration at a truncated message; on Darwin that would leak descriptors already installed.

We considered `descriptors` and `closeReceivedDescriptors()` on the unsafe view, documented as the caller's responsibility. But the view can't know whether `.peek` was passed, and closing what a Darwin or FreeBSD peek delivers closes unrelated descriptors (standard input on Darwin). A `descriptors` with a required `peeked:` argument can be added later.

### Truncation on Windows

We considered throwing `WSAEMSGSIZE` from Windows `receiveMessage`, but that would differ from Unix and lose the truncated datagram. If Winsock reports no byte count on `WSAEMSGSIZE`, throwing `.messageTooLong` would also drop the datagram, and a count that starts at 0 is already safe. Zero-filling the span's free capacity before the receive and advancing by all of it would be wrong when only the control data is truncated: the datagram fit, and the span would claim bytes that weren't received.

### Message headers

We considered leaving the message-header structs without Swift-named members. Under `MemberImportVisibility`, a `CInterop` typealias doesn't expose the C fields, so callers would keep the C import. An `init()` on the C structs would be ambiguous beside the C module's own in files that import both.

### Emulated batches

We considered emulating batches on Darwin and Windows. Emulation would hide the per-message system call that a batch exists to avoid, and Darwin's own batch calls are private. We also considered a timeout parameter on `receiveMessages`, but on Linux and OpenBSD `recvmmsg` can't bound the wait for the first datagram.

### Vectored I/O

Safe span forms of vectored I/O aren't possible yet, because `RawSpan` can't be an array element. We considered `writev` and `readv`, but they take no flags and no address.

### `WSARecvMsg` and `WSASendMsg`

We considered caching the `WSARecvMsg` pointer, per process or per family, type and protocol (see **Looking up `WSARecvMsg`**), and looking up `WSASendMsg` at run time. `WSASendMsg` is exported by `ws2_32.dll` and declared in `winsock2.h`, and a call to the export still reaches the socket's own provider, even though its reference page describes looking it up with `WSAIoctl`.

### Descriptor passing

We considered merging several rights messages into one on OpenBSD, but it would silently change the caller's layout. We also considered a fix-up helper for Darwin's descriptor leaks, but it would need `fcntl`, which is out of scope, and couldn't close the race.

### Decoders and appends

We considered decoders only where the platform delivers their message, as message types and appends are. A cross-platform receive loop would then need `#if` around decoders that only read, as swift-nio's needs today around UDP GRO, and on a platform without the message, `nil` is already the true answer.

We considered `interfaceIndex: NetworkInterface = NetworkInterface(rawValue: 0)` in `appendIPv4SourceAddress`. It puts a magic value at every call site, which [SYS-0023](0023-socket-options.md)'s multicast calls also reject. `IPv6PacketInfo.interfaceIndex` keeps 0 when sending, which lets the kernel pick the outgoing interface (RFC 3542, section 6.1), because the struct mirrors `in6_pktinfo`, which the kernel fills on receive.

We considered reading DSCP with `getsockopt` in the ECN append, but that would cost a system call per send; DSCP 0 matches NIO.

We considered a nicer timestamp type than `timespec`, or the plain name `timestamp`. System uses `rawTimestamp` instead, which keeps the plain name free for a future clock type, as released `Stat` does by naming its `timespec` properties after C (`st_mtim`). Likewise, `unsafeValue(as:)` follows the standard library's `RawSpan.unsafeLoad(as:)`, rather than a `value(as:)` marked only with the `@unsafe` attribute.

We considered typed credentials messages, and deferred them: Linux needs `SO_PASSCRED` and a hidden `ucred`, FreeBSD has two schemes, Darwin hides `cmsgcred`, and OpenBSD has none. [SYS-0023](0023-socket-options.md)'s peer credentials cover the common need.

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
| `ipv4PacketInfo` (message) | yes | yes | yes | yes | yes | yes | yes |
| `ipv4ReceivedDestinationAddress`, `ipv4ReceivedInterfaceIndex` | yes | yes | yes | yes | yes | yes | yes |
| `ipv4PacketInfo` (buffer), `appendIPv4SourceAddress` | yes | yes | yes | yes | yes | yes | yes |
| `ipv6PacketInfo`, `appendIPv6PacketInfo` | yes | yes | yes | yes | yes | yes | yes |
| `typeOfService` | yes | yes | yes | yes | yes | yes | yes |
| `appendTypeOfService` | yes | yes | yes | yes | yes | no | no |
| `trafficClass` | yes | yes | yes | yes | yes | yes | yes |
| `appendTrafficClass` | yes | yes | yes | yes | yes | yes | no |
| `explicitCongestionNotification`, `appendExplicitCongestionNotification` | yes | yes | yes | yes | yes | IPv6 only | yes |
| `rawTimestamp` | yes | yes | yes | yes | yes | yes | no |
| `appendUDPSegmentSize` | no | yes | yes | yes | no | no | no |
| `udpReceivedSegmentSize` | yes | yes | yes | yes | yes | yes | yes |
| `MessageFlags.waitForOne` | no | yes | yes | yes | yes | yes | no |

`AncillaryMessageType` members and their C constants, which also show where each decoder's message arrives:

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
| `ipv6PacketInfo` | ipv6 | `IPV6_3542PKTINFO` | `IPV6_PKTINFO` | `IPV6_PKTINFO` | `IPV6_PKTINFO` | `IPV6_PKTINFO` |
| `ipv6TrafficClass` | ipv6 | `IPV6_TCLASS` | `IPV6_TCLASS` | `IPV6_TCLASS` | `IPV6_TCLASS` | `IPV6_TCLASS` |
| `ipv6ExplicitCongestionNotification` | ipv6 | no | no | no | no | `IPV6_ECN` |
| `udpSegmentSize` (send) | udp | no | `UDP_SEGMENT` | no | no | no |
| `udpReceivedSegmentSize` | udp | no | `UDP_GRO` | no | no | `UDP_COALESCED_INFO` |

On FreeBSD, and for `sendMessages` on 64-bit musl, the C library implements the batch as a loop over `sendmsg`/`recvmsg`, so a batch saves no system calls there; elsewhere, each batch is one system call.

### Descriptor pitfalls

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
