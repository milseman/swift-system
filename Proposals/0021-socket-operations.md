# Socket Operations for Swift System

* Proposal: [SYS-0021](0021-socket-operations.md)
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

> TODO (prose): 2 to 4 sentences. Third pitch in the sockets series (after descriptors and constants, and addresses and resolution): the calls that create, connect and transfer data on a `SocketDescriptor`, plus cross-platform non-blocking mode. Socket options are [SYS-0023](0023-socket-options.md), reviewed in parallel. Windows ships alongside Unix.

## Motivation

> TODO (prose): every adopter writes the socket calls once per C library, plus a Windows path, and each platform-specific step (atomic non-blocking creation, SIGPIPE suppression, `EINTR` loops, Windows `ioctlsocket`) is reimplemented in each package. The examples below are real adopter code at pinned commits, each followed by the same code with this pitch.

### Non-blocking accept

> TODO (prose): swift-nio accepts with `accept4(SOCK_NONBLOCK)` on Linux, and elsewhere with `accept` followed by `fcntl` (or `ioctlsocket` on Windows), closing the new socket if that second step fails. `accept(nonBlocking:)` does the same on every platform, including the cleanup ([spec §11](sockets-spec.md#11-non-blocking-p3-layer-2-settled)). NIO sets the mode four ways in all: `socket(SOCK_NONBLOCK)` on Linux ([`BaseSocket.swift:182-185`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocket.swift#L182-L185)), `accept4` (below), `fcntl(F_SETFL, flags | O_NONBLOCK)` ([`System.swift:1083-1087`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/System.swift#L1083-L1087)) and `ioctlsocket(FIONBIO)` on Windows ([`BSDSocketAPIWindows.swift:620-622`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BSDSocketAPIWindows.swift#L620-L622)). `makeSocket` has the same shape as `accept` and becomes `SocketDescriptor.open(_:_:protocol:nonBlocking:)`.

[swift-nio's `ServerSocket.accept(setNonBlocking:)`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/ServerSocket.swift#L107-L140):

```swift
func accept(setNonBlocking: Bool = false) throws -> Socket? {
    try withUnsafeHandle { fd in
        #if os(Linux)
        let flags: Int32
        if setNonBlocking {
            flags = Linux.SOCK_NONBLOCK
        } else {
            flags = 0
        }
        let result = try Linux.accept4(descriptor: fd, addr: nil, len: nil, flags: flags)
        #else
        let result = try NIOBSDSocket.accept(socket: fd, address: nil, address_len: nil)
        #endif

        guard let fd = result else {
            return nil
        }

        let sock = try Socket(socket: fd)

        #if !os(Linux)
        if setNonBlocking {
            do {
                try sock.setNonBlocking()
            } catch {
                // best effort
                try? sock.close()
                throw error
            }
        }
        #endif
        return sock
    }
}
```

With this proposal:

```swift
func accept(setNonBlocking: Bool = false) throws -> Socket? {
    try withUnsafeHandle { fd in
        let accepted: SocketDescriptor
        do {
            accepted = try SocketDescriptor(rawValue: fd).accept(nonBlocking: setNonBlocking)
        } catch SocketError.wouldBlock {
            return nil
        }
        return try Socket(socket: accepted.rawValue)
    }
}
```

> TODO (prose): `SocketDescriptor(rawValue:)` takes NIO's handle type on every platform (`CInt` on Unix, `SOCKET` on Windows). NIO's mapping of errors into its own `IOError` is unchanged and left out of both versions. NIO's `accept4` path is Linux-only; Android, FreeBSD and OpenBSD have `accept4` too, and System uses it wherever it exists.

### SIGPIPE

> TODO (prose): on Unix, sending on a connection the peer has closed raises SIGPIPE, which ends the process by default, so every surveyed adopter opts out, each a different way per platform. BlueSocket passes `MSG_NOSIGNAL` on Linux and sets `SO_NOSIGPIPE` elsewhere, and calls `Glibc.send` or `Darwin.send` by name. swift-nio ignores the signal process-wide on Linux and sets `F_SETNOSIGPIPE` on Darwin ([`SocketProtocols.swift:85-93, 113`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/SocketProtocols.swift#L85-L113)); swifter and FlyingFox do it their own ways. Whether `send` should suppress SIGPIPE by default is an open question (see **SIGPIPE** below); this example uses the explicit flag either way.

[BlueSocket's `write(from:bufSize:)`](https://github.com/Kitura/BlueSocket/blob/7b23a867008e0027bfd6f4d398d44720707bc8ca/Sources/Socket/Socket.swift#L2969-L3039) (excerpt; the TLS delegate path is left out):

```swift
var sent = 0
var sendFlags: Int32 = 0
#if os(Linux)
    // Ignore SIGPIPE to avoid process termination if the reader has closed the connection.
    // On Linux, we set the MSG_NOSIGNAL send flag. On OSX, we set SO_NOSIGPIPE during init().
    sendFlags = Int32(MSG_NOSIGNAL)
#endif
while sent < bufSize {
    var s = 0
    #if os(Linux)
        s = Glibc.send(self.socketfd, buffer.advanced(by: sent), Int(bufSize - sent), sendFlags)
    #else
        s = Darwin.send(self.socketfd, buffer.advanced(by: sent), Int(bufSize - sent), sendFlags)
    #endif
    if s <= 0 {

        if errno == EAGAIN && !isBlocking {

            // We have written out as much as we can...
            return sent
        }

        // - Handle a connection reset by peer (ECONNRESET) and throw a different exception...
        if errno == ECONNRESET {
            self.remoteConnectionClosed = true
            throw Error(code: Socket.SOCKET_ERR_CONNECTION_RESET, reason: self.lastError())
        }

        throw Error(code: Socket.SOCKET_ERR_WRITE_FAILED, reason: self.lastError())
    }
    sent += s
}
return sent
```

and, for platforms other than Linux, [at initialization](https://github.com/Kitura/BlueSocket/blob/7b23a867008e0027bfd6f4d398d44720707bc8ca/Sources/Socket/Socket.swift#L3748-L3760):

```swift
var on: Int32 = 1
if setsockopt(self.socketfd, SOL_SOCKET, SO_NOSIGPIPE, &on, socklen_t(MemoryLayout<Int32>.size)) < 0 {
    throw Error(code: Socket.SOCKET_ERR_SETSOCKOPT_FAILED, reason: self.lastError())
}
```

With this proposal, one send on every platform, and no setup:

```swift
let socket = SocketDescriptor(rawValue: self.socketfd)
var sent = 0
while sent < bufSize {
    let chunk = UnsafeRawBufferPointer(start: buffer.advanced(by: sent), count: Int(bufSize - sent))
    do {
        sent += try socket.send(chunk, flags: .noSignal)
    } catch SocketError.wouldBlock where !isBlocking {
        // We have written out as much as we can...
        return sent
    } catch SocketError.connectionReset {
        self.remoteConnectionClosed = true
        throw Error(code: Socket.SOCKET_ERR_CONNECTION_RESET, reason: "\(SocketError.connectionReset)")
    } catch {
        throw Error(code: Socket.SOCKET_ERR_WRITE_FAILED, reason: "\(error)")
    }
}
return sent
```

> TODO (prose): `.noSignal` is `MSG_NOSIGNAL`, which Darwin has from macOS 11; on Windows it has no effect, so the same line compiles everywhere ([SYS-0019](0019-socket-descriptor.md)). `send` retries `EINTR` itself (`retryOnInterrupt: true`).

### More candidates

> TODO (prose): pick from these if a section needs another example.
> - FlyingFox sets non-blocking mode with `fcntl(F_SETFL, O_NONBLOCK)` alone ([`Socket.swift:131-133`](https://github.com/swhitty/FlyingFox/blob/e845dc0a8ed9f0bac42ecc5d218ef6c4e8a8a02b/FlyingSocks/Sources/Socket.swift#L131-L133), called from [`AsyncSocket.swift:120`](https://github.com/swhitty/FlyingFox/blob/e845dc0a8ed9f0bac42ecc5d218ef6c4e8a8a02b/FlyingSocks/Sources/AsyncSocket.swift#L120)), replacing the other status flags rather than adding to them, and defines its own `O_NONBLOCK` on Windows ([`Socket+WinSock2.swift:41`](https://github.com/swhitty/FlyingFox/blob/e845dc0a8ed9f0bac42ecc5d218ef6c4e8a8a02b/FlyingSocks/Sources/Socket+WinSock2.swift#L41)) to reach `ioctlsocket(FIONBIO)` ([`:119-120`](https://github.com/swhitty/FlyingFox/blob/e845dc0a8ed9f0bac42ecc5d218ef6c4e8a8a02b/FlyingSocks/Sources/Socket+WinSock2.swift#L119-L120)). `setNonBlocking(_:)` reads the flags first, and maps to `ioctlsocket` on Windows.
> - swift-corelibs-foundation emulates `socketpair` on Windows over loopback ([`Process.swift:462-468`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/Foundation/Process.swift#L462-L468)); relevant to `pair` being Unix-only.
> - swift-corelibs-foundation defines `ioctlsocket(FIONBIO)` as `ioctl` on POSIX to share one code path ([`CFSocket.c:206`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L206), [`:604-605`](https://github.com/swiftlang/swift-corelibs-foundation/blob/06fda2da7d917f85a0b72ea747f893ad3801b3c4/Sources/CoreFoundation/CFSocket.c#L604-L605)).
> - The [January 2026 sockets draft](https://github.com/apple/swift-system/pull/281)'s TCP server, client and UDP examples, which are illustrative rather than from an adopter.

## Proposed solution

> TODO (prose): one paragraph. Operations on `SocketDescriptor`: `open`, `close`, `shutdown`, `pair`, `bind`, `listen`, `accept`, `connect`, `send`, `receive` (with to/from forms), local and peer address; `RawSpan`/`OutputRawSpan` buffers plus unsafe buffer and `sockaddr` pointer overloads; cross-platform non-blocking mode; two Windows-only `ioctlsocket` queries. Every operation `throws(SocketError)`. Socket options are in [SYS-0023](0023-socket-options.md).

## Detailed design

> TODO (prose): see the Appendix for Swift to C mappings. All API is `@_alwaysEmitIntoClient`. Every operation `throws(SocketError)` (`Errno` on Unix, the Winsock error type on Windows; [SYS-0019](0019-socket-descriptor.md)). Operations that can fail with `EINTR` take `retryOnInterrupt: Bool = true`, following `FileDescriptor` ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed); EINTR table below).

### Creation and lifecycle

```swift
extension SocketDescriptor {
  /// Creates a socket. The corresponding C function is `socket` (Windows: `WSASocketW`).
  public static func open(
    _ domain: Domain,
    _ type: ConnectionType,
    protocol: ProtocolID = .default,
    options: OpenOptions = []
  ) throws(SocketError) -> SocketDescriptor

  /// Closes the socket; never retried after `EINTR`. The corresponding C function is `close` (Windows: `closesocket`).
  public func close() throws(SocketError)

  /// Shuts down part of a full-duplex connection. The corresponding C function is `shutdown`.
  public func shutdown(_ how: ShutdownKind) throws(SocketError)

  #if !os(Windows)
  /// Creates a pair of connected sockets; the ends are interchangeable. The corresponding C function is `socketpair`.
  public static func pair(
    _ domain: Domain,
    _ type: ConnectionType,
    protocol: ProtocolID = .default,
    options: OpenOptions = []
  ) throws(SocketError) -> (SocketDescriptor, SocketDescriptor)
  #endif
}
```

> TODO (prose): `open` has no `retryOnInterrupt` (POSIX `socket()` lists no `EINTR`). Windows `open` passes `WSA_FLAG_OVERLAPPED`, matching `socket()`'s default ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed)).

### Connections

```swift
extension SocketDescriptor {
  /// Binds the socket to a local address. The corresponding C function is `bind`.
  public func bind(
    to address: SocketAddress,
    retryOnInterrupt: Bool = true
  ) throws(SocketError)

  /// Marks the socket as accepting connections; `backlog` is clamped to `CInt`. The corresponding C function is `listen`.
  public func listen(backlog: Int) throws(SocketError)

  /// Connects the socket to an address; not retried after `EINTR`. The corresponding C function is `connect`.
  public func connect(to address: SocketAddress) throws(SocketError)

  /// Accepts a connection. The corresponding C function is `accept`.
  public func accept(retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection and stores the peer's address in `client`. The corresponding C function is `accept`.
  public func accept(
    client: inout SocketAddress,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)  // where accept4 exists; Darwin from macOS 27 if its SDK has it
  /// Accepts a connection, applying `options` atomically. The corresponding C function is `accept4`.
  public func accept(
    options: OpenOptions,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection with `options` and stores the peer's address. The corresponding C function is `accept4`.
  public func accept(
    client: inout SocketAddress,
    options: OpenOptions,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor
  #endif
}
```

> TODO (prose): `bind` takes `retryOnInterrupt` because Linux and FreeBSD `AF_UNIX` binds can fail with `EINTR` ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed)). `listen` clamping and kernel maximums ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed)); why `connect` has no `retryOnInterrupt` and how to finish an interrupted or non-blocking connect (wait for writability, then read the pending error: `SO_ERROR`, [SYS-0023](0023-socket-options.md)'s `pendingError()`; second-`connect` table below; [spec §13](sockets-spec.md#13-per-platform-behavior)). `accept(options:)` exists wherever the OS has `accept4`, as `duplicate(as:options:)` exists wherever it has `dup3`.

### Sending and receiving

```swift
extension SocketDescriptor {
  /// Sends bytes on a connected socket; returns the count sent. The corresponding C function is `send`.
  public func send(
    _ buffer: RawSpan,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Sends bytes to `address`; returns the count sent. The corresponding C function is `sendto`.
  public func send(
    _ buffer: RawSpan,
    to address: SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes into `buffer`; returns the kernel's count. The corresponding C function is `recv`.
  public func receive(
    into buffer: inout OutputRawSpan,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes and stores the sender's address; returns the kernel's count. The corresponding C function is `recvfrom`.
  public func receive(
    into buffer: inout OutputRawSpan,
    sender: inout SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int
}
```

```swift
extension SocketDescriptor {
  /// Sends bytes from an unsafe buffer. The corresponding C function is `send`.
  @unsafe public func send(
    _ buffer: UnsafeRawBufferPointer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Sends bytes from an unsafe buffer to `address`. The corresponding C function is `sendto`.
  @unsafe public func send(
    _ buffer: UnsafeRawBufferPointer,
    to address: SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes into an unsafe buffer; returns the kernel's count. The corresponding C function is `recv`.
  @unsafe public func receive(
    into buffer: UnsafeMutableRawBufferPointer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes into an unsafe buffer and stores the sender's address. The corresponding C function is `recvfrom`.
  @unsafe public func receive(
    into buffer: UnsafeMutableRawBufferPointer,
    sender: inout SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int
}
```

> TODO (prose): `receive(into: inout OutputRawSpan)` precondition (free capacity, since 0 reads as end of stream), advance by min(count, free capacity), return value is the kernel's count (Linux `MSG_TRUNC` input returns the full datagram length), Windows oversized datagram throws `.messageTooLong` without advancing ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed)). Would-block throws `.wouldBlock` (`.nowInProgress` for Unix `connect`), as `FileDescriptor.read` does. Darwin installs and leaks descriptors a peer passes to a plain `receive`; point to [SYS-0022](0022-socket-messages.md)'s `receiveMessage` ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed)). Span-taking entries need the standard library's span availability ([spec Notation](sockets-spec.md#notation)).

### Local and peer address

```swift
extension SocketDescriptor {
  /// Returns the socket's local address. The corresponding C function is `getsockname`.
  public func localAddress() throws(SocketError) -> SocketAddress

  /// Returns the connected peer's address. The corresponding C function is `getpeername`.
  public func peerAddress() throws(SocketError) -> SocketAddress
}
```

> TODO (prose): no `get` prefix, and getters return the value, as released System's `stat()` does; the January draft's `get`-prefixed spelling is in **Alternatives considered**. `accept(client:)` and `receive(into:sender:)` fill an `inout` address, so a server loop reuses one; returning it is in **Alternatives considered**.

### C address pointer overloads

```swift
extension SocketDescriptor {
  /// Binds to a C socket address of `addressLength` bytes. The corresponding C function is `bind`.
  @unsafe public func bind(
    to address: UnsafePointer<CInterop.SockAddr>,
    addressLength: CInterop.SocketLength,
    retryOnInterrupt: Bool = true
  ) throws(SocketError)

  /// Connects to a C socket address of `addressLength` bytes. The corresponding C function is `connect`.
  @unsafe public func connect(
    to address: UnsafePointer<CInterop.SockAddr>,
    addressLength: CInterop.SocketLength
  ) throws(SocketError)

  /// Accepts a connection; `clientLength` is the buffer's capacity in and the address length out. The corresponding C function is `accept`.
  @unsafe public func accept(
    client: UnsafeMutablePointer<CInterop.SockAddr>,
    clientLength: inout CInterop.SocketLength,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
  /// Accepts a connection with `options` into a C address buffer. The corresponding C function is `accept4`.
  @unsafe public func accept(
    client: UnsafeMutablePointer<CInterop.SockAddr>,
    clientLength: inout CInterop.SocketLength,
    options: OpenOptions,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor
  #endif

  /// Sends bytes to a C socket address. The corresponding C function is `sendto`.
  @unsafe public func send(
    _ buffer: RawSpan,
    to address: UnsafePointer<CInterop.SockAddr>,
    addressLength: CInterop.SocketLength,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes and writes the sender's address to a C buffer. The corresponding C function is `recvfrom`.
  @unsafe public func receive(
    into buffer: inout OutputRawSpan,
    sender: UnsafeMutablePointer<CInterop.SockAddr>,
    senderLength: inout CInterop.SocketLength,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Writes the local address to a C buffer. The corresponding C function is `getsockname`.
  @unsafe public func localAddress(
    into address: UnsafeMutablePointer<CInterop.SockAddr>,
    addressLength: inout CInterop.SocketLength
  ) throws(SocketError)

  /// Writes the peer's address to a C buffer. The corresponding C function is `getpeername`.
  @unsafe public func peerAddress(
    into address: UnsafeMutablePointer<CInterop.SockAddr>,
    addressLength: inout CInterop.SocketLength
  ) throws(SocketError)
}
```

> TODO (prose): one pointer-plus-length overload per address-taking operation, no overloads per concrete C struct; the pointer keeps the safe label and the length is named after it; no `unsafe` in labels, as `FileDescriptor.read(into:)` ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed)). The local and peer address forms take `into:`, since their safe forms have no argument.

> TODO (prose): pointer-address forms exist for the span forms and the plain and `options:` accepts only. The unsafe-buffer `send(_:to:)`/`receive(into:sender:)` and the `nonBlocking:` accepts get none, since no surveyed adopter needs them.

### Non-blocking mode

```swift
extension SocketDescriptor {
  /// Turns non-blocking mode on or off. The corresponding C function is `fcntl` (Windows: `ioctlsocket` with `FIONBIO`).
  public func setNonBlocking(_ enabled: Bool) throws(SocketError)

  #if !os(Windows)
  /// Returns whether the socket is in non-blocking mode. The corresponding C function is `fcntl`.
  public func isNonBlocking() throws(SocketError) -> Bool
  #endif

  /// Creates a socket in the requested mode; `nonBlocking` wins over `options`. The corresponding C function is `socket` (Windows: `WSASocketW`, then `ioctlsocket` with `FIONBIO`).
  public static func open(
    _ domain: Domain,
    _ type: ConnectionType,
    protocol: ProtocolID = .default,
    options: OpenOptions = [],
    nonBlocking: Bool
  ) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection in the requested mode, on every platform. The corresponding C function is `accept4` or `accept`.
  public func accept(
    nonBlocking: Bool,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection in the requested mode and stores the peer's address. The corresponding C function is `accept4` or `accept`.
  public func accept(
    client: inout SocketAddress,
    nonBlocking: Bool,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor
}
```

> TODO (prose): fused forms use `SOCK_NONBLOCK` where it exists, otherwise `fcntl`/`ioctlsocket` right after creation, so they are two steps on Darwin and Windows. `nonBlocking:` has no default, so it never competes with the plain overloads. The fused `accept` always sets the mode, because plain `accept` inherits the listener's mode on Darwin, FreeBSD, OpenBSD and Windows but not on Linux or Android. Darwin `fcntl(F_SETFL)` on a socket can fail with `EINVAL`. On Darwin and Windows, if setting the mode fails, the fused forms close the new socket and throw, as swift-nio does ([spec §11](sockets-spec.md#11-non-blocking-p3-layer-2-settled)).

### Windows `ioctlsocket` queries

```swift
#if os(Windows)
extension SocketDescriptor {
  /// Returns the number of bytes ready to read (datagram sockets: all queued bytes). The corresponding C function is `ioctlsocket` with `FIONREAD`.
  public func readableByteCount() throws(SocketError) -> Int

  /// Returns whether all out-of-band data has been read. The corresponding C function is `ioctlsocket` with `SIOCATMARK`.
  public func isAtOutOfBandMark() throws(SocketError) -> Bool
}
#endif
```

> TODO (prose): why typed methods and no raw wrapper: `ioctlsocket` has exactly three commands, and `FIONBIO` is already `setNonBlocking` ([spec §8](sockets-spec.md#8-operations-p3-settled-the-windows-ioctlsocket-methods-and-sigpipe-handling-proposed)).

### SIGPIPE

> TODO (prose): on Unix, sending on a connection the peer has closed raises SIGPIPE, which by default ends the process with no error. `send` passes exactly the caller's flags, as `FileDescriptor.write` does; the docs list the opt-outs. `.noSignal` has no effect on Windows, so the same code compiles everywhere. POSIX: `EPIPE` "shall still be returned" when `MSG_NOSIGNAL` suppresses the signal.

| Platform | `MessageFlags.noSignal` (`MSG_NOSIGNAL`) | `SocketOption.noSigPipe` (`SO_NOSIGPIPE`; set with [SYS-0023](0023-socket-options.md)) | Other |
|---|---|---|---|
| Darwin | macOS 11 and later | yes | `fcntl(F_SETNOSIGPIPE)` sets the same flag |
| Linux, Android | yes | no | |
| FreeBSD | yes | yes | |
| OpenBSD | yes | no | only per call, or ignoring the signal process-wide |
| Windows | value 0, no effect | no | no signal |

### Per-platform behavior

| Behavior | Darwin | Linux, Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|
| `accept` inherits the listener's mode | yes: all file status flags | no | yes: non-blocking and async | yes: non-blocking only | yes |
| `accept4(..., 0)` | n/a | blocking | blocking | blocking | n/a |
| Non-blocking `connect` | `.nowInProgress` | `.nowInProgress`; `AF_UNIX` to a full backlog gives `.wouldBlock` | `.nowInProgress` | `.nowInProgress` | `.wouldBlock`; `select` reports failure in exceptfds |
| Finishing a connect | wait for writability, then read `SO_ERROR` | same | same | same | same, but a failure shows in exceptfds |
| Broken connection on send | SIGPIPE, or `.brokenPipe` when suppressed | same | same | same | `.connectionReset`, `.connectionAbort`, `.networkReset` or `.socketShutdown`; no signal |
| `close` and `EINTR` | possible while lingering; the descriptor is released anyway | never | as Darwin | as Darwin | non-blocking with linger: `.wouldBlock` and the handle stays open |
| `connect` under `SA_RESTART` | never restarted | restarted, unless `SO_SNDTIMEO` is set | never restarted | never restarted | n/a |
| `accept`, `send`, `recv` under `SA_RESTART` | restarted | restarted, unless `SO_RCVTIMEO`/`SO_SNDTIMEO` is set | restarted | restarted | n/a |
| Datagram larger than the buffer | truncated; `MSG_TRUNC` reported | same; with `MSG_TRUNC` as an input flag, returns the full length | as Darwin | as Darwin | buffer filled, then `WSAEMSGSIZE` |
| Unbound `listen` / `getsockname` | autobinds; wildcard | autobinds; wildcard | as Darwin | as Darwin | `WSAEINVAL` for both |
| UDP receive after ICMP port unreachable | | | | | `.connectionReset` |

A second `connect` on the same socket:

| Platform | in progress, blocking | in progress, non-blocking | after the connection completes |
|---|---|---|---|
| Linux | blocks again until done | `EALREADY` | `0` the first time, then `EISCONN` |
| Darwin | `EISCONN` | `EALREADY` | `EISCONN` |
| FreeBSD | `EALREADY` | `EALREADY` | `EISCONN` |
| OpenBSD | `EALREADY` | `EALREADY` | `EISCONN` |
| Windows | n/a | `WSAEALREADY` (docs: treat `WSAEINVAL` and `WSAEWOULDBLOCK` the same way) | `WSAEISCONN` |

### Errors

> TODO (prose): the codes adopters branch on, per operation. Unix column is POSIX's ERRORS list filtered to commonly returned codes, plus kernel extras; Windows column is from each function's documentation. Swift names follow [SYS-0019](0019-socket-descriptor.md)'s naming rule. Same names don't mean the same behavior (non-blocking `connect`, no `EPIPE` on Windows).

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| `open` | `EAFNOSUPPORT`, `EPROTONOSUPPORT`, `EPROTOTYPE`, `EMFILE`, `ENFILE`, `ENOBUFS`, `EACCES` | `WSANOTINITIALISED`, `WSAEAFNOSUPPORT`, `WSAEPROTONOSUPPORT`, `WSAEPROTOTYPE`, `WSAESOCKTNOSUPPORT`, `WSAEMFILE`, `WSAENOBUFS`, `WSAEINVAL` |
| `pair` | `EAFNOSUPPORT`, `EOPNOTSUPP`, `EPROTONOSUPPORT`, `EMFILE`, `ENFILE` | n/a |
| `bind` | `EADDRINUSE`, `EADDRNOTAVAIL`, `EACCES`, `EINVAL` (already bound); `AF_UNIX`: `ENOENT`, `EROFS`, `ENAMETOOLONG`, `EADDRINUSE` (path exists); Linux and FreeBSD `AF_UNIX`: `EINTR` | `WSAEADDRINUSE`, `WSAEADDRNOTAVAIL`, `WSAEACCES`, `WSAEINVAL`, `WSAEFAULT`, `WSAENOBUFS` |
| `listen` | `EINVAL`, `EOPNOTSUPP`, `EDESTADDRREQ`; Linux also `EADDRINUSE` (autobind at listen) | `WSAEINVAL` (not bound: no autobind), `WSAEADDRINUSE`, `WSAEISCONN`, `WSAEOPNOTSUPP`, `WSAEMFILE`, `WSAENOBUFS` |
| `connect` | `EINPROGRESS`, `EALREADY`, `EISCONN`, `ECONNREFUSED`, `ETIMEDOUT`, `ENETUNREACH`, `EHOSTUNREACH`, `EADDRINUSE`, `EADDRNOTAVAIL`, `ECONNRESET`, `EINTR`, `EACCES`; Linux `AF_UNIX`: `EAGAIN` | `WSAEWOULDBLOCK`, `WSAEALREADY`, `WSAEISCONN`, `WSAECONNREFUSED`, `WSAETIMEDOUT`, `WSAENETUNREACH`, `WSAEHOSTUNREACH`, `WSAEADDRINUSE`, `WSAEADDRNOTAVAIL`, `WSAEACCES` |
| `accept` | `EAGAIN`, `ECONNABORTED`, `EINTR`, `EMFILE`, `ENFILE`, `ENOBUFS`, `EINVAL` (not listening), `EPROTO` | `WSAEWOULDBLOCK`, `WSAECONNRESET` (peer gave up before accept), `WSAEINVAL` (`listen` not called), `WSAEMFILE`, `WSAENOBUFS` |
| `send`, `send(_:to:)` | `EAGAIN`, `EPIPE`, `ECONNRESET`, `EMSGSIZE`, `ENOBUFS`, `ENOTCONN`, `EDESTADDRREQ`, `EINTR`, `EACCES`, `ENETUNREACH`, `EHOSTUNREACH` | `WSAEWOULDBLOCK`, `WSAECONNRESET`, `WSAECONNABORTED`, `WSAENETRESET`, `WSAESHUTDOWN`, `WSAEMSGSIZE`, `WSAENOBUFS`, `WSAENOTCONN`, `WSAETIMEDOUT`, `WSAEHOSTUNREACH`, `WSAEACCES` |
| `receive`, `receive(into:sender:)` | `EAGAIN`, `ECONNRESET`, `ENOTCONN`, `ETIMEDOUT`, `EINTR`, `ENOBUFS` | `WSAEWOULDBLOCK`, `WSAECONNRESET` (UDP: an earlier send drew ICMP port unreachable), `WSAECONNABORTED`, `WSAENETRESET`, `WSAEMSGSIZE` (datagram truncated; Unix instead returns the truncated length and sets `MSG_TRUNC`), `WSAESHUTDOWN`, `WSAETIMEDOUT`, `WSAENOTCONN` |
| `shutdown` | `ENOTCONN`, `EINVAL` | `WSAENOTCONN`, `WSAEINVAL`, `WSAECONNABORTED`, `WSAECONNRESET` |
| `close` | `EBADF`; `EINTR` (Darwin, FreeBSD, OpenBSD only, while lingering; descriptor released); `EIO` | `WSAENOTSOCK`, `WSAEWOULDBLOCK` (handle still open), `WSAEINTR` |
| `localAddress()` | `EBADF`, `ENOTSOCK`, `ENOBUFS`, `EINVAL` | `WSAEINVAL` (not bound; Unix returns a wildcard address), `WSAEFAULT` |
| `peerAddress()` | `ENOTCONN`, `EINVAL` | `WSAENOTCONN`, `WSAEFAULT` |
| `setNonBlocking` | `EBADF` | `WSAEINVAL` (`setNonBlocking(false)` while `WSAEventSelect`/`WSAAsyncSelect` is active), `WSAENOTSOCK`, `WSAEFAULT` |
| `isNonBlocking` | `EBADF` | n/a |
| `readableByteCount`, `isAtOutOfBandMark` | n/a | `WSANOTINITIALISED`, `WSAENETDOWN`, `WSAEINPROGRESS`, `WSAENOTSOCK`, `WSAEFAULT` |

Can each call fail with `EINTR`?

| Operation | POSIX | Darwin | Linux | FreeBSD | OpenBSD |
|---|---|---|---|---|---|
| `socket`, `socketpair`, `listen`, `shutdown`, `getsockname` | no | no | no | no | no |
| `bind` | no | no | `AF_UNIX` only | `AF_UNIX` only | not found |
| `accept`, `accept4` | yes | yes | yes | yes | yes |
| `connect` | yes (continues asynchronously) | yes, never restarted | yes; restarted under `SA_RESTART` unless `SO_SNDTIMEO` | yes, never restarted | yes, never restarted |
| `send`, `sendto`, `recv`, `recvfrom` | yes (only before any data) | yes | yes | yes | yes |
| `close` | unspecified | while lingering only; descriptor released | never | while lingering only; descriptor released | while lingering only; descriptor released |
| `fcntl` `F_GETFL`/`F_SETFL` | no | no | no | no | no |

### Platform availability

Per-platform availability is in the [Appendix](#platform-availability-1).

## Windows

> TODO (prose): what's shared, what diverges. Facts:

- `SocketDescriptor` stores a `SOCKET` and has no `FileDescriptor` conversion ([SYS-0019](0019-socket-descriptor.md)).
- Winsock must be started before any socket call (`WSAStartup`). System does it lazily, on the first call that touches Winsock, once per process, and never calls `WSACleanup` ([SYS-0019](0019-socket-descriptor.md)). A startup failure throws `Win32.SocketError` from that call.
- Inheritance: sockets are inheritable by child processes by default. `WSASocketW` takes `WSA_FLAG_NO_HANDLE_INHERIT` (0x80; Windows 7 SP1 and later) to turn this off atomically. `options: [.closeOnExec]` passes it, as `FileDescriptor.OpenOptions.closeOnExec` is `O_NOINHERIT` on Windows. An accepted socket keeps the listener's inheritable or non-inheritable state (Microsoft documents only "same properties as socket s"; .NET's Windows tests and Rust std rely on it). For review by Windows experts.
- `close` is `closesocket`. On a non-blocking socket with a nonzero linger it can fail with `.wouldBlock` while the handle stays open; System doesn't retry (as `FileDescriptor.close()` never does), and the docs tell the caller to call `close()` again, or to clear the linger or switch to blocking first.
- `pair` is unavailable. A loopback emulation (as swift-corelibs-foundation does) could come later.
- Errors are `Win32.SocketError` ([SYS-0019](0019-socket-descriptor.md)). A non-blocking `connect` throws `.wouldBlock`, not `.nowInProgress`.
- No SIGPIPE: a broken connection gives `.connectionReset`, `.connectionAbort`, `.networkReset` or `.socketShutdown`.
- A datagram larger than the buffer: Winsock fills the buffer, then `receive` throws `.messageTooLong`; the span doesn't advance. A UDP receive after an ICMP port unreachable throws `.connectionReset`.
- Non-blocking: `setNonBlocking` uses `ioctlsocket(FIONBIO)`. Windows can't report the mode, so `isNonBlocking()` is unavailable.

`int ioctlsocket(SOCKET s, long cmd, u_long *argp)` commands:

| Command | Argument | Swift |
|---|---|---|
| `FIONBIO` | `u_long` in | `setNonBlocking(_:)` |
| `FIONREAD` | `u_long` out; for datagram sockets, all queued bytes | `readableByteCount()` |
| `SIOCATMARK` | `BOOL` out | `isAtOutOfBandMark()` |

`FIOASYNC` is defined in the headers, but `ioctlsocket` doesn't support it.

## Source compatibility

> TODO (prose): additive; adds no top-level names (everything is on `SocketDescriptor`).

## ABI compatibility

> TODO (prose): additive and ABI-compatible; all API is `@_alwaysEmitIntoClient`.

## Implications on adoption

> TODO (prose): freely adoptable; per-member availability needs `#if` guards (`pair`, `accept(options:)`, `isNonBlocking`, the Windows queries); span-taking entries carry the standard library's span availability.

## Future directions

> TODO (prose): pointers, each one line:

- Readiness polling, and with it a helper that finishes a connect in progress (out of scope).
- `IORing` socket requests; file control (`fcntl`). Separate efforts.
- Messages: `sendmsg`/`recvmsg`, ancillary data, batches ([SYS-0022](0022-socket-messages.md)).
- Socket options: get and set per level, and typed accessors ([SYS-0023](0023-socket-options.md)).
- A Windows `pair` emulated over loopback.
- An `InputSpan`-style send that tracks consumption (the January draft's future direction).
- async/await integration.
- `sendfile`/`TransmitFile`; overlapped I/O (`AcceptEx`, `ConnectEx`); a `WSAIoctl` wrapper.

## Alternatives considered

In the lists below, "Lost" introduces why an alternative wasn't chosen.

- **`retryOnInterrupt` on `open`** (January draft): POSIX `socket()` lists no `EINTR`.
- **`retryOnInterrupt` on `connect`**: an interrupted connect keeps going asynchronously, and a retry gets a different result on each platform (second-`connect` table).
- **`retryOnInterrupt` left off `bind`, with the rule restated as "operations POSIX lists with `EINTR`"**: lost; Linux (`mutex_lock_interruptible`) and FreeBSD (`V_PCATCH`) `AF_UNIX` binds can fail with `EINTR`, and released System's `stat` and `duplicate` take it though POSIX lists no `EINTR`.
- **`accept(options:)` as `accept` plus `fcntl`/`ioctlsocket` where `accept4` is missing**: lost; not atomic, and silently mapping one onto the other hides that inheritance differs by platform. Released `duplicate(as:options:)` (`dup3`) isn't emulated either.
- **`accept(options:)` available everywhere, calling plain `accept` where `accept4` is missing**: lost; on Darwin the set's members express only `[]`, but on Windows a mismatch with the listener's inheritance needs `SetHandleInformation` after accepting, which isn't atomic, and released System doesn't emulate `dup3`.
- **`accept(options:)` unavailable on Darwin and Windows whatever their SDKs add**: lost; `duplicate(as:options:)` is available on Darwin from macOS 27, where `dup3` arrived.
- **`accept` returning `(SocketDescriptor, client: SocketAddress)`, and `receive` returning `(count, sender)`**: lost; a server loop reuses one address, `receive` already returns the count and fills an `inout` buffer, and a returning form needs new names, since it would differ from `accept()` and `receive(into:)` only in return type. `accept()` followed by `peerAddress()` already gives the value shape (swift-nio's). For it: shipped System returns results (`stat()`, and `localAddress()` here), and `SocketAddress` stores its bytes inline, so a returned address allocates nothing.
- **Non-throwing would-block variants returning `nil`** (swift-nio's shape): typed throws already make `.wouldBlock` allocation-free, and `FileDescriptor.read` throws.
- **A helper that finishes a non-blocking `connect`**: it needs readiness polling, which is out of scope.
- **`receive(filling:)` looping variant** (January draft): streams are unbounded and datagrams discrete; `MessageFlags.waitForAll` covers "wait for N bytes".
- **`MutableRawSpan` for receive** (January draft): `OutputRawSpan` models a partial write of the buffer.
- **A labeled tuple from `pair`** (as `pipe()`'s `readEnd`/`writeEnd`): the two ends are interchangeable.
- **The January draft's `getLocalAddress(into:)`/`getPeerAddress(into:)`, filling an `inout` address**: lost to `localAddress()`/`peerAddress()` returning values; released System has no `get` prefix and returns values (`stat()`).
- **Overloads per concrete C address type** (`sockaddr_in`, `sockaddr_in6`, ...): one `sockaddr` pointer plus a length covers them all.
- **`unsafe` in pointer-overload labels**: the pointer type already makes the overload unsafe (SE-0458), and `FileDescriptor.read(into:)` has no such label.
- **`send` adding `MSG_NOSIGNAL` automatically**: lost; `send` passes the caller's flags unchanged, as `FileDescriptor.write` does.
- **Retrying a Windows `close` that fails with `.wouldBlock`**: `FileDescriptor.close()` never retries.
- **A raw `ioctlsocket` wrapper**: lost; it has only three commands, and `FIONBIO` is already `setNonBlocking`.
- **Pointer-address forms for the unsafe-buffer send and receive and the `nonBlocking:` accepts**: lost for now; no surveyed adopter needs them.
- **A default for `nonBlocking:`**: would make `open(.ipv4, .stream)` ambiguous.
- **Fused `nonBlocking:` forms that leave the new socket open when setting the mode fails**: lost; every caller would write its own cleanup (swift-nio closes it, `BaseSocket.swift:193-200`).
- **`listen(backlog:)` trapping above `CInt.max`**: lost; every kernel caps the backlog at its own maximum anyway.
- **Allowing zero free capacity in `receive(into:)`**: lost; a 0 return reads as end of stream, and a datagram would be discarded.
- **Windows `open` without `WSA_FLAG_OVERLAPPED`**: lost; `SO_RCVTIMEO` and `SO_SNDTIMEO` then silently never take effect.

Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy) is being discussed separately for all of System's descriptor types; this pitch follows `FileDescriptor`'s copyable model.

## Open questions

None.

## Appendix

### Swift API to C mappings

| Swift | C (Unix) | C (Windows) |
|---|---|---|
| `open(_:_:protocol:options:)` | `socket` | `WSASocketW(..., WSA_FLAG_OVERLAPPED)` |
| `close()` | `close` | `closesocket` |
| `shutdown(_:)` | `shutdown` | `shutdown` |
| `pair(_:_:protocol:options:)` | `socketpair` | n/a |
| `bind(to:retryOnInterrupt:)`, `bind(to:addressLength:retryOnInterrupt:)` | `bind` | `bind` |
| `listen(backlog:)` | `listen` | `listen` |
| `connect(to:)`, `connect(to:addressLength:)` | `connect` | `connect` |
| `accept(retryOnInterrupt:)`, `accept(client:...)` | `accept` | `accept` |
| `accept(options:...)`, `accept(client:options:...)` | `accept4` | n/a |
| `send(_:flags:retryOnInterrupt:)` | `send` | `send` |
| `send(_:to:...)` | `sendto` | `sendto` |
| `receive(into:flags:retryOnInterrupt:)` | `recv` | `recv` |
| `receive(into:sender:...)` | `recvfrom` | `recvfrom` |
| `localAddress()`, `localAddress(into:addressLength:)` | `getsockname` | `getsockname` |
| `peerAddress()`, `peerAddress(into:addressLength:)` | `getpeername` | `getpeername` |
| `setNonBlocking(_:)` | `fcntl(F_GETFL/F_SETFL, O_NONBLOCK)` | `ioctlsocket(FIONBIO)` |
| `isNonBlocking()` | `fcntl(F_GETFL)` | n/a |
| `open(_:_:protocol:options:nonBlocking:)` | `socket` with `SOCK_NONBLOCK`, or `socket` then `fcntl` (Darwin) | `WSASocketW` then `ioctlsocket(FIONBIO)` |
| `accept(nonBlocking:...)`, `accept(client:nonBlocking:...)` | `accept4`, or `accept` then `fcntl` (Darwin) | `accept` then `ioctlsocket(FIONBIO)` |
| `readableByteCount()` | n/a | `ioctlsocket(FIONREAD)` |
| `isAtOutOfBandMark()` | n/a | `ioctlsocket(SIOCATMARK)` |

### Platform availability

| Pitch | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| Socket operations | yes | yes | yes | yes | yes | yes | yes |

Members not available everywhere:

| Member | Darwin | Linux | Android | FreeBSD | OpenBSD | Windows | Note |
|---|---|---|---|---|---|---|---|
| `pair(_:_:protocol:options:)` | yes | yes | yes | yes | yes | no | Winsock has no `socketpair` |
| `accept(options:)`, `accept(client:options:)` and its pointer form | from macOS 27 if its SDK has `accept4` (unverified) | yes | yes | yes | yes | no | `accept4` |
| `isNonBlocking()` | yes | yes | yes | yes | yes | no | Windows can't report the mode |
| `readableByteCount()`, `isAtOutOfBandMark()` | no | no | no | no | no | yes | Windows `ioctlsocket` |

> TODO (prose): `OpenOptions` has no members on Darwin ([SYS-0019](0019-socket-descriptor.md)), so `open(options:)` takes only `[]` there; on Windows its only member is `closeOnExec` (`WSA_FLAG_NO_HANDLE_INHERIT`). Span-taking entries carry the standard library's span availability.
