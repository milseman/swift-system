# Socket Operations for Swift System

* Proposal: [SYS-0021](0021-socket-operations.md)
* Authors: [Michael Ilseman](https://github.com/milseman), [Karoy Lorentey](https://github.com/lorentey)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: TBD

#### Revision history

* **v1** Initial version

## Introduction

We propose adding socket operations to Swift System, allowing systems-level Swift programs to create sockets, connect them, and send and receive data, on Darwin, Linux, Android, FreeBSD, OpenBSD and Windows.

This proposal is the third in the sockets series, after [SYS-0019](0019-socket-descriptor.md) (Socket Descriptors) and [SYS-0020](0020-socket-addresses-and-resolution.md) (Socket Addresses and Name Resolution). It adds the operations as methods on `SocketDescriptor`, along with non-blocking mode. Messages and socket options come in [SYS-0022](0022-socket-messages.md) and [SYS-0023](0023-socket-options.md).

## Motivation

The socket calls themselves are the same on every Unix platform, and Winsock follows them closely. What differs is the work around them: creating or accepting a socket that's already non-blocking, keeping a send on a broken connection from raising `SIGPIPE`, and on Windows, `ioctlsocket` in place of `fcntl`. Each package works these out for itself, per platform.

### Non-blocking accept

swift-nio makes a socket non-blocking in four ways: with [`SOCK_NONBLOCK` when it creates one on Linux](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocket.swift#L182-L185), with `accept4` and `SOCK_NONBLOCK` when it accepts one on Linux, and otherwise after the fact, with [`fcntl`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/System.swift#L1083-L1087) or, on Windows, [`ioctlsocket`](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BSDSocketAPIWindows.swift#L620-L622). When that second step fails, NIO has to close the new socket itself.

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
            let listener = SocketDescriptor(rawValue: fd)
            accepted = try setNonBlocking ? listener.accept(nonBlocking: true) : listener.accept()
        } catch SocketError.wouldBlock {
            return nil
        }
        return try Socket(socket: accepted.rawValue)
    }
}
```

`accept(nonBlocking:)` uses `accept4` where the OS has it, and otherwise sets the mode itself and closes the new socket if that fails, so the `#if`s and the cleanup go away. `SocketDescriptor(rawValue:)` takes NIO's handle type on every platform (`CInt` on Unix, `SOCKET` on Windows). Errors other than would-block throw `SocketError` here; NIO would still convert them to its own `IOError`, as its wrappers do today, and that conversion is left out. On Darwin, `fcntl` sometimes fails with `EINVAL` when setting the mode; NIO turns that into `NIOFcntlFailedError` and keeps the listening socket open, so its conversion would map `EINVAL` from `accept(nonBlocking:)` the same way. NIO's `makeSocket` has the same shape: `SocketDescriptor.open(_:_:protocol:options:nonBlocking:)` replaces its creation and non-blocking steps, and its `IPV6_V6ONLY` setup stays as it is.

### SIGPIPE

