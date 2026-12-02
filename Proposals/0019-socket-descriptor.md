# Socket Descriptors for Swift System

* Proposal: [SYS-0019](0019-socket-descriptor.md)
* Authors: [Michael Ilseman](https://github.com/milseman), [Karoy Lorentey](https://github.com/lorentey), [Franz Busch](https://github.com/FranzBusch)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: ([pitch, v1](https://forums.swift.org/t/pitch-socketdescriptor/90148))
* Depends on: [SYS-0010](https://github.com/jrflat/swift-system/blob/win32-file-api-proposal-series/Proposals/0010-win32-namespace-and-error.md) ([apple/swift-system#392](https://github.com/apple/swift-system/pull/392))

> [sockets-spec.md](sockets-spec.md) is the source of truth for the API in this proposal and SYS-0020 to SYS-0023; see **The sockets series** below.

#### Revision history

* **v1** Initial version
* **v2**
  * Adds Windows: `SocketDescriptor` stores a `SOCKET`; every constant has a Windows availability; Winsock linkage and startup rules.
  * Adds `SocketError`: `Errno` on Unix, `Win32.SocketError` on Windows.
  * Adds option levels (`OptionLevel`) and one option-name type per level: `SocketOption`, `TCPOption`, `UDPOption`, `IPOption`, `IPv6Option`, `LocalOption`, `MPTCPOption`.
  * Adds the members later pitches need: `MessageFlags.waitForOne`, the message option names (`IPOption.receiveDestinationAddress`, `.receiveInterface`, `.receiveExplicitCongestionNotification`, `IPv6Option.receiveExplicitCongestionNotification`), and the seven Windows lookup error names.
  * Removes `ProtocolID.mptcp` on Android: no Android kernel enables MPTCP.
  * Makes `MessageFlags.endOfRecord` Unix-only, `MessageFlags.noSignal` a member with no effect on Windows, and `MessageFlags.doNotRoute` available on Windows.
  * Makes `OpenOptions.closeOnExec` available on Windows, mapped to `WSA_FLAG_NO_HANDLE_INHERIT`.
  * Notes minimum versions and kernel modules: `vsock` and `noSignal` need macOS 11 on Darwin; `keyManagement` needs a kernel module on FreeBSD and Linux; `receivedDescriptorsCloseOnFork` and `closeOnFork` need FreeBSD 15.0 or OpenBSD 7.8.
  * Records that there is no `invalid` socket constant.
  * Declares `fileDescriptor`, `init(_:)` and `init(unchecked:)` unavailable on Windows, with a message.

## The sockets series

This is the first of five proposals that add sockets to System:

| # | Proposal | Contents | Depends on |
|---|---|---|---|
| 1 | This proposal (Socket Descriptors) | `SocketDescriptor`, its constant types, option levels and names, `SocketError`, and the Windows rules | [SYS-0010](https://github.com/jrflat/swift-system/blob/win32-file-api-proposal-series/Proposals/0010-win32-namespace-and-error.md) (Windows) |
| 2 | [SYS-0020](0020-socket-addresses-and-resolution.md): Socket Addresses and Name Resolution | `SocketAddress` with IPv4, IPv6 and Unix views, IP text forms, name resolution and interface lookup | [SYS-0019](0019-socket-descriptor.md) |
| 3 | [SYS-0021](0021-socket-operations.md): Socket Operations | `open`, `bind`, `listen`, `accept`, `connect`, `send`, `receive`, `shutdown` and the rest, plus non-blocking mode | [SYS-0019](0019-socket-descriptor.md), [SYS-0020](0020-socket-addresses-and-resolution.md) |
| 4 | [SYS-0022](0022-socket-messages.md): Socket Messages | `sendMessage`/`receiveMessage`, vectored I/O, control messages, descriptor passing and batches | [SYS-0019](0019-socket-descriptor.md), [SYS-0020](0020-socket-addresses-and-resolution.md), [SYS-0021](0021-socket-operations.md), [SYS-0023](0023-socket-options.md) |
| 5 | [SYS-0023](0023-socket-options.md): Socket Options | Option get and set per level, plus typed accessors for timeouts, linger, credentials and multicast | [SYS-0019](0019-socket-descriptor.md), [SYS-0020](0020-socket-addresses-and-resolution.md) |

[SYS-0021](0021-socket-operations.md) and [SYS-0023](0023-socket-options.md) are reviewed in parallel.

The full API spec, [sockets-spec.md](sockets-spec.md), is the source of truth for all five; each proposal is a slice of it.

## Introduction

We propose adding support for socket programming to Swift System, allowing systems-level Swift programs to create, configure, and communicate over network and local sockets on Darwin, Linux, Android, FreeBSD, OpenBSD and Windows.

This proposal is the first step: `SocketDescriptor`, nested types for the constants that socket calls take, option levels and option names, and `SocketError`. This revision (v2) adds Windows and the option names.

Later proposals in this series cover addresses and name resolution, socket operations, messages, and socket options (see **The sockets series**).

## Motivation

Socket programming is essential for building networked applications, servers, and systems software. Currently, this functionality is accessed through imported C APIs, which are error-prone and unwieldy, and which are spelled differently in each C library, so cross-platform code repeats itself once per platform.

### More portable constant spellings

This proposal covers the socket types and their constants; socket operations come in later proposals. Even with this subset, we can see potential for cleanup.

[swift-corelibs-foundation plays an import dance](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/Foundation/Port.swift#L103-L134) to define a couple of constants:

```swift
#if canImport(Darwin)
import Darwin
fileprivate let FOUNDATION_SOCK_STREAM = SOCK_STREAM
fileprivate let FOUNDATION_IPPROTO_TCP = IPPROTO_TCP
#endif

#if canImport(Glibc) && !os(OpenBSD) && !os(FreeBSD)
@preconcurrency import Glibc
fileprivate let FOUNDATION_SOCK_STREAM = Int32(SOCK_STREAM.rawValue)
fileprivate let FOUNDATION_IPPROTO_TCP = Int32(IPPROTO_TCP)
#endif

#if canImport(Musl)
@preconcurrency import Musl
fileprivate let FOUNDATION_SOCK_STREAM = Int32(SOCK_STREAM)
fileprivate let FOUNDATION_IPPROTO_TCP = Int32(IPPROTO_TCP)
#endif

#if canImport(Glibc) && (os(OpenBSD) || os(FreeBSD))
@preconcurrency import Glibc
fileprivate let FOUNDATION_SOCK_STREAM = Int32(SOCK_STREAM)
fileprivate let FOUNDATION_IPPROTO_TCP = Int32(IPPROTO_TCP)
fileprivate let INADDR_ANY: in_addr_t = 0
fileprivate let INADDR_LOOPBACK = 0x7f000001
#endif

#if canImport(Android)
@preconcurrency import Android
fileprivate let FOUNDATION_SOCK_STREAM = Int32(Android.SOCK_STREAM)
fileprivate let FOUNDATION_IPPROTO_TCP = Int32(Android.IPPROTO_TCP)
fileprivate let INADDR_ANY: in_addr_t = 0
#endif
```

With this proposal:

```swift
import SystemPackage

fileprivate let FOUNDATION_SOCK_STREAM = SocketDescriptor.ConnectionType.stream.rawValue
fileprivate let FOUNDATION_IPPROTO_TCP = SocketDescriptor.ProtocolID.tcp.rawValue
```

(The `INADDR_ANY` and `INADDR_LOOPBACK` definitions go away with [SYS-0020](0020-socket-addresses-and-resolution.md)'s `SocketAddress.IPv4.Address.any` and `.loopback`.)

[swift-nio defines the socket creation flags](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/Linux.swift#L182-L191) once per C library:

```swift
#if os(Android)
static let SOCK_CLOEXEC = Android.SOCK_CLOEXEC
static let SOCK_NONBLOCK = Android.SOCK_NONBLOCK
#elseif canImport(Musl)
static let SOCK_CLOEXEC = Musl.SOCK_CLOEXEC
static let SOCK_NONBLOCK = Musl.SOCK_NONBLOCK
#else
static let SOCK_CLOEXEC = CInt(bitPattern: Glibc.SOCK_CLOEXEC.rawValue)
static let SOCK_NONBLOCK = CInt(bitPattern: Glibc.SOCK_NONBLOCK.rawValue)
#endif
```

With this proposal:

```swift
static let SOCK_CLOEXEC = SocketDescriptor.OpenOptions.closeOnExec.rawValue
static let SOCK_NONBLOCK = SocketDescriptor.OpenOptions.nonBlocking.rawValue
```

And once the operations in [SYS-0021](0021-socket-operations.md) take these types directly, the use sites improve further, and the `.rawValue`s go away.

### Option names that differ per platform

Some option names aren't imported into Swift at all, or are spelled differently on each platform, so adopters write C shims to get them. On Darwin, `IPV6_RECVPKTINFO` and `IPV6_DONTFRAG` are defined only when `__APPLE_USE_RFC_3542` is set, so the Darwin module doesn't import them. This proposal supplies those values itself.

[swift-nio picks the packet-info option per platform](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/System.swift#L544-L567), through three C shim modules:

```swift
#if canImport(Darwin)
static let IP_RECVPKTINFO: CInt = CNIODarwin.IP_RECVPKTINFO
static let IP_PKTINFO: CInt = CNIODarwin.IP_PKTINFO

static let IPV6_RECVPKTINFO: CInt = CNIODarwin_IPV6_RECVPKTINFO
static let IPV6_PKTINFO: CInt = CNIODarwin_IPV6_PKTINFO
#elseif os(Linux) || os(FreeBSD) || os(Android)
static let IP_RECVPKTINFO: CInt = CInt(CNIOLinux.IP_PKTINFO)
static let IP_PKTINFO: CInt = CInt(CNIOLinux.IP_PKTINFO)

static let IPV6_RECVPKTINFO: CInt = CInt(CNIOLinux.IPV6_RECVPKTINFO)
static let IPV6_PKTINFO: CInt = CInt(CNIOLinux.IPV6_PKTINFO)
#elseif os(OpenBSD)
static let IP_PKTINFO: CInt = CInt(-1)  // Not actually present.

static let IPV6_RECVPKTINFO: CInt = CInt(CNIOOpenBSD.IPV6_RECVPKTINFO)
static let IPV6_PKTINFO: CInt = CInt(CNIOOpenBSD.IPV6_PKTINFO)
#elseif os(Windows)
static let IP_RECVPKTINFO: CInt = CInt(WinSDK.IP_PKTINFO)
static let IP_PKTINFO: CInt = CInt(WinSDK.IP_PKTINFO)

static let IPV6_RECVPKTINFO: CInt = CInt(WinSDK.IPV6_PKTINFO)
static let IPV6_PKTINFO: CInt = CInt(WinSDK.IPV6_PKTINFO)
#endif
```

With this proposal, the option names are:

```swift
#if !os(FreeBSD) && !os(OpenBSD)
static let IP_RECVPKTINFO = SocketDescriptor.IPOption.receivePacketInfo.rawValue
#endif
static let IPV6_RECVPKTINFO = SocketDescriptor.IPv6Option.receivePacketInfo.rawValue
```

FreeBSD and OpenBSD have no IPv4 packet-info option (they use `receiveDestinationAddress` and `receiveInterface` instead), so `IPOption.receivePacketInfo` doesn't exist there. Code that sets it still needs an `#if`, but now the condition says why. (`IP_PKTINFO` and `IPV6_PKTINFO` above are control-message types, which [SYS-0022](0022-socket-messages.md) covers.)

[swift-nio's `ipv6_dontfrag`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOCore/BSDSocketAPI.swift#L473-L487) needs the same shim, and exists only on Darwin and Linux:

```swift
#if canImport(Darwin) || os(Linux)
extension NIOBSDSocket.Option {
    /// Don't fragment outgoing IPv6 packets.
    ///
    /// - Seealso: https://datatracker.ietf.org/doc/html/rfc3542#section-11.2
    @inlinable
    public static var ipv6_dontfrag: NIOBSDSocket.Option {
        #if canImport(Darwin)
        NIOBSDSocket.Option(rawValue: CNIODarwin_IPV6_DONTFRAG)
        #else
        NIOBSDSocket.Option(rawValue: IPV6_DONTFRAG)
        #endif
    }
}
#endif
```

With this proposal, it exists on every platform:

```swift
extension NIOBSDSocket.Option {
    /// Don't fragment outgoing IPv6 packets.
    @inlinable
    public static var ipv6_dontfrag: NIOBSDSocket.Option {
        NIOBSDSocket.Option(rawValue: SocketDescriptor.IPv6Option.doNotFragment.rawValue)
    }
}
```

### Windows

The first version of this pitch left Windows out. [Forum feedback](https://forums.swift.org/t/pitch-socketdescriptor/90148) asked for Windows in the first pitch, because mapping Winsock's types was a major source of friction for swift-nio on Windows. Today, even NIO's shutdown constants have separate Unix and Windows paths, and its shared definitions trap on Windows.

[swift-nio defines the shutdown constants](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/System.swift#L456-L512) once per C library, with stubs that trap on Windows (excerpt; `@usableFromInline` and `UIO_MAXIOV` lines omitted):

```swift
#if canImport(Darwin)
static let SHUT_RD: CInt = CInt(Darwin.SHUT_RD)
static let SHUT_WR: CInt = CInt(Darwin.SHUT_WR)
static let SHUT_RDWR: CInt = CInt(Darwin.SHUT_RDWR)
#elseif os(Linux) || os(FreeBSD) || os(Android) || os(OpenBSD)
#if canImport(Glibc)
static let SHUT_RD: CInt = CInt(Glibc.SHUT_RD)
static let SHUT_WR: CInt = CInt(Glibc.SHUT_WR)
static let SHUT_RDWR: CInt = CInt(Glibc.SHUT_RDWR)
#elseif canImport(Musl)
static let SHUT_RD: CInt = CInt(Musl.SHUT_RD)
static let SHUT_WR: CInt = CInt(Musl.SHUT_WR)
static let SHUT_RDWR: CInt = CInt(Musl.SHUT_RDWR)
#elseif canImport(Android)
static let SHUT_RD: CInt = CInt(Android.SHUT_RD)
static let SHUT_WR: CInt = CInt(Android.SHUT_WR)
static let SHUT_RDWR: CInt = CInt(Android.SHUT_RDWR)
#endif
#else
static var SHUT_RD: Int {
    fatalError("unsupported OS")
}
static var SHUT_WR: Int {
    fatalError("unsupported OS")
}
static var SHUT_RDWR: Int {
    fatalError("unsupported OS")
}
#endif
```

Then it maps its `Shutdown` enum to C twice, [for Unix](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BSDSocketAPIPosix.swift#L21-L32):

```swift
extension Shutdown {
    internal var cValue: CInt {
        switch self {
        case .RD:
            return CInt(Posix.SHUT_RD)
        case .WR:
            return CInt(Posix.SHUT_WR)
        case .RDWR:
            return CInt(Posix.SHUT_RDWR)
        }
    }
}
```

and [for Windows](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BSDSocketAPIWindows.swift#L177-L188):

```swift
extension Shutdown {
    internal var cValue: CInt {
        switch self {
        case .RD:
            return WinSDK.SD_RECEIVE
        case .WR:
            return WinSDK.SD_SEND
        case .RDWR:
            return WinSDK.SD_BOTH
        }
    }
}
```

With this proposal, all of that is one mapping, on every platform:

```swift
extension Shutdown {
    internal var cValue: CInt {
        switch self {
        case .RD: SocketDescriptor.ShutdownKind.read.rawValue
        case .WR: SocketDescriptor.ShutdownKind.write.rawValue
        case .RDWR: SocketDescriptor.ShutdownKind.readWrite.rawValue
        }
    }
}
```

Once [SYS-0021](0021-socket-operations.md)'s `shutdown(_:)` takes a `ShutdownKind` directly, this mapping goes away entirely.

### Checking that a descriptor is a socket

One operation that we do pitch here is testing whether a file descriptor is a socket (on Unix; a Windows `SOCKET` isn't a C runtime file descriptor).

Today, System can tell whether a file descriptor refers to a socket, using `stat` ([SYS-0006](https://github.com/apple/swift-system/blob/main/Proposals/0006-system-stat.md)):

```swift
guard try fd.stat().type == .socket else { throw Errno.notSocket }
// `fd` is still a `FileDescriptor`; nothing in its type says it's a socket
```

With this proposal, the check produces a value whose type says it's a socket:

```swift
let socket = try SocketDescriptor(fd)   // throws Errno.notSocket or Errno.badFileDescriptor
```

## Proposed solution

We introduce `SocketDescriptor`, a descriptor type that is known to refer to a socket, and six nested types for the constants that socket calls take: `Domain`, `ConnectionType` and `ProtocolID` (the arguments to `socket()`), `OpenOptions` (flags applied when a socket is created or accepted), `MessageFlags` (flags for sending and receiving) and `ShutdownKind` (the argument to `shutdown()`).

We also introduce `OptionLevel` and one option-name type per level (`SocketOption`, `TCPOption`, `UDPOption`, `IPOption`, `IPv6Option`, `LocalOption` and `MPTCPOption`), and `SocketError`, the error that socket calls throw: `Errno` on Unix and `Win32.SocketError` on Windows.

Socket operations, addresses, option get and set, and messages come in the later proposals of this series.

## Detailed design

See the **Appendix** for a table of Swift API to C mappings.

- All API is `@_alwaysEmitIntoClient`, except `SocketDescriptor.init(_:)` and the `description` properties, which follow `FileDescriptor`.
- New API is `@available(System 199, *)` until a release is assigned.
- Every constant and option-name type is a `@frozen` struct with a `CInt` raw value on every platform, Windows included, nested in `SocketDescriptor`.

### `SocketDescriptor`

> TODO (prose): the doc comment says that a `SocketDescriptor` is an unmanaged reference to a socket, which whoever owns it must close.

```swift
/// A socket descriptor.
///
/// A `SocketDescriptor` is a type-safe wrapper around an operating system
/// socket handle.
///
/// Unlike `FileDescriptor`, a `SocketDescriptor` explicitly represents a
/// socket rather than a general file descriptor.
@frozen
public struct SocketDescriptor: RawRepresentable, Sendable, Hashable, Codable {
  #if os(Windows)
  /// The raw Winsock socket handle.
  public let rawValue: SOCKET

  /// Creates a strongly-typed socket descriptor from a raw Winsock socket handle.
  public init(rawValue: SOCKET)
  #else
  /// The raw C socket handle.
  public let rawValue: CInt

  /// Creates a strongly-typed socket descriptor from a raw C socket handle.
  public init(rawValue: CInt)
  #endif

  /// The file descriptor for this socket.
  @available(Windows, unavailable, message: "A SOCKET is not a C runtime file descriptor; use SocketDescriptor's own operations.")
  public var fileDescriptor: FileDescriptor { get }

  /// Creates a socket descriptor from a file descriptor, verifying that the
  /// file descriptor refers to a socket.
  ///
  /// If `fd` is open but doesn't refer to a socket, this initializer throws
  /// `Errno.notSocket`. If `fd` isn't open, it throws `Errno.badFileDescriptor`.
  ///
  /// The corresponding C function is `getsockopt` with the `SO_TYPE` option.
  @available(Windows, unavailable, message: "A SOCKET is not a C runtime file descriptor; use SocketDescriptor's own operations.")
  public init(_ fd: FileDescriptor) throws(Errno)

  /// Creates a socket descriptor from a file descriptor without verification.
  ///
  /// This initializer does not verify that the file descriptor actually
  /// refers to a socket.
  @available(Windows, unavailable, message: "A SOCKET is not a C runtime file descriptor; use SocketDescriptor's own operations.")
  public init(unchecked fd: FileDescriptor)
}
```

There is no `invalid` constant (see **Alternatives considered**).

### `Domain`

```swift
extension SocketDescriptor {
  /// Communications domain, identifying the protocol family.
  @frozen
  public struct Domain: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Unspecified domain.
    ///
    /// The corresponding C constants are `AF_UNSPEC` and `PF_UNSPEC`.
    public static var unspecified: Domain { get }

    /// Local (Unix domain) communication.
    ///
    /// The corresponding C constants are `AF_LOCAL` and `PF_LOCAL`
    /// (`AF_UNIX` on Windows).
    public static var local: Domain { get }

    /// Local (Unix domain) communication; the same value as `local`.
    ///
    /// The corresponding C constants are `AF_UNIX` and `PF_UNIX`.
    public static var unix: Domain { get }

    /// Internet Protocol version 4.
    ///
    /// The corresponding C constants are `AF_INET` and `PF_INET`.
    public static var ipv4: Domain { get }

    /// Internet Protocol version 6.
    ///
    /// The corresponding C constants are `AF_INET6` and `PF_INET6`.
    public static var ipv6: Domain { get }

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD) || os(OpenBSD)
    /// Internal routing protocol.
    ///
    /// The corresponding C constants are `AF_ROUTE` and `PF_ROUTE`.
    public static var routing: Domain { get }
    #endif

    #if !os(Windows)
    /// Internal key-management function.
    ///
    /// The corresponding C constant is `PF_KEY`.
    public static var keyManagement: Domain { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android)
    /// Communication between a virtual machine and its host.
    /// Available on macOS 11 and later.
    ///
    /// The corresponding C constants are `AF_VSOCK` and `PF_VSOCK`.
    public static var vsock: Domain { get }
    #endif

    #if os(Linux) || os(Android)
    /// Raw packets at the device-driver level.
    ///
    /// The corresponding C constants are `AF_PACKET` and `PF_PACKET`.
    public static var packet: Domain { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN
    /// Kernel event and kernel control messages.
    ///
    /// The corresponding C constants are `AF_SYSTEM` and `PF_SYSTEM`.
    public static var system: Domain { get }

    /// Raw access to network device.
    ///
    /// The corresponding C constants are `AF_NDRV` and `PF_NDRV`.
    public static var networkDevice: Domain { get }
    #endif
  }
}
```

### `ConnectionType`

```swift
extension SocketDescriptor {
  /// The socket type, specifying the semantics of communication.
  @frozen
  public struct ConnectionType: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Sequenced, reliable, two-way, connection-based byte streams.
    ///
    /// The corresponding C constant is `SOCK_STREAM`.
    public static var stream: ConnectionType { get }

    /// Connectionless, unreliable datagrams of a fixed maximum length.
    ///
    /// The corresponding C constant is `SOCK_DGRAM`.
    public static var datagram: ConnectionType { get }

    /// Raw network protocol access.
    ///
    /// The corresponding C constant is `SOCK_RAW`.
    public static var raw: ConnectionType { get }

    #if os(Linux) || os(Android)
    /// Reliably-delivered message.
    ///
    /// The corresponding C constant is `SOCK_RDM`.
    public static var reliablyDeliveredMessage: ConnectionType { get }
    #endif

    #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
    /// Sequenced packet stream.
    ///
    /// The corresponding C constant is `SOCK_SEQPACKET`.
    public static var sequencedPacketStream: ConnectionType { get }
    #endif
  }
}
```

### `ProtocolID`

```swift
extension SocketDescriptor {
  /// Identifies a particular protocol to use for communication.
  @frozen
  public struct ProtocolID: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Default protocol for the domain and socket type; the same value as `ip`.
    public static var `default`: ProtocolID { get }

    /// Internet Protocol (IP).
    ///
    /// The corresponding C constant is `IPPROTO_IP`.
    public static var ip: ProtocolID { get }

    /// IPv4 encapsulation.
    ///
    /// The corresponding C constant is `IPPROTO_IPV4`, or `IPPROTO_IPIP` on
    /// Linux and Android.
    public static var ipv4: ProtocolID { get }

    /// IPv6 header.
    ///
    /// The corresponding C constant is `IPPROTO_IPV6`.
    public static var ipv6: ProtocolID { get }

    /// Internet Control Message Protocol.
    ///
    /// The corresponding C constant is `IPPROTO_ICMP`.
    public static var icmp: ProtocolID { get }

    /// Transmission Control Protocol (TCP).
    ///
    /// The corresponding C constant is `IPPROTO_TCP`.
    public static var tcp: ProtocolID { get }

    /// User Datagram Protocol (UDP).
    ///
    /// The corresponding C constant is `IPPROTO_UDP`.
    public static var udp: ProtocolID { get }

    /// Raw IP packet.
    ///
    /// The corresponding C constant is `IPPROTO_RAW`.
    public static var raw: ProtocolID { get }

    #if os(Linux)
    /// Multipath TCP.
    ///
    /// The corresponding C constant is `IPPROTO_MPTCP`.
    public static var mptcp: ProtocolID { get }
    #endif
  }
}
```

### `MessageFlags`

```swift
extension SocketDescriptor {
  /// Flags for send and receive operations.
  @frozen
  public struct MessageFlags: OptionSet, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Process out-of-band data.
    ///
    /// The corresponding C constant is `MSG_OOB`.
    public static var outOfBand: MessageFlags { get }

    #if !os(OpenBSD)
    /// Bypass routing, use direct interface.
    ///
    /// The corresponding C constant is `MSG_DONTROUTE`.
    public static var doNotRoute: MessageFlags { get }
    #endif

    /// Peek at incoming message without removing it.
    ///
    /// The corresponding C constant is `MSG_PEEK`.
    public static var peek: MessageFlags { get }

    /// Wait for full request or error.
    ///
    /// The corresponding C constant is `MSG_WAITALL`.
    public static var waitForAll: MessageFlags { get }

    #if !os(Windows)
    /// End-of-record marker.
    ///
    /// The corresponding C constant is `MSG_EOR`.
    public static var endOfRecord: MessageFlags { get }
    #endif

    /// Data was truncated.
    ///
    /// The corresponding C constant is `MSG_TRUNC`.
    public static var dataTruncated: MessageFlags { get }

    /// Control data was truncated.
    ///
    /// The corresponding C constant is `MSG_CTRUNC`.
    public static var controlTruncated: MessageFlags { get }

    /// Do not generate `SIGPIPE` on broken pipe; the operation fails with
    /// `Errno.brokenPipe` instead. Darwin: macOS 11 and iOS 14 and later;
    /// earlier kernels ignore it and still raise `SIGPIPE`. On Windows, which
    /// raises no signal, the value is 0 and the flag has no effect.
    ///
    /// The corresponding C constant is `MSG_NOSIGNAL`.
    public static var noSignal: MessageFlags { get }

    #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
    /// Set close-on-exec on file descriptors received in ancillary data.
    ///
    /// The corresponding C constant is `MSG_CMSG_CLOEXEC`.
    public static var receivedDescriptorsCloseOnExec: MessageFlags { get }
    #endif

    #if os(FreeBSD) || os(OpenBSD)
    /// Set close-on-fork on file descriptors received in ancillary data.
    /// FreeBSD 15.0 and OpenBSD 7.8 and later.
    ///
    /// The corresponding C constant is `MSG_CMSG_CLOFORK`.
    public static var receivedDescriptorsCloseOnFork: MessageFlags { get }
    #endif

    #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
    /// Return from a blocking batch receive after the first message.
    ///
    /// The corresponding C constant is `MSG_WAITFORONE`.
    public static var waitForOne: MessageFlags { get }
    #endif
  }
}
```

### `ShutdownKind`

```swift
extension SocketDescriptor {
  /// Specifies which parts of a full-duplex connection to shut down.
  @frozen
  public struct ShutdownKind: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Disallow further receives.
    ///
    /// The corresponding C constant is `SHUT_RD` (`SD_RECEIVE` on Windows).
    public static var read: ShutdownKind { get }

    /// Disallow further sends.
    ///
    /// The corresponding C constant is `SHUT_WR` (`SD_SEND` on Windows).
    public static var write: ShutdownKind { get }

    /// Disallow further sends and receives.
    ///
    /// The corresponding C constant is `SHUT_RDWR` (`SD_BOTH` on Windows).
    public static var readWrite: ShutdownKind { get }
  }
}
```

### `OpenOptions`

```swift
extension SocketDescriptor {
  /// Options that specify behavior for a newly created or accepted socket,
  /// applied atomically when the socket is created or accepted.
  @frozen
  public struct OpenOptions: OptionSet, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    #if !SYSTEM_PACKAGE_DARWIN && !os(Windows)
    /// Indicates that all subsequent input and output operations on the
    /// socket will be nonblocking.
    ///
    /// The corresponding C constant is `SOCK_NONBLOCK`.
    public static var nonBlocking: OpenOptions { get }
    #endif

    #if !SYSTEM_PACKAGE_DARWIN
    /// Indicates that executing a program closes the socket. On Windows,
    /// child processes don't inherit the socket.
    ///
    /// The corresponding C constant is `SOCK_CLOEXEC` (Windows:
    /// `WSA_FLAG_NO_HANDLE_INHERIT`).
    public static var closeOnExec: OpenOptions { get }
    #endif

    #if os(FreeBSD) || os(OpenBSD)
    /// Indicates that forking a program closes the socket.
    /// FreeBSD 15.0 and OpenBSD 7.8 and later.
    ///
    /// The corresponding C constant is `SOCK_CLOFORK`.
    public static var closeOnFork: OpenOptions { get }
    #endif
  }
}
```

The type exists on every platform. It has no members on Darwin, and only `closeOnExec` on Windows. Darwin's empty set is checked through macOS 26 only: macOS 27 added `dup3` and `pipe2`, and whether its SDK also has `SOCK_CLOEXEC`, `SOCK_NONBLOCK`, `SOCK_CLOFORK` and `MSG_CMSG_CLOEXEC` is unverified. If it does, Darwin gets those members from macOS 27, as `PipeOptions` did.

> Note: `closeOnExec` on Windows is for review by Windows experts. Also for them: should `open` with no `options:` be non-inheritable on Windows, as released `FileDescriptor.pipe()` is and as Rust's std always does? Until then, `[]` means inheritable.

### `OptionLevel`

```swift
extension SocketDescriptor {
  /// The protocol level at which a socket option is defined.
  @frozen
  public struct OptionLevel: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Socket-level options.
    ///
    /// The corresponding C constant is `SOL_SOCKET`.
    public static var socket: OptionLevel { get }

    /// IPv4 protocol options.
    ///
    /// The corresponding C constant is `IPPROTO_IP`.
    public static var ip: OptionLevel { get }

    /// IPv6 protocol options.
    ///
    /// The corresponding C constant is `IPPROTO_IPV6`.
    public static var ipv6: OptionLevel { get }

    /// TCP protocol options.
    ///
    /// The corresponding C constant is `IPPROTO_TCP`.
    public static var tcp: OptionLevel { get }

    /// UDP protocol options.
    ///
    /// The corresponding C constant is `IPPROTO_UDP`.
    public static var udp: OptionLevel { get }

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD)
    /// Local (Unix domain) socket options; the same value as `ip`.
    ///
    /// The corresponding C constant is `SOL_LOCAL`.
    public static var local: OptionLevel { get }
    #endif

    #if os(Linux) && !canImport(Musl)  // glibc only: musl doesn't define SOL_MPTCP
    /// Multipath TCP options.
    ///
    /// The corresponding C constant is `SOL_MPTCP`.
    public static var mptcp: OptionLevel { get }
    #endif
  }
}
```

### Option names

Option names are unique only within a level, so there is one name type per level. Each type implies its level.

The option-name types have the same conformances as the constant types. Each exists where its option level does: `LocalOption` on Darwin and FreeBSD, `MPTCPOption` on Linux with glibc, and the rest everywhere. This follows released System, which compiles platform-specific types such as `FileFlags`, `Mach` and `IORing` only where they apply. `OpenOptions` is different: it exists everywhere, because `open` and `accept` take it on every platform.

#### `SocketOption`

```swift
extension SocketDescriptor {
  /// Socket-level option names.
  @frozen
  public struct SocketOption: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Enable debugging.
    ///
    /// The corresponding C constant is `SO_DEBUG`.
    public static var debug: SocketOption { get }

    /// Allow local address reuse.
    ///
    /// The corresponding C constant is `SO_REUSEADDR`.
    public static var reuseAddress: SocketOption { get }

    #if !os(Windows)
    /// Allow local port reuse.
    ///
    /// The corresponding C constant is `SO_REUSEPORT`.
    public static var reusePort: SocketOption { get }
    #endif

    #if os(Windows)
    /// Prevent other sockets from binding the same address and port.
    ///
    /// The corresponding C constant is `SO_EXCLUSIVEADDRUSE`.
    public static var exclusiveAddressUse: SocketOption { get }
    #endif

    /// Keep connections alive.
    ///
    /// The corresponding C constant is `SO_KEEPALIVE`.
    public static var keepAlive: SocketOption { get }

    #if !os(Windows)
    /// Bypass routing, use direct interface.
    ///
    /// The corresponding C constant is `SO_DONTROUTE`.
    public static var doNotRoute: SocketOption { get }
    #endif

    /// Linger on close if data present.
    ///
    /// The corresponding C constant is `SO_LINGER`.
    public static var linger: SocketOption { get }

    /// Permit sending of broadcast messages.
    ///
    /// The corresponding C constant is `SO_BROADCAST`.
    public static var broadcast: SocketOption { get }

    /// Send buffer size.
    ///
    /// The corresponding C constant is `SO_SNDBUF`.
    public static var sendBufferSize: SocketOption { get }

    /// Receive buffer size.
    ///
    /// The corresponding C constant is `SO_RCVBUF`.
    public static var receiveBufferSize: SocketOption { get }

    #if !os(Windows)
    /// Send low water mark.
    ///
    /// The corresponding C constant is `SO_SNDLOWAT`.
    public static var sendLowWaterMark: SocketOption { get }

    /// Receive low water mark.
    ///
    /// The corresponding C constant is `SO_RCVLOWAT`.
    public static var receiveLowWaterMark: SocketOption { get }
    #endif

    /// Send timeout.
    ///
    /// The corresponding C constant is `SO_SNDTIMEO`.
    public static var sendTimeout: SocketOption { get }

    /// Receive timeout.
    ///
    /// The corresponding C constant is `SO_RCVTIMEO`.
    public static var receiveTimeout: SocketOption { get }

    /// Get and clear the pending socket error.
    ///
    /// The corresponding C constant is `SO_ERROR`.
    public static var error: SocketOption { get }

    /// Get socket type.
    ///
    /// The corresponding C constant is `SO_TYPE`.
    public static var type: SocketOption { get }

    /// Whether the socket is listening for connections.
    ///
    /// The corresponding C constant is `SO_ACCEPTCONN`.
    public static var acceptsConnections: SocketOption { get }

    /// Leave received out-of-band data inline.
    ///
    /// The corresponding C constant is `SO_OOBINLINE`.
    public static var outOfBandInline: SocketOption { get }

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD)
    /// Do not generate `SIGPIPE` on broken pipe.
    ///
    /// The corresponding C constant is `SO_NOSIGPIPE`.
    public static var noSigPipe: SocketOption { get }
    #endif

    #if os(Linux) || os(Android) || os(OpenBSD)
    /// Credentials of the connected peer.
    ///
    /// The corresponding C constant is `SO_PEERCRED`.
    public static var peerCredentials: SocketOption { get }
    #endif

    #if !os(Windows)
    /// Enable receive timestamps as control messages.
    ///
    /// The corresponding C constant is `SO_TIMESTAMP`.
    public static var timestamp: SocketOption { get }
    #endif
  }
}
```

#### `TCPOption`

```swift
extension SocketDescriptor {
  /// TCP-level option names.
  @frozen
  public struct TCPOption: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Disable the Nagle algorithm.
    ///
    /// The corresponding C constant is `TCP_NODELAY`.
    public static var noDelay: TCPOption { get }

    #if !os(Windows)
    /// Maximum segment size.
    ///
    /// The corresponding C constant is `TCP_MAXSEG`.
    public static var maxSegmentSize: TCPOption { get }
    #endif

    #if !os(OpenBSD)
    /// Idle time before keepalive probes, in seconds.
    ///
    /// The corresponding C constant is `TCP_KEEPALIVE` on Darwin and
    /// `TCP_KEEPIDLE` elsewhere.
    public static var keepAliveIdle: TCPOption { get }

    /// Interval between keepalive probes, in seconds.
    ///
    /// The corresponding C constant is `TCP_KEEPINTVL`.
    public static var keepAliveInterval: TCPOption { get }

    /// Number of keepalive probes before the connection is dropped.
    ///
    /// The corresponding C constant is `TCP_KEEPCNT`.
    public static var keepAliveCount: TCPOption { get }
    #endif

    #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
    /// Connection information.
    ///
    /// The corresponding C constant is `TCP_INFO`.
    public static var info: TCPOption { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN
    /// Connection information.
    ///
    /// The corresponding C constant is `TCP_CONNECTION_INFO`.
    public static var connectionInfo: TCPOption { get }
    #endif
  }
}
```

#### `UDPOption`

```swift
extension SocketDescriptor {
  /// UDP-level option names.
  @frozen
  public struct UDPOption: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    #if os(Linux) || os(Android)
    /// Segment size for UDP segmentation offload on send.
    ///
    /// The corresponding C constant is `UDP_SEGMENT`.
    public static var segmentSize: UDPOption { get }

    /// Enable UDP receive offload (coalescing).
    ///
    /// The corresponding C constant is `UDP_GRO`.
    public static var receiveOffload: UDPOption { get }
    #endif
  }
}
```

#### `IPOption`

```swift
extension SocketDescriptor {
  /// IPv4-level option names.
  @frozen
  public struct IPOption: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// The application supplies the IP header (raw sockets only).
    ///
    /// The corresponding C constant is `IP_HDRINCL`.
    public static var headerIncluded: IPOption { get }

    /// Outgoing interface for multicast.
    ///
    /// The corresponding C constant is `IP_MULTICAST_IF`.
    public static var multicastInterface: IPOption { get }

    /// Time to live for outgoing multicast.
    ///
    /// The corresponding C constant is `IP_MULTICAST_TTL`.
    public static var multicastTimeToLive: IPOption { get }

    /// Loop back outgoing multicast.
    ///
    /// The corresponding C constant is `IP_MULTICAST_LOOP`.
    public static var multicastLoop: IPOption { get }

    /// Join a multicast group.
    ///
    /// The corresponding C constant is `IP_ADD_MEMBERSHIP`.
    public static var addMembership: IPOption { get }

    /// Leave a multicast group.
    ///
    /// The corresponding C constant is `IP_DROP_MEMBERSHIP`.
    public static var dropMembership: IPOption { get }

    #if !os(OpenBSD)
    /// Receive the type-of-service byte as a control message.
    ///
    /// The corresponding C constant is `IP_RECVTOS`.
    public static var receiveTypeOfService: IPOption { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(Linux) || os(Android) || os(Windows)
    /// Receive packet information as a control message.
    ///
    /// The corresponding C constant is `IP_RECVPKTINFO` on Darwin and
    /// `IP_PKTINFO` on Linux, Android and Windows.
    public static var receivePacketInfo: IPOption { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD) || os(Windows)
    /// Set the Don't Fragment bit on outgoing packets.
    ///
    /// The corresponding C constant is `IP_DONTFRAG`, or `IP_DONTFRAGMENT`
    /// on Windows.
    public static var doNotFragment: IPOption { get }
    #endif

    #if os(Linux) || os(Android) || os(Windows)
    /// Path MTU discovery mode.
    ///
    /// The corresponding C constant is `IP_MTU_DISCOVER`.
    public static var mtuDiscover: IPOption { get }
    #endif

    #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD) || os(OpenBSD)
    /// Receive the destination address as a control message.
    ///
    /// The corresponding C constant is `IP_RECVDSTADDR`.
    public static var receiveDestinationAddress: IPOption { get }

    /// Receive the incoming interface as a control message.
    ///
    /// The corresponding C constant is `IP_RECVIF`.
    public static var receiveInterface: IPOption { get }
    #endif

    #if os(Windows)
    /// Receive the ECN bits as a control message.
    ///
    /// The corresponding C constant is `IP_RECVECN`.
    public static var receiveExplicitCongestionNotification: IPOption { get }
    #endif
  }
}
```

#### `IPv6Option`

```swift
extension SocketDescriptor {
  /// IPv6-level option names.
  @frozen
  public struct IPv6Option: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Restrict the socket to IPv6 only.
    ///
    /// The corresponding C constant is `IPV6_V6ONLY`.
    public static var v6Only: IPv6Option { get }

    /// Hop limit for outgoing unicast packets.
    ///
    /// The corresponding C constant is `IPV6_UNICAST_HOPS`.
    public static var unicastHops: IPv6Option { get }

    /// Outgoing interface for multicast.
    ///
    /// The corresponding C constant is `IPV6_MULTICAST_IF`.
    public static var multicastInterface: IPv6Option { get }

    /// Hop limit for outgoing multicast.
    ///
    /// The corresponding C constant is `IPV6_MULTICAST_HOPS`.
    public static var multicastHops: IPv6Option { get }

    /// Loop back outgoing multicast.
    ///
    /// The corresponding C constant is `IPV6_MULTICAST_LOOP`.
    public static var multicastLoop: IPv6Option { get }

    /// Join a multicast group.
    ///
    /// The corresponding C constant is `IPV6_JOIN_GROUP`.
    public static var joinGroup: IPv6Option { get }

    /// Leave a multicast group.
    ///
    /// The corresponding C constant is `IPV6_LEAVE_GROUP`.
    public static var leaveGroup: IPv6Option { get }

    /// Receive the traffic class as a control message.
    ///
    /// The corresponding C constant is `IPV6_RECVTCLASS`.
    public static var receiveTrafficClass: IPv6Option { get }

    /// Receive packet information as a control message.
    ///
    /// The corresponding C constant is `IPV6_RECVPKTINFO`, or `IPV6_PKTINFO`
    /// on Windows.
    public static var receivePacketInfo: IPv6Option { get }

    /// Do not fragment outgoing packets.
    ///
    /// The corresponding C constant is `IPV6_DONTFRAG`.
    public static var doNotFragment: IPv6Option { get }

    #if os(Linux) || os(Android) || os(Windows)
    /// Path MTU discovery mode.
    ///
    /// The corresponding C constant is `IPV6_MTU_DISCOVER`.
    public static var mtuDiscover: IPv6Option { get }
    #endif

    #if os(Windows)
    /// Receive the ECN bits as a control message.
    ///
    /// The corresponding C constant is `IPV6_RECVECN`.
    public static var receiveExplicitCongestionNotification: IPv6Option { get }
    #endif
  }
}
```

#### `LocalOption`

```swift
extension SocketDescriptor {
  #if SYSTEM_PACKAGE_DARWIN || os(FreeBSD)
  /// Local (Unix domain) option names.
  @frozen
  public struct LocalOption: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Credentials of the connected peer.
    ///
    /// The corresponding C constant is `LOCAL_PEERCRED`.
    public static var peerCredentials: LocalOption { get }

    #if SYSTEM_PACKAGE_DARWIN
    /// Effective process ID of the connected peer.
    ///
    /// The corresponding C constant is `LOCAL_PEEREPID`.
    public static var peerEffectiveProcessID: LocalOption { get }
    #endif
  }
  #endif
}
```

#### `MPTCPOption`

```swift
extension SocketDescriptor {
  #if os(Linux) && !canImport(Musl)  // glibc only: musl doesn't define SOL_MPTCP
  /// Multipath TCP option names.
  @frozen
  public struct MPTCPOption: RawRepresentable, Sendable, Hashable, Codable {
    public var rawValue: CInt
    public init(rawValue: CInt)

    /// Multipath TCP connection information.
    ///
    /// The corresponding C constant is `MPTCP_INFO`.
    public static var info: MPTCPOption { get }
  }
  #endif
}
```

### `SocketError`

```swift
#if os(Windows)
public typealias SocketError = Win32.SocketError
#else
public typealias SocketError = Errno
#endif
```

```swift
#if os(Windows)
extension Win32 {
  /// A Winsock error code.
  @frozen
  public struct SocketError: RawRepresentable, Error, Sendable, Hashable, Codable,
                             CustomStringConvertible, CustomDebugStringConvertible {
    /// The value `WSAGetLastError` returned, unchanged.
    public let rawValue: CInt
    public init(rawValue: CInt)

    /// Converts the bit pattern of a Win32 error code.
    public init(_ error: Win32Error)

    /// The system's message for this error.
    ///
    /// The corresponding C function is `FormatMessageW`.
    public var description: String { get }

    /// The C constant name and value, for example
    /// `WSAECONNRESET (10054, 0x2746)`.
    public var debugDescription: String { get }

    public static func ~= (lhs: Self, rhs: any Error) -> Bool
  }
}

extension Win32Error {
  /// Converts the bit pattern of a Winsock error code.
  public init(_ error: Win32.SocketError)
}
#else
// Win32.SocketError is an unavailable stub here, following SYS-0010's pattern.
#endif
```

Each named `WSAE*` code takes the name `Errno` uses for the same BSD code. Every member of `Win32.SocketError` and its extensions is `@_alwaysEmitIntoClient`, as `Errno`'s are, except `description` and `debugDescription`, which follow `Errno`'s.

```swift
#if os(Windows)
extension Win32.SocketError {
  /// The corresponding C constant is `WSAEINTR`.
  /// Microsoft: a blocking call was canceled by `WSACancelBlockingCall`.
  public static var interrupted: Self { get }
  /// The corresponding C constant is `WSAEBADF`.
  public static var badFileDescriptor: Self { get }
  /// The corresponding C constant is `WSAEACCES`.
  public static var permissionDenied: Self { get }
  /// The corresponding C constant is `WSAEFAULT`.
  public static var badAddress: Self { get }
  /// The corresponding C constant is `WSAEINVAL`.
  public static var invalidArgument: Self { get }
  /// The corresponding C constant is `WSAEMFILE`.
  public static var tooManyOpenFiles: Self { get }
  /// The corresponding C constant is `WSAEWOULDBLOCK`.
  public static var wouldBlock: Self { get }
  /// The corresponding C constant is `WSAEINPROGRESS`.
  public static var nowInProgress: Self { get }
  /// The corresponding C constant is `WSAEALREADY`.
  public static var alreadyInProcess: Self { get }
  /// The corresponding C constant is `WSAENOTSOCK`.
  public static var notSocket: Self { get }
  /// The corresponding C constant is `WSAEDESTADDRREQ`.
  public static var addressRequired: Self { get }
  /// The corresponding C constant is `WSAEMSGSIZE`.
  public static var messageTooLong: Self { get }
  /// The corresponding C constant is `WSAEPROTOTYPE`.
  public static var protocolWrongTypeForSocket: Self { get }
  /// The corresponding C constant is `WSAENOPROTOOPT`.
  public static var protocolNotAvailable: Self { get }
  /// The corresponding C constant is `WSAEPROTONOSUPPORT`.
  public static var protocolNotSupported: Self { get }
  /// The corresponding C constant is `WSAESOCKTNOSUPPORT`.
  public static var socketTypeNotSupported: Self { get }
  /// The corresponding C constant is `WSAEOPNOTSUPP`.
  public static var notSupportedOnSocket: Self { get }
  /// The corresponding C constant is `WSAEPFNOSUPPORT`.
  public static var protocolFamilyNotSupported: Self { get }
  /// The corresponding C constant is `WSAEAFNOSUPPORT`.
  public static var addressFamilyNotSupported: Self { get }
  /// The corresponding C constant is `WSAEADDRINUSE`.
  public static var addressInUse: Self { get }
  /// The corresponding C constant is `WSAEADDRNOTAVAIL`.
  public static var addressNotAvailable: Self { get }
  /// The corresponding C constant is `WSAENETDOWN`.
  public static var networkDown: Self { get }
  /// The corresponding C constant is `WSAENETUNREACH`.
  public static var networkUnreachable: Self { get }
  /// The corresponding C constant is `WSAENETRESET`.
  public static var networkReset: Self { get }
  /// The corresponding C constant is `WSAECONNABORTED`.
  public static var connectionAbort: Self { get }
  /// The corresponding C constant is `WSAECONNRESET`.
  public static var connectionReset: Self { get }
  /// The corresponding C constant is `WSAENOBUFS`.
  public static var noBufferSpace: Self { get }
  /// The corresponding C constant is `WSAEISCONN`.
  public static var socketIsConnected: Self { get }
  /// The corresponding C constant is `WSAENOTCONN`.
  public static var socketNotConnected: Self { get }
  /// The corresponding C constant is `WSAESHUTDOWN`.
  public static var socketShutdown: Self { get }
  /// The corresponding C constant is `WSAETOOMANYREFS`.
  public static var tooManyReferences: Self { get }
  /// The corresponding C constant is `WSAETIMEDOUT`.
  public static var timedOut: Self { get }
  /// The corresponding C constant is `WSAECONNREFUSED`.
  public static var connectionRefused: Self { get }
  /// The corresponding C constant is `WSAELOOP`.
  /// Microsoft: "Cannot translate name".
  public static var tooManySymbolicLinkLevels: Self { get }
  /// The corresponding C constant is `WSAENAMETOOLONG`.
  /// Microsoft: "A name component or a name was too long".
  public static var fileNameTooLong: Self { get }
  /// The corresponding C constant is `WSAEHOSTDOWN`.
  public static var hostIsDown: Self { get }
  /// The corresponding C constant is `WSAEHOSTUNREACH`.
  public static var noRouteToHost: Self { get }
  /// The corresponding C constant is `WSAENOTEMPTY`.
  public static var directoryNotEmpty: Self { get }
  /// The corresponding C constant is `WSAEPROCLIM`.
  /// Microsoft: too many applications are using Winsock.
  public static var tooManyProcesses: Self { get }
  /// The corresponding C constant is `WSAEUSERS`.
  public static var tooManyUsers: Self { get }
  /// The corresponding C constant is `WSAEDQUOT`.
  public static var diskQuotaExceeded: Self { get }
  /// The corresponding C constant is `WSAESTALE`.
  /// Microsoft: "Stale file handle reference".
  public static var staleNFSFileHandle: Self { get }
  /// The corresponding C constant is `WSAEREMOTE`.
  /// Microsoft: "Item is remote".
  public static var tooManyRemoteLevels: Self { get }

  // Windows-only startup codes (names: Open question 3)

  /// The corresponding C constant is `WSASYSNOTREADY`.
  public static var networkSubsystemNotReady: Self { get }
  /// The corresponding C constant is `WSAVERNOTSUPPORTED`.
  public static var versionNotSupported: Self { get }
  /// The corresponding C constant is `WSANOTINITIALISED`.
  public static var notInitialized: Self { get }

  // Address lookup codes, used by SYS-0020's name resolution

  /// The corresponding C constant is `WSATRY_AGAIN` (`EAI_AGAIN`).
  public static var temporaryFailure: Self { get }
  /// The corresponding C constant is `WSAEINVAL` (`EAI_BADFLAGS`); the same
  /// value as `invalidArgument`.
  public static var invalidFlags: Self { get }
  /// The corresponding C constant is `WSANO_RECOVERY` (`EAI_FAIL`).
  public static var nonRecoverableFailure: Self { get }
  /// The corresponding C constant is `WSA_NOT_ENOUGH_MEMORY` (`EAI_MEMORY`).
  public static var noMemory: Self { get }
  /// The corresponding C constant is `WSANO_DATA`.
  public static var noAddress: Self { get }
  /// The corresponding C constant is `WSAHOST_NOT_FOUND` (`EAI_NONAME`).
  public static var unknownName: Self { get }
  /// The corresponding C constant is `WSATYPE_NOT_FOUND` (`EAI_SERVICE`).
  public static var serviceNotSupported: Self { get }
}
#endif
```

- Other Windows-only codes are reachable through `rawValue` (listed in the Appendix, **Known constants not included**).
- Conversions between `Win32.SocketError` and `Win32Error` are bit-pattern conversions, because a value-preserving conversion between `CInt` and `DWORD` would trap at or above `0x80000000`.

### Descriptions

Each constant and option-name type conforms to `CustomStringConvertible` and `CustomDebugStringConvertible`, as `FileDescriptor.AccessMode` and `FileDescriptor.OpenOptions` do.

- A value prints as its constant's name (`stream`).
- An option set prints as a list (`[.peek, .waitForAll]`).
- Bits or values with no named constant print as the type and raw value (`ConnectionType(rawValue: 10)`).
- Where two names share a value, the description uses `local` and `default` (`Domain`, `ProtocolID`) and `ip` (`OptionLevel`).

### Platform availability

Per-platform availability is in the [Appendix](#platform-availability-1).

## Windows

Windows ships in this proposal alongside Unix. Winsock follows BSD sockets closely, but differs in its handle type, its error codes and its startup.

### `SocketDescriptor`

- `rawValue` is `SOCKET` (`UINT_PTR`), not `CInt`.
- `fileDescriptor`, `init(_:)` and `init(unchecked:)` are declared `@available(Windows, unavailable, message:)`, so a call explains itself: a `SOCKET` is not a C runtime file descriptor, and is closed with `closesocket`.
- No `invalid` constant (`INVALID_SOCKET`). Calls that return a socket throw instead.

### Constants

- Members unavailable on Windows are listed in the Appendix, **Platform availability**.
- `MessageFlags.noSignal` exists on Windows with value 0 and no effect, so the same code compiles everywhere.
- `OpenOptions.closeOnExec` maps to `WSA_FLAG_NO_HANDLE_INHERIT`, which `WSASocketW` takes to stop child processes inheriting the socket, as released `FileDescriptor.OpenOptions.closeOnExec` maps to `O_NOINHERIT`. For review by Windows experts.
- `ShutdownKind` maps to `SD_RECEIVE`, `SD_SEND`, `SD_BOTH`.

### Option names

- Unavailable members are listed in the Appendix, **Platform availability**.
- Windows only: `exclusiveAddressUse`, and `receiveExplicitCongestionNotification` on `IPOption` and `IPv6Option`.
- `IPOption.doNotFragment` maps to `IP_DONTFRAGMENT`; `IPv6Option.receivePacketInfo` maps to `IPV6_PKTINFO`; `TCP_KEEPIDLE` is an alias of `TCP_KEEPALIVE`.

### Errors

- `SocketError` is `Win32.SocketError`, wrapping `WSAGetLastError()` unchanged.
- The names are shared with `Errno`, not the values: on Windows, `Errno.connectionReset` holds the C runtime's value, so it doesn't equal `SocketError.connectionReset`. Catch socket errors as `SocketError`.

### Linkage and startup

- System imports `WinSDK`, which autolinks `WS2_32.Lib` (and `iphlpapi.lib`, which [SYS-0020](0020-socket-addresses-and-resolution.md)'s interface lookups need).
- `WSAStartup` must precede any Winsock call, `getaddrinfo` included, and is reference-counted with `WSACleanup`. System calls it itself, lazily, on the first call that touches Winsock (creating a socket, resolving a name, or any other Winsock call), once per process behind a thread-safe once-guard (`WSAStartup` isn't thread-safe under Wine), requesting version 2.2.
- System never calls `WSACleanup`: process exit cleans up, and System's reference keeps Winsock started even when a caller pairs its own `WSAStartup` and `WSACleanup`.
- A startup failure throws its error as `Win32.SocketError` from the call that triggered it. A failure is remembered: every later Winsock call throws the same error, with no retry (Go's `sync.OnceFunc` does the same; Rust's standard library instead tries again on the next call). There is no public API. A call on an adopted `SOCKET` runs the same once-guard.
- Startup and linkage are per-platform hooks, not Windows special cases. A future platform whose socket layer needs initialization or a link library (for example lwIP) supplies its own.

## Source compatibility

This proposal is additive and source-compatible with existing code. It adds two top-level names, `SocketDescriptor` and `SocketError`; the other types are nested in `SocketDescriptor` or in `Win32`.

For anyone who adopted v1's draft: `ProtocolID.mptcp` is no longer available on Android.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility.

Constants are available only on the platforms whose C libraries define them and whose kernels support them (see **Platform availability** in the Appendix). Cross-platform code guards those uses with `#if`, as it already does for `FileDescriptor.PipeOptions.closeOnFork`. On Windows, socket calls throw `SocketError` (`Win32.SocketError`), not `Errno`.

## Future directions

Here's what comes next, in this series and beyond:

- Socket addresses and address resolution (`getaddrinfo`, `getnameinfo`) ([SYS-0020](0020-socket-addresses-and-resolution.md)).
- Socket operations, including non-blocking mode ([SYS-0021](0021-socket-operations.md)).
- Socket options: raw get and set per level, and typed option accessors ([SYS-0023](0023-socket-options.md)).
- Messages: `sendmsg`, `recvmsg`, ancillary data, batch send and receive ([SYS-0022](0022-socket-messages.md)).
- Separate efforts: `IORing` socket requests, file control (`fcntl`), ownership.
- Not planned for now: readiness polling, vsock and Hyper-V addresses, `TCP_INFO`-style typed structs, `sendfile`/`TransmitFile`, overlapped I/O (`AcceptEx`, `ConnectEx`), WASI.

### WASI

Supporting WASI is future work. wasi-libc defines a subset of these constants, and what sockets can do on WASI depends on its version: WASI 0.2 and later can create IPv4 and IPv6 sockets, while preview 1 can only use sockets provided by the host.

## Alternatives considered

### Extension on `FileDescriptor`

We considered adding socket operations directly to `FileDescriptor`:

```swift
extension FileDescriptor {
    public func bind(to address: SocketAddress) throws
    public func listen(backlog: Int) throws
    // ...
}
```

This approach has drawbacks:

- **Namespace pollution**: Socket operations would clutter `FileDescriptor`'s API for non-socket uses
- **Type safety**: Nothing prevents calling `listen()` on a regular file
- **Intent documentation**: A separate type makes socket usage explicit

We chose `SocketDescriptor` for cleaner namespacing, better type safety, and clearer documentation of intent.

### Noncopyable `SocketDescriptor`

We considered making `SocketDescriptor` `~Copyable`. We instead propose a copyable `SocketDescriptor`, following `FileDescriptor`.

The benefit of a noncopyable descriptor is that the compiler prevents double close and use-after-close. These bugs are dangerous because a closed descriptor's number can be reused immediately by an unrelated `open`, `socket`, or `accept`, so a stale descriptor silently refers to the wrong resource.

However, descriptors in the general case do not have lifetimes that can be statically modeled with non-copyable types. The OS manages descriptor lifetimes dynamically, through explicit calls such as `dup` and `close` and by passing descriptors between processes. A noncopyable type can express only a subset of these lifetimes: it defines out some bugs, but it also defines out important and plausible uses. For example, I/O code may keep the same descriptor in several places at once, such as an event loop's registry and a connection object. Some descriptors (e.g. received by C code), may have no clear owner in the program at all.

System's lifetime support facilities should be an opt-in to greater-but-constrained safety, not an opt-out that removes all the other guards. With only a noncopyable `SocketDescriptor`, code that doesn't fit a statically-linear lifetime model would drop down to the raw `CInt`, giving up System's strong types, `Errno` errors, and `EINTR` retry along with lifetime checking.

This is especially important for incremental adoption: a copyable type can be adopted one call site at a time. A noncopyable one potentially requires rearchitecting major portions of code. If incremental adoption entails frequent use of escape hatches, it can create a situation where the net result is less safe (akin to ["Cross-Language Attacks," NDSS 2022](https://www.ndss-symposium.org/wp-content/uploads/2022-78-paper.pdf)).

System is a strongly typed, error-throwing, but faithful representation of low-level OS concepts. It is not an end-developer-facing library for I/O. Libraries built on System, which typically present their own (sometimes cross-platform) I/O abstractions, are better placed to define their common path and the lifetime model that fits those abstractions, as well as their escape hatches.

Future work could include an additional higher-level owned type, owning wrappers, etc. For example, System today has the opt-in `FileDescriptor.closeAfter(_:)`, which predates non-copyable types. Furthermore, dependent-lifetime types in Swift (still under development) could provide an even better model for opt-in facilities in System and/or for those future I/O libraries to use.

Since v1, Jonathan Flat [has agreed](https://forums.swift.org/t/pitch-socketdescriptor/90148/15) that `SocketDescriptor` should be copyable, with owned or linear types added later as wrappers. Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy) is being discussed separately for all of System's descriptor types.

### Names

Some alternative names for `OpenOptions` could be: `SocketFlags`, `CreationOptions`, `TypeFlags`, etc. `OpenOptions` follows `FileDescriptor.OpenOptions`, `PipeOptions` and `DuplicateOptions`, named for the call that takes them.

`datagram` and `raw` are connectionless, so the name `ConnectionType` fits only some of its members. C and POSIX call this argument the socket *type*, and the GNU C Library manual calls it the *communication style*. Alternatives include `Style`, `Semantics` and `Kind`; `SocketType` would repeat `Socket` inside `SocketDescriptor`. This proposal keeps `ConnectionType`, the name used by earlier drafts of this API.

`SocketOption` also repeats "Socket" inside `SocketDescriptor`, but it's the [January 2026 sockets draft](https://github.com/apple/swift-system/pull/281)'s name, and we keep it. Following the posted `doNotRoute`, the January draft's `SocketOption.dontRoute` becomes `doNotRoute`, and `IPOption.dontFragment` becomes `doNotFragment`; `UDPOption.segment` becomes `segmentSize`, naming the value's role. The January draft's `MessageFlags.none` is dropped in favor of `[]`, following released System.

### `OpenOptions` unavailable on Darwin

Since `OpenOptions` has no members on Darwin, it could be unavailable there instead. This proposal keeps the type available on every platform so that `open` and `pair` ([SYS-0021](0021-socket-operations.md)) have the same signature everywhere: cross-platform code can pass `[]`, or options built under `#if`, without guarding the call itself. Platform differences live in which members exist, as with `FileDescriptor.PipeOptions`, whose `closeOnFork` is unavailable on Linux.

(`accept(options:)` is different: it's available only where the OS has `accept4`, as released `duplicate(as:options:)` is only where it has `dup3`.)

### Windows-only gaps left out of the declaration

We could have left `fileDescriptor`, `init(_:)` and `init(unchecked:)` out of the declaration on Windows. Instead they're declared unavailable with a message, as released System marks its Windows gaps, so a call explains why rather than failing with "no member".

### `routing` on Linux

On Darwin and the BSDs, `PF_ROUTE` is the routing socket. On Linux, `PF_ROUTE` is defined as `PF_NETLINK`, a general kernel messaging family whose routing protocol uses a different message format, so code written for the routing socket wouldn't work there. This proposal makes `routing` unavailable on Linux and Android. Alternatives were to keep `routing` available everywhere with a note, or to add a separate `netlink` constant for Linux.

### An `invalid` socket constant

We considered an `invalid` constant (`INVALID_SOCKET` on Windows, `-1` on Unix). `FileDescriptor` has no sentinel, and [SYS-0011](https://github.com/jrflat/swift-system/blob/win32-file-api-proposal-series/Proposals/0011-win32-filehandle.md) (Jonathan Flat's Win32 handle proposal, [apple/swift-system#392](https://github.com/apple/swift-system/pull/392)) rejects `.invalid` because every operation on it would fail. Calls that return a socket throw instead.

### One option-name type for all levels

A single option-name type, as the January draft's raw `getOption(_:_:)` takes a level and a bare `CInt`, would let a name be used with the wrong level. Option names are unique only within a level, so each name type implies its level.

### `LocalOption` and `MPTCPOption` on every platform

We considered declaring both types on every platform, empty where their level doesn't exist, as `OpenOptions` is. But neither appears in an operation's signature (the `local` and `mptcp` levels have no per-level calls), and `OptionLevel.local` and `.mptcp` need `#if` anyway, so an empty type buys no portable code. Adding a platform later is additive; removing one isn't.

Declaring them everywhere but unavailable with a message, as released `StatFS` is on Windows, would still need `#if` plus `@available(*, unavailable)` off Apple platforms and Windows.

### One member per platform spelling

Where a platform spells an option differently but it means the same thing, one member maps to each platform's constant, as `ProtocolID.ipv4` and the January draft's `keepAliveIdle` do. The alternative is separate members for `TCP_KEEPALIVE` and `TCP_KEEPIDLE`, `IP_RECVPKTINFO` and `IP_PKTINFO`, and `IP_DONTFRAG` and `IP_DONTFRAGMENT`.

### More option names

`IP_TTL` and `IP_TOS` are left out: they aren't POSIX, and no surveyed package sets them (see **Known constants not included** in the Appendix).

### Members a platform ignores

OpenBSD and Windows document `MSG_DONTROUTE` and `SO_DONTROUTE`, respectively, as ignored, so `MessageFlags.doNotRoute` is unavailable on OpenBSD and `SocketOption.doNotRoute` on Windows, rather than silently doing nothing.

### Members that need a kernel module

`keyManagement` needs a kernel module on FreeBSD (`ipsec`) and Linux (`CONFIG_NET_KEY`), as does Linux `mptcp`. They stay, with a note, because the shipped kernel's stock modules provide them.

### `ProtocolID.mptcp` on Android

Android's headers define `IPPROTO_MPTCP`, but no Android kernel enables MPTCP, and it can't be a vendor module, so `ProtocolID.mptcp` is unavailable on Android.

### Windows errors as `Errno`

We considered having socket calls throw `Errno` on Windows too. That conversion would be lossy, because Windows `Errno` mostly holds C runtime values, not Winsock's. An explicit conversion could still be added later.

### Naming every Winsock code

`Win32.SocketError` names the codes that share a BSD name, plus the startup and lookup codes; other Windows-only codes stay unnamed and are reachable through `rawValue`. `WSAECANCELLED` has no BSD counterpart, so it doesn't take the name `canceled`.

### Importing the Winsock submodule

System imports `WinSDK` rather than its Winsock submodule, whose path differs between Swift 6.1 to 6.3 and main; importing `WinSDK` builds with both.

### Value-preserving conversions between `Win32.SocketError` and `Win32Error`

Conversions between `Win32.SocketError` and `Win32Error` are bit-pattern conversions. `Win32Error.rawValue` is a `DWORD`, and a value-preserving conversion to `CInt` would trap at or above `0x80000000`, which includes [SYS-0010](https://github.com/jrflat/swift-system/blob/win32-file-api-proposal-series/Proposals/0010-win32-namespace-and-error.md)'s synthesized codes.

### A top-level Windows error type

We considered a top-level `Win32SocketError`, like the Win32 proposal's top-level `Win32Error`, and chose the nested `Win32.SocketError`.

### `OpenOptions` empty on Windows

`OpenOptions` could have no members on Windows. But Windows sockets are inheritable by default, and `WSA_FLAG_NO_HANDLE_INHERIT` gives `closeOnExec` its meaning there, as `O_NOINHERIT` does for `FileDescriptor.OpenOptions`.

### `MessageFlags.noSignal` unavailable on Windows

`MessageFlags.noSignal` could be unavailable on Windows. Windows raises no signal, so a member with no effect lets the same `send` call compile everywhere.

### Who starts Winsock

Winsock must be started with `WSAStartup` before any other Winsock call. We propose that System start it itself, lazily, on the first call that touches Winsock, once per process, and never clean it up. This follows Rust's standard library (`library/std/src/sys/pal/windows/winsock.rs`: `call_once_force`; cleanup is a no-op, because "exiting the process will cause the OS to clean everything for us, which is faster"), Go (`src/internal/poll/fd_windows.go`: `InitWSA = sync.OnceFunc`, "to avoid loading ws2_32.dll when net is not used"), Chromium (`net/base/winsock_init.cc`, which never cleans up, because "Worker pool threads that use the Windows Sockets API may still be running at shutdown") and swift-corelibs-foundation (`CFSocket.c`: lazy, once).

swift-nio instead starts Winsock at load time, from a C runtime initializer (`Sources/CNIOWindows/WSAStartup.c`, `.CRT$XCU`), and exits the process if startup fails. But Microsoft's `WSAStartup` page says it "should not be called from the DllMain function in a application DLL. This can potentially cause deadlocks", and a DLL's C runtime initializers run inside `DllMain`.

Leaving it to the caller, as in C, means every adopter must remember, and forgetting gives `WSANOTINITIALISED`. Calling `WSACleanup`, for example at exit, buys nothing: process exit cleans up, and threads may still be using sockets at shutdown (Chromium's reason). An explicit opt-in call, for example to surface a startup failure early, could be added later.

### Each later pitch adding its own members to these types

Each later proposal could add its own members to these types. Instead v2 carries every addition, so each constant type is reviewed complete in one place.

## Open questions

1. The name `OpenOptions` (**Names**). Posted in v1; still open for the forum.
2. Names for `MSG_CMSG_CLOEXEC` and `MSG_CMSG_CLOFORK`. Candidates: `receivedDescriptorsCloseOnExec` (this proposal), `closeOnExecForReceivedDescriptors`, `controlMessageCloseOnExec`. Posted in v1; still open for the forum.
3. Names for the Windows startup codes: `networkSubsystemNotReady`, `versionNotSupported`, `notInitialized`.

## Appendix

### Swift API to C mappings

| Swift | C |
|---|---|
| `SocketDescriptor` | `int` (Unix); `SOCKET` (Windows) |
| `SocketDescriptor.init(_:)` | `getsockopt(fd, SOL_SOCKET, SO_TYPE, ...)` |
| `Domain` | `AF_*` and `PF_*` |
| `ConnectionType` | `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_RAW`, `SOCK_RDM`, `SOCK_SEQPACKET` |
| `ProtocolID` | `IPPROTO_*` |
| `MessageFlags` | `MSG_*` |
| `ShutdownKind` | `SHUT_*`; Windows `SD_*` |
| `OpenOptions` | `SOCK_NONBLOCK`, `SOCK_CLOEXEC`, `SOCK_CLOFORK`; Windows `WSA_FLAG_NO_HANDLE_INHERIT` |
| `OptionLevel` | `SOL_SOCKET`, `IPPROTO_IP`, `IPPROTO_IPV6`, `IPPROTO_TCP`, `IPPROTO_UDP`, `SOL_LOCAL`, `SOL_MPTCP` |
| `SocketOption` | `SO_*` |
| `TCPOption` | `TCP_*` |
| `UDPOption` | `UDP_*` |
| `IPOption` | `IP_*` |
| `IPv6Option` | `IPV6_*` |
| `LocalOption` | `LOCAL_*` |
| `MPTCPOption` | `MPTCP_*` |
| `SocketError` | `errno` (Unix); `WSAGetLastError()` (Windows) |
| `Win32.SocketError.description` | `FormatMessageW` |

### Platform availability

| | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | WASI |
|---|---|---|---|---|---|---|---|---|
| This pitch | yes | yes | yes | yes | yes | yes | yes | no |

A member exists where the platform's headers define it and its shipped kernel, with stock loadable modules, supports it. A member whose meaning differs on a platform, or that a platform documents as ignored, is left out there.

#### Constants not available everywhere

| Constant | Darwin | Linux | Android | FreeBSD | OpenBSD | Windows | Note |
|---|---|---|---|---|---|---|---|
| `Domain.routing` | yes | no | no | yes | yes | no | Linux's `PF_ROUTE` is netlink |
| `Domain.keyManagement` | yes | yes | yes | yes | yes | no | FreeBSD: needs the `ipsec` kernel module; Linux: needs `CONFIG_NET_KEY` |
| `Domain.vsock` | yes | yes | yes | no | no | no | Darwin: macOS 11 and later |
| `Domain.packet` | no | yes | yes | no | no | no | |
| `Domain.system`, `Domain.networkDevice` | yes | no | no | no | no | no | |
| `ConnectionType.reliablyDeliveredMessage` | no | yes | yes | no | no | no | Linux and Android via TIPC |
| `ConnectionType.sequencedPacketStream` | no | yes | yes | yes | yes | no | Darwin's `AF_UNIX` handles only stream and datagram |
| `ProtocolID.mptcp` | no | yes | no | no | no | no | Linux 5.6 and later with `CONFIG_MPTCP`; no Android kernel enables it |
| `MessageFlags.doNotRoute` | yes | yes | yes | yes | no | yes | OpenBSD ignores it. Windows: a provider may ignore it |
| `MessageFlags.endOfRecord` | yes | yes | yes | yes | yes | no | |
| `MessageFlags.receivedDescriptorsCloseOnExec` | no | yes | yes | yes | yes | no | |
| `MessageFlags.receivedDescriptorsCloseOnFork` | no | no | no | 15.0+ | 7.8+ | no | |
| `MessageFlags.waitForOne` | no | yes | yes | yes | yes | no | |
| `OpenOptions.nonBlocking` | no | yes | yes | yes | yes | no | |
| `OpenOptions.closeOnExec` | no | yes | yes | yes | yes | yes | Windows: `WSA_FLAG_NO_HANDLE_INHERIT` (Windows 7 SP1 and later); for review by Windows experts |
| `OpenOptions.closeOnFork` | no | no | no | 15.0+ | 7.8+ | no | |

#### Constants available everywhere, with platform notes

| Constant | Note |
|---|---|
| `Domain.unix` | Windows: Windows 10 version 1803 and later, stream only, no ancillary data |
| `Domain.local` | Windows uses `AF_UNIX` (no `AF_LOCAL`) |
| `Domain.ipv6` | value differs per platform (Windows 23) |
| `ConnectionType.raw`, `ProtocolID.raw` | Windows: needs Administrator |
| `ProtocolID.icmp` | Windows: raw sockets only |
| `MessageFlags.waitForAll` | Windows: blocking stream sockets only |
| `MessageFlags.dataTruncated`, `.controlTruncated` | Windows: result flags from `WSARecvMsg` only |
| `MessageFlags.noSignal` | Darwin: macOS 11, iOS 14 and later; earlier kernels ignore it. Windows: value 0, no effect |

#### Option levels and names not available everywhere

| Member | Darwin | Linux | Android | FreeBSD | OpenBSD | Windows | Note |
|---|---|---|---|---|---|---|---|
| `OptionLevel.local`, `LocalOption` | yes | no | no | yes | no | no | |
| `OptionLevel.mptcp`, `MPTCPOption` | no | glibc only | no | no | no | no | musl and bionic don't define `SOL_MPTCP` |
| `SocketOption.reusePort` | yes | yes | yes | yes | yes | no | |
| `SocketOption.exclusiveAddressUse` | no | no | no | no | no | yes | |
| `SocketOption.doNotRoute` | yes | yes | yes | yes | yes | no | Windows providers silently ignore it |
| `SocketOption.sendLowWaterMark` | yes | get only | get only | yes | yes | no | Linux always returns 1. Windows fails get and set with `WSAEINVAL` |
| `SocketOption.receiveLowWaterMark` | yes | yes | yes | yes | yes | no | Windows fails get and set with `WSAEINVAL` |
| `SocketOption.noSigPipe` | yes | no | no | yes | no | no | |
| `SocketOption.peerCredentials` | no | yes | yes | no | yes | no | OpenBSD's struct has a different field order |
| `SocketOption.timestamp` | yes | yes | yes | yes | yes | no | Windows' `SO_TIMESTAMP` names only a control message |
| `TCPOption.maxSegmentSize` | yes | yes | yes | yes | yes | no | until a Windows test shows `TCP_MAXSEG` works. OpenBSD: set only lowers it |
| `TCPOption.keepAliveIdle` | yes | yes | yes | yes | no | yes | Windows 10 version 1709 and later |
| `TCPOption.keepAliveInterval` | yes | yes | yes | yes | no | yes | Windows 10 version 1709 and later |
| `TCPOption.keepAliveCount` | yes | yes | yes | yes | no | yes | Windows 10 version 1703 and later, at most 255 |
| `TCPOption.info` | no | yes | yes | yes | yes | no | layout differs per platform. Windows uses the `SIO_TCP_INFO` ioctl |
| `TCPOption.connectionInfo` | yes | no | no | no | no | no | |
| `UDPOption.segmentSize`, `.receiveOffload` | no | yes | yes | no | no | no | |
| `IPOption.receiveTypeOfService` | yes | yes | yes | yes | no | yes | Windows: datagram sockets only |
| `IPOption.receivePacketInfo` | yes | yes | yes | no | no | yes | FreeBSD and OpenBSD use `receiveDestinationAddress` and `receiveInterface` |
| `IPOption.doNotFragment` | yes | no | no | yes | no | yes | Windows: UDP and ICMP only |
| `IPOption.mtuDiscover`, `IPv6Option.mtuDiscover` | no | yes | yes | no | no | yes | enum values differ between Linux and Windows |
| `IPOption.receiveDestinationAddress`, `.receiveInterface` | yes | no | no | yes | yes | no | |
| `IPOption.receiveExplicitCongestionNotification`, `IPv6Option.receiveExplicitCongestionNotification` | no | no | no | no | no | yes | |
| `LocalOption.peerCredentials` | yes | no | no | yes | no | no | struct layout differs between Darwin and FreeBSD |
| `LocalOption.peerEffectiveProcessID` | yes | no | no | no | no | no | |

#### Option platform notes

Reference for reviewers and the implementation ([spec §3](sockets-spec.md#3-option-levels-and-names-p1-proposed)). Doc comments describe System's interface, not these platform behaviors; of these, only `reuseAddress`'s takeover on Windows is a footgun worth a note.

- `reuseAddress`: semantics differ on every family.
  - Darwin, FreeBSD, OpenBSD: allows binding a specific address on a port a wildcard socket holds (and the reverse), and rebinding while connected sockets, including `TIME_WAIT`, hold the port. Two sockets on the same unicast address and port still conflict unless the existing one set `reusePort`. For a multicast address it counts as `reusePort`.
  - Linux TCP: allows rebinding over `TIME_WAIT`, never a second listener.
  - Linux UDP: if both sockets set it, they may bind the same address and port.
  - Windows: a second socket that sets it may bind a port already in use unless the holder set `exclusiveAddressUse`. Since Windows Server 2003, a bind from a different user account succeeds only if the first socket also set it; from the same account it succeeds whether or not the first socket set it. After a forced bind, which socket receives traffic is indeterminate, except for multicast.
- `reusePort`: BSDs and Darwin allow full duplicate binding if every socket sets it, with no load balancing (FreeBSD balances only with `SO_REUSEPORT_LB`). Linux requires the same user ID on every socket and load-balances.
- `linger`: `l_linger` counts ticks on Darwin. Windows fields are `u_short`.
- `sendBufferSize`, `receiveBufferSize`: Linux doubles the value.
- `sendTimeout`, `receiveTimeout`: Unix `struct timeval`; Windows `DWORD` milliseconds.
- `error`: get only; reading it clears the error.
- `debug`: Linux needs `CAP_NET_ADMIN` to set it.
- `keepAliveIdle`: seconds on every platform.
- `multicastTimeToLive`, `IPOption.multicastLoop`: one byte on OpenBSD.
- `addMembership`, `dropMembership`: Darwin takes `ip_mreq` only; Linux, FreeBSD and OpenBSD also take `ip_mreqn`.
- `v6Only`: OpenBSD rejects 0 and allows it only before bind; Windows defaults to on.
- `IPv6Option.doNotFragment`: Windows documents its effect only under `IPV6_USER_MTU`.
- `IPv6Option.receivePacketInfo`, `IPv6Option.doNotFragment`: Darwin defines them only under `__APPLE_USE_RFC_3542`, so the Darwin module doesn't import them; System supplies the values.
- `mtuDiscover`: Linux `DONT` 0, `WANT` 1, `DO` 2, `PROBE` 3, `INTERFACE` 4, `OMIT` 5; Windows `NOT_SET` 0, `DO` 1, `DONT` 2, `PROBE` 3.

### Known constants not included

- Option names: `IP_TTL`, `IP_TOS`; `SO_LINGER_SEC` (Darwin; used internally by [SYS-0023](0023-socket-options.md)'s `linger` accessor); `LOCAL_PEERPID`, `LOCAL_PEERUUID`, `LOCAL_PEEREUUID`, `LOCAL_PEERTOKEN` (Darwin); `SO_REUSEPORT_LB` (FreeBSD); `UDP_SEND_MSG_SIZE`, `UDP_RECV_MAX_COALESCED_SIZE` (Windows); `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO`, `SO_TIMESTAMPNS`, `SO_PASSCRED`, `SO_PASSRIGHTS`, `SO_RIGHTS_NOTRUNC` (Linux); `SO_PASSRIGHTS`, `IP_ORIGDSTADDR`, `IP_FLOWID` (FreeBSD); `IP_RECVTTL` (Darwin); `IPV6_HOPLIMIT`; `IP_ORIGINAL_ARRIVAL_IF`, `SO_TIMESTAMP_ID`, `SO_REUSE_UNICASTPORT`, `SO_PORT_SCALABILITY`, `SO_CONDITIONAL_ACCEPT`, `SO_MAX_MSG_SIZE`, `SO_UPDATE_ACCEPT_CONTEXT` (Windows).
- Message flags: `MSG_DONTWAIT`, `MSG_ERRQUEUE`, `MSG_ZEROCOPY`, `MSG_CONFIRM`, `MSG_MORE` (Linux; Windows also defines `MSG_ERRQUEUE`); `MSG_BCAST`, `MSG_MCAST`, `MSG_PARTIAL`, `MSG_PUSH_IMMEDIATE`, `MSG_INTERRUPT` (Windows).
- Winsock codes: service lookup, provider and QOS codes, `WSAEDISCON` and `WSAECANCELLED`, reachable through `rawValue`.

### Other descriptor kinds

We are not yet pitching these, but for illustration purposes here are some other descriptor-like types in System's future:

```swift
/// A descriptor that refers to a terminal.
@frozen
public struct TerminalDescriptor: RawRepresentable, Sendable, Hashable, Codable {
  public let rawValue: CInt
  public init(rawValue: CInt)

  /// The file descriptor for this terminal.
  public var fileDescriptor: FileDescriptor { get }

  /// Throws `Errno.inappropriateIOCTLForDevice` if `fd` isn't a terminal.
  ///
  /// The corresponding C function is `isatty`.
  public init(_ fd: FileDescriptor) throws(Errno)

  public init(unchecked fd: FileDescriptor)
}

/// A descriptor that refers to an open directory.
@frozen
public struct DirectoryDescriptor: RawRepresentable, Sendable, Hashable, Codable {
  public let rawValue: CInt
  public init(rawValue: CInt)

  /// The file descriptor for this directory.
  public var fileDescriptor: FileDescriptor { get }

  /// Throws `Errno.notDirectory` if `fd` isn't a directory.
  ///
  /// The corresponding C function is `fstat`.
  public init(_ fd: FileDescriptor) throws(Errno)

  public init(unchecked fd: FileDescriptor)
}
```