On Unix, sending on a connection the peer has closed raises `SIGPIPE`, which ends the process by default. BlueSocket and swift-nio both opt out, differently on each platform. BlueSocket passes `MSG_NOSIGNAL` on Linux and sets `SO_NOSIGPIPE` elsewhere, calling `Glibc.send` or `Darwin.send` by name. swift-nio [ignores the signal process-wide on Linux, Android and OpenBSD, and sets `F_SETNOSIGPIPE` on Darwin](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/SocketProtocols.swift#L85-L113).

[BlueSocket's `write(from:bufSize:)`](https://github.com/Kitura/BlueSocket/blob/7b23a867008e0027bfd6f4d398d44720707bc8ca/Sources/Socket/Socket.swift#L2968-L3045) (excerpt; the TLS delegate path is left out):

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

With this proposal, the send needs neither the flag nor an `#if`:

```swift
let socket = SocketDescriptor(rawValue: self.socketfd)
var sent = 0
while sent < bufSize {
    let chunk = UnsafeRawBufferPointer(start: buffer.advanced(by: sent), count: Int(bufSize - sent))
    do {
        sent += try socket.send(chunk, retryOnInterrupt: false)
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

On Unix, `send` passes `MSG_NOSIGNAL` itself (see **SIGPIPE**). BlueSocket keeps its `SO_NOSIGPIPE` setup on Darwin: it also covers the TLS delegate's writes, and macOS before 11 ignores `MSG_NOSIGNAL`. `retryOnInterrupt: false` keeps BlueSocket's behavior of failing on `EINTR`.

## Proposed solution

We add the socket operations to `SocketDescriptor`: `open`, `close` and `shutdown`, and on Unix `pair`; `bind`, `listen`, `accept` and `connect`; `send` and `receive`, with forms that send to a destination or report the sender; and `localAddress()` and `peerAddress()`. Buffers are `RawSpan` and `OutputRawSpan`, with unsafe-buffer overloads. Most operations that take or return an address also have an overload that takes a C `sockaddr` pointer and a length (see **C address pointer overloads**).

`setNonBlocking(_:)` turns non-blocking mode on or off, and forms of `open` and `accept` with a `nonBlocking:` argument set it as they create the socket. On Windows, two `ioctlsocket` queries, `readableByteCount()` and `isAtOutOfBandMark()`, are also available; whether they should exist on Unix too is an open question (see **Windows `ioctlsocket` queries**).

Every operation throws `SocketError`. On Unix, every send passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE` throws `.brokenPipe` instead. That differs from C, and we'd especially like feedback on it (see **SIGPIPE**).

## Detailed design

See the **Appendix** for a table of Swift API to C mappings. All API is `@_alwaysEmitIntoClient`. Every operation throws `SocketError` (`Errno` on Unix, `Win32.SocketError` on Windows; see [SYS-0019](0019-socket-descriptor.md)). Operations that can fail with `EINTR` take `retryOnInterrupt: Bool = true`, following `FileDescriptor`, except `connect` and `close`, which are never retried; see the `EINTR` table below.

### Creation and lifecycle

```swift
extension SocketDescriptor {
  /// Creates a socket.
  ///
  /// The corresponding C function is `socket` (Windows: `WSASocketW`).
  public static func open(
    _ domain: Domain,
    _ type: ConnectionType,
    protocol: ProtocolID = .default,
    options: OpenOptions = []
  ) throws(SocketError) -> SocketDescriptor

  /// Closes the socket.
  ///
  /// It's never retried after `EINTR`. On Windows, a non-blocking socket with a nonzero linger time can throw `.wouldBlock`; the socket is then still
  /// open, and `close()` must be called again.
  ///
  /// The corresponding C function is `close` (Windows: `closesocket`).
  public func close() throws(SocketError)

  /// Shuts down part of a full-duplex connection.
  ///
  /// The corresponding C function is `shutdown`.
  public func shutdown(_ how: ShutdownKind) throws(SocketError)

  #if !os(Windows)
  /// Creates a pair of connected sockets.
  ///
  /// The two ends are interchangeable.
  ///
  /// The corresponding C function is `socketpair`.
  public static func pair(
    _ domain: Domain,
    _ type: ConnectionType,
    protocol: ProtocolID = .default,
    options: OpenOptions = []
  ) throws(SocketError) -> (SocketDescriptor, SocketDescriptor)
  #endif
}
```

`open` has no `retryOnInterrupt`, because POSIX lists no `EINTR` for `socket()`. On Windows, `open` passes `WSA_FLAG_OVERLAPPED`, matching `socket()`'s default, and `WSA_FLAG_NO_HANDLE_INHERIT`, so child processes don't inherit the socket (see **Windows**).

### Connections

```swift
extension SocketDescriptor {
  /// Binds the socket to a local address.
  ///
  /// The corresponding C function is `bind`.
  public func bind(
    to address: SocketAddress,
    retryOnInterrupt: Bool = true
  ) throws(SocketError)

  /// Marks the socket as accepting connections.
  ///
  /// `backlog` is clamped to `CInt`, and every platform caps it at its own maximum.
  ///
  /// The corresponding C function is `listen`.
  public func listen(backlog: Int) throws(SocketError)

  /// Connects the socket to an address.
  ///
  /// It's never retried after `EINTR`.
  ///
  /// The corresponding C function is `connect`.
  public func connect(to address: SocketAddress) throws(SocketError)

  /// Accepts a connection.
  ///
  /// The corresponding C function is `accept`.
  public func accept(retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection and stores the peer's address in `client`.
  ///
  /// The corresponding C function is `accept`.
  public func accept(
    client: inout SocketAddress,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)  // where the OS has accept4
  /// Accepts a connection, applying `options` atomically.
  ///
  /// The corresponding C function is `accept4`.
  public func accept(
    options: OpenOptions,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection with `options` and stores the peer's address.
  ///
  /// The corresponding C function is `accept4`.
  public func accept(
    client: inout SocketAddress,
    options: OpenOptions,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor
  #endif
}
```

`bind` takes `retryOnInterrupt`, because `AF_UNIX` binds on Linux and FreeBSD can fail with `EINTR`. `listen` clamps the backlog to a `CInt`, and every platform caps it at its own maximum.

`connect` has no `retryOnInterrupt`. An interrupted connect keeps going asynchronously, and a second `connect` gets a different result on each platform (see the table below).

An interrupted or non-blocking connect finishes when the socket becomes writable. On Windows, `select` reports a failed connect in its exception set, `exceptfds`, rather than as writable. [SYS-0023](0023-socket-options.md)'s `pendingError()` then reports the result.

`accept(options:)` exists only where the OS has `accept4`; it isn't emulated (see **Alternatives considered**).

### Sending and receiving

```swift
extension SocketDescriptor {
  /// Sends bytes on a connected socket; returns the count sent.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE` throws `Errno.brokenPipe` instead.
  ///
  /// The corresponding C function is `send`.
  public func send(
    _ buffer: RawSpan,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Sends bytes to `address`; returns the count sent.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE` throws `Errno.brokenPipe` instead.
  ///
  /// The corresponding C function is `sendto`.
  public func send(
    _ buffer: RawSpan,
    to address: SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes into `buffer`; returns the kernel's count.
  ///
  /// `buffer` must have free capacity, or this traps.
  ///
  /// The corresponding C function is `recv`.
  public func receive(
    into buffer: inout OutputRawSpan,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes and stores the sender's address; returns the kernel's count.
  ///
  /// `buffer` must have free capacity, or this traps.
  ///
  /// The corresponding C function is `recvfrom`.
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
  /// Sends bytes from an unsafe buffer.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE` throws `Errno.brokenPipe` instead.
  ///
  /// The corresponding C function is `send`.
  @unsafe public func send(
    _ buffer: UnsafeRawBufferPointer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Sends bytes from an unsafe buffer to `address`.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE` throws `Errno.brokenPipe` instead.
  ///
  /// The corresponding C function is `sendto`.
  @unsafe public func send(
    _ buffer: UnsafeRawBufferPointer,
    to address: SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes into an unsafe buffer; returns the kernel's count.
  ///
  /// The corresponding C function is `recv`.
  @unsafe public func receive(
    into buffer: UnsafeMutableRawBufferPointer,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes into an unsafe buffer and stores the sender's address.
  ///
  /// The corresponding C function is `recvfrom`.
  @unsafe public func receive(
    into buffer: UnsafeMutableRawBufferPointer,
    sender: inout SocketAddress,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int
}
```

`receive(into:)` requires the span to have free capacity, because a receive of 0 bytes reads as end of stream (and discards a datagram). The span advances by the returned count, up to its free capacity. The returned count is the kernel's, and with some flags it can be larger than the span's free capacity. On Windows, a datagram larger than the buffer throws `.messageTooLong`, and the span doesn't advance.

On a non-blocking socket, a call that would block throws `.wouldBlock` (`.nowInProgress` for `connect` on Unix), as `FileDescriptor.read` does.

On Darwin, a plain `receive` on a Unix-domain socket whose peer passes descriptors installs them and leaks them; to receive descriptors, use [SYS-0022](0022-socket-messages.md)'s `receiveMessage`.

### Local and peer address

```swift
extension SocketDescriptor {
  /// Returns the socket's local address.
  ///
  /// The corresponding C function is `getsockname`.
  public func localAddress() throws(SocketError) -> SocketAddress

  /// Returns the connected peer's address.
  ///
  /// The corresponding C function is `getpeername`.
  public func peerAddress() throws(SocketError) -> SocketAddress
}
```

`localAddress()` and `peerAddress()` return their value, as released System's `stat()` does. `accept(client:)` and `receive(into:sender:)` instead fill an `inout` address, so a server loop can reuse one (see **Alternatives considered**).

### C address pointer overloads

```swift
extension SocketDescriptor {
  /// Binds to a C socket address of `addressLength` bytes.
  ///
  /// The corresponding C function is `bind`.
  @unsafe public func bind(
    to address: UnsafePointer<CInterop.SockAddr>,
    addressLength: CInterop.SocketLength,
    retryOnInterrupt: Bool = true
  ) throws(SocketError)

  /// Connects to a C socket address of `addressLength` bytes.
  ///
  /// The corresponding C function is `connect`.
  @unsafe public func connect(
    to address: UnsafePointer<CInterop.SockAddr>,
    addressLength: CInterop.SocketLength
  ) throws(SocketError)

  /// Accepts a connection; `clientLength` is the buffer's capacity in and the address length out.
  ///
  /// The corresponding C function is `accept`.
  @unsafe public func accept(
    client: UnsafeMutablePointer<CInterop.SockAddr>,
    clientLength: inout CInterop.SocketLength,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  #if os(Linux) || os(Android) || os(FreeBSD) || os(OpenBSD)
  /// Accepts a connection with `options` into a C address buffer.
  ///
  /// The corresponding C function is `accept4`.
  @unsafe public func accept(
    client: UnsafeMutablePointer<CInterop.SockAddr>,
    clientLength: inout CInterop.SocketLength,
    options: OpenOptions,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor
  #endif

  /// Sends bytes to a C socket address.
  ///
  /// On Unix, passes `MSG_NOSIGNAL`, so a send that would raise `SIGPIPE` throws `Errno.brokenPipe` instead.
  ///
  /// The corresponding C function is `sendto`.
  @unsafe public func send(
    _ buffer: RawSpan,
    to address: UnsafePointer<CInterop.SockAddr>,
    addressLength: CInterop.SocketLength,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Receives bytes and writes the sender's address to a C buffer.
  ///
  /// The corresponding C function is `recvfrom`.
  @unsafe public func receive(
    into buffer: inout OutputRawSpan,
    sender: UnsafeMutablePointer<CInterop.SockAddr>,
    senderLength: inout CInterop.SocketLength,
    flags: MessageFlags = [],
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> Int

  /// Writes the local address to a C buffer.
  ///
  /// The corresponding C function is `getsockname`.
  @unsafe public func localAddress(
    into address: UnsafeMutablePointer<CInterop.SockAddr>,
    addressLength: inout CInterop.SocketLength
  ) throws(SocketError)

  /// Writes the peer's address to a C buffer.
  ///
  /// The corresponding C function is `getpeername`.
  @unsafe public func peerAddress(
    into address: UnsafeMutablePointer<CInterop.SockAddr>,
    addressLength: inout CInterop.SocketLength
  ) throws(SocketError)
}
```

Most operations that take or return an address have one overload taking a pointer and a length, with no overloads per concrete C struct. The pointer keeps the safe form's label, and the length is named after it; as with `FileDescriptor.read(into:)`, no label says `unsafe`. The local and peer address forms take `into:`, since their safe forms have no argument.

Pointer-address forms exist for the span forms and for the plain and `options:` accepts. The unsafe-buffer `send(_:to:)`/`receive(into:sender:)` and the `nonBlocking:` accepts have none; they can be added later.

### Non-blocking mode

```swift
extension SocketDescriptor {
  /// Turns non-blocking mode on or off.
  ///
  /// The corresponding C function is `fcntl` (Windows: `ioctlsocket` with `FIONBIO`).
  public func setNonBlocking(_ enabled: Bool) throws(SocketError)

  #if !os(Windows)
  /// Returns whether the socket is in non-blocking mode.
  ///
  /// The corresponding C function is `fcntl`.
  public func isNonBlocking() throws(SocketError) -> Bool
  #endif

  /// Creates a socket in the requested mode; the `nonBlocking` argument takes precedence over `.nonBlocking` in `options`.
  ///
  /// On Darwin and Windows, the mode is set right after creating the socket; if that fails, the socket is closed and
  /// the error is thrown.
  ///
  /// The corresponding C function is `socket` (Darwin: `socket`, then `fcntl`; Windows: `WSASocketW`, then
  /// `ioctlsocket` with `FIONBIO`).
  public static func open(
    _ domain: Domain,
    _ type: ConnectionType,
    protocol: ProtocolID = .default,
    options: OpenOptions = [],
    nonBlocking: Bool
  ) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection in the requested mode, on every platform.
  ///
  /// On Darwin and Windows, which have no `accept4`, the mode is set right after accepting; if that fails, the new
  /// socket is closed and the error is thrown.
  ///
  /// The corresponding C function is `accept4` (Darwin: `accept`, then `fcntl`; Windows: `accept`, then
  /// `ioctlsocket` with `FIONBIO`).
  public func accept(
    nonBlocking: Bool,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor

  /// Accepts a connection in the requested mode and stores the peer's address.
  ///
  /// On Darwin and Windows, which have no `accept4`, the mode is set right after accepting; if that fails, the new
  /// socket is closed and the error is thrown.
  ///
  /// The corresponding C function is `accept4` (Darwin: `accept`, then `fcntl`; Windows: `accept`, then
  /// `ioctlsocket` with `FIONBIO`).
  public func accept(
    client: inout SocketAddress,
    nonBlocking: Bool,
    retryOnInterrupt: Bool = true
  ) throws(SocketError) -> SocketDescriptor
}
```

The `nonBlocking:` forms use `SOCK_NONBLOCK` where it exists, and otherwise call `fcntl` or `ioctlsocket` right after creating the socket, so they're two steps on Darwin and Windows. If that second step fails, they close the new socket and throw, as swift-nio does. `accept(nonBlocking:)` always sets the mode, because plain `accept` inherits the listener's mode on Darwin, FreeBSD, OpenBSD and Windows, but not on Linux or Android. `nonBlocking:` has no default, so these forms never compete with the plain overloads.

### Windows `ioctlsocket` queries

```swift
#if os(Windows)
extension SocketDescriptor {
  /// Returns the number of bytes ready to read (datagram sockets: all queued bytes).
  ///
  /// The corresponding C function is `ioctlsocket` with `FIONREAD`.
  public func readableByteCount() throws(SocketError) -> Int

  /// Returns whether all out-of-band data has been read.
  ///
  /// Applies only to a stream socket with `SocketOption.outOfBandInline` set.
  ///
  /// The corresponding C function is `ioctlsocket` with `SIOCATMARK`.
  public func isAtOutOfBandMark() throws(SocketError) -> Bool
}
#endif
```

There's no general `ioctlsocket` wrapper: it has exactly three commands, and `FIONBIO` is already `setNonBlocking(_:)`, so the other two are typed methods. With them, Windows code needs no `WinSDK` call for `ioctlsocket`.

**Open question.** Both queries are Windows-only. Unix has the same two, `FIONREAD` through `ioctl` and `SIOCATMARK` through `ioctl` or `sockatmark()`, but on a datagram socket `FIONREAD` answers differently on each platform, and out-of-band data is discouraged for new code. We'd especially like feedback on whether either query should be cross-platform; the options are in **Alternatives considered**.

### SIGPIPE

On Unix, sending on a connection the peer has closed raises `SIGPIPE`, which by default ends the process with no error. Every send in this proposal and in [SYS-0022](0022-socket-messages.md) passes `MSG_NOSIGNAL` along with the caller's flags, so a send that would raise the signal throws `.brokenPipe` instead; POSIX requires `EPIPE` when `MSG_NOSIGNAL` suppresses the signal. Windows raises no signal. Portable code needs neither a flag nor `#if`, and passing `MessageFlags.noSignal` ([SYS-0019](0019-socket-descriptor.md)) is redundant.

**Open question.** This departs from C, where `send` raises the signal unless the caller passes `MSG_NOSIGNAL`, and from `FileDescriptor.write`, which raises it. `send` has no way to get the signal back, though a write through `fileDescriptor` still raises it. We'd especially like feedback on this choice; the pass-through alternative is the first entry in **Alternatives considered**.

Before macOS 11 and iOS 14, Darwin ignores `MSG_NOSIGNAL`; to suppress the signal there, set `SocketOption.noSigPipe` with [SYS-0023](0023-socket-options.md). The mechanisms per platform:

| Platform | `MSG_NOSIGNAL` (passed by every send) | `SocketOption.noSigPipe` (`SO_NOSIGPIPE`; set with [SYS-0023](0023-socket-options.md)) | Other |
|---|---|---|---|
| Darwin | macOS 11, iOS 14 and later | yes | `fcntl(F_SETNOSIGPIPE)` sets the same flag |
| Linux, Android | yes | no | |
| FreeBSD | yes | yes | |
| OpenBSD | yes | no | only per call, or ignoring the signal process-wide |
| Windows | unavailable | no | no signal |

### Per-platform behavior

| Behavior | Darwin | Linux, Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|
| `accept` inherits the listener's mode | yes: all file status flags | no | yes: non-blocking and async | yes: non-blocking only | yes |
| `accept4(..., 0)` | n/a | blocking | blocking | blocking | n/a |
| Non-blocking `connect` | `.nowInProgress` | `.nowInProgress`; `AF_UNIX` to a full backlog gives `.wouldBlock` | `.nowInProgress` | `.nowInProgress` | `.wouldBlock`; `select` reports failure in exceptfds |
| Finishing a connect | wait for writability, then read `SO_ERROR` | same | same | same | same, but a failure shows in exceptfds |
| Broken connection on send | `.brokenPipe`; before macOS 11 and iOS 14, `SIGPIPE` unless `noSigPipe` is set | `.connectionReset` if the peer reset the connection and that hasn't been reported yet, otherwise `.brokenPipe` | `.brokenPipe` | `.brokenPipe` | `.connectionReset`, `.connectionAbort`, `.networkReset` or `.socketShutdown`; no signal |
| `close` and `EINTR` | possible while lingering; the descriptor is released anyway. If the signal handler has `SA_RESTART`, the kernel restarts `close`, which then throws `EBADF` | never | possible while lingering; the descriptor is released anyway | as Darwin | non-blocking with linger: can fail with `.wouldBlock`, and the handle stays open |
| `accept`, `send`, `recv` under `SA_RESTART` | restarted | restarted, unless `SO_RCVTIMEO`/`SO_SNDTIMEO` is set | restarted | restarted | n/a |
| Datagram larger than the buffer | truncated silently; `receiveMessage` reports `.dataTruncated` ([SYS-0022](0022-socket-messages.md)) | same; with `MSG_TRUNC` as an input flag, returns the full length | as Linux | as Darwin | buffer filled, then `WSAEMSGSIZE` |
| Unbound `listen` / `getsockname` (IP sockets) | autobinds; wildcard | autobinds; wildcard | as Darwin | as Darwin | `WSAEINVAL` for both |
| UDP receive after ICMP port unreachable | connected sockets only: `.connectionRefused` | same | same | same | `.connectionReset`, connected or not |

A second `connect` on the same socket:

| Platform | in progress, blocking | in progress, non-blocking | after the connection completes |
|---|---|---|---|
| Linux | blocks again until done | `EALREADY` | `0` the first time, then `EISCONN` |
| Darwin | `EISCONN` | `EALREADY` | `EISCONN` |
| FreeBSD | `EALREADY` | `EALREADY` | `EISCONN` |
| OpenBSD | `EALREADY` | `EALREADY` | `EISCONN` |
| Windows | n/a | `WSAEALREADY` (Microsoft's `connect` page says to handle `WSAEINVAL` and `WSAEWOULDBLOCK` the same way) | `WSAEISCONN` |

### Errors

The table lists the codes callers commonly branch on, per operation. The same situation can throw different errors on Windows: a non-blocking `connect` that's still in progress throws `.wouldBlock` there, not `.nowInProgress`, and a send on a broken connection throws `.connectionReset`, `.connectionAbort`, `.networkReset` or `.socketShutdown`, not `.brokenPipe` (see **Windows**).

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| `open` | `EAFNOSUPPORT`, `EPROTONOSUPPORT`, `EPROTOTYPE`, `EMFILE`, `ENFILE`, `ENOBUFS`, `EACCES` | `WSASYSNOTREADY`, `WSAEAFNOSUPPORT`, `WSAEPROTONOSUPPORT`, `WSAEPROTOTYPE`, `WSAESOCKTNOSUPPORT`, `WSAEMFILE`, `WSAENOBUFS`, `WSAEINVAL` |
| `pair` | `EAFNOSUPPORT`, `EOPNOTSUPP`, `EPROTONOSUPPORT`, `EMFILE`, `ENFILE` | n/a |
| `bind` | `EADDRINUSE`, `EADDRNOTAVAIL`, `EACCES`, `EINVAL` (already bound); `AF_UNIX`: `ENOENT`, `EROFS`, `ENAMETOOLONG`, `EADDRINUSE` (path exists); Linux and FreeBSD `AF_UNIX`: `EINTR` | `WSAEADDRINUSE`, `WSAEADDRNOTAVAIL`, `WSAEACCES`, `WSAEINVAL`, `WSAEFAULT`, `WSAENOBUFS` |
| `listen` | `EINVAL`, `EOPNOTSUPP`, `EDESTADDRREQ`; Linux also `EADDRINUSE` (autobind at listen) | `WSAEINVAL` (not bound: no autobind), `WSAEADDRINUSE`, `WSAEISCONN`, `WSAEOPNOTSUPP`, `WSAEMFILE`, `WSAENOBUFS` |
| `connect` | `EINPROGRESS`, `EALREADY`, `EISCONN`, `ECONNREFUSED`, `ETIMEDOUT`, `ENETUNREACH`, `EHOSTUNREACH`, `EADDRINUSE`, `EADDRNOTAVAIL`, `ECONNRESET`, `EINTR`, `EACCES`; Linux `AF_UNIX`: `EAGAIN` | `WSAEWOULDBLOCK`, `WSAEALREADY`, `WSAEISCONN`, `WSAECONNREFUSED`, `WSAETIMEDOUT`, `WSAENETUNREACH`, `WSAEHOSTUNREACH`, `WSAEADDRINUSE`, `WSAEADDRNOTAVAIL`, `WSAEACCES` |
| `accept` | `EAGAIN`, `ECONNABORTED`, `EINTR`, `EMFILE`, `ENFILE`, `ENOBUFS`, `EINVAL` (not listening), `EPROTO` | `WSAEWOULDBLOCK`, `WSAECONNRESET` (peer gave up before accept), `WSAEINVAL` (`listen` not called), `WSAEMFILE`, `WSAENOBUFS` |
| `send`, `send(_:to:)` | `EAGAIN`, `EPIPE`, `ECONNRESET`, `EMSGSIZE`, `ENOBUFS`, `ENOTCONN`, `EDESTADDRREQ`, `EINTR`, `EACCES`, `ENETUNREACH`, `EHOSTUNREACH` | `WSAEWOULDBLOCK`, `WSAECONNRESET`, `WSAECONNABORTED`, `WSAENETRESET`, `WSAESHUTDOWN`, `WSAEMSGSIZE`, `WSAENOBUFS`, `WSAENOTCONN`, `WSAETIMEDOUT`, `WSAEHOSTUNREACH`, `WSAEACCES` |
| `receive`, `receive(into:sender:)` | `EAGAIN`, `ECONNRESET`, `ECONNREFUSED` (connected UDP: an earlier send drew ICMP port unreachable), `ENOTCONN`, `ETIMEDOUT`, `EINTR`, `ENOBUFS` | `WSAEWOULDBLOCK`, `WSAECONNRESET` (UDP: an earlier send drew ICMP port unreachable), `WSAECONNABORTED`, `WSAENETRESET`, `WSAEMSGSIZE` (datagram truncated; Unix instead returns the truncated length), `WSAESHUTDOWN`, `WSAETIMEDOUT`, `WSAENOTCONN` |
| `shutdown` | `ENOTCONN`, `EINVAL` | `WSAENOTCONN`, `WSAEINVAL`, `WSAECONNABORTED`, `WSAECONNRESET` |
| `close` | `EBADF` (also on Darwin and OpenBSD when an interrupted linger is restarted under `SA_RESTART`); `EINTR` (Darwin, FreeBSD, OpenBSD only, while lingering; descriptor released); `EIO` | `WSAENOTSOCK`, `WSAEWOULDBLOCK` (handle still open), `WSAEINTR` |
| `localAddress()` | `EBADF`, `ENOTSOCK`, `ENOBUFS`, `EINVAL` | `WSAEINVAL` (not bound; Unix returns a wildcard address), `WSAEFAULT` |
| `peerAddress()` | `ENOTCONN`, `EINVAL` | `WSAENOTCONN`, `WSAEFAULT` |
| `setNonBlocking` | `EBADF` | `WSAEINVAL` (`setNonBlocking(false)` while `WSAEventSelect`/`WSAAsyncSelect` is active), `WSAENOTSOCK`, `WSAEFAULT` |
| `isNonBlocking` | `EBADF` | n/a |
| `readableByteCount`, `isAtOutOfBandMark` | n/a | `WSAENETDOWN`, `WSAEINPROGRESS`, `WSAENOTSOCK`, `WSAEFAULT` |

Can each call fail with `EINTR`?

| Operation | POSIX | Darwin | Linux | FreeBSD | OpenBSD |
|---|---|---|---|---|---|
| `socket`, `socketpair`, `listen`, `shutdown`, `getsockname` | no | no | no | no | no |
| `bind` | no | no | `AF_UNIX` only | `AF_UNIX` only | no |
| `accept`, `accept4` | yes | yes | yes | yes | yes |
| `connect` | yes (continues asynchronously) | yes, never restarted | yes; restarted under `SA_RESTART` unless `SO_SNDTIMEO` | yes, never restarted | yes, never restarted |
| `send`, `sendto`, `recv`, `recvfrom` | yes (only before any data) | yes | yes | yes | yes |
| `close` | unspecified | while lingering only; descriptor released; under `SA_RESTART`, restarted and throws `EBADF` | never | while lingering only; descriptor released | while lingering only; descriptor released; under `SA_RESTART`, restarted and throws `EBADF` |
| `fcntl` `F_GETFL`/`F_SETFL` | no | no | no | no | no |

## Windows

Winsock follows BSD sockets closely, and this proposal gives Windows the same API as Unix. The differences that matter to code using it:

- `SocketDescriptor` stores a `SOCKET` and has no `FileDescriptor` conversion ([SYS-0019](0019-socket-descriptor.md)).
- Winsock must be started before any socket call (`WSAStartup`). System does it lazily, on the first call that touches Winsock, once per process, and never calls `WSACleanup` ([SYS-0019](0019-socket-descriptor.md)). A startup failure throws `Win32.SocketError` from that call.
- Inheritance: sockets from `socket` and `WSASocketW` are inheritable by child processes by default. `open` always passes `WSA_FLAG_NO_HANDLE_INHERIT`, which turns this off atomically. An accepted socket keeps the inheritability its listener was created with. Microsoft documents only that it has "the same properties as socket s"; .NET's Windows tests, Rust's standard library and APR rely on this, while CPython and socket2 clear inheritance again after `accept`. So `accept` on a listener from `open` gives a non-inheritable socket; on a listener System didn't create, the result depends on how that listener was created.
- `close` is `closesocket`. On a non-blocking socket with a nonzero linger it can fail with `.wouldBlock` while the handle stays open; System doesn't retry (as `FileDescriptor.close()` never does), and `close()`'s doc comment says what to do.
- `pair` is unavailable. A loopback emulation (as swift-corelibs-foundation does) could come later.
- Errors are `Win32.SocketError` ([SYS-0019](0019-socket-descriptor.md)). A non-blocking `connect` throws `.wouldBlock`, not `.nowInProgress`.
- No `SIGPIPE`: a broken connection gives `.connectionReset`, `.connectionAbort`, `.networkReset` or `.socketShutdown`.
- A datagram larger than the buffer: Winsock fills the buffer, then `receive` throws `.messageTooLong`; the span doesn't advance. A UDP receive after an ICMP port unreachable throws `.connectionReset`, even on a socket that isn't connected; Unix reports it only on a connected socket, as `.connectionRefused`.
- Winsock's lengths are 32-bit `int`: `send` and `receive` pass at most `Int32.max` bytes of a larger buffer, so a larger send returns a partial count.
- Non-blocking: `setNonBlocking` uses `ioctlsocket(FIONBIO)`. Windows can't report the mode, so `isNonBlocking()` is unavailable.

`int ioctlsocket(SOCKET s, long cmd, u_long *argp)` commands:

| Command | Argument | Swift |
|---|---|---|
| `FIONBIO` | `u_long` in | `setNonBlocking(_:)` |
| `FIONREAD` | `u_long` out; for datagram sockets, all queued bytes | `readableByteCount()` |
| `SIOCATMARK` | `BOOL` out | `isAtOutOfBandMark()` |

## Source compatibility

This proposal is additive and source-compatible with existing code. It adds no top-level names: everything is on `SocketDescriptor`.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code; all API is `@_alwaysEmitIntoClient`.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility.

Some members exist only on some platforms (`pair`, `accept(options:)`, `isNonBlocking()` and the Windows queries; see **Platform availability** in the Appendix), so cross-platform code guards those uses with `#if`.

## Future directions

- Messages, with ancillary data and batches ([SYS-0022](0022-socket-messages.md)), and socket options ([SYS-0023](0023-socket-options.md)): the next proposals in this series.
- Readiness polling, and with it a helper that finishes a connect in progress.
- Socket requests for `IORing`, and file control (`fcntl`, and `ioctl` on Unix), as separate efforts.
- A Windows `pair` emulated over loopback.
- An `InputSpan`-style send that tracks how much was consumed.
- A way to get `SIGPIPE` back from `send`, if code turns out to need it.
- async/await integration.
- `sendfile` and `TransmitFile`.
- Overlapped I/O on Windows (`AcceptEx`, `ConnectEx`), and a `WSAIoctl` wrapper.

## Alternatives considered

### SIGPIPE

We'd especially like feedback on how `send` handles `SIGPIPE`.

- **`send` passing the caller's flags unchanged**, as C does. A send on a broken connection would then end the process unless the caller opts out: with `.noSignal`, behind `#if` because it's unavailable on Windows; with `SocketOption.noSigPipe` on Darwin and FreeBSD; or by ignoring `SIGPIPE` for the whole process.
  - For it: each send would do exactly what its C function does, the caller would decide about the signal, and `send` would match `FileDescriptor.write`.
  - Against it: the default ends the process without an error, and networking code opts out in practice. swift-nio ignores the signal process-wide on Linux, Android and OpenBSD and sets `F_SETNOSIGPIPE` on Darwin; BlueSocket passes `MSG_NOSIGNAL` on Linux and sets `SO_NOSIGPIPE` elsewhere; [swifter](https://github.com/httpswift/swifter/blob/1e4f51c92d7ca486242d8bf0722b99de2c3531aa/Xcode/Sources/Socket.swift#L214-L222) and [FlyingFox](https://github.com/swhitty/FlyingFox/blob/e845dc0a8ed9f0bac42ecc5d218ef6c4e8a8a02b/FlyingSocks/Sources/Socket+Glibc.swift#L185) also opt out. Rust's standard library ignores `SIGPIPE` before `main`, and also passes `MSG_NOSIGNAL` on Linux and the BSDs and sets `SO_NOSIGPIPE` on Darwin. Python ignores `SIGPIPE` at startup. Go turns it into an `EPIPE` error except on standard output and standard error.
  - The two choices differ in what it costs to change course after release: adding a way to get the signal back is additive, while switching from pass-through to suppression would silently turn crashes into errors in code that already shipped.
- **Setting `SO_NOSIGPIPE` when `open` creates a socket** (what Rust's standard library does on Darwin): it covers Darwin before macOS 11 and iOS 14, but not sockets that System didn't create, and Linux, Android and OpenBSD don't have the option.
- **A way to get the signal back from `send`**, such as a parameter: not proposed. We know of no code that wants the signal from a socket send, a write through `fileDescriptor` still raises it, and it can be added later without breaking anything.
- **Ignoring `SIGPIPE` process-wide**, as Rust and Python do at startup and swift-nio does on Linux, Android and OpenBSD: a library shouldn't change signal handling for the whole process.

### Windows-only `ioctlsocket` queries

We'd also like feedback on whether `readableByteCount()` and `isAtOutOfBandMark()` should exist beyond Windows.

- **`readableByteCount()` on every platform**, through `ioctl(FIONREAD)` on Unix, as .NET's [`Socket.Available`](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets.socket.available) does. On a stream socket, every platform reports the unread bytes. On a datagram socket the answer differs: Linux reports the next datagram's size; FreeBSD, OpenBSD and Windows report all queued data; Darwin reports all queued bytes, counting each datagram's address and any ancillary data too. [GLib](https://gitlab.gnome.org/GNOME/glib/merge_requests/70) reads it for datagram sockets only on Linux for this reason. A cross-platform version would have to document the difference, or apply only to stream sockets.
- **`isAtOutOfBandMark()` on every platform**, through `ioctl(SIOCATMARK)` or `sockatmark()`. It reports on TCP urgent data, which [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.8.5) says new applications SHOULD NOT use, and Android's C library leaves out `sockatmark`.
- **Neither query**: Windows code would keep calling `ioctlsocket` through `WinSDK` for these two.
- **A raw `ioctlsocket` wrapper**: it has only three commands, and `FIONBIO` is already `setNonBlocking`. On Unix, `ioctl` applies to every kind of descriptor, so a wrapper belongs with file control for `FileDescriptor` (see **Future directions**).

Either query can become cross-platform later without breaking source; removing one after release would.

### `retryOnInterrupt`

We considered taking `retryOnInterrupt` exactly where POSIX lists `EINTR`. But `AF_UNIX` binds on Linux and FreeBSD can fail with `EINTR`, so `bind` takes it too, as released System's `stat` does although POSIX lists no `EINTR` for `stat()`. `connect` doesn't take it, even though POSIX lists `EINTR`: an interrupted connect keeps going asynchronously, and retrying it gets a different result on each platform.

### `accept(options:)` where `accept4` is missing

We considered emulating `accept(options:)` where the OS has no `accept4`, either with `accept` followed by `fcntl` or `ioctlsocket`, or with plain `accept`. The first isn't atomic, and both would hide that inheritance differs by platform: on Darwin the options can only be `[]`, but on Windows, matching the options to the listener's inheritance would need `SetHandleInformation` after accepting. Released `duplicate(as:options:)`, which uses `dup3`, isn't emulated either.

### Returning the peer's address

We considered `accept` returning `(SocketDescriptor, client: SocketAddress)` and `receive` returning `(count, sender)`. With the `inout` forms a server loop reuses one address, and `receive` already returns the count and fills an `inout` buffer. A returning form would also need new names, since it would differ from `accept()` and `receive(into:)` only in its return type, and `accept()` followed by `peerAddress()` already gives that shape, which is swift-nio's. In its favor, released System returns results (`stat()`, and `localAddress()` here), and `SocketAddress` stores its bytes inline, so a returned address allocates nothing.

### Would-block as `nil`

We considered non-throwing variants that return `nil` when a call would block, as swift-nio's wrappers do. Typed throws already make `.wouldBlock` free of allocation, and `FileDescriptor.read` throws too.

### Receive buffers

We considered a `receive(filling:)` that loops until the buffer is full. Streams are unbounded and datagrams are discrete, and `MessageFlags.waitForAll` covers waiting for a number of bytes. We also considered `MutableRawSpan` for receive buffers, but `OutputRawSpan` models a receive that writes only part of the buffer.

A buffer with no free capacity is rejected, because a receive of 0 bytes reads as end of stream, and on a datagram socket it would discard a datagram.

### Names and shapes

`pair` returns an unlabeled tuple, rather than labeled ends like `pipe()`'s `readEnd` and `writeEnd`, because its two ends are interchangeable. `localAddress()` and `peerAddress()` return their value, rather than a `getLocalAddress(into:)` that fills an `inout` address: released System has no `get` prefixes and returns values (`stat()`). `nonBlocking:` has no default, because a default would make `open(.ipv4, .stream)` ambiguous.

### C address pointers

We considered overloads for each concrete C address type (`sockaddr_in`, `sockaddr_in6`, and so on); one `sockaddr` pointer and a length covers them all. We also considered putting `unsafe` in the pointer overloads' labels, but the pointer type already makes an overload unsafe (SE-0458), and `FileDescriptor.read(into:)` has no such label. Pointer-address forms for the unsafe-buffer send and receive and for the `nonBlocking:` accepts are left out for now; they can be added later.

### Failing to set the mode

We considered `nonBlocking:` forms that leave the new socket open when setting the mode fails. Every caller would then write its own cleanup, as swift-nio [does](https://github.com/apple/swift-nio/blob/b440f7bae8894b5ec42e0f1842fcd77483ab3984/Sources/NIOPosix/BaseSocket.swift#L193-L200).

### `listen` backlog

We considered trapping when the backlog is above `CInt.max`. Every platform caps the backlog at its own maximum anyway, so `listen` clamps it.

### `close` and creation flags on Windows

We considered retrying a Windows `close` that fails with `.wouldBlock`, but `FileDescriptor.close()` never retries. We also considered creating Windows sockets without `WSA_FLAG_OVERLAPPED`; `SO_RCVTIMEO` and `SO_SNDTIMEO` then silently never take effect.

Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy) is a separate effort covering all of System's descriptor types; this proposal follows `FileDescriptor`'s copyable model.

## Appendix

### Swift API to C mappings

| Swift | C (Unix) | C (Windows) |
|---|---|---|
| `open(_:_:protocol:options:)` | `socket` | `WSASocketW(..., WSA_FLAG_OVERLAPPED \| WSA_FLAG_NO_HANDLE_INHERIT)` |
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
| `accept(options:)`, `accept(client:options:)` and its pointer form | no | yes | yes | yes | yes | no | `accept4` |
| `isNonBlocking()` | yes | yes | yes | yes | yes | no | Windows can't report the mode |
| `readableByteCount()`, `isAtOutOfBandMark()` | no | no | no | no | no | yes | Windows `ioctlsocket` |

`OpenOptions` has no members on Darwin ([SYS-0019](0019-socket-descriptor.md)), so `open(options:)` takes only `[]` there; on Windows its only member is `closeOnExec`, which has no further effect, because `open` always creates non-inheritable sockets there. Entries that take spans carry the standard library's span availability.
