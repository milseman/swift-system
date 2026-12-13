# Sockets in Swift System: API spec

Pitch tags map to the proposals as follows:

| Pitch tag | Proposal |
|---|---|
| [P1] | [SYS-0019](0019-socket-descriptor.md): Socket Descriptors for Swift System |
| [P2] | [SYS-0020](0020-socket-addresses-and-resolution.md): Socket Addresses and Name Resolution for Swift System |
| [P3] | [SYS-0021](0021-socket-operations.md): Socket Operations for Swift System |
| [P4] | [SYS-0022](0022-socket-messages.md): Socket Messages for Swift System |
| [P5] | [SYS-0023](0023-socket-options.md): Socket Options for Swift System |

The single source of truth for all socket API in `System`/`SystemPackage`. Pitches are views of it: each entry carries a pitch tag, and a pitch is the set of entries with that tag. The proposals' Detailed design sections, the implementation and the tests all derive from this file.

- **Status:** complete draft, for review alongside the five proposals. Open questions are the `> TODO` lines in each proposal. A few platform facts are unverified; each is marked "unverified" where it appears.
- **Sources:** listed at the end.

## Notation

- **Pitch tags:** [P1] descriptors and constants, [P2] addresses and resolution, [P3] operations, [P4] messages, [P5] socket options. Five pitches; socket options (§9, §10) are reviewed in parallel with operations (§8, §11). A revision of pitch 1 (v2) carries every addition to pitch 1's types (Settled).
- **Status:** every design point carries one of two marks.
  - **Settled**: a design decision, or one that follows directly from the design decisions or guidelines below.
  - **Proposed**: chosen from evidence (verified platform facts, released swift-system precedent, Swift's own rules, memory safety) and open to review.
- **Platforms:** Darwin; Linux (glibc and musl); Android; FreeBSD; OpenBSD; Windows. WASI is out of scope for now.
  - **All** means all six.
  - **Unix** means all except Windows.
- **Availability is per member (a guideline, not a rule):** members generally exist where the platform's headers define them and its default kernel supports them. A member whose meaning differs on a platform, or that the platform rejects, is usually left out there, and the entry records why. A member the platform accepts but may ignore is usually kept, with a note (`doNotRoute` on Windows and OpenBSD). The default kernel is the kernel the platform ships, with its stock loadable modules. A member that needs a kernel option (`keyManagement` on Linux) stays, with a note. A member that no shipped configuration of the platform enables is left out there (Android `mptcp`). A member that needs a minimum OS version (Darwin `vsock` and `noSignal` before macOS 11) stays, with the version in its note.
- **`@available`:** new API is `@available(System 199, *)`, the placeholder swift-system main uses for unreleased API (`Package.swift:66`, mapped to OS 9999). The real version replaces it when a release is assigned, as `StatFS` went from 199 to 1.9.0 (swift-system commit `443e03c`, 2026-11-04). In ABI-stable builds the placeholder already exceeds any OS floor the span types set. In package builds, span-taking and `Duration`-taking entries add the standard library's availability for those types where the compiler requires it (CI builds with `-require-explicit-availability=error`).
- **C names** go in doc comments: "The corresponding C function is `x`." / "The corresponding C constant is `X`."
- **Emission:** all API is `@_alwaysEmitIntoClient` over `@usableFromInline` internals, except where an entry says otherwise. The exceptions are `SocketDescriptor.init(_:)` and the `description` and `debugDescription` properties, following `FileDescriptor.OpenOptions` and `AccessMode` (`description` is `@inline(never)`) (Settled).
- **Memory safety (SE-0458; Proposed):**
  1. An entry with an unsafe type in its signature (`Unsafe*Pointer`, `UnsafeAncillaryMessages`, or a C struct with pointer fields such as `CInterop.MsgHdr`/`MMsgHdr`; not `SockAddr`/`SockAddrStorage`) is unsafe by that signature. The spec still writes `@unsafe` on it, as the Win32 proposals do, so every unsafe entry is visible in the listings. This has no semantic or ABI effect.
  2. A `withUnsafe*` method that hands out initialized, bounds-correct memory and trusts no count from its closure beyond a clamp is `@safe`, as the standard library's `withUnsafeBytes` and `withUnsafeBufferPointer` are.
  3. A method that trusts a count its closure reports over uninitialized memory stays `@unsafe` (standard library precedent: `OutputRawSpan.withUnsafeMutableBytes`).
  4. An entry with no unsafe type that can still build invalid values or copy uninitialized padding (generic `BitwiseCopyable` loads and stores) is marked `@unsafe` explicitly, and the generic load also says so in its name, `unsafeValue(as:)` (Settled) (standard library precedent: `RawSpan.unsafeLoad(as:)`, `MutableRawSpan.storeBytes`). The attribute changes nothing at run time, so the length checks and zero-fill stay. Socket options have no generic `BitwiseCopyable` forms (§9, Settled).
  5. Pointer-typed parameters don't get `unsafe` in their labels (`String(cString:)`, `FileDescriptor.read(into:)`), so `SocketAddress.init(address:length:)` keeps its name.
  6. The attributes need Swift 6.2, which main already requires.

## Design decisions (Settled)

1. **Module:** `System`/`SystemPackage`. No separate socket module.
2. **Copyable descriptors.** Following `FileDescriptor`. Ownership is a separate cross-cutting effort. Each proposal records this in Future directions or Alternatives considered: "Ownership (noncopyable socket types, borrowing access to sockets the program doesn't own, deinit policy) is being discussed separately for all of System's descriptor types; this pitch follows `FileDescriptor`'s copyable model." Note that `FileDescriptor` on main doesn't yet declare `Sendable` (the decision is pending there), while `SocketDescriptor` does.
3. **Constant types.** These are `@frozen` `RawRepresentable` structs or `OptionSet`s with `CInt` raw values on every platform, Windows included. They are `Sendable, Hashable, Codable`, with descriptions.
4. **Nesting.** Constant and option-name types nest under `SocketDescriptor`. Address forms nest under `SocketAddress`.
5. **Layer 2 next to layer 1.** Layer 2 conveniences sit beside the layer 1 primitives they build on.
6. **Layout equivalence.** Swift address types are layout-equivalent to their C structs. Operations that take addresses also get unsafe overloads taking C pointers, so clients holding C addresses don't need to copy them into `SocketAddress`. (Wording Proposed: the overloads take only `CInterop.SockAddr`, so a caller holding `sockaddr_in` still rebinds the pointer.)
7. **Errors.** Socket operations `throws(SocketError)`: `SocketError` is a typealias for `Errno` on Unix and for a Winsock error type on Windows (§4). This series adds no conversion between `SocketError` and `Errno` on Windows: one by value would be lossy. An explicit conversion could be added later.
8. **Windows.** Windows ships in every pitch, alongside Unix. Pitch 1 v1, as posted, is Unix-only; its revision adds Windows.

## Guidelines

These are the design guidelines for this series: defaults and tiebreakers, not rules. When two pull in different directions, the spec describes the tradeoff.

- **The January draft.** Where the [January 2026 sockets draft](https://github.com/apple/swift-system/pull/281) answers a design question, start from its answer, and record the other option in Alternatives considered or as an open question.
- **Released System over the January draft.** Where the January draft and released swift-system disagree, prefer released System, and record the January choice in Alternatives considered.
- **Constants.** A constant or option-name type includes the January draft's constants, plus additions with a reason: POSIX lists it, or a real adopter needs it. Every other constant a platform defines is listed by name as a known constant not included, so nothing deferred is forgotten.
- **C names.** C names go in doc comments. Use `@available(*, unavailable, renamed:)` declarations under C names sparingly.
- **Doc comments.** Doc comments describe System's interface, not the platforms' behavior: System isn't a manual for systems programming, and obscure platform behavior is for the developer to look up. A doc comment adds a note only for a clear footgun (for example `SIGPIPE` on `send`, or a handle that stays open after a failed `close`). The platform facts in this spec are a reference for reviewers and the implementation, not doc-comment content.
- **Descriptor kinds.** Downcasts throw and upcasts don't, as one pattern across descriptor kinds (`SocketDescriptor(_: FileDescriptor) throws`, `fileDescriptor` never fails).
- **Getters.** Getters follow shipped System's style: no `get` prefix, and the value is returned (`localAddress()`). This is about getters; it doesn't mean every output is returned.

## Pitch views

| Section | Pitch |
|---|---|
| 1 `SocketDescriptor`, 2 Constant types, 3 Option levels and names, 4 Errors, 5 Windows platform rules | P1 |
| 6 Addresses, 7 Resolution | P2 |
| 8 Operations, 11 Non-blocking | P3 |
| 12 Messages | P4 |
| 9 Option get/set, 10 Typed option accessors | P5 |
| §7.3's `Win32.SocketError` lookup-code extension, §12.10's additions | P1 (v2) |
| 13 Per-platform behavior, 14 Out of scope, 15 Departures from the January draft, Appendices | all |

Later sections add members to pitch 1's types: §3's `local` level and the new option names, §7.3's lookup codes on `Win32.SocketError`, and §12.10's additions. Each is listed where it is needed. Pitch 1 v2 carries all of them (Settled), so each constant type is reviewed complete.

---

## 1. `SocketDescriptor` [P1] (Settled)

Unix:

```swift
@frozen public struct SocketDescriptor: RawRepresentable, Sendable, Hashable, Codable {
  public let rawValue: CInt
  public init(rawValue: CInt)
  public var fileDescriptor: FileDescriptor { get }      // upcast; never fails
  public init(_ fd: FileDescriptor) throws(Errno)          // getsockopt(SOL_SOCKET, SO_TYPE); ENOTSOCK / EBADF
  public init(unchecked fd: FileDescriptor)               // no check
}
```

Windows:

```swift
@frozen public struct SocketDescriptor: RawRepresentable, Sendable, Hashable, Codable {
  public let rawValue: SOCKET                             // UINT_PTR
  public init(rawValue: SOCKET)
  @available(Windows, unavailable, message: "A SOCKET is not a C runtime file descriptor; use SocketDescriptor's own operations.")
  public var fileDescriptor: FileDescriptor { get }
  @available(Windows, unavailable, message: "A SOCKET is not a C runtime file descriptor; use SocketDescriptor's own operations.")
  public init(_ fd: FileDescriptor) throws(Errno)
  @available(Windows, unavailable, message: "A SOCKET is not a C runtime file descriptor; use SocketDescriptor's own operations.")
  public init(unchecked fd: FileDescriptor)
  // A SOCKET is not a CRT file descriptor. Microsoft allows socket handles with
  // ReadFile/WriteFile (at a cost for non-IFS providers) but says not to use DuplicateHandle
  // on them (socket-handles-2.md). They are closed with closesocket, and sockets from open
  // (and from socket()) are overlapped, so the CRT's read/write can report completion while
  // the kernel still owns the buffer.
}
```

**Windows-unavailable members (Proposed):** declared with `@available(Windows, unavailable, message:)`, as released System marks its Windows gaps (`duplicate(as:options:)` is `@available(Windows, unavailable)`), so a call gets an explanation instead of "no member". Alternatives considered: leaving them out on Windows.

**No `invalid` constant (Proposed):** neither platform has one (`INVALID_SOCKET` on Windows, `-1` on Unix). This follows `FileDescriptor` on main, which has no sentinel, and [SYS-0011](https://github.com/jrflat/swift-system/blob/win32-file-api-proposal-series/Proposals/0011-win32-filehandle.md) (in [apple/swift-system#392](https://github.com/apple/swift-system/pull/392), not yet on main), whose handle types have no sentinel either: `init?(rawValue:)` rejects `INVALID_HANDLE_VALUE` (its "Two invalid sentinels" section; v1 rejected `.invalid` explicitly, v2 dropped that sentence). An `invalid` socket would be one on which every operation fails. Calls that return a socket throw instead of returning a sentinel. swift-nio checks `INVALID_SOCKET` internally and doesn't expose it.

## 2. Constant types [P1] (Settled)

Each type is nested in `SocketDescriptor`. `.local` and `.unix` share a value, as do `.default` and `.ip`; descriptions print `local` and `default`.

### `Domain`

| Member | C | Availability | Note |
|---|---|---|---|
| `unspecified` | `AF_UNSPEC`/`PF_UNSPEC` | All | |
| `local` | `AF_LOCAL`/`PF_LOCAL` | All | Windows uses `AF_UNIX` (no `AF_LOCAL`) |
| `unix` | `AF_UNIX`/`PF_UNIX` | All | Windows: 10 version 1803+, stream only, no ancillary data |
| `ipv4` | `AF_INET`/`PF_INET` | All | |
| `ipv6` | `AF_INET6`/`PF_INET6` | All | value differs per platform (Windows 23) |
| `routing` | `AF_ROUTE`/`PF_ROUTE` | Darwin, FreeBSD, OpenBSD | Linux's `PF_ROUTE` is netlink, so it's left out there |
| `keyManagement` | `PF_KEY` | Unix | Linux: needs `CONFIG_NET_KEY` |
| `vsock` | `AF_VSOCK`/`PF_VSOCK` | Darwin, Linux, Android | Darwin: macOS 11+ (xnu-7195). Windows `AF_HYPERV` uses different addresses and would be a separate constant |
| `packet` | `AF_PACKET`/`PF_PACKET` | Linux, Android | |
| `system` | `AF_SYSTEM`/`PF_SYSTEM` | Darwin | |
| `networkDevice` | `AF_NDRV`/`PF_NDRV` | Darwin | |

**`keyManagement` on FreeBSD:** built in through `IPSEC_SUPPORT` in GENERIC (`sys/conf/files:4618`, `keysock.c:356`); `ipsec.ko` doesn't contain it. Checked from source, not on a running system.

### `ConnectionType`

| Member | C | Availability | Note |
|---|---|---|---|
| `stream` | `SOCK_STREAM` | All | |
| `datagram` | `SOCK_DGRAM` | All | |
| `raw` | `SOCK_RAW` | All | Windows: needs Administrator |
| `reliablyDeliveredMessage` | `SOCK_RDM` | Linux, Android | Linux and Android via TIPC. Windows defines it, but only the optional Reliable Multicast provider supports it |
| `sequencedPacketStream` | `SOCK_SEQPACKET` | Linux, Android, FreeBSD, OpenBSD | Windows defines it (5), but no in-box provider supports it. Darwin's `AF_UNIX` handles only stream and datagram |

### `ProtocolID`

| Member | C | Availability | Note |
|---|---|---|---|
| `default` | `0` | All | |
| `ip` | `IPPROTO_IP` | All | |
| `ipv4` | `IPPROTO_IPV4` (`IPPROTO_IPIP` on Linux and Android) | All | |
| `ipv6` | `IPPROTO_IPV6` | All | |
| `icmp` | `IPPROTO_ICMP` | All | Windows: raw sockets only |
| `tcp` | `IPPROTO_TCP` | All | |
| `udp` | `IPPROTO_UDP` | All | |
| `raw` | `IPPROTO_RAW` | All | Windows: Administrator |
| `mptcp` | `IPPROTO_MPTCP` | Linux | Linux 5.6+ with `CONFIG_MPTCP`. Android's headers define it, but no Android GKI kernel enables MPTCP, and it can't be a vendor module. So it's left out on Android (Notation). Pitch 1 v1 lists Android; v2 corrects it |

### `MessageFlags` (`OptionSet`)

Every option set in the series (`MessageFlags`, `OpenOptions`, `ResolutionFlags`, `ReverseResolutionFlags`) declares `public let rawValue` (Settled 2026-12-03, Michael). Building a set up still works (`flags.insert(...)`): the standard library's `formUnion` assigns `self = Self(rawValue: ...)`. Only in-place bit edits on `rawValue` are lost. Precedent: released `FilePermissions` (`let`); released `FileDescriptor.OpenOptions` uses `var`. The same rule covers the constant types (Settled 2026-12-07, Michael: `let` unless the value is meant to be mutated across lines, as configuration structs may be): SYS-0019's `Domain`, `ConnectionType`, `ProtocolID`, `ShutdownKind`, `OptionLevel` and the option-name types; SYS-0020's `NetworkInterface` and host `Address` types; SYS-0022's `AncillaryMessageType` and `ExplicitCongestionNotification`. The socket address types (`IPv4`, `IPv6`, `Unix`), `ResolutionHints` and the result structs keep `var`.

| Member | C | Availability | Note |
|---|---|---|---|
| `outOfBand` | `MSG_OOB` | All | |
| `doNotRoute` | `MSG_DONTROUTE` | All | Windows and OpenBSD may ignore it (see below) |
| `peek` | `MSG_PEEK` | All | |
| `waitForAll` | `MSG_WAITALL` | All | Windows: blocking stream sockets only |
| `endOfRecord` | `MSG_EOR` | Unix | |
| `dataTruncated` | `MSG_TRUNC` | All | Windows: result flag from `WSARecvMsg` only |
| `controlTruncated` | `MSG_CTRUNC` | All | as above |
| `noSignal` | `MSG_NOSIGNAL` | Unix | Darwin: macOS 11 and later (xnu-7195); earlier kernels ignore it. Not on Windows (see below). |
| `receivedDescriptorsCloseOnExec` | `MSG_CMSG_CLOEXEC` | Linux, Android, FreeBSD, OpenBSD | name: posted pitch 1 asks the forum (second open question in the posted v1) |
| `receivedDescriptorsCloseOnFork` | `MSG_CMSG_CLOFORK` | FreeBSD 15.0+, OpenBSD 7.8+ | as above |

**`doNotRoute` (Settled):** available everywhere, with a doc note. Windows: "A Windows Sockets service provider can choose to ignore this flag" (`send` docs). OpenBSD defines it (`sys/socket.h:508`), but no kernel code reads it.

**`noSignal` on Windows (Settled):** unavailable. Its value there would be 0, and a zero member of an option set is contained in every value.

### `ShutdownKind`

| Member | C | Availability |
|---|---|---|
| `read` | `SHUT_RD` (Windows: `SD_RECEIVE`) | All |
| `write` | `SHUT_WR` (Windows: `SD_SEND`) | All |
| `readWrite` | `SHUT_RDWR` (Windows: `SD_BOTH`) | All |

### `OpenOptions` (`OptionSet`; the type itself exists on all platforms)

| Member | C | Availability |
|---|---|---|
| `nonBlocking` | `SOCK_NONBLOCK` | Linux, Android, FreeBSD, OpenBSD |
| `closeOnExec` | `SOCK_CLOEXEC` (Windows: `WSA_FLAG_NO_HANDLE_INHERIT`) | Linux, Android, FreeBSD, OpenBSD, Windows |
| `closeOnFork` | `SOCK_CLOFORK` | FreeBSD 15.0+, OpenBSD 7.8+ |

The type has no members on Darwin: the newest published xnu (xnu-12377.121.6, a macOS 26 release) has no `SOCK_CLOEXEC`, `SOCK_NONBLOCK` or `SOCK_CLOFORK`. The macOS 27 SDK added `dup3`, `pipe2` and `O_CLOFORK` (released System uses them from 1.8.0) but not `accept4` or `SOCK_NONBLOCK`: two independent builds against it report both missing (heavycircle/dionysus issue 191; tosnetwork/tos PR 501, macOS 27.2.1 with SDK 27.2). `SOCK_CLOEXEC`, `SOCK_CLOFORK` and `MSG_CMSG_CLOEXEC` on macOS 27 aren't individually confirmed, and macOS 27's source isn't published. POSIX.1-2024 has these flags; if a later SDK adds them, Darwin gets these members from that release, as `PipeOptions` did. The same check decides `accept(options:)` (`accept4`, §8) and `MSG_CMSG_CLOEXEC` (§12.8) on Darwin. On Windows its only member is `closeOnExec`.

**`closeOnExec` on Windows (Settled):** Windows sockets are inheritable by child processes by default, and `WSASocketW` takes `WSA_FLAG_NO_HANDLE_INHERIT` (0x80; Windows 7 SP1 and later) to turn this off atomically. `closeOnExec` is available on Windows with that flag as its value, as released System maps `FileDescriptor.OpenOptions.closeOnExec` to `O_NOINHERIT` on Windows. This changes one of pitch 1 v1's Windows availability fixes (v1 listed every `OpenOptions` member as unavailable on Windows).

**Windows default (Settled):** On Windows, `open` always creates a socket that child processes don't inherit, with or without `closeOnExec`. Winsock's default is the opposite: `socket` and `WSASocketW` create inheritable sockets. System passes `WSA_FLAG_NO_HANDLE_INHERIT` on every `open`, as Go, Rust's standard library, CPython (since 3.4), .NET, APR and libuv do. `closeOnExec` stays available on Windows with no further effect, so portable code compiles unchanged, as with `MessageFlags.noSignal`. On other platforms, `[]` still gives an inheritable socket, as `socket` does. Open question for Windows experts: does anyone need a socket that is inheritable from the moment it's created, rather than made inheritable when it's handed to a child? An opt-in could be added later without breaking source.

**Name (Settled):** `OpenOptions`, as posted in pitch 1, following released System (`FileDescriptor.OpenOptions`, `PipeOptions`). The posted pitch asks the forum about `SocketFlags` (first open question in the posted v1).

## 3. Option levels and names [P1] (Proposed)

Availability follows each platform's headers and kernel (cited per row).

Option names are only unique within a level, so there is one name type per level, nested in `SocketDescriptor`. Each type implies its level. Each name type has the constant types' conformances (Design decisions: constant types).

**Where the name types exist (Settled):** each exists where its level does. `SocketOption`, `TCPOption`, `UDPOption`, `IPOption` and `IPv6Option` exist everywhere; `LocalOption` exists on Darwin and FreeBSD. This follows released System, whose platform-specific types (`FileFlags`, `Mach`, `IORing`) are compiled only where they apply. A type that appears in cross-platform signatures exists everywhere instead, empty where it has no members, as `OpenOptions` does (`open` takes it on every platform). Alternatives considered:
- Declaring `LocalOption` everywhere, empty where its level doesn't exist. It appears in no operation's signature (the `local` level gets no per-level calls, §9), and `OptionLevel.local` needs `#if` anyway, so an empty type buys no portable code; adding a platform later is additive, removing one isn't.
- Declaring them everywhere but unavailable with a message, as `StatFS` is on Windows. Off Apple platforms and Windows, this needs `#if` plus `@available(*, unavailable)` anyway, for no gain over leaving the type out.

Naming (Proposed): the January draft's names stand where it has them (`SocketOption`, `noSigPipe` beside `MessageFlags.noSignal`, `error` for `SO_ERROR`); the "Socket" repetition in `SocketOption` is recorded in Alternatives considered. New names spell out "do not" as the posted `doNotRoute` does (`doNotFragment`), and name the value's role (`segmentSize`, as in §12.5's `appendUDPSegmentSize`).

`OptionLevel` serves the raw `(level, name)` form in §9. Its members are `socket`, `ip`, `ipv6`, `tcp`, `udp` and `local`. `local` (`SOL_LOCAL`) has the same value as `ip` (0), like `Domain.local`/`.unix`; descriptions print `ip`. `LocalOption` is the name type for the last.

**No `mptcp` level (Settled):** `OptionLevel.mptcp` and `MPTCPOption` are left out of this series, to come back with a typed `mptcp_info` (§14). No C library defines `MPTCP_INFO` or `struct mptcp_info` (only Linux's uapi `linux/mptcp.h`); glibc defines `SOL_MPTCP` only from 2.36, and musl and bionic not at all; both constants need Linux 5.16. A level with one get-only option whose result Swift can't read added little. `ProtocolID.mptcp` stays. swift-nio hard-codes 284 and 1 and ships its own `mptcp_info` copy (`BSDSocketAPI.swift:340,556`, `CNIOLinux.h:61`).

**Membership (Settled; follows the constants guideline):** names from the January draft, plus names POSIX lists (POSIX.1-2017 `<sys/socket.h>` and `<netinet/in.h>`; Issue 8 not rechecked), plus names a real package uses (the options survey). Everything else is listed below as known constants not included.

Known constants not included: `IP_TOS` (not POSIX; no package sets it; NIO uses `IP_TOS` only as a control-message type); `SO_LINGER_SEC` (Darwin; §10's `linger` uses it internally, since `SO_LINGER` counts ticks there); `IP_MULTICAST_IFINDEX` (Darwin; §10's `setIPv4MulticastInterface(_: NetworkInterface)` uses it internally); `LOCAL_PEERUUID`, `LOCAL_PEEREUUID`, `LOCAL_PEERTOKEN` (Darwin); `SO_REUSEPORT_LB` (FreeBSD); `UDP_SEND_MSG_SIZE`, `UDP_RECV_MAX_COALESCED_SIZE` (Windows analogs of `segmentSize` and `receiveOffload`, with different value types); `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO` (Linux); `SO_REUSE_UNICASTPORT`, `SO_PORT_SCALABILITY`, `SO_CONDITIONAL_ACCEPT`, `SO_MAX_MSG_SIZE`, `SO_UPDATE_ACCEPT_CONTEXT` (Windows).

Member names are proposals. Where a platform spells the C constant differently but the option means the same thing, one member maps per platform, and its doc comment names each platform's C constant (Proposed; precedents: the live pitch's `ProtocolID.ipv4` is `IPPROTO_IPV4`, or `IPPROTO_IPIP` on Linux and Android, and the January draft's `keepAliveIdle` is `TCP_KEEPALIVE` or `TCP_KEEPIDLE`). Where the meaning differs, the Notation rule leaves the member out instead:
- `keepAliveIdle`: `TCP_KEEPALIVE`/`TCP_KEEPIDLE`.
- IPv4 `receivePacketInfo`: `IP_RECVPKTINFO`/`IP_PKTINFO`.
- IPv6 `receivePacketInfo`: `IPV6_RECVPKTINFO`/`IPV6_PKTINFO`.
- IPv4 `doNotFragment`: `IP_DONTFRAG`/`IP_DONTFRAGMENT`.

Key:
- **Y v**: defined (with value v) and accepted.
- **D**: defined, but the kernel rejects it or ignores it (see the note).
- **--**: not defined.
- **"Linux"** values are the same in glibc, musl and bionic unless a column says otherwise.
- **Windows** column: "Y" also means the option appears in Microsoft's table for that level.

### Option levels

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | Notes |
|---|---|---|---|---|---|---|---|---|---|
| `socket` | `SOL_SOCKET` | 0xffff | 1 | 1 | 1 | 0xffff | 0xffff | 0xffff | Linux alpha/mips/parisc/sparc use 0xffff (arch/*/include/uapi/asm/socket.h); musl arch/mips/bits/socket.h:4 too. No Swift-supported Linux arch is affected. |
| `ip` | `IPPROTO_IP` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | |
| `ipv6` | `IPPROTO_IPV6` | 41 | 41 | 41 | 41 | 41 | 41 | 41 | |
| `tcp` | `IPPROTO_TCP` | 6 | 6 | 6 | 6 | 6 | 6 | 6 | |
| `udp` | `IPPROTO_UDP` | 17 | 17 | 17 | 17 | 17 | 17 | 17 | |
| `local` | `SOL_LOCAL` | 0 | -- | -- | -- | 0 | -- | -- | xnu un.h:85; FreeBSD un.h:62 |

### `SocketOption` (level `SOL_SOCKET`)

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | Value type and notes |
|---|---|---|---|---|---|---|---|---|---|
| `debug` | `SO_DEBUG` | Y 0x1 | Y 1 | Y 1 | Y 1 | Y 0x1 | Y 0x1 | Y 0x1 | int. Linux: setting it nonzero needs CAP_NET_ADMIN, else EACCES (sock.c:1316-1321). Windows: "Microsoft providers currently do not output any debug information". |
| `reuseAddress` | `SO_REUSEADDR` | Y 0x4 | Y 2 | Y 2 | Y 2 | Y 0x4 | Y 0x4 | Y 0x4 | int; Windows DWORD BOOL. Semantics differ on every family (see the semantics below). |
| `reusePort` | `SO_REUSEPORT` | Y 0x200 | Y 15 | Y 15 | Y 15 | Y 0x200 | Y 0x200 | -- | int. Semantics differ (see the semantics below). |
| `exclusiveAddressUse` | `SO_EXCLUSIVEADDRUSE` | -- | -- | -- | -- | -- | -- | Y -5 | DWORD BOOL; `((int)(~SO_REUSEADDR))` (mingw winsock2.h:202; windows-sys `-5i32`). |
| `keepAlive` | `SO_KEEPALIVE` | Y 0x8 | Y 9 | Y 9 | Y 9 | Y 0x8 | Y 0x8 | Y 0x8 | int / DWORD BOOL |
| `doNotRoute` | `SO_DONTROUTE` | Y 0x10 | Y 5 | Y 5 | Y 5 | Y 0x10 | -- | Y 0x10 | int. OpenBSD: setting it fails with `EOPNOTSUPP` (`uipc_socket.c:1948`). Windows: ignored (see the Windows notes below). |
| `linger` | `SO_LINGER` | Y 0x80 | Y 13 | Y 13 | Y 13 | Y 0x80 | Y 0x80 | Y 0x80 | `struct linger`. On Darwin `l_linger` is in **ticks** (uipc_socket.c:4795-4797, 5867-5868). Windows fields are `u_short` (_ip_types.h:63-66). |
| `broadcast` | `SO_BROADCAST` | Y 0x20 | Y 6 | Y 6 | Y 6 | Y 0x20 | Y 0x20 | Y 0x20 | int / DWORD BOOL |
| `sendBufferSize` | `SO_SNDBUF` | Y 0x1001 | Y 7 | Y 7 | Y 7 | Y 0x1001 | Y 0x1001 | Y 0x1001 | int / DWORD. Linux doubles the value. |
| `receiveBufferSize` | `SO_RCVBUF` | Y 0x1002 | Y 8 | Y 8 | Y 8 | Y 0x1002 | Y 0x1002 | Y 0x1002 | as above |
| `sendLowWaterMark` | `SO_SNDLOWAT` | Y 0x1003 | D 19 | D 19 | D 19 | Y 0x1003 | Y 0x1003 | D 0x1003 | int. Linux: get only, always returns 1 (sock.c:1930-1932); there is no set case, so set fails with ENOPROTOOPT. Windows: the TCP/IP provider fails both get and set with WSAEINVAL. |
| `receiveLowWaterMark` | `SO_RCVLOWAT` | Y 0x1004 | Y 18 | Y 18 | Y 18 | Y 0x1004 | Y 0x1004 | D 0x1004 | int. Windows: WSAEINVAL, as above. |
| `sendTimeout` | `SO_SNDTIMEO` | Y 0x1005 | Y 21 / 67 | Y 21 / 67 | Y 21 / 67 | Y 0x1005 | Y 0x1005 | Y 0x1005 | Unix `struct timeval`; Windows DWORD ms. On Linux, 21 is the _OLD value and 67 the _NEW value, used on 32-bit with 64-bit time_t. glibc and bionic define it as a `sizeof(time_t) == sizeof(__kernel_long_t) ? ... : ...` expression on 32-bit (asm-generic/socket.h:174-175), which Swift cannot import. musl picks by `__LONG_MAX` (sys/socket.h:227-235). |
| `receiveTimeout` | `SO_RCVTIMEO` | Y 0x1006 | Y 20 / 66 | Y 20 / 66 | Y 20 / 66 | Y 0x1006 | Y 0x1006 | Y 0x1006 | as above |
| `error` | `SO_ERROR` | Y 0x1007 | Y 4 | Y 4 | Y 4 | Y 0x1007 | Y 0x1007 | Y 0x1007 | int, get only; Windows DWORD WSA code |
| `type` | `SO_TYPE` | Y 0x1008 | Y 3 | Y 3 | Y 3 | Y 0x1008 | Y 0x1008 | Y 0x1008 | int, get only |
| `acceptsConnections` | `SO_ACCEPTCONN` | Y 0x2 | Y 30 | Y 30 | Y 30 | Y 0x2 | Y 0x2 | Y 0x2 | int, get only (POSIX). xnu socket.h:125; asm-generic/socket.h:51; musl sys/socket.h:219; bionic uapi asm-generic/socket.h:45; FreeBSD socket.h:129; OpenBSD socket.h:93; mingw winsock2.h:192. Windows: DWORD BOOL, get only, connection-oriented sockets |
| `outOfBandInline` | `SO_OOBINLINE` | Y 0x100 | Y 10 | Y 10 | Y 10 | Y 0x100 | Y 0x100 | Y 0x100 | int (POSIX). xnu socket.h:137; asm-generic/socket.h:22; musl :209; bionic :23; FreeBSD :138; OpenBSD :100; mingw :199. Windows: DWORD BOOL, connection-oriented sockets |
| `noSigPipe` | `SO_NOSIGPIPE` | Y 0x1022 | -- | -- | -- | Y 0x800 | -- | -- | int. FreeBSD socket.h and uipc_socket.c:3930, 4190. |
| `peerCredentials` | `SO_PEERCRED` | -- | Y 17 | Y 17 | Y 17 | -- | Y 0x1022 | -- | Get only. Linux `struct ucred {pid, uid, gid}` (glibc bits/socket.h:382-387, under `__USE_GNU`; musl socket.h:57). OpenBSD `struct sockpeercred {uid, gid, pid}`, a **different field order** (socket.h:306-310; uipc_socket.c:2200). |
| `timestamp` | `SO_TIMESTAMP` | Y 0x400 | Y 29 / 63 | Y 29 / 63 | Y 29 / 63 | Y 0x400 | Y 0x800 | D 0x300A | int flag; enables a timestamp control message. The message type differs from the option value: on Linux `SCM_TIMESTAMP` equals `SO_TIMESTAMP` (29/63); the BSDs use `SCM_TIMESTAMP` (Darwin and FreeBSD 2, OpenBSD 4). On 32-bit Linux it's a `sizeof`-conditional macro that Swift can't import (see below). Windows: 0x300A (`mstcpip.h`) is only a control-message type; reception is enabled with the `SIO_TIMESTAMPING` ioctl, not `setsockopt`, and the option isn't in Microsoft's SOL_SOCKET table. |

### `TCPOption` (level `IPPROTO_TCP`)

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | Value type and notes |
|---|---|---|---|---|---|---|---|---|---|
| `noDelay` | `TCP_NODELAY` | Y 1 | Y 1 | Y 1 | Y 1 | Y 1 | Y 1 | Y 1 | int / DWORD BOOL |
| `maxSegmentSize` | `TCP_MAXSEG` | Y 2 | Y 2 | Y 2 | Y 2 | Y 2 | Y 2 | Y 4 | int. OpenBSD set only lowers it (tcp_usrreq.c:372-380). Windows: get only; Microsoft's `getsockopt` page documents `TCP_MAXSEG` (Windows 10 and later), and neither the `setsockopt` page nor the IPPROTO_TCP table lists it. |
| `keepAliveIdle` | `TCP_KEEPIDLE` / `TCP_KEEPALIVE` | Y `TCP_KEEPALIVE` 0x10 | Y 4 | Y 4 | Y 4 | Y 0x100 | -- | Y 3 | int seconds. Darwin `optval * TCP_RETRANSHZ` (tcp_usrreq.c:2455), FreeBSD `ui *= hz` (tcp_usrreq.c:2244), Windows DWORD seconds, 10 1709+. On Windows `TCP_KEEPIDLE` is an alias of `TCP_KEEPALIVE` (ws2ipdef.h:256, 270). |
| `keepAliveInterval` | `TCP_KEEPINTVL` | Y 0x101 | Y 5 | Y 5 | Y 5 | Y 0x200 | -- | Y 17 | int seconds; Windows 10 1709+ |
| `keepAliveCount` | `TCP_KEEPCNT` | Y 0x102 | Y 6 | Y 6 | Y 6 | Y 0x400 | -- | Y 16 | int; Windows 10 1703+, at most 255 |
| `info` | `TCP_INFO` | -- | Y 11 | Y 11 | Y 11 | Y 32 | Y 9 | -- | `struct tcp_info`, a different layout on each OS. xnu's kernel handles it (tcp_usrreq.c:2909, 3331), but public tcp.h does not define it. Windows uses the `SIO_TCP_INFO` ioctl instead. |
| `connectionInfo` | `TCP_CONNECTION_INFO` | Y 0x106 | -- | -- | -- | -- | -- | -- | `struct tcp_connection_info` (xnu tcp.h:248) |

### `UDPOption` (level `IPPROTO_UDP`)

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | Value type and notes |
|---|---|---|---|---|---|---|---|---|---|
| `segmentSize` | `UDP_SEGMENT` | -- | Y 103 | Y 103 | Y 103 | -- | -- | -- | int (u16 size), udp.c:3009, 3074. bionic gets it via netinet/udp.h:35, which includes linux/udp.h. The Windows analog is `UDP_SEND_MSG_SIZE` 2 (DWORD). |
| `receiveOffload` | `UDP_GRO` | -- | Y 104 | Y 104 | Y 104 | -- | -- | -- | int flag, udp.c:3015, 3078. The Windows analog is `UDP_RECV_MAX_COALESCED_SIZE` 3, which takes a DWORD size, not a flag. |

### `IPOption` (level `IPPROTO_IP`)

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | Value type and notes |
|---|---|---|---|---|---|---|---|---|---|
| `headerIncluded` | `IP_HDRINCL` | Y 2 | Y 3 | Y 3 | Y 3 | Y 2 | Y 2 | Y 2 | int; raw sockets only (handled in raw_ip.c on the BSDs) |
| `timeToLive` | `IP_TTL` | Y 4 | Y 2 | Y 2 | Y 2 | Y 4 | Y 4 | Y 4 | int (Windows DWORD). xnu, FreeBSD and OpenBSD in.h; Linux uapi in.h; windows-sys. Microsoft: "IP_TTL support is not required"; a provider without it fails `getsockopt`. Added 2026-12-11 (Michael), for parity with `IPv6Option.unicastHops`; Rust std, Go x/net/ipv4 and .NET expose it |
| `multicastInterface` | `IP_MULTICAST_IF` | Y 9 | Y 32 | Y 32 | Y 32 | Y 9 | Y 9 | Y 9 | `in_addr` or `ip_mreqn` by size (see the options survey); Windows DWORD (address or index) |
| `multicastTimeToLive` | `IP_MULTICAST_TTL` | Y 10 | Y 33 | Y 33 | Y 33 | Y 10 | Y 10 | Y 10 | `u_char`. OpenBSD requires exactly 1 byte (ip_output.c:1497). Windows DWORD. |
| `multicastLoop` | `IP_MULTICAST_LOOP` | Y 11 | Y 34 | Y 34 | Y 34 | Y 11 | Y 11 | Y 11 | as above |
| `addMembership` | `IP_ADD_MEMBERSHIP` | Y 12 | Y 35 | Y 35 | Y 35 | Y 12 | Y 12 | Y 12 | `ip_mreq`. Linux, FreeBSD and OpenBSD also take `ip_mreqn` (ip_sockglue.c:1234-1243; in_mcast.c:1914; ip_output.c:1522). Darwin takes `ip_mreq` only (in_mcast.c:2134; a longer `ip_mreqn` is read as `ip_mreq`, so its index is ignored), but has the index-based `MCAST_JOIN_GROUP` with `group_req` (in.h:483; in_mcast.c:2175). Windows reads an `imr_interface` in 0.0.0.0/8, other than 0.0.0.0, as an interface index (Microsoft's IP_MREQ page). OpenBSD has no `MCAST_JOIN_GROUP`. |
| `dropMembership` | `IP_DROP_MEMBERSHIP` | Y 13 | Y 36 | Y 36 | Y 36 | Y 13 | Y 13 | Y 13 | as above |
| `receiveTypeOfService` | `IP_RECVTOS` | Y 27 | Y 13 | Y 13 | Y 13 | Y 68 | -- | Y 40 | int flag; enables a cmsg. Windows: documented in Microsoft's IPPROTO_IP table (`ipproto-ip-socket-options.md:42`; the returned message type is `IP_TOS`), `SOCK_DGRAM` only; `IP_RECVECN` (50) separately delivers `IP_ECN` |
| `receivePacketInfo` | Darwin `IP_RECVPKTINFO`; Linux, Windows `IP_PKTINFO` | Y 26 | Y 8 | Y 8 | Y 8 | -- | -- | Y 19 | int flag. On Darwin `IP_RECVPKTINFO` is defined as `IP_PKTINFO` (in.h:444-445). FreeBSD and OpenBSD have neither name; they use `IP_RECVDSTADDR`/`IP_RECVIF`. |
| `doNotFragment` | `IP_DONTFRAG` | Y 28 | -- | -- | -- | Y 67 | -- | Y `IP_DONTFRAGMENT` 14 | int / DWORD BOOL. Linux has no `IP_DONTFRAG` (it uses `IP_MTU_DISCOVER`). Windows spells it `IP_DONTFRAGMENT` and honors it for UDP and ICMP only. |
| `mtuDiscover` | `IP_MTU_DISCOVER` | -- | Y 10 | Y 10 | Y 10 | -- | -- | Y 71 | int enum. **The enum values differ:** Linux DONT=0, WANT=1, DO=2, PROBE=3, INTERFACE=4, OMIT=5 (uapi in.h:136-148); Windows NOT_SET=0, DO=1, DONT=2, PROBE=3 (ws2ipdef.h:175-181). |

### `IPv6Option` (level `IPPROTO_IPV6`)

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | Value type and notes |
|---|---|---|---|---|---|---|---|---|---|
| `v6Only` | `IPV6_V6ONLY` | Y 27 | Y 26 | Y 26 | Y 26 | Y 27 | Y 27 | Y 27 | int. OpenBSD rejects 0 (see the options survey) and only allows it before bind (ip6_output.c:1146-1154). Windows defaults to on. |
| `unicastHops` | `IPV6_UNICAST_HOPS` | Y 4 | Y 16 | Y 16 | Y 16 | Y 4 | Y 4 | Y 4 | int, -1..255 |
| `multicastInterface` | `IPV6_MULTICAST_IF` | Y 9 | Y 17 | Y 17 | Y 17 | Y 9 | Y 9 | Y 9 | u_int ifindex / DWORD |
| `multicastHops` | `IPV6_MULTICAST_HOPS` | Y 10 | Y 18 | Y 18 | Y 18 | Y 10 | Y 10 | Y 10 | int / DWORD |
| `multicastLoop` | `IPV6_MULTICAST_LOOP` | Y 11 | Y 19 | Y 19 | Y 19 | Y 11 | Y 11 | Y 11 | u_int (Linux int) / DWORD |
| `joinGroup` | `IPV6_JOIN_GROUP` | Y 12 | Y 20 | Y 20 | Y 20 | Y 12 | Y 12 | Y 12 | `ipv6_mreq`. The Linux uapi spelling is `IPV6_ADD_MEMBERSHIP`; glibc (bits/in.h:180), musl (in.h:333) and bionic (netinet/in6.h:96) define `IPV6_JOIN_GROUP`. Windows docs say it is the same as `IPV6_ADD_MEMBERSHIP`. |
| `leaveGroup` | `IPV6_LEAVE_GROUP` | Y 13 | Y 21 | Y 21 | Y 21 | Y 13 | Y 13 | Y 13 | as above |
| `receiveTrafficClass` | `IPV6_RECVTCLASS` | Y 35 | Y 66 | Y 66 | Y 66 | Y 57 | Y 57 | Y 40 | int flag |
| `receivePacketInfo` | `IPV6_RECVPKTINFO` | Y\* 61 | Y 49 | Y 49 | Y 49 | Y 36 | Y 36 | Y `IPV6_PKTINFO` 19 | int flag. \*Darwin defines it only under `__APPLE_USE_RFC_3542` (in6.h:574-646), so the Darwin module does not import it. NIO uses a C shim (`CNIODarwin_IPV6_RECVPKTINFO`, System.swift:548). Windows has no `IPV6_RECVPKTINFO`; setting `IPV6_PKTINFO` enables it. |
| `doNotFragment` | `IPV6_DONTFRAG` | Y\* 62 | Y 62 | Y 62 | Y 62 | Y 62 | Y 62 | -- | int. \*Darwin: same `__APPLE_USE_RFC_3542` guard (in6.h:630). Windows: see the Windows notes below. |
| `mtuDiscover` | `IPV6_MTU_DISCOVER` | -- | Y 23 | Y 23 | Y 23 | -- | -- | Y 71 | int enum; the values differ, as for `IP_MTU_DISCOVER` |

### `LocalOption` (level `SOL_LOCAL`)

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows | Value type and notes |
|---|---|---|---|---|---|---|---|---|---|
| `peerCredentials` | `LOCAL_PEERCRED` | Y 0x1 | -- | -- | -- | Y 1 | -- | -- | `struct xucred`, get only; the layout differs between Darwin and FreeBSD. xnu un.h:88; FreeBSD un.h:65. Used by grpc-swift-nio-transport (options survey). Linux and OpenBSD use `SocketOption.peerCredentials` (`SO_PEERCRED`) |
| `peerProcessID` | `LOCAL_PEERPID` | Y 0x2 | -- | -- | -- | -- | -- | -- | `pid_t`, get only. xnu un.h:89. Read by SYS-0023's `peerProcessID()` |
| `peerEffectiveProcessID` | `LOCAL_PEEREPID` | Y 0x3 | -- | -- | -- | -- | -- | -- | `pid_t`, get only. xnu un.h:90. Used by grpc-swift-nio-transport |

Per-platform notes that follow from the table (Settled; see Notation):
- **Windows:**
  - `sendLowWaterMark` and `receiveLowWaterMark` are unavailable: both get and set fail with `WSAEINVAL`.
  - `exclusiveAddressUse` exists only on Windows.
  - `timestamp` is unavailable: on Windows, `SO_TIMESTAMP` names only a control message, which the `SIO_TIMESTAMPING` ioctl enables (the meaning differs).
  - `doNotRoute` is available with a doc note: Microsoft providers accept it and silently ignore it.
  - `maxSegmentSize` is available, for reading (Settled 2026-12-11, Michael): Microsoft's `getsockopt` page documents `TCP_MAXSEG` for Windows 10 and later; the `setsockopt` page and the IPPROTO_TCP table don't list it. Its doc comment says it can only be read there.
  - IPv6 `doNotFragment` is unavailable: it's missing from Microsoft's IPPROTO_IPV6 table, and is mentioned only in the `IPV6_USER_MTU` row.
- **Linux:** `sendLowWaterMark` is get-only and always returns 1; setting it fails.
- **Darwin:** `IPV6_RECVPKTINFO` (61) and `IPV6_DONTFRAG` (62) are defined only under `__APPLE_USE_RFC_3542`, so the Darwin module doesn't import them. System supplies the values itself, as NIO does. Darwin also delivers IPv6 packet info as message type 46 (`IPV6_3542PKTINFO`), which the module doesn't import either.
- **glibc (implementation):** `UDP_SEGMENT` and `UDP_GRO` (`<netinet/udp.h>`) are not visible through `import Glibc`, because `SwiftGlibc.h` doesn't include those headers (compile check, Swift 6.1.3). The implementation hard-codes 103 and 104, as it does for `EAI_NODATA` (-5).
- **32-bit Linux and Android (implementation):** `SO_RCVTIMEO`, `SO_SNDTIMEO` and `SO_TIMESTAMP` are `sizeof`-conditional macros (values 66/67/63) that Swift can't import. The implementation hard-codes them, as NIO does.
- **`mtuDiscover` (IPv4 and IPv6):** the value is an enum whose numbering differs between Linux and Windows (`DO` is 2 on Linux, 1 on Windows). The value goes through §9's integer forms; there's no typed value, because no package uses the option (§10's inclusion rule). A typed accessor can be added later.

Platform behavior, for reference (verified against kernel source; not doc-comment content, see Guidelines):

**SO_REUSEADDR**
- **xnu, FreeBSD, OpenBSD:**
  - Without SO_REUSEADDR, the bind lookup is wildcard. With it, the lookup only matches an *unconnected* socket on exactly the same local address and port (xnu in_pcb.c:850-852 and 2341-2365; FreeBSD in_pcb.c:1024-1025 and 2118-2143; OpenBSD in_pcb.c:288-291 and 955).
  - So it allows two things: binding a specific address on a port that a wildcard socket holds (and the reverse), and rebinding while connected sockets, including TIME_WAIT, still hold the port.
  - Two sockets bound to the same unicast address and port still conflict unless the existing one has SO_REUSEPORT (xnu :1046-1050; FreeBSD :980-990; OpenBSD :425).
  - **Exception:** for a multicast address, SO_REUSEADDR counts as SO_REUSEPORT (xnu :886-897; FreeBSD :919-934; OpenBSD :372-383).
- **Linux TCP:** bind conflicts unless both sockets set SO_REUSEADDR and the other socket is not listening (inet_connection_sock.c:170-176). So it allows rebinding over TIME_WAIT, but never a second listener.
- **Linux UDP:** if both sockets set it, they may bind the same address and port, unicast included (udp.c:150).
- **Windows:** a second socket that sets SO_REUSEADDR may bind a port already in use, unless the holder set SO_EXCLUSIVEADDRUSE. Since Windows Server 2003, if the second bind comes from a different user account, it succeeds only when the first socket also set SO_REUSEADDR; from the same account it succeeds whether or not the first socket set it. After a forced bind, which socket receives traffic is indeterminate, except for multicast (`using-so-reuseaddr-and-so-exclusiveaddruse.md:34-38, 146`). This is a takeover risk.

**SO_REUSEPORT**
- **BSDs and xnu:** full duplicate binding, if every socket sets it. There is no load-balancing code in xnu's or OpenBSD's in_pcb.c. FreeBSD load-balances only with `SO_REUSEPORT_LB` (0x10000).
- **Linux:** every socket must set it and have the same uid (inet_connection_sock.c:177-181; udp.c:155-158). The kernel load-balances across the group.
- **Windows:** absent.

**Other platform facts**
- `IP_MULTICAST_TTL`/`IP_MULTICAST_LOOP`: one byte on OpenBSD.
- `IPV6_V6ONLY`: 0 is rejected on OpenBSD; the default is on for Windows.
- `SO_LINGER`: ticks on Darwin.

## 4. Errors [P1 defines, including 7.3's lookup-code members (pitch 1 v2); P2 to P5 throw] (Settled)

```swift
#if os(Windows)
public typealias SocketError = Win32.SocketError
#else
public typealias SocketError = Errno
#endif
```

**The Windows error type's name (Settled):** nested `Win32.SocketError`, used throughout this spec. Jonathan Flat's Win32 proposal made its own error type top-level (`Win32Error`); pitch 1 (v2) does not record a top-level `Win32SocketError` in Alternatives considered.

```swift
extension Win32 {
  @frozen public struct SocketError: RawRepresentable, Error, Sendable, Hashable, Codable,
                                     CustomStringConvertible, CustomDebugStringConvertible {
    public let rawValue: CInt            // WSAGetLastError()'s value, unchanged
    public init(rawValue: CInt)
    public init(_ error: Win32Error)     // bit-pattern conversion (Win32Error.rawValue is DWORD)
    public var description: String { get }       // FormatMessageW
    public var debugDescription: String { get }  // e.g. "WSAECONNRESET (10054, 0x2746)"
    public static func ~= (lhs: Self, rhs: any Error) -> Bool
  }
}
extension Win32Error { public init(_ error: Win32.SocketError) }   // bit-pattern conversion
```

- **Emission (Settled):** every member of `Win32.SocketError` and its extensions (the named codes in Appendix A, §7.3's lookup codes, `init(rawValue:)`, the two conversions and `~=`) is `@_alwaysEmitIntoClient`, as `Errno`'s are. The exceptions are `description` and `debugDescription`, which follow `Errno`'s (`@inline(never)`; Notation, Emission).
- **Conversions:** they're lossless only as bit-pattern conversions. A value-preserving conversion between `CInt` and `DWORD` traps at or above `0x80000000`, which includes the synthesized codes of [SYS-0010](https://github.com/jrflat/swift-system/blob/win32-file-api-proposal-series/Proposals/0010-win32-namespace-and-error.md) (Jonathan Flat's `Win32Error` proposal, in [apple/swift-system#392](https://github.com/apple/swift-system/pull/392), not yet on main).
- **Capture rule:** System reads `WSAGetLastError()` immediately after the failing call. `WSAStartup` and `GetAddrInfoW`/`GetNameInfoW` return their error code directly; System uses that return value, not `WSAGetLastError()`.
- **Naming rule (Settled):** each `WSAE*` code takes the name `Errno` uses for the same BSD code. Appendix A lists all 100 Winsock error constants: the 43 that map to BSD `errno` names (42 of them have an `Errno` member on Windows; `tooManyProcesses` is Darwin-only), and the Windows-only codes.
- **Same names, not the same values (fact):** on Windows, System's `Errno` already mixes domains. Ten `Errno` constants hold Winsock values: `socketTypeNotSupported`, `notSupported` (10045), `protocolFamilyNotSupported`, `socketShutdown`, `tooManyReferences`, `hostIsDown`, `tooManyUsers`, `diskQuotaExceeded`, `staleNFSFileHandle` and `tooManyRemoteLevels`. The rest, including `wouldBlock` and `connectionReset`, hold C runtime values. So on Windows:
  - `Errno.socketShutdown` equals `SocketError.socketShutdown`, but `Errno.connectionReset` does not equal `SocketError.connectionReset`.
  - Under the naming rule, `WSAEOPNOTSUPP` is `.notSupportedOnSocket`, while Windows `Errno.notSupported` already holds 10045.

  The naming rule shares names, not values.
- **Non-Windows builds:** `Win32.SocketError` is an unavailable stub, following [SYS-0010](https://github.com/jrflat/swift-system/blob/win32-file-api-proposal-series/Proposals/0010-win32-namespace-and-error.md)'s pattern (Settled).
- **Windows-only codes (Proposed):** `Win32.SocketError` names the startup codes (`WSASYSNOTREADY`, `WSAVERNOTSUPPORTED`, `WSANOTINITIALISED`; proposed names `networkSubsystemNotReady`, `versionNotSupported`, `notInitialized`, which the pitch asks the forum about) and P2's lookup codes (§7.3). Other Windows-only codes this series' calls can return stay unnamed and are reachable through `rawValue`: the provider codes `WSAEINVALIDPROVIDER`, `WSAEINVALIDPROCTABLE` and `WSAEPROVIDERFAILEDINIT` (from `socket`/`WSASocketW`, `nf-winsock2-socket.md:172-184`) and `WSAEDISCON` (from `WSARecv` on a message-oriented socket, `nf-winsock2-wsarecv.md:84-85`). `WSAEPROCLIM` takes `tooManyProcesses` under the naming rule. `WSAECANCELLED` has no BSD counterpart, so the naming rule doesn't give it `canceled`; like the other service-lookup, provider and QOS codes, it stays unnamed and is reachable through `rawValue`.
- **Odd-reading names (Settled: follows the naming rule):** where a shared name reads oddly for its Winsock code (Appendix A's Note column: `interrupted`, `tooManySymbolicLinkLevels`, `fileNameTooLong`, `staleNFSFileHandle`, `tooManyRemoteLevels`), the doc comment quotes Microsoft's meaning.

## 5. Windows platform rules [P1] (Proposed; startup Settled)

- **Linkage (verified):** importing the Winsock module autolinks `WS2_32.Lib`. The module is `WinSDK.WinSock2` in Swift 6.1, 6.2 and 6.3 and `WinSDK.UM.WinSock2` on main. Importing `WinSDK` links every non-explicit submodule's libraries, because Clang exports all non-explicit submodules (`clang/lib/Basic/Module.cpp`, `getExportedModules`) and Swift collects link libraries along that graph (`lib/AST/Module.cpp`, `collectLinkLibraries`). That covers `WS2_32.Lib` and `iphlpapi.lib` (`WinSDK.core.iphlp`, or `WinSDK.UM.core.iphlp` on main). System imports `WinSDK`, not a submodule, so the same code builds with both layouts. This is what every Windows file on swift-system main does (for example `ErrnoWindows.swift:12`, `Internals/Constants.swift:18`), and swift-nio imports from `WinSDK` too (`BSDSocketAPIWindows.swift:22-32`).
- **Startup (Settled):** `WSAStartup` must come before any Winsock call, `getaddrinfo` included (which fails with `WSANOTINITIALISED` otherwise), and it is reference-counted with `WSACleanup`. System calls it itself:
  - lazily, on the first call that touches Winsock: creating a socket, resolving a name, or any other Winsock call;
  - once per process, behind a thread-safe once-guard (`WSAStartup` isn't thread-safe under Wine);
  - requesting version 2.2;
  - never calling `WSACleanup`. Process exit cleans up, and System's own reference keeps Winsock started even when a caller pairs its own `WSAStartup` and `WSACleanup`.

  A startup failure throws its error as `Win32.SocketError` from the call that triggered it (for example `.networkSubsystemNotReady` from `open`). System never asserts or exits. A failure is remembered: every later Winsock call throws the same error, with no retry (Proposed. Rust's standard library is the counterexample: it asserts inside `call_once_force`, which runs again after a panic, so it tries again on the next call. `WSAStartup`'s failures, such as the network subsystem not being ready or too many processes, aren't ones a retry fixes). There is no public API; the guard is internal state in System's binary, as §12.6's cached `WSARecvMsg` pointer is. A call on an adopted `SOCKET` runs the same once-guard.

  Precedent for once and no cleanup: Rust's standard library (`library/std/src/sys/pal/windows/winsock.rs`: lazy `call_once_force`; cleanup is a no-op, because "exiting the process will cause the OS to clean everything for us, which is faster"); Go (never cleans up, but not lazy: `net` calls `poll.InitWSA()` from a package `init()`, `src/net/fd_windows.go`); Chromium (`net/base/winsock_init.cc`: a lazy singleton that never cleans up, because "Worker pool threads that use the Windows Sockets API may still be running at shutdown"); swift-corelibs-foundation (`CFSocket.c`: lazy, once).

  Alternatives considered:
  - At load time, as swift-nio does (`Sources/CNIOWindows/WSAStartup.c`, a `.CRT$XCU` initializer). Microsoft's `WSAStartup` page says it "should not be called from the DllMain function in a application DLL. This can potentially cause deadlocks", and a DLL's C runtime initializers run inside `DllMain`. NIO also calls `_exit` when startup fails.
  - The caller calls it, as in C. Every adopter must remember, and forgetting gives `WSANOTINITIALISED`.
  - An explicit opt-in call, for example to surface a failure early. Not now; adding it later is additive.

  The Win32 proposals ([apple/swift-system#392](https://github.com/apple/swift-system/pull/392)) don't touch Winsock.
- **Other socket stacks:** startup and linkage are per-platform hooks, not Windows special cases. Windows is the only supported platform that needs them today. A future platform whose socket layer needs initialization or a link library (for example lwIP on embedded systems) supplies its own under the same rules.

## 6. Addresses [P2] (design Settled; details Proposed)

The pitch 2 design is Settled as a whole: one general `SocketAddress` with `IPv4`/`IPv6`/`Unix` views that each store exactly their C struct, plus host-address types and a settable `port`; System parsing and printing IP text itself; Linux abstract Unix names left for later; network interfaces by index and name only; name resolution in this pitch; and Windows included. Rationale, alternatives and adopter impact: the addresses rationale notes (see Sources).

All types are `Sendable`. All API is `@_alwaysEmitIntoClient` over `@usableFromInline` internals, except `description` properties (per Notation). Address forms nest under `SocketAddress` (Design decisions: nesting). Nothing in §6 or §7 uses spans, so P2 sets no OS availability floor of its own.

**Assumes:** the Windows error type is `Win32.SocketError` (Settled); `resolve`/`reverseLookup` run the lazy `WSAStartup` (§5, Settled); text forms and interfaces don't use Winsock; no `get` prefix (Settled: `name()`, `reverseLookup`). Memory-safety marking and `@available` per Notation (P2 uses no spans, so it adds no span floor). No address type is `Codable`: encoding the C struct's bytes isn't portable (layouts differ, and so do family values: `AF_INET6` is 10 on Linux, 30 on Darwin, 23 on Windows), and a portable encoding such as the text forms is a separate design choice; adding it later is compatible.

### 6.1 Platform facts this section rests on

Verified against each platform's headers (cited per cell).

| Fact | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| `sa_family_t` | `__uint8_t` (`_sa_family_t.h:31`) | `unsigned short` (`bits/sockaddr.h:28`) | `unsigned short` (`alltypes.h.in:84`) | `unsigned short` (`bits/sa_family_t.h:39`) | `__uint8_t` (`_types.h:159`) | `__uint8_t` (`_types.h:59`) | `ADDRESS_FAMILY` = `u_short` (`winsock2.h:604`; windows-sys `u16`) |
| `sa_len`/`sin_len`/`sun_len` byte | yes (`socket.h:448`) | no | no | no | yes (`socket.h:337`) | yes (`socket.h:215`) | no |
| `socklen_t` | `__uint32_t` (`arm/_types.h:127`) | `__socklen_t` (unsigned int) | `unsigned` (`alltypes.h.in:83`) | `int32_t` on 32-bit, `uint32_t` on LP64 (`sys/types.h:111-118`) | `__uint32_t` (`_types.h:160`) | `__uint32_t` (`_types.h:61`) | `int` (`ws2tcpip.h:247`) |
| `sizeof(sockaddr_storage)` | 128 (`_SS_MAXSIZE`, `socket.h:480`) | 128 (`_SS_SIZE`, `bits/sockaddr.h:40`) | 128 (`sys/socket.h:376`) | 128 (`bits/sockaddr_storage.h`) | 128 (`_sockaddr_storage.h:38`) | **256** (`socket.h:232-238`) | 128 (`winsock2.h:263`) |
| `sun_path` capacity | 104 (`un.h:79`) | 108 (`socket/sys/un.h:32`) | 108 (`sys/un.h:19`) | 108 (`uapi/linux/un.h:10`) | 104 (`SUNPATHLEN`, `un.h:49`) | 104 (`un.h:52`) | 108 (`afunix.h:10`; windows-sys `UNIX_PATH_MAX`) |
| `sin6_flowinfo` byte order | network (`ip6.h:135-141` masks differ by endianness) | network (`uapi in6.h:53`, `__be32`) | same as glibc | same | network | network | network (`ns-ws2ipdef-sockaddr_in6_lh.md`: "All of the data ... except for the address family, must be specified in network-byte-order") |
| `IF_NAMESIZE` | 16 (`net/if.h:66`) | 16 (`gnu/net/if.h:31`) | 16 | 16 (`IFNAMSIZ`) | 16 | 16 | `NDIS_IF_MAX_STRING_SIZE` = 256 (`netioapi.h:42`; windows-sys `IF_MAX_STRING_SIZE`) |
| `INET_ADDRSTRLEN` / `INET6_ADDRSTRLEN` | 16 / 46 (`in.h:397`, `in6.h:174`) | 16 / 46 | 16 / 46 | 16 / 46 | 16 / 46 | 16 / 46 | **22 / 65** (windows-sys `mod.rs:1591-1592`) |

`AF_x == PF_x` for every `Domain` member on every platform (Windows `winsock2.h:277-301`). Darwin and FreeBSD have no `AF_KEY`: `PF_KEY` is `pseudo_AF_KEY` (xnu `socket.h:533`; FreeBSD `socket.h:389`).

### 6.2 `CInterop` typealiases [P2] (Proposed)

Following `CInterop.Stat` naming (swift-system `CInterop.swift:88`) and the January draft's `SockAddr` for the struct aliases, and released `CInterop`'s descriptive names for the scalar aliases (`DeviceID` for `dev_t`):

| Alias | Unix | Windows |
|---|---|---|
| `CInterop.SockAddr` | `sockaddr` | `sockaddr` (`SOCKADDR`) |
| `CInterop.SocketLength` | `socklen_t` | `socklen_t` (`int`) |
| `CInterop.SockAddrStorage` | `sockaddr_storage` | `sockaddr_storage` |
| `CInterop.SockAddrIn` | `sockaddr_in` | `sockaddr_in` |
| `CInterop.SockAddrIn6` | `sockaddr_in6` | `sockaddr_in6` |
| `CInterop.SockAddrUn` | `sockaddr_un` | `sockaddr_un` (`afunix.h`; NIO imports `struct WinSDK.sockaddr_un`, `SocketAddresses.swift:37`) |
| `CInterop.AddressFamily` | `sa_family_t` | `ADDRESS_FAMILY` |
| `CInterop.InAddr` | `in_addr` | `IN_ADDR` |
| `CInterop.In6Addr` | `in6_addr` | `IN6_ADDR` |

`addrinfo`/`ADDRINFOW` stay internal (§7 copies results out). NIO defines its own `in_port_t` and `sa_family_t` aliases on Windows (`SocketAddresses.swift:43-44`); these aliases replace that need.

**Scalar alias names (Settled):** `SocketLength` and `AddressFamily`, following released `CInterop`'s descriptive scalar names (`DeviceID` for `dev_t`). Alternatives considered: the January draft's C-style `SockLen`, with `SAFamily` in the same style, which would give all nine aliases one style.

### 6.3 `SocketAddress` [P2] (Proposed)

```swift
public struct SocketAddress: Sendable, Hashable, CustomStringConvertible {
  // Stored (internal, @usableFromInline): _storage: CInterop.SockAddrStorage, then _length: CInterop.SocketLength.

  public init()                                   // empty: length 0, family .unspecified
  @unsafe public init(address: UnsafePointer<CInterop.SockAddr>, length: CInterop.SocketLength)
      // copies `length` bytes; precondition 0 <= length <= capacity
  public static var capacity: Int { get }         // MemoryLayout<CInterop.SockAddrStorage>.size: 128 (OpenBSD 256)
  public var family: SocketDescriptor.Domain { get }   // Domain(rawValue: CInt(ss_family)); .unspecified when empty
  public var length: Int { get }
  public var isEmpty: Bool { get }                // length == 0
  @safe public func withUnsafePointer<R, E: Error>(
    _ body: (UnsafePointer<CInterop.SockAddr>, CInterop.SocketLength) throws(E) -> R
  ) throws(E) -> R
  @safe   // zeroes, then clamps; as String.init(unsafeUninitializedCapacity:initializingUTF8With:) (Settled 2026-12-04, Michael)
  public init<E: Error>(
    unsafeUninitializedCapacity body: (UnsafeMutablePointer<CInterop.SockAddr>, inout CInterop.SocketLength) throws(E) -> Void
  ) throws(E)                                     // output-length rule below
  @safe public mutating func withUnsafeMutablePointer<R, E: Error>(
    _ body: (UnsafeMutablePointer<CInterop.SockAddr>, inout CInterop.SocketLength) throws(E) -> R
  ) throws(E) -> R                                // in-place edit: contents and length passed unchanged
  public mutating func clear()                    // back to empty
  public var description: String { get }
}
```

- **Layout:** not `@frozen` (Settled 2026-12-12, Michael: a 136-byte value is passed indirectly anyway, and `@frozen` would fix the layout in the SDK for little gain; released System's `FilePath` isn't `@frozen` either). The same applies to `ResolutionHints`, `ResolvedAddress`, `ReverseLookupResult`, and §12's `ReceivedMessage`, `IPv4PacketInfo` and `IPv6PacketInfo`; `RawRepresentable` wrappers over C types and constants stay `@frozen`. Internally, storage first, then the length, so a pointer to the storage is a valid `sockaddr *` of `capacity` bytes. The struct is larger on OpenBSD (256-byte storage).
- **`init(address:length:)`:** copies bytes as given; it doesn't validate the family or rewrite `sa_len`. A length above `capacity` traps (it can't come from a kernel for any supported family: the largest is a Linux `AF_UNIX` name at 2 + 108 + 1 = 111 bytes, `af_unix.c:369`). On Windows and 32-bit Android (where `socklen_t` is `int32_t`, bionic `sys/types.h:111-113`), a negative length traps. Unsafe by its `UnsafePointer` parameter and written `@unsafe` (Notation, memory safety rules 1 and 5). It zero-fills the storage beyond `length`, the same guarantee the output-length rule gives.
- **Output-length rule:** `init(unsafeUninitializedCapacity:)` zeroes the storage and passes `capacity` as the length before `body` runs. After `body` returns, the length is clamped to `0...capacity`. If `body` throws, the initializer throws. Its doc says a failed C call must throw: a body that returns normally after a failure produces an all-zero address of `capacity` bytes. Zeroing means a short kernel write never leaves stale bytes for the typed views in 6.4 to read. `withUnsafeMutablePointer` passes the current contents and length, and clamps the length to `0...capacity` afterward. It is for editing an existing address; to receive one (`accept`, `recvfrom`, `getsockname`), use `init(unsafeUninitializedCapacity:)`, which passes `capacity` (an empty address would pass length 0, and the kernel would write nothing).
- **`family` uses `Domain` (Settled; rationale: the addresses rationale notes, section 1.1).** `Domain.rawValue` is `CInt`, which holds every `sa_family_t` value on every platform. `family` is get-only, so no truncation to Darwin's or the BSDs' 8-bit field can happen through `SocketAddress`.
- **Equality and hashing (family-aware):**
  - `ipv4`, `ipv6` and `unix` families compare through the typed views' equality (6.4, 6.5). So `SocketAddress(ipv4: a) == SocketAddress(ipv4: b)` exactly when `a == b`, and a kernel-returned address equals a user-built one even when `sin_zero`, `sa_len` or the stored length differ.
  - Other families compare length and bytes in `0..<length`, skipping the `sa_len` byte on Darwin and the BSDs.
  - When the typed view is `nil` (`ipv4`/`ipv6` with a short length, or a Linux abstract name), the address compares by the other-families rule (length plus bytes, skipping `sa_len`). Otherwise all abstract names would compare equal through an empty path.
  - Empty addresses are equal to each other.
  - `hash(into:)` hashes the same components.
- **`description`:** IPv4 `192.0.2.1:80`; IPv6 `[2001:db8::1]:443`, with a numeric zone when the scope ID is nonzero (`[fe80::1%4]:80`); Unix the path, or `(unnamed)`; Linux abstract names `@name` with non-printable bytes as `\xHH`; empty `(empty)`; any other family `SocketAddress(family: 18, length: 20)`. The text forms are System's own (6.7). `description` never performs I/O, so it never looks up interface names. The IPv4, IPv6 and path forms are the January draft's; the unknown-family form follows released System's `Type(rawValue: n)` style.
- **Windows:** identical API and semantics. The storage is `SOCKADDR_STORAGE` (128 bytes), the family is a 16-bit `ADDRESS_FAMILY`, and there's no `sa_len`.
- **Name collision (for Alternatives considered):** `NIOCore.SocketAddress` is also public, so a file that imports both NIOCore and System has to qualify the name. The top-level name is the January draft's.

### 6.4 `SocketAddress.IPv4` and `SocketAddress.IPv6` [P2] (Proposed)

```swift
extension SocketAddress {
  @frozen public struct IPv4: RawRepresentable, Sendable, Hashable, BitwiseCopyable, CustomStringConvertible {
    // BitwiseCopyable on Unix only (#if !os(Windows)); see the layout bullet below
    public var rawValue: CInterop.SockAddrIn
    public init(rawValue: CInterop.SockAddrIn)     // stored as given (escape hatch, like Stat)
    public init(address: Address, port: UInt16)     // sets sin_family (and sin_len on Darwin/BSD), zeroes sin_zero
    public var address: Address { get set }         // sin_addr
    public var port: UInt16 { get set }             // host byte order; stored as sin_port in network order
    public static func any(port: UInt16) -> IPv4    // INADDR_ANY
    public static func loopback(port: UInt16) -> IPv4   // INADDR_LOOPBACK
    public init?(_ address: String, port: UInt16)   // layer 2, 6.7
    public var description: String { get }          // "192.0.2.1:80"

    @frozen public struct Address: RawRepresentable, Sendable, Hashable, BitwiseCopyable,
                                   LosslessStringConvertible {   // BitwiseCopyable on Unix only
      public let rawValue: CInterop.InAddr
      public init(rawValue: CInterop.InAddr)
      public init(_ a: UInt8, _ b: UInt8, _ c: UInt8, _ d: UInt8)   // Address(127, 0, 0, 1)
      public init(bits: UInt32)                     // host byte order: 0x7F00_0001 is 127.0.0.1
      public var bits: UInt32 { get }
      public init?(bytes: some Collection<UInt8>)   // nil unless exactly 4 bytes, network order
      public static var any: Address { get }        // 0.0.0.0, INADDR_ANY
      public static var loopback: Address { get }   // 127.0.0.1, INADDR_LOOPBACK
      public static var broadcast: Address { get }  // 255.255.255.255, INADDR_BROADCAST
      public var isUnspecified: Bool { get }        // 0.0.0.0
      public var isLoopback: Bool { get }           // 127.0.0.0/8
      public var isMulticast: Bool { get }          // 224.0.0.0/4
      public init?(_ description: String)           // layer 2, 6.7
      public var description: String { get }        // layer 2, 6.7
    }
  }

  @frozen public struct IPv6: RawRepresentable, Sendable, Hashable, CustomStringConvertible {   // not BitwiseCopyable (Proposed)
    public var rawValue: CInterop.SockAddrIn6
    public init(rawValue: CInterop.SockAddrIn6)
    public init(address: Address, port: UInt16, flowLabel: UInt32 = 0, scopeID: UInt32 = 0)
    public var address: Address { get set }         // sin6_addr
    public var port: UInt16 { get set }             // host byte order
    public var flowLabel: UInt32 { get set }        // low 20 bits of sin6_flowinfo (network order in the struct);
                                                    // the setter keeps the other bits; precondition value < 1 << 20
    public var scopeID: UInt32 { get set }          // sin6_scope_id (an interface index for link-local scope)
    public static func any(port: UInt16) -> IPv6    // in6addr_any
    public static func loopback(port: UInt16) -> IPv6   // in6addr_loopback
    public init?(_ address: String, port: UInt16)   // layer 2, 6.7
    public var description: String { get }          // "[2001:db8::1]:443", "[fe80::1%4]:80"

    @frozen public struct Address: RawRepresentable, Sendable, Hashable,
                                   LosslessStringConvertible {   // not BitwiseCopyable (Proposed)
      public let rawValue: CInterop.In6Addr
      public init(rawValue: CInterop.In6Addr)
      public init(_ g0: UInt16, _ g1: UInt16, _ g2: UInt16, _ g3: UInt16,
                  _ g4: UInt16, _ g5: UInt16, _ g6: UInt16, _ g7: UInt16)   // groups in host order
      public init?(bytes: some Collection<UInt8>)   // nil unless exactly 16 bytes
      @safe public func withUnsafeBytes<R, E: Error>(_ body: (UnsafeRawBufferPointer) throws(E) -> R) throws(E) -> R
      public static var any: Address { get }        // ::
      public static var loopback: Address { get }   // ::1
      public init(ipv4Mapped: IPv4.Address)         // ::ffff:a.b.c.d
      public var ipv4Mapped: IPv4.Address? { get }  // non-nil only for ::ffff:0:0/96
      public var isUnspecified: Bool { get }
      public var isLoopback: Bool { get }
      public var isMulticast: Bool { get }          // ff00::/8
      public var isLinkLocal: Bool { get }          // fe80::/10
      public init?(_ description: String)           // layer 2, 6.7; rejects a zone
      public var description: String { get }        // layer 2, 6.7 (RFC 5952)
    }
  }
}
```

- **Layout equivalence (Design decisions):** each type stores exactly its C struct (`rawValue`), so `MemoryLayout<SocketAddress.IPv4>.size == MemoryLayout<sockaddr_in>.size`, and so on.
- **`BitwiseCopyable` (Proposed):** `IPv4`, `IPv4.Address` and `Unix` declare it, so they work with §12.3's `unsafeValue(as:)` and `appendMessage(_:value:)`. `IPv6` and `IPv6.Address` don't, because `in6_addr`'s only field is a C union on every platform and Swift doesn't infer `BitwiseCopyable` for imported unions or for structs that contain one (compile check; the rule is the same on swiftlang/swift `release/6.2` and `main`, `lib/Sema/TypeCheckBitwise.cpp`). For the same reason the IPv4 conformance is Unix only: Windows `IN_ADDR` holds its address in a union (`S_un`). C structs that contain `in6_addr` (`sockaddr_in6`, `ipv6_mreq`, `in6_pktinfo`) can't go through `unsafeValue(as:)`; §10's IPv6 join and §12.5's IPv6 packet info copy bytes internally.
- **`rawValue`** follows `Stat` (swift-system `Stat.swift:36-44`): public, mutable, not validated.
- **Host types are named `Address`** (`ipv4.address`). Not `Host`: in this pitch "hostname" means a name to resolve. Not top-level `IPv4Address`: address forms nest under `SocketAddress` (Design decisions: nesting), and Network.framework has that name.
- **Ports** are host byte order everywhere (January draft). The conversion to `in_port_t` network order is internal.
- **Equality:**
  - IPv4 compares family, port and address; `sin_zero` and `sin_len` are ignored.
  - IPv6 is strict (the January draft's decision, recorded in its Alternatives): family, port, the whole `sin6_flowinfo`, address and scope ID.
  - The host `Address` types compare their bits.
  - NIO uses the same semantics (`SocketAddresses.swift:618-660`).
- **Classification properties** (`isMulticast` and so on) are layer 2. NIO's `isMulticast` (`SocketAddresses.swift:722-746`) is the adopter use; the rest are the minimal set the zone rules in 6.7 and the P5 multicast accessors need.
- **Windows:**
  - `in_addr` holds its address in a union (`S_un.S_addr`) and `in6_addr` in `u.Byte`/`u.Word`; `sin6_scope_id` is in an anonymous union with `SCOPE_ID` (windows-sys `SOCKADDR_IN6_0`).
  - The views' members hide all of it. NIO needs `#if os(Windows)` at every `s_addr` access (`SocketAddresses.swift:621-629, 704-711, 728-738`); converting to a view (`SocketAddress.IPv4(rawValue:)`), it needs none.

#### No Swift-named members on the address C structs (Settled 2026-12-11)

System adds no public members to `sockaddr_in`, `sockaddr_in6`, `sockaddr_un`, `sockaddr` or `sockaddr_storage`. Code holding one converts with the view's `init(rawValue:)` (`SocketAddress.IPv4(rawValue: x).address`), which needs no C import under `MemberImportVisibility`.

- **Why:** they aren't needed. The views store exactly the C struct, so code holding one wraps it with `init(rawValue:)` and uses the view's members, with no C import. Background: such code exists while libraries keep C structs in their public API (NIO 2's `IPv4Address.address: sockaddr_in`; swift-nio-extras reads its fields in `WritePCAPHandler.swift:623-627` and `NIOSOCKS/Messages/SOCKSRequest.swift:225-231`), and NIO's own extensions on these structs are internal (`SocketAddresses.swift:776-820`, `BaseSocket.swift:44-82`).
- **Previously proposed:** `address`, `port` and an initializer on `sockaddr_in` and `sockaddr_in6` (plus `flowLabel` and `scopeID` on `sockaddr_in6`), `path` on `sockaddr_un`, `family` on `sockaddr` and `sockaddr_storage`, under a "members on C structs" guideline, now deleted. Michael on 2026-12-11: do we "_really_ expect libraries to be interacting with the C structs instead of our wrappers?"
- **Message headers differ:** §12.9's members stay, because no view type covers `msghdr`, `cmsghdr` or `iovec`.

### 6.5 `SocketAddress.Unix` [P2] (Proposed)

```swift
extension SocketAddress {
  @frozen public struct Unix: RawRepresentable, Sendable, Hashable, BitwiseCopyable, CustomStringConvertible {
    public var rawValue: CInterop.SockAddrUn
    public init(rawValue: CInterop.SockAddrUn)
    public init?(_ path: FilePath)              // nil if the path's byte count exceeds maxPathLength, or (Windows) it can't be encoded as UTF-8;
                                                // an empty path gives .unnamed
    public static var maxPathLength: Int { get }   // sun_path capacity - 1: 103 Darwin/BSD, 107 Linux/Android/Windows
    public static var unnamed: Unix { get }
    public var path: FilePath { get }           // sun_path bytes up to the first NUL or the capacity
    public var isUnnamed: Bool { get }          // path is empty
    public var description: String { get }      // the path, or "(unnamed)"
  }
}
```

- **`maxPathLength` is the capacity minus one,** so every address System builds is NUL-terminated inside `sun_path`. Raising it later only makes more paths succeed; lowering it would break callers.
  - The longest path every kernel accepts that way: OpenBSD rejects a full 104-byte path (`uipc_usrreq.c:1604-1606`). FreeBSD rejects any address longer than `sizeof(sockaddr_un)` (106 bytes; `uipc_usrreq.c:582-583`), so with the NUL counted in the length its limit is 103 too. Linux accepts 108 bytes and stores the NUL past the struct, so `getsockname` then reports 111 bytes, more than `sizeof(sockaddr_un)` (`af_unix.c:347-369`). Darwin takes the name length from `sun_len` (`uipc_usrreq.c:1173`), but the syscall layer has already overwritten `sun_len` with the `socklen_t` argument (xnu `uipc_syscalls.c:3383`; FreeBSD does the same, `uipc_syscalls.c:1530`).
  - NIO's limit is 103 on every platform (`SocketAddresses.swift:345`).
  - Reading accepts longer, unterminated kernel-returned paths (`path` stops at the capacity).
- **Conversion lengths:**
  - `SocketAddress(unix:)` uses `offsetof(sun_path) + pathBytes + 1` for a pathname, the form Linux returns from `getsockname`. On Darwin and the BSDs `sun_len` gets the same value; OpenBSD and xnu accept a length that includes the NUL (`openbsd uipc_usrreq.c:1603-1612`).
  - An unnamed address has length `offsetof(sun_path)`.
- **Unnamed semantics:**
  - Binding `.unnamed` autobinds to an abstract name on Linux and Android (`af_unix.c:1473-1475`). It fails with `EINVAL` on Darwin (`uipc_usrreq.c:1174-1176`) and FreeBSD (`uipc_usrreq.c:611-612`), and with `ENOENT` on OpenBSD (the empty path reaches `namei`, `vfs_lookup.c:163-164`).
  - An unnamed peer reads back as `isUnnamed`: Darwin, FreeBSD and OpenBSD return a 16-byte `sun_noname` (xnu `uipc_usrreq.c:193`; FreeBSD `:126-127`; OpenBSD `:114`), Linux a 2-byte address (`af_unix.c:1907-1910`).
- **Linux abstract namespace: deferred** (the January draft's future direction, kept; Settled), without loss:
  - `SocketAddress` holds abstract addresses losslessly, because it carries the length. Accepted peers round-trip, and `description` prints `@name`.
  - `SocketAddress.unix` returns `nil` for them, because a `sun_path` that begins with NUL has no `FilePath` meaning and its length is significant.
  - A later addition, such as `SocketAddress(unixAbstractName:)` or `isUnixAbstract`, is purely additive. Rationale: the addresses rationale notes, section 1.6.
- **Equality:** `Unix` compares `sun_family` and the `sun_path` bytes up to the first NUL or the capacity, and ignores `sun_len` and any bytes after the NUL. This is NIO's rule (`strncmp` over `sun_path`, `SocketAddresses.swift:643-666`; `strnlen` hash, `:680-697`). It's needed because Darwin's `getsockname` returns the address as the binder passed it, with `sun_len` set to their `socklen_t` (xnu `uipc_syscalls.c:3383`), so bytes after the NUL are whatever they sent. FreeBSD keeps a copy of the address as passed too (`uipc_usrreq.c:698`, `sodupsockaddr`).
- **Path encoding:**
  - On Unix, `FilePath`'s bytes are copied unchanged.
  - On Windows, `sun_path` holds UTF-8. `FilePath` there holds `UInt16` code units, which may include unpaired surrogates, so `init?(_:)` returns `nil` for a path that can't be encoded as UTF-8 (as Rust's standard library fails with "path must be valid UTF-8"). Windows accepts abstract addresses and does not autobind.
- **Windows:** 10 version 1803 or later, stream sockets only (as `Domain.unix` in §2). Same 108-byte `sun_path`, no `sun_len`.

### 6.6 Conversions [P2] (Proposed; as in the January draft)

```swift
extension SocketAddress {
  public init(ipv4: IPv4)     ; public var ipv4: IPv4? { get }   // nil unless family .ipv4 and length >= sizeof(sockaddr_in)
  public init(ipv6: IPv6)     ; public var ipv6: IPv6? { get }   // nil unless family .ipv6 and length >= sizeof(sockaddr_in6)
  public init(unix: Unix)     ; public var unix: Unix? { get }   // nil unless family .unix; nil for Linux abstract names
}
```

The `init`s set the length (`sizeof(sockaddr_in)`, `sizeof(sockaddr_in6)`, or the Unix rule in 6.5) and, on Darwin and the BSDs, `sa_len`.

- **Abstract names** (`length > offsetof(sun_path)` and `sun_path[0] == 0`) are detected on Linux and Android only. Darwin, FreeBSD and OpenBSD return a 16-byte `sun_noname` whose path is all zeros (xnu `uipc_usrreq.c:193`; FreeBSD `:126-127`; OpenBSD `:114`). It must read as unnamed, not abstract. Windows: Microsoft's AF_UNIX announcement says Windows accepts abstract addresses but doesn't autobind; System doesn't detect them there (untested), so `unix` reads one as unnamed.
- **`unix` copies `MemoryLayout<sockaddr_un>.size` bytes** from the storage, never `length` bytes. Linux reports 111 for a 108-byte path, one more than `sizeof(sockaddr_un)` = 110 (`af_unix.c:369`).

### 6.7 Text forms [P2, layer 2] (Proposed)

System parses and prints addresses itself, in Swift. It doesn't call `inet_pton`/`inet_ntop` or `getaddrinfo(AI_NUMERICHOST)`. The output is identical on every platform, needs no `WSAStartup`, and doesn't vary with locale or libc. The evidence that the C functions disagree is in the addresses rationale notes, section 1.4 (for example, `010.1.1.1` is accepted by Darwin, OpenBSD and Android and rejected by glibc, musl and FreeBSD).

| API | Accepts / produces | Closest C |
|---|---|---|
| `IPv4.Address.init?(_:)` | Exactly four decimal parts, each 0 to 255, separated by `.`. No leading zeros (a part `0` is allowed; `01` is not), no shorthand (`127.1`), no hex or octal, no surrounding space. Strict on purpose: `inet_aton` reads a leading 0 as octal (`010` is 8; glibc `inet_addr.c:128-133`), `inet_pton` reads it as decimal on Darwin, OpenBSD and Android and rejects it on glibc, musl and FreeBSD, and Go and Python reject leading zeros for that reason (CVE-2021-29923, CVE-2021-29921). Every string System accepts means the same address to every platform's `inet_pton` and `inet_aton`, and accepting more later is compatible. | `inet_pton(AF_INET)` as glibc, musl and FreeBSD implement it |
| `IPv4.Address.description` | Dotted decimal, no leading zeros | `inet_ntop(AF_INET)` |
| `IPv6.Address.init?(_:)` | RFC 4291 §2.2: 1 to 4 hex digits per group, case-insensitive, at most one `::` (which may stand for a single group), optional trailing dotted IPv4 under the IPv4 rules above. Rejects `%`. | `inet_pton(AF_INET6)` |
| `IPv6.Address.description` | RFC 5952 §4: lowercase, no leading zeros, `::` for the longest run of two or more zero groups (the first on ties), never for a single group. Dotted form only for IPv4-mapped `::ffff:0:0/96` (§5). | `inet_ntop(AF_INET6)`, minus platform variations |
| `IPv4.init?(_ address: String, port: UInt16)` | an `IPv4.Address` string | January draft |
| `IPv6.init?(_ address: String, port: UInt16)` | an `IPv6.Address` string, optionally followed by `%zone` (RFC 4007 §11). A decimal zone is used as the scope ID (at most `UInt32.max`). Any other zone is an interface name, looked up with `NetworkInterface(named:)` (6.8); `nil` if not found. An empty zone is rejected. | `getaddrinfo(AI_NUMERICHOST)` with a zone |
| `IPv4.description`, `IPv6.description`, `SocketAddress.description` | as in 6.3 (zone always numeric) | |

- The January draft's `addressString` becomes `address.description`, the same text by a clearer route.
- **String literals (Settled: deferred):** no `ExpressibleByStringLiteral` in this pitch. Future direction: the January draft's design, `let a: SocketAddress.IPv4 = "127.0.0.1:8080"`, which traps on bad text as released `FilePath.Component` and `FilePath.Root` literals do, with one constraint: an IPv6 literal accepts only a numeric zone, so a literal never looks up an interface. Adding the conformance later is compatible. Rationale for not including it now: the addresses rationale notes, section 1.5.
- **Windows:** the same Swift code runs. No `InetPtonW` (which needs `ws2_32`), no `WSAStartup`. An interface-name zone is looked up with `NetworkInterface(named:)` (6.8), which takes the NDIS interface name (such as `ethernet_32768`), not the friendly name. Windows displays numeric zones (`fe80::1%12`), and System both prints and accepts them.

### 6.8 `NetworkInterface` [P2] (Proposed; interface index and name only)

```swift
@frozen public struct NetworkInterface: RawRepresentable, Sendable, Hashable, Codable, CustomStringConvertible {
  public let rawValue: UInt32                   // the interface index; 0 means "none"
  public init(rawValue: UInt32)
  @unsafe public init?(named name: UnsafePointer<CChar>) // if_nametoindex, bytes unchanged; nil when it returns 0
  public init?(named name: String)              // convenience over the C-string form; Windows: wide string to ConvertInterfaceNameToLuidW
  @safe public func withName<Result, E: Error>(_ body: (UnsafePointer<CChar>) throws(E) -> Result) throws(E) -> Result?
                                                // if_indextoname; nil when it returns NULL
  public func name() -> String?                 // convenience; nil when the lookup fails or the name isn't valid UTF-8 (Windows: wide string from ConvertInterfaceLuidToNameW; nil unless valid UTF-16)
  public var description: String { get }        // the index as decimal (no lookup)
}
```

- **Why it's in P2:**
  - IPv6 zone text (6.7) needs it.
  - P5's multicast accessors (§10, "P2 host types plus a `NetworkInterface`") take this type.
  - It's two functions with the same shape on all six platforms.
- **Optional, not throwing:**
  - Windows `if_nametoindex` documents that "it is not possible to determine an error code" (`nf-netioapi-if_nametoindex.md`).
  - On Linux and Android, glibc, musl and bionic open a socket to `ioctl(SIOCGIFINDEX)` (`if_index.c:39-46`; musl `if_nametoindex.c:13-15`; bionic `net_if.cpp:56-63`), so a 0 can mean `EMFILE` as well as "no such interface".
- **Name check:** `init?(named:)` returns `nil` without calling `if_nametoindex` when the name's UTF-8 count is `>= IF_NAMESIZE` (16 on Unix) or the name contains a NUL. musl copies it with an unterminated `strncpy` (`if_nametoindex.c:14`), and the kernel cuts it at 15 bytes (`dev_ioctl.c:704`); bionic cuts it at 15 bytes itself (`net_if.cpp:56-63`). Either way, a long name can match a *different* interface. glibc already rejects it (`if_index.c:33-37`, `ENODEV`). The `%zone` parsing in 6.7 goes through this initializer, so it gets the same check. On Windows the `String` form skips the length check and checks only for a NUL: `ConvertInterfaceNameToLuidW` returns `ERROR_INVALID_NAME` for a name longer than the maximum (`nf-netioapi-convertinterfacenametoluidw`), and that maximum counts wide characters, not UTF-8 bytes.
- **Names (Proposed):** the C-string forms are the core and pass bytes unchanged, following `FilePath(platformString:)`; the `String` forms are conveniences. `name()` is strict (`nil`, not U+FFFD), because a repaired name wouldn't find the same interface again. Whether to offer a repairing form too is open (per occurrence; see the handoff's wide-string note).
  - **Windows (Settled 2026-12-02):** the `String` forms can't pass UTF-8 to Windows' `if_nametoindex`, which takes the active code page, so they call the wide-character functions: `ConvertInterfaceNameToLuidW` then `ConvertInterfaceLuidToIndex`, and `ConvertInterfaceIndexToLuid` then `ConvertInterfaceLuidToNameW`. The C-string forms keep `if_nametoindex`/`if_indextoname`. Windows wide strings are not guaranteed to be valid UTF-16 (they can hold unpaired surrogates), so `name()` returns `nil` for one that isn't.
    - Same names (verified): Microsoft's `if_nametoindex` page says it can be replaced by `ConvertInterfaceNameToLuidA` plus `ConvertInterfaceLuidToIndex` and that the ConvertInterface functions are preferred; the `if_indextoname` page says the same for `ConvertInterfaceIndexToLuid` plus `ConvertInterfaceLuidToNameA`; the W pages describe the same conversion for wide strings. Wine's `iphlpapi_main.c` implements it that way (commit 259f7c7c, `if_nametoindex` via the ConvertInterface functions; 363fc54a, the A forms call the W forms).
    - Not chosen: ASCII only. Windows-generated names are ASCII in practice (`ethernet_32768`, `wireless_32768`, `loopback_0`; JDK-8303477, which moved JDK 21 to them), but no Microsoft document says so. The ANSI functions depend on the active code page.
    - Friendly names ("Ethernet", user-renamed, possibly localized) go through `ConvertInterfaceAliasToLuid`, which System doesn't call. swift-nio's Windows `NIONetworkInterface.name` is the adapter's `FriendlyName` (`Interfaces.swift` at b440f7b), so passing it to `init?(named:)` returns `nil` on Windows. Not in the pitch.
    - Unverified: whether the ConvertInterface functions need `WSAStartup` (they're IP Helper functions, like `if_nametoindex`, which doesn't).
- **Not a method on IPv6:** IPv4 multicast (`ip_mreqn.imr_ifindex`, `IP_MULTICAST_IF` on Windows) uses interface indices too.
- **Windows:**
  - `if_nametoindex`/`if_indextoname` live in `Iphlpapi.dll` (windows-sys `IpHelper/mod.rs:294-295`), Vista and later, ANSI names. They don't need `WSAStartup`.
  - `withName(_:)` uses a 257-byte buffer and `name()` a 257-element `WCHAR` one (`ConvertInterfaceLuidToNameW` counts its length in characters): `IF_NAMESIZE` is `NDIS_IF_MAX_STRING_SIZE` (256), the maximum length "without the terminating NULL" (`nf-netioapi-if_indextoname.md:83`). Unix uses 16.
  - Importing `WinSDK` autolinks `iphlpapi.lib` (§5).
- **Android:** `if_nametoindex`/`if_indextoname` are available at every API level (`net/if.h:48-49`).
- **Deferred to a later pitch (the addresses rationale notes, section 1.7; Settled):** enumeration (`getifaddrs`, `GetAdaptersAddresses`), interface flags, link-layer addresses, and `gethostname`. Facts for that pitch: Android gates `getifaddrs` at API 24, and `gethostname` has three Windows mappings.

### 6.9 Availability

| Entry | Darwin | glibc | Musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| `SocketAddress`, IPv4, IPv6 (all members), text forms | Y | Y | Y | Y | Y | Y | Y |
| `SocketAddress.Unix` | Y | Y | Y | Y | Y | Y | Y (10 1803+, stream only) |
| `NetworkInterface` | Y | Y | Y | Y | Y | Y | Y (Vista+) |

**Y**: proposed, as in §12.11.

Windows is included for §6 (Settled); every type maps one-to-one onto a Winsock struct.

---

## 7. Resolution [P2] (design and reverse-lookup names Settled; details Proposed)

Rationale: the addresses rationale notes (see Sources). Resolution stays in pitch 2 (Settled).

### 7.1 API

```swift
extension SocketAddress {
  public struct ResolutionHints: Sendable, Hashable {
    public var family: SocketDescriptor.Domain?            // nil: AF_UNSPEC
    public var socketType: SocketDescriptor.ConnectionType? // nil: 0 (any)
    public var `protocol`: SocketDescriptor.ProtocolID?    // nil: 0 (any)
    public var flags: ResolutionFlags
    public init(family: SocketDescriptor.Domain? = nil, socketType: SocketDescriptor.ConnectionType? = nil,
                protocol: SocketDescriptor.ProtocolID? = nil, flags: ResolutionFlags = [])
  }

  @frozen public struct ResolutionFlags: OptionSet, Sendable, Hashable, Codable, CustomStringConvertible {
    public let rawValue: CInt
    public init(rawValue: CInt)
    public static var passive: ResolutionFlags { get }           // AI_PASSIVE
    public static var canonicalName: ResolutionFlags { get }     // AI_CANONNAME
    public static var numericHost: ResolutionFlags { get }       // AI_NUMERICHOST
    #if !os(Windows)
    public static var numericService: ResolutionFlags { get }    // AI_NUMERICSERV (7.2)
    #endif
    #if !os(Android) && !os(OpenBSD)
    public static var v4Mapped: ResolutionFlags { get }          // AI_V4MAPPED (7.2)
    public static var all: ResolutionFlags { get }               // AI_ALL (7.2)
    #endif
    public static var addressConfigured: ResolutionFlags { get } // AI_ADDRCONFIG
  }

  public struct ResolvedAddress: Sendable, Hashable {
    public let family: SocketDescriptor.Domain        // ai_family
    public let socketType: SocketDescriptor.ConnectionType   // ai_socktype
    public let `protocol`: SocketDescriptor.ProtocolID       // ai_protocol
    public let address: SocketAddress                 // copied from ai_addr/ai_addrlen
    public let canonicalName: String?                 // ai_canonname; only on the first element (POSIX; January draft)
    public init(family: SocketDescriptor.Domain, socketType: SocketDescriptor.ConnectionType,
                protocol: SocketDescriptor.ProtocolID, address: SocketAddress, canonicalName: String? = nil)
  }

  /// Blocks the calling thread. The corresponding C function is `getaddrinfo`.
  public static func resolve(hostname: String?, service: String? = nil,
                             hints: ResolutionHints = ResolutionHints())
    throws(AddressResolutionError) -> [ResolvedAddress]

  /// Layer 2: passes the port as a numeric service, adding .numericService where it is available.
  public static func resolve(hostname: String?, port: UInt16,
                             hints: ResolutionHints = ResolutionHints())
    throws(AddressResolutionError) -> [ResolvedAddress]

  @frozen public struct ReverseResolutionFlags: OptionSet, Sendable, Hashable, Codable, CustomStringConvertible {
    public let rawValue: CInt
    public init(rawValue: CInt)
    public static var numericHost: ReverseResolutionFlags { get }      // NI_NUMERICHOST
    public static var numericService: ReverseResolutionFlags { get }   // NI_NUMERICSERV
    public static var datagram: ReverseResolutionFlags { get }         // NI_DGRAM
    public static var noFullyQualified: ReverseResolutionFlags { get } // NI_NOFQDN
    public static var nameRequired: ReverseResolutionFlags { get }     // NI_NAMEREQD
  }

  public struct ReverseLookupResult: Sendable, Hashable {
    public let hostname: String
    public let service: String
    public init(hostname: String, service: String)
  }

  /// Blocks the calling thread. The corresponding C function is `getnameinfo`.
  public func reverseLookup(flags: ReverseResolutionFlags = [])
    throws(AddressResolutionError) -> ReverseLookupResult
}
```

- **Initializers (Settled):** `ResolvedAddress` and `ReverseLookupResult` have `let` fields and public memberwise initializers, so tests and mock resolvers can build results; no invariant ties the fields together. The January draft had no public initializer.
- **Reverse-lookup names (Settled):** `reverseLookup`, `ReverseResolutionFlags` and `ReverseLookupResult` are the January draft's names. `ReverseResolutionFlags` pairs with `ResolutionFlags`, so the two flag sets read as one family. Alternatives considered: `ReverseLookupFlags`, which names the flags after the call (`reverseLookup`) and avoids mixing two verbs; and renaming the call to `reverseResolve`, which changes more names. `ResolutionHints.socketType` is the January draft's name too, matching C's `ai_socktype`.
- **`v4Mapped`** is the January draft's name. The spelling `ipv4Mapped`, which would match `IPv6.Address.ipv4Mapped`, goes to Alternatives considered (the January-draft guideline).
- **Nesting:** `ResolutionFlags` and `ReverseResolutionFlags` nest under `SocketAddress`, as in the January draft. The nesting decision puts the socket constants and option names under `SocketDescriptor` (§2, §3).
- **Results are an owning array (January draft).** System walks the `addrinfo` list, copies each entry into a `ResolvedAddress`, then calls `freeaddrinfo` (`FreeAddrInfoW`) before returning, on success and on failure alike. No C memory escapes. Rationale: the addresses rationale notes, section 1.8.
- **Strings:**
  - Unix passes `hostname` and `service` as UTF-8 C strings, with no IDN encoding (glibc's `AI_IDN` is not offered).
  - A `hostname` or `service` that contains a NUL byte throws `.unknownName` before any lookup; passing it on would cut it at the NUL and resolve a different name. `NetworkInterface(named:)` returns `nil` for the same reason (6.8).
  - Windows calls the wide-character `GetAddrInfoW`/`GetNameInfoW`, as NIO (`GetaddrinfoResolver.swift:138-150`) and swift-corelibs-foundation (`Host.swift:215-270`) do. The ANSI `getaddrinfo` would use the active code page.
- **Buffers:**
  - `reverseLookup` always requests both the host and the service, into `NI_MAXHOST` = 1025 and `NI_MAXSERV` = 32 byte buffers. Those are the sizes on Darwin, glibc, bionic, FreeBSD and Windows; musl defines 255 and OpenBSD 256 (`musl netdb.h:148`; `openbsd netdb.h:179`), so 1025 is safe everywhere.
  - **Length (Settled 2026-12-03):** for IP families `reverseLookup` passes `sizeof(sockaddr_in)`/`sizeof(sockaddr_in6)`, not the stored length: OpenBSD's `getnameinfo` fails with `EAI_FAIL` unless `sa_len` is exactly that (`lib/libc/asr/getnameinfo_async.c`, the `sa_len != sizeof` check); FreeBSD clamps.
  - **Text out (Settled 2026-12-03):** `hostname`, `service`, `canonicalName`, `description`, and `Unix.path` on Windows repair invalid text with U+FFFD (swift-corelibs-foundation's `Host` uses `String(cString:)` and `String(decodingCString:as:)`, which repair). `NetworkInterface.name()` stays strict (6.8).
  - bionic's `getnameinfo` takes `size_t` buffer lengths, an "Android ABI error" (`netdb.h:205-206`; swift-corelibs-foundation shims it at `Host.swift:27-30`), and so do FreeBSD's and OpenBSD's (`netdb.h:252-253`, `netdb.h:319-320`). System hides it.
- **Flags of zero mean different things:**
  - Darwin treats `ai_flags == 0` as `AI_DEFAULT` (`AI_V4MAPPED_CFG | AI_ADDRCONFIG`; `libinfo.c:2468`, `netdb.h:230-234`). `AI_DEFAULT`'s `AI_V4MAPPED_CFG` is then rewritten to `AI_V4MAPPED` (`si_getaddrinfo.c:1518-1522`), so `family: .ipv6, flags: []` returns IPv4-mapped addresses for a name with no IPv6 address (`si_getaddrinfo.c:924`: mapped entries are kept only when `v6_count == 0` or `AI_ALL`), on Darwin only.
  - glibc, musl, the BSDs and Windows treat it as no flags.
  - System passes `flags.rawValue` unchanged and documents the difference: layer 1 keeps each platform's C behavior. On Darwin, a caller who wants no defaults passes `ResolutionFlags(rawValue: 0x1000_0000)`, the value of `AI_UNUSABLE` (Libinfo `netdb.h:234`). `AI_UNUSABLE` is a known constant not included (7.2), so the C name needs `import Darwin`.
- **Future direction:** skipping the host or the service in `reverseLookup` (saves an `/etc/services` lookup) is additive later.
- **Blocking and threads:**
  - Both calls block, possibly for seconds, and can't be cancelled. They're thread-safe (POSIX).
  - They take no `retryOnInterrupt`, because they don't fail with `EINTR`. An `EAI_SYSTEM` carries whatever `errno` the resolver hit.
  - The docs tell callers to run them off latency-sensitive threads. NIO offloads to a dispatch queue (`GetaddrinfoResolver.swift:103-118`).
- **Windows startup:** both calls run System's lazy, once-per-process `WSAStartup` first (§5, Settled), since `GetAddrInfoW` otherwise fails with `WSANOTINITIALISED` (`nf-ws2tcpip-getaddrinfow.md`, error table).

### 7.2 Flag availability

Values as defined by each platform's headers. **D** means defined but rejected or ignored, so the member is left out there (Notation rule).

| Member | C | Darwin | glibc | musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|---|
| `passive` | `AI_PASSIVE` | 0x1 | 0x1 | 0x1 | 0x1 | 0x1 | 1 | 1 |
| `canonicalName` | `AI_CANONNAME` | 0x2 | 0x2 | 0x2 | 0x2 | 0x2 | 2 | 2 |
| `numericHost` | `AI_NUMERICHOST` | 0x4 | 0x4 | 0x4 | 0x4 | 0x4 | 4 | 4 |
| `numericService` | `AI_NUMERICSERV` | 0x1000 | 0x400 | 0x400 | 0x8 | 0x8 | 16 | **D** 8: "not supported by Microsoft providers" (`nf-ws2tcpip-getaddrinfow.md:636`) |
| `v4Mapped` | `AI_V4MAPPED` | 0x800 | 0x8 | 0x8 | **D** 0x800: not in `AI_MASK`, so `EAI_BADFLAGS` (`dns/net/getaddrinfo.c:622-623`) | 0x800 | -- (not defined) | 0x800 (Vista+) |
| `all` | `AI_ALL` | 0x100 | 0x10 | 0x10 | **D** 0x100 (same) | 0x100 | -- | 0x100 (Vista+) |
| `addressConfigured` | `AI_ADDRCONFIG` | 0x400 | 0x20 | 0x20 | 0x400 | 0x400 | 64 | 0x400 (Vista+) |
| `numericHost` (reverse) | `NI_NUMERICHOST` | 0x2 | 1 | 0x1 | 0x2 | 0x2 | 1 | 2 |
| `numericService` (reverse) | `NI_NUMERICSERV` | 0x8 | 2 | 0x2 | 0x8 | 0x8 | 2 | 8 |
| `noFullyQualified` | `NI_NOFQDN` | 0x1 | 4 | 0x4 | 0x1 | 0x1 | 4 | 1 |
| `nameRequired` | `NI_NAMEREQD` | 0x4 | 8 | 0x8 | 0x4 | 0x4 | 8 | 4 |
| `datagram` | `NI_DGRAM` | 0x10 | 16 | 0x10 | 0x10 | 0x10 | 16 | 0x10 |

Sources: Libinfo `netdb.h:211-254`; glibc `netdb.h:596-646`; musl `netdb.h:27-41`; bionic `netdb.h:159-188`; FreeBSD `netdb.h:190-220`; OpenBSD `netdb.h:159-175`; windows-sys `mod.rs:594-621, 3037-3043`. Darwin's `AI_MASK` omits `AI_V4MAPPED`/`AI_ALL` too, but Libinfo never checks it and honors both flags (`si_getaddrinfo.c:1518-1533`).

All seven `AI_*` and the five `NI_*` are POSIX. POSIX's `NI_NUMERICSCOPE` is left out (the addresses rationale notes, section 1.9). Known constants not included: `AI_V4MAPPED_CFG`, `AI_DEFAULT` (Darwin, Android, FreeBSD); `AI_UNUSABLE` (Darwin); `AI_IDN`, `AI_CANONIDN`, `NI_IDN` (glibc); `AI_EXT`, `AI_FQDN` (OpenBSD); `NI_WITHSCOPEID` (Darwin, Android); Windows `AI_FQDN`, `AI_FILESERVER`, `AI_RETURN_PREFERRED_NAMES`, `AI_SECURE`, `AI_NON_AUTHORITATIVE`, `AI_DISABLE_IDN_ENCODING`, `AI_BYPASS_DNS_CACHE`, `AI_EXTENDED`, `AI_RESOLUTION_HANDLE` and the others in windows-sys `mod.rs:594-621`.

The layer 2 `resolve(hostname:port:)` adds `.numericService` everywhere except Windows. On Windows the numeric service string works without it. On Darwin, when `hints.flags` is empty, it sends `AI_DEFAULT | AI_NUMERICSERV`, so it gets the same defaults as layer 1 called with empty flags (`libinfo.c:2468`).

### 7.3 `AddressResolutionError` [P2] (Proposed; the `SocketError` pattern)

```swift
#if os(Windows)
public typealias AddressResolutionError = Win32.SocketError     // GetAddrInfoW returns WSA codes
#else
@frozen public struct AddressResolutionError: RawRepresentable, Error, Sendable, Hashable, Codable,
                                              CustomStringConvertible, CustomDebugStringConvertible {
  public let rawValue: CInt                 // the EAI_* value returned, unchanged
  public let systemError: Errno?            // non-nil only for .system: errno read immediately after the call
  public init(rawValue: CInt)               // systemError = nil
  public init(systemError: Errno)           // rawValue = EAI_SYSTEM
  public var description: String { get }    // gai_strerror; for .system, followed by the Errno's description
  public var debugDescription: String { get }   // e.g. "EAI_NONAME (8)"
  public static func ~= (lhs: Self, rhs: any Error) -> Bool   // matches rawValue only
  public static func == (lhs: Self, rhs: Self) -> Bool       // rawValue and systemError
  public func hash(into hasher: inout Hasher)                // rawValue and systemError
  public init(from decoder: any Decoder) throws              // keyed: rawValue, systemError
  public func encode(to encoder: any Encoder) throws

  public static var temporaryFailure: Self { get }          // EAI_AGAIN
  public static var invalidFlags: Self { get }              // EAI_BADFLAGS
  public static var nonRecoverableFailure: Self { get }     // EAI_FAIL
  public static var addressFamilyNotSupported: Self { get } // EAI_FAMILY
  public static var noMemory: Self { get }                  // EAI_MEMORY
  public static var noAddress: Self { get }                 // EAI_NODATA
  public static var unknownName: Self { get }               // EAI_NONAME
  public static var serviceNotSupported: Self { get }       // EAI_SERVICE
  public static var socketTypeNotSupported: Self { get }    // EAI_SOCKTYPE
  public static var system: Self { get }                    // EAI_SYSTEM
  public static var bufferOverflow: Self { get }            // EAI_OVERFLOW
}
#endif

#if os(Windows)
extension Win32.SocketError {   // [P1 v2] the seven lookup codes marked "new" or "alias" below; all @_alwaysEmitIntoClient (§4)
  public static var temporaryFailure: Self { get }          // WSATRY_AGAIN
  public static var invalidFlags: Self { get }              // WSAEINVAL, same value as .invalidArgument
  public static var nonRecoverableFailure: Self { get }     // WSANO_RECOVERY
  public static var noMemory: Self { get }                  // WSA_NOT_ENOUGH_MEMORY
  public static var noAddress: Self { get }                 // WSANO_DATA
  public static var unknownName: Self { get }               // WSAHOST_NOT_FOUND
  public static var serviceNotSupported: Self { get }       // WSATYPE_NOT_FOUND
}
#endif
```

| Member (both platforms) | C | Darwin, Android, FreeBSD | glibc, musl | OpenBSD | Windows (mingw-w64 `ws2tcpip.h:153-163`; `nf-ws2tcpip-getaddrinfow.md` error tables) |
|---|---|---|---|---|---|
| `temporaryFailure` | `EAI_AGAIN` | 2 | -3 | -3 | `WSATRY_AGAIN` 11002 (new on `Win32.SocketError`) |
| `invalidFlags` | `EAI_BADFLAGS` | 3 | -1 | -1 | `WSAEINVAL` 10022 (alias of `.invalidArgument`) |
| `nonRecoverableFailure` | `EAI_FAIL` | 4 | -4 | -4 | `WSANO_RECOVERY` 11003 (new) |
| `addressFamilyNotSupported` | `EAI_FAMILY` | 5 | -6 | -6 | `WSAEAFNOSUPPORT` 10047 (existing name) |
| `noMemory` | `EAI_MEMORY` | 6 | -10 | -10 | `WSA_NOT_ENOUGH_MEMORY` 8 (new) |
| `noAddress` | `EAI_NODATA` | 7 (Darwin: `!_POSIX_C_SOURCE \|\| _DARWIN_C_SOURCE`; FreeBSD: `__BSD_VISIBLE`) | -5 (glibc: `__USE_GNU`, so `import Glibc` doesn't see it; hard-coded, §3) | -5 | `WSANO_DATA` 11004 (new; the Windows SDK defines `EAI_NODATA` as `EAI_NONAME`, per its `WS2tcpip.h`, where `#define EAI_NODATA WSANO_DATA` is commented out) |
| `unknownName` | `EAI_NONAME` | 8 | -2 | -2 | `WSAHOST_NOT_FOUND` 11001 (new) |
| `serviceNotSupported` | `EAI_SERVICE` | 9 | -8 | -8 | `WSATYPE_NOT_FOUND` 10109 (new) |
| `socketTypeNotSupported` | `EAI_SOCKTYPE` | 10 | -7 | -7 | `WSAESOCKTNOSUPPORT` 10044 (existing name) |
| `system` (Unix only) | `EAI_SYSTEM` | 11 | -11 | -11 | n/a |
| `bufferOverflow` (Unix only) | `EAI_OVERFLOW` | 14 (FreeBSD: `__BSD_VISIBLE`) | -12 | -14 | n/a |

- **Names** describe the failure in words, as `Errno`'s do. §4's naming rule fixes two of them: on Windows, `EAI_FAMILY` and `EAI_SOCKTYPE` are the codes `Errno` names `addressFamilyNotSupported` and `socketTypeNotSupported`. `noAddress` avoids `noData`, which `Errno` uses for `ENODATA`.
- **Membership:** POSIX's ten codes plus `EAI_NODATA`. glibc, musl, Android and OpenBSD return `EAI_NODATA` (glibc `nss/getaddrinfo.c:862, 1011`; musl `getaddrinfo.c:97`, `lookup_ipliteral.c:18, 37`; bionic `dns/net/getaddrinfo.c:422, 728`; OpenBSD `asr/getaddrinfo_async.c:165`), and Windows returns `WSANO_DATA` (`nf-ws2tcpip-getaddrinfow.md`, error table). Darwin's Libinfo and FreeBSD's libc never return it: Libinfo never sets `SI_STATUS_EAI_NODATA`, and FreeBSD returns `EAI_NONAME` where it "used to be EAI_NODATA" (`getaddrinfo.c:562`). Known codes not included (reachable via `rawValue`): `EAI_ADDRFAMILY` (returned by glibc, `nss/getaddrinfo.c:937`), `EAI_BADHINTS`, `EAI_PROTOCOL`, glibc's `EAI_INPROGRESS`...`EAI_IDN_ENCODE`.
- **`EAI_SYSTEM` on Unix:** `errno` is captured immediately after the call and stored. `AddressResolutionError` is its own type, separate from `Errno`. System sets `errno` to 0 before the call, so an `EAI_SYSTEM` that leaves it at 0 keeps `systemError == nil`.
- **Equality, hashing and coding:** `==` and `hash(into:)` use `rawValue` and `systemError`, so equal values are interchangeable. These are written explicitly: for a `RawRepresentable` struct, the standard library's defaults would compare, hash and encode `rawValue` alone and drop `systemError`, and the compiler doesn't synthesize over them (compile check: two values with different `systemError` compared equal and encoded as the bare raw value). `catch AddressResolutionError.system` still matches any `EAI_SYSTEM`, because `~=` compares `rawValue` only. `Codable` encodes both fields, so decoding gives back an equal value; `init(rawValue:)` gives `systemError == nil`.
- **Darwin (platform facts):** the synchronous `getaddrinfo` maps errno-class failures to `EAI_FAIL` (`libinfo.c:2480-2482`) and returns `EAI_SYSTEM` only from the Mach async entry points (`libinfo.c:2776-2796`). It rejects an unsupported socket type or protocol with `EAI_BADHINTS` (12), not `EAI_SOCKTYPE` (`si_getaddrinfo.c:1477-1508`). It never returns `EAI_BADFLAGS`, since unknown flags are ignored. There is no `badHints` member (not POSIX, no adopter use); `EAI_BADHINTS` is reachable through `rawValue`.
- **Windows:** the `EAI_*` codes are Winsock codes. The function's other failures (`WSANOTINITIALISED`, a `WSAStartup` failure) are Winsock codes too. So the typealias is `Win32.SocketError` itself. `.system`, `.bufferOverflow`, `systemError` and `init(systemError:)` are Unix only. Don't use the `EAI_NODATA` macro on Windows: mingw defines it as 11004, while Wine's header, which follows the Windows SDK, defines it as `EAI_NONAME` (11001). The implementation uses `WSANO_DATA`.
  - The seven names marked "new" or "alias" above are static members of `Win32.SocketError`, declared in pitch 1 v2 (Settled), so `catch AddressResolutionError.unknownName` compiles and matches on all platforms. These are the Windows-only lookup codes §4 names.
  - `description` uses `FormatMessageW` (§4) with a buffer of its own, never `gai_strerrorA`, which Microsoft documents as not thread-safe (`nf-ws2tcpip-getaddrinfow.md:140-145`): the SDK defines it inline in `WS2tcpip.h` to format into one `static` 1,025-byte buffer shared by all threads. NIO calls `gai_strerrorA` (`SocketAddresses.swift:555`; `GetaddrinfoResolver.swift:155`).
- **Unix `description`:** `gai_strerror` returns static strings on Darwin (`si_getaddrinfo.c:180-200`) and musl (`gai_strerror.c:4-25`).

### 7.4 Availability

| Entry | Darwin | glibc | Musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| `resolve`, `reverseLookup`, hints, results | Y | Y | Y | Y | Y | Y | Y (`GetAddrInfoW`/`GetNameInfoW`, lazy `WSAStartup`) |
| `AddressResolutionError` | Y (struct) | Y | Y | Y | Y | Y | Y (typealias) |
| per-flag and per-code exceptions | 7.2, 7.3 | | | | | | |

Windows is included for §7 (Settled).

---

## 8. Operations [P3] (Settled; the Windows `ioctlsocket` methods open; SIGPIPE Settled and open for feedback)

On `SocketDescriptor`. Every operation `throws(SocketError)`.

```swift
// Creation and lifecycle (Settled)
static func open(_ domain: Domain, _ type: ConnectionType, protocol: ProtocolID = .default,
                 options: OpenOptions = []) throws(SocketError) -> SocketDescriptor
    // Unix: socket. Windows: WSASocketW(…, WSA_FLAG_OVERLAPPED | WSA_FLAG_NO_HANDLE_INHERIT); OVERLAPPED matches socket()'s default;
    // without it, SO_RCVTIMEO/SO_SNDTIMEO silently never take effect.
func close() throws(SocketError)            // Unix: close (never retried after EINTR). Windows: closesocket
func shutdown(_ how: ShutdownKind) throws(SocketError)
static func pair(_ domain: Domain, _ type: ConnectionType, protocol: ProtocolID = .default,
                 options: OpenOptions = []) throws(SocketError) -> (SocketDescriptor, SocketDescriptor)  // socketpair; Unix only

// Connections (Settled)
func bind(to address: SocketAddress, retryOnInterrupt: Bool = true) throws(SocketError)   // Linux and FreeBSD AF_UNIX bind can return EINTR
func listen(backlog: Int) throws(SocketError)          // CInt(clamping: backlog); every platform caps it at its own maximum, and negative values also mean the maximum on Linux, Darwin, FreeBSD and OpenBSD. Windows SOMAXCONN is 0x7fffffff (Winsock 2 winsock2.h; windows-sys reports the old winsock.h value 5)
func connect(to address: SocketAddress) throws(SocketError)                           // no retryOnInterrupt. An interrupted or non-blocking connect finishes asynchronously (§13)
func accept(retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor    // accept(fd, NULL, NULL)
func accept(client: inout SocketAddress, retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor
func accept(options: OpenOptions, retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor   // accept4; wherever the OS has it: Linux, Android, FreeBSD, OpenBSD; not Darwin, whose SDK has no `accept4` through macOS 27 (§2)
func accept(client: inout SocketAddress, options: OpenOptions, retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor

// Data (Settled)
func send(_ buffer: RawSpan, flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
func send(_ buffer: RawSpan, to address: SocketAddress, flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int   // sendto
func receive(into buffer: inout OutputRawSpan, flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
func receive(into buffer: inout OutputRawSpan, sender: inout SocketAddress, flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int  // recvfrom
// plus unsafe buffer overloads (UnsafeRawBufferPointer / UnsafeMutableRawBufferPointer) of each,
// matching FileDescriptor.read(into:) / write(_:)

// Local and peer address (Settled: no `get` prefix, the getter returns the value, as stat() does)
func localAddress() throws(SocketError) -> SocketAddress                             // getsockname
func peerAddress() throws(SocketError) -> SocketAddress                              // getpeername
```

- **Unsafe address overloads (Settled):** every operation above that takes or returns an address gets an overload taking `UnsafePointer<CInterop.SockAddr>` plus `CInterop.SocketLength`. For outputs, it's `UnsafeMutablePointer` plus an `inout` length, documented as the buffer's byte capacity in and the address length out. There are no overloads per concrete C type. Labels: the pointer keeps the safe form's label, and the length is labeled with the address parameter's name plus `Length`:
  `bind(to address: UnsafePointer<CInterop.SockAddr>, addressLength: CInterop.SocketLength, retryOnInterrupt:)`;
  `connect(to address:, addressLength:)`;
  `accept(client: UnsafeMutablePointer<CInterop.SockAddr>, clientLength: inout CInterop.SocketLength, ...)` (and with `options:`);
  `send(_:to address:addressLength:flags:retryOnInterrupt:)`;
  `receive(into:sender:senderLength:flags:retryOnInterrupt:)`;
  `localAddress(into address: UnsafeMutablePointer<CInterop.SockAddr>, addressLength: inout CInterop.SocketLength)` and `peerAddress(into:addressLength:)` (the safe forms have no argument, so the pointer takes `into:`, as in `FileDescriptor.read(into:)`).
  No label contains `unsafe`. SE-0458 already makes each overload unsafe, because its signature has a pointer type, and the spec writes `@unsafe` on them (Notation, memory safety rule 1), as on the unsafe buffer overloads.
  Not for the unsafe-buffer `send(_:to:)` and `receive(into:sender:)` or for §11's `nonBlocking:` accepts: no surveyed adopter needs them (Proposed).
- **`accept(options:)` availability (Settled):** available wherever the OS has `accept4`, with an availability floor where it arrived later. This follows released `duplicate(as:options:)` (`dup3`), which is unavailable on Windows, available on Darwin from macOS 27 (the first Darwin with `dup3`; swift-system 1.8.0), and never emulated. Today that's Linux, Android, FreeBSD and OpenBSD. Windows has no `accept4`. Darwin has none through macOS 26 (xnu-12377.121.6), and the macOS 27 SDK doesn't declare it either (§2); if a later SDK does, Darwin gets `accept(options:)` from that release. Making it available on more platforms later is compatible; taking availability away isn't. Alternatives considered:
  - Available everywhere, calling plain `accept` where `accept4` is missing. On Darwin the set's members can express only `[]`. On Windows, `SetHandleInformation` after accepting when the requested inheritance differs from the listener's, which isn't atomic. Released System doesn't emulate `dup3` either.
  - Unavailable on Darwin and Windows whatever their SDKs add. It no longer matches `duplicate(as:options:)`.
  - `accept` followed by `fcntl` or `ioctlsocket`. Not atomic, which is the point of `accept4`.

  Windows facts: an accepted socket inherits the listener's non-blocking mode (documented) and keeps the no-inherit state its listener was created with (behavioral evidence: two independent tests, and .NET, Rust std and APR rely on it), so `accept` on a listener from `open` gives a non-inheritable socket.
- **`retryOnInterrupt` on `bind` (Settled):** both forms take it. Linux `AF_UNIX` bind can fail with `EINTR` (`mutex_lock_interruptible` in `af_unix.c`), and so can FreeBSD's (`vn_start_write` with `V_PCATCH`, `uipc_usrreq.c:662`). A retry is safe: Linux removes the inode on that error path. Released System already takes `retryOnInterrupt` where POSIX lists no `EINTR` (`stat`; POSIX does list `EINTR` for `dup2`). Alternatives considered: no `retryOnInterrupt`, restating pitch 3's rule as "operations POSIX lists with `EINTR`". Callers would have to loop on `.interrupted` themselves on two platforms.
- **Address outputs (Settled):** `accept(client:)` and `receive(into:sender:)` fill an address the caller passes (`inout SocketAddress`).
  - A server loop reuses one address; `receive` already returns a count and already fills an `inout` buffer; the pointer overloads have the same shape.
  - swift-nio: its `accept` asks for no address and reads the peer's later with `getpeername` (`ServerSocket.swift:107-139`, `BaseSocketChannel.swift:553`); its datagram read loop reuses one `sockaddr_storage` and converts each result to a value (`SocketChannel.swift:806-824`, at `b440f7b`). Here, `accept()` followed by `peerAddress()` already gives NIO's shape, by value.
  - Alternatives considered: returning the address, with `accept` returning `(SocketDescriptor, client: SocketAddress)` and `receive` returning `(count, sender)`. For it: shipped System returns results (`stat()`, and `localAddress()` here), and `SocketAddress` stores its bytes inline (128, or 256 on OpenBSD), so a returned address allocates nothing and reusing one saves only a copy. Not chosen: a returning form can't reuse the names `accept()` and `receive(into:)`, because it would differ from them only in return type, so it needs new spellings; a server loop could no longer reuse one address; and the value shape already exists for `accept` as `accept()` then `peerAddress()`.
- **Spans:** availability follows the Notation rule (`System 199`, plus the standard library's span availability in package builds).
- **`receive(into: inout OutputRawSpan)`:** precondition: the span has free capacity (a zero-length receive returns 0, which reads as end of stream, and discards a datagram). The span advances by min(returned count, free capacity). The return value is the kernel's count, which with Linux `MSG_TRUNC` as an input flag is the datagram's full length. On Windows, a datagram larger than the buffer throws `.messageTooLong` (`WSAEMSGSIZE`) after Winsock has filled the buffer, and the span doesn't advance; `receiveMessage` (§12.1) reports truncation in its flags instead. The unsafe buffer overloads return the kernel's count unchanged, documented the same way.
- **Would-block:** on a non-blocking socket, `send`, `receive`, `accept` and `connect` throw `.wouldBlock` (or `.nowInProgress` for `connect` on Unix), as `FileDescriptor.read` does. Typed throws make this allocation-free. Non-throwing variants returning `nil` (NIO's shape) are an alternative considered.
- **Passed descriptors on Darwin:** a `receive` on a Unix-domain socket whose peer sent descriptors (`SCM_RIGHTS`) installs them all and then discards their numbers, so they leak until the process exits. Linux, FreeBSD and OpenBSD discard them without installing (12.8). When a peer may pass descriptors, receive with `receiveMessage` and an ancillary buffer.
- **SIGPIPE (Settled 2026-12-07; flagged in the pitch as an open question for feedback):** on Unix, sending on a connection the peer has closed raises `SIGPIPE`, which by default ends the process with no error. Every send passes `MSG_NOSIGNAL` along with the caller's flags on Unix (Linux, Android, FreeBSD, OpenBSD; Darwin from macOS 11 and iOS 14): `send` and `send(_:to:)` in all their forms here, and §12's `sendMessage`, vectored `send` and `sendMessages`. A send that would raise `SIGPIPE` throws `.brokenPipe` instead (POSIX: `EPIPE` is still returned); on Linux, the first send after a reset throws `.connectionReset`, as the per-platform table says. There is no way to get the signal back from `send` (a Future direction); a write through `fileDescriptor` still raises it. Darwin before macOS 11 and iOS 14 ignores the flag; `noSigPipe` covers it. `MessageFlags.noSignal` stays (§2) and is redundant with System's sends. Alternatives considered, in the pitch's own `SIGPIPE` subsection: pass-through (C, `FileDescriptor.write`, the January draft), not chosen because swift-nio, BlueSocket, swifter and FlyingFox all opt out, as do Rust (`SIGPIPE` ignored before `main`; `MSG_NOSIGNAL` on Linux and the BSDs, `SO_NOSIGPIPE` on Darwin), Python and Go, and because moving from pass-through to suppression after release would silently change shipped behavior, while adding a way back to the signal later is additive; `SO_NOSIGPIPE` at `open` (covers old macOS, but not sockets System didn't create, and Linux, Android and OpenBSD lack it); a parameter to get the signal back (no known need; additive later); ignoring the signal process-wide (a library shouldn't). Evidence: `claude/sockets-0021-open-questions-research.md` in the system-next project. Mechanisms per platform: §13.
- **Windows:**
  - All lengths are 32-bit `int`, so buffers are clamped to `Int32.max`.
  - `pair` is unavailable: Winsock has no `socketpair`. A loopback emulation (as Foundation does) could come later as layer 2. The result is unlabeled because the two ends are interchangeable (unlike `pipe()`'s `readEnd`/`writeEnd`).
  - `close` on a non-blocking socket with a nonzero linger can fail with `.wouldBlock` while the handle stays open (§13). System doesn't retry, as `FileDescriptor.close()` doesn't; `close()`'s doc comment says it must then be called again, as Microsoft's `closesocket` page does.
  - **Inheritance (Settled):** sockets from `socket` and `WSASocketW` are inheritable by child processes by default. `open` always passes `WSA_FLAG_NO_HANDLE_INHERIT` (0x80; Windows 7 SP1 and later), which turns this off atomically. An accepted socket keeps the inheritability its listener was created with. Microsoft documents only that it has "the same properties as socket s"; .NET's Windows tests (`CreateSocketTests.cs:128-218`, dotnet/runtime `4c3c15c`), Rust's standard library and APR rely on this, while CPython and socket2 clear inheritance again after `accept`. So `accept` on a listener from `open` gives a non-inheritable socket; on a listener System didn't create, the result depends on how that listener was created. Evidence: `claude/sockets-windows-inheritance-report.md` in the system-next project.
  - **`ioctlsocket` (Open, 2026-12-07; flagged in the pitch as an open question, with cross-platform versions and "neither" in its Alternatives; evidence in `claude/sockets-0021-open-questions-research.md`):** two typed Windows-only methods, `readableByteCount()` (`FIONREAD`) and `isAtOutOfBandMark()` (`SIOCATMARK`), and no raw wrapper; `FIONBIO` stays behind §11's `setNonBlocking`. The C signature is `int ioctlsocket(SOCKET s, long cmd, u_long *argp)`, with commands `FIONBIO` (`u_long` in), `FIONREAD` (`u_long` out; for datagram sockets, all queued bytes) and `SIOCATMARK` (BOOL out). `FIOASYNC` is defined in the headers, but `ioctlsocket` doesn't support it. `SIOCATMARK` is its only socket-level command.

## 9. Option get/set [P5] (Settled; values that don't fit trap "for now")

```swift
// One set per level: Socket (SocketOption), TCP, UDP, IP (IPOption), IPv6 (IPv6Option)

// Typed: Bool and any integer, converted through System's per-option width table
func setSocketOption(_ name: SocketOption, to value: Bool) throws(SocketError)                    // C 0 or 1
func setSocketOption<T: BinaryInteger>(_ name: SocketOption, to value: T) throws(SocketError)
func socketOption(_ name: SocketOption, as: Bool.Type) throws(SocketError) -> Bool                // nonzero is true
func socketOption<T: BinaryInteger>(_ name: SocketOption, as: T.Type) throws(SocketError) -> T

// Bytes: the escape hatch for struct-valued and platform-specific options
func setSocketOption(_ name: SocketOption, bytes: RawSpan) throws(SocketError)
func socketOption(_ name: SocketOption, into buffer: inout OutputRawSpan) throws(SocketError)
    // advances by the length the system reports (at most the free capacity)
@unsafe func setSocketOption(_ name: SocketOption, bytes: UnsafeRawBufferPointer) throws(SocketError)
@unsafe func socketOption(_ name: SocketOption, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int
    // returns the length the system reports

// likewise per level: setTCPOption/tcpOption, setUDPOption/udpOption,
// setIPOption/ipOption, setIPv6Option/ipv6Option

// Raw (level, name): bytes only
func setOption(level: OptionLevel, name: CInt, bytes: RawSpan) throws(SocketError)
func option(level: OptionLevel, name: CInt, into buffer: inout OutputRawSpan) throws(SocketError)
@unsafe func setOption(level: OptionLevel, name: CInt, bytes: UnsafeRawBufferPointer) throws(SocketError)
@unsafe func option(level: OptionLevel, name: CInt, into buffer: UnsafeMutableRawBufferPointer) throws(SocketError) -> Int
```

The calls are per level, not one overloaded name, because some option names exist at two levels (`.multicastLoop` is on both `IPOption` and `IPv6Option`). The `local` level gets no per-level calls (Proposed): its options are get-only structs, so callers use the raw form.

**Rules (Settled):**
- **The width table.** An internal per-name table records each option's C value kind (integer or not) and width per platform. The typed setters convert the value to that width: C `int` almost everywhere, 1 byte for OpenBSD's `IP_MULTICAST_TTL` and `IP_MULTICAST_LOOP`.
- **Known non-integer options given a number trap, in all builds** (`.linger`, the timeouts, `.addMembership`). Use §10's accessors or the bytes forms.
- **Values that don't fit trap**, on set (the option's C width) and on get (`T`). Settled "for now".
- **Names made with `init(rawValue:)`** aren't in the table, so they're sent as C `int`.
- **Decoding reads the reported length.** The getters pass storage of the table's width and decode the length the system reports, so a narrower answer (OpenBSD's 1 byte) decodes correctly.
- **The bytes forms** pass the caller's bytes and length unchanged, as `send` and `receive` do. The pointer overloads follow §8's unsafe buffer overloads.
- **No generic `BitwiseCopyable` forms.** A future safe generic getter (once the standard library has a protocol for types that can be loaded from any bytes) takes a distinct label, such as `socketOption(_:loading:)`: under `as:` it is ambiguous with the integer getter for `Int` and `UInt8` (compile-tested).

Facts behind the width table (verified against kernel sources). What happens when the value has the wrong width:

| Platform | Set an 8-byte value on an `int` option | Get into an 8-byte buffer |
|---|---|---|
| Linux | accepted, first 4 bytes read (wrong on big-endian) | writes 4 bytes and reports 4; the upper bytes stay unwritten |
| Darwin, FreeBSD | accepted, first 4 bytes read | |
| OpenBSD | `SOL_SOCKET` and TCP accept it; `IPPROTO_IP` and `IPPROTO_IPV6` reject it with `EINVAL`; multicast TTL and loop take exactly 1 byte | |
| Windows | fails only when the length is too small (docs); larger lengths are undocumented | |

**Corner cases (Settled).** Each is a cost of the typed forms, and a reason socket options are their own pitch.

| Case | Example | What System does | Alternative considered |
|---|---|---|---|
| A width other than `int` on one platform | OpenBSD `IP_MULTICAST_TTL`/`IP_MULTICAST_LOOP`: exactly 1 byte (`ip_output.c:1497`) | the table sends 1 byte there | always `int`: OpenBSD rejects it with `EINVAL` |
| A 1-byte value elsewhere | FreeBSD `IP_TOS`: 1 byte as a send control message (`udp_usrreq.c:1243-1248`) | not an option name here; pitch 4's typed append picks the width | none needed in this pitch |
| Unknown name | `IPOption(rawValue: 99)` | sent as C `int`; get decodes the reported length | trap, or require the bytes form: `int` is the common case, and the bytes form covers the rest |
| Known non-integer option given a number | `setSocketOption(.linger, to: 1)` | traps in all builds | a debug-only check sends an `int` where the kernel expects a struct in release builds, and Windows accepts an integer timeout, so code would work there and fail elsewhere |
| Value too large for the option | `UInt64.max` to an `int` option; 300 to OpenBSD's TTL | traps | throw: System would invent an error the kernel never returned; truncate: silently sends a different value |
| Value too large for `T` | `socketOption(.receiveBufferSize, as: UInt8.self)` | traps | clamp, or truncate: both return a value the kernel didn't report |
| A count read as `Bool` | `socketOption(.receiveBufferSize, as: Bool.self)` | nonzero is `true`, as C reads it | trap for counts: the table would have to classify flags and counts on every platform |
| Linux doubles `SO_RCVBUF`/`SO_SNDBUF` | set 4096, get 8192 (`socket(7)`) | passed through | halve on get on Linux: the kernel also clamps to `rmem_max`/`wmem_max`, so halving doesn't recover the value set, and it hides the real size |

**Alternatives considered:**
- **The generic `T` form** (the January draft's `getOption<T>`, and an `@unsafe` generic get and set). A wrong `T` builds an invalid value or sends padding, and with a generic setter beside the `Int` overload, a `CInt` or `UInt8` argument picks the generic and sends its own width (one byte to an `int` option) with no diagnostic (compile-tested with Swift 6.1.3).
- **A `T: BinaryInteger & BitwiseCopyable` overload beside the generic setter**. Dropped with the generic forms; it existed only to win overload resolution against them.
- **A distinct label for the generic setter, `setSocketOption(_:toBytesOf:)`.** The bytes forms cover the same need without a generic.
- **Bytes only, no typed forms.** Every flag and count would need hand encoding at each platform's width, which is the mistake the table exists to prevent (swift-nio passes an 8-byte `Int` on glibc Linux, `ChannelOption.swift:21-28`).
- **Throwing instead of trapping** for non-integer options and values that don't fit. Both are programming errors, as in Swift's own integer conversions (`CInt(x)` traps); `throws(SocketError)` carries only what the system reports.
- **`unsafeSocketOption(_:as:)` and the per-level `unsafe` getters.** Removed with the generic forms.
- **A safe generic getter under `as:`.** It would go under the reserved `loading:` label instead: with both `T: BinaryInteger` and a protocol for loadable types under `as:`, `socketOption(o, as: Int.self)` is ambiguous (compile-tested).

## 10. Typed option accessors [P5, layer 2] (Proposed; linger and multicast Settled)

These are get and set pairs, and they have to be methods, because properties can't have throwing setters. They're included only where the C value type is a trap and a package uses the option:

| Accessor | Value | Per-platform handling |
|---|---|---|
| `receiveTimeout`, `sendTimeout` | `Duration?` (`nil`: no timeout) | `timeval` on Unix (`_NEW` layout on 32-bit Linux); `DWORD` milliseconds on Windows. C's zero ("never time out") maps to `nil` both ways. Setting zero or a negative value is a precondition failure. Positive values round up to the platform unit and clamp to its maximum. On Windows, a timed-out receive leaves the connection indeterminate, and it should be closed |
| `linger` | `Duration?` | `SO_LINGER_SEC` on Darwin, because `SO_LINGER` counts ticks; Windows `linger` has `u_short` fields (65535 s at most). Values: see "Linger" below |
| `pendingError()` (a method) | `SocketError?` | `SO_ERROR`; 0 is `nil`. Reading it clears it, so it is a method, not a property |
| `peerCredentials` | `PeerCredentials`, a view of the platform's struct; `PeerCredentials?` on Darwin and FreeBSD | Per platform, not unified: `SO_PEERCRED` on Linux, Android (`ucred`: pid, uid, gid) and OpenBSD (`sockpeercred`: uid, gid, pid); `LOCAL_PEERCRED` on Darwin and FreeBSD (`xucred`, a different layout on each; FreeBSD's has `cr_pid`). Darwin's pid is separate calls, `peerProcessID()` and `peerEffectiveProcessID()`. See "Peer credentials" below |
| multicast join and leave, IPv4 and IPv6 | P2 host types plus a `NetworkInterface?` (6.8), or an IPv4 interface address | see "Multicast" below |
| multicast interface, TTL/hops, loop | P2 host types or `NetworkInterface`; `Int`; `Bool` | OpenBSD takes a 1-byte TTL and loop; Windows takes a `DWORD` |

`reuseAddress` has no typed accessor; it goes through §9's `Bool` form. The constant exists on Windows, where `SO_REUSEADDR` lets one socket take over a port another socket is using unless that socket set `SO_EXCLUSIVEADDRUSE` (§3), so its documentation must say so. `TCP_INFO`-style structs are deferred.

**`CInterop.Linger` (Proposed):** a typealias for `linger` (Windows `LINGER`, `u_short` fields), so code that keeps the C struct in its own API needs no C import, as `CInterop.InAddr` does for `in_addr`. NIO's public `NIOLinger` is `linger` (`SocketOptionProvider.swift:178, 201, 209`). No Swift-named members: `l_linger` counts ticks on Darwin (§3), so a `seconds` member would mislead there.

**Which accessors ship (Proposed):** `peerCredentials` is in (grpc-swift's transport uses it; Darwin and FreeBSD read it through §3's `OptionLevel.local` and `LocalOption`). `keepAliveIdle` is out: no surveyed package uses it directly, its option name stays in §3, and §9's integer forms send seconds on every platform that has the option (OpenBSD has none). Accessor names have no `get` prefix (Settled).

Signatures (Proposed, except where marked):

```swift
func receiveTimeout() throws(SocketError) -> Duration?
func setReceiveTimeout(_ timeout: Duration?) throws(SocketError)
func sendTimeout() throws(SocketError) -> Duration?
func setSendTimeout(_ timeout: Duration?) throws(SocketError)
func linger() throws(SocketError) -> Duration?                 // Settled
func setLinger(_ duration: Duration?) throws(SocketError)     // Settled
func pendingError() throws(SocketError) -> SocketError?
func peerCredentials() throws(SocketError) -> PeerCredentials          // Linux, Android, OpenBSD (SO_PEERCRED)
func peerCredentials() throws(SocketError) -> PeerCredentials?         // Darwin, FreeBSD (LOCAL_PEERCRED); nil: not a whole xucred
func peerProcessID() throws(SocketError) -> ProcessID                  // Darwin (LOCAL_PEERPID): most recent user, read at the call
func peerEffectiveProcessID() throws(SocketError) -> ProcessID         // Darwin (LOCAL_PEEREPID)

// Multicast (Settled). nil interface: the one the routing table picks for the group.
func joinMulticastGroup(_ group: SocketAddress.IPv4.Address,
                        interface: NetworkInterface? = nil) throws(SocketError)
func leaveMulticastGroup(_ group: SocketAddress.IPv4.Address,
                         interface: NetworkInterface? = nil) throws(SocketError)
func joinMulticastGroup(_ group: SocketAddress.IPv4.Address,
                        interfaceAddress: SocketAddress.IPv4.Address) throws(SocketError)   // ip_mreq; All
func leaveMulticastGroup(_ group: SocketAddress.IPv4.Address,
                         interfaceAddress: SocketAddress.IPv4.Address) throws(SocketError)  // ip_mreq; All
func joinMulticastGroup(_ group: SocketAddress.IPv6.Address,
                        interface: NetworkInterface? = nil) throws(SocketError)
func leaveMulticastGroup(_ group: SocketAddress.IPv6.Address,
                         interface: NetworkInterface? = nil) throws(SocketError)
func ipv4MulticastInterface() throws(SocketError) -> SocketAddress.IPv4.Address   // IP_MULTICAST_IF; Unix only
func setIPv4MulticastInterface(_ address: SocketAddress.IPv4.Address) throws(SocketError)
func setIPv4MulticastInterface(_ interface: NetworkInterface) throws(SocketError)
func ipv6MulticastInterface() throws(SocketError) -> NetworkInterface?            // IPV6_MULTICAST_IF; nil when unset
func setIPv6MulticastInterface(_ interface: NetworkInterface) throws(SocketError)

// Multicast TTL, hops and loop (names Proposed)
func ipv4MulticastTimeToLive() throws(SocketError) -> Int                          // IP_MULTICAST_TTL
func setIPv4MulticastTimeToLive(_ ttl: Int) throws(SocketError)                    // precondition: 0...255
func ipv6MulticastHops() throws(SocketError) -> Int                                // IPV6_MULTICAST_HOPS
func setIPv6MulticastHops(_ hops: Int) throws(SocketError)                         // precondition: -1...255
func ipv4MulticastLoop() throws(SocketError) -> Bool                               // IP_MULTICAST_LOOP
func setIPv4MulticastLoop(_ enabled: Bool) throws(SocketError)
func ipv6MulticastLoop() throws(SocketError) -> Bool                               // IPV6_MULTICAST_LOOP
func setIPv6MulticastLoop(_ enabled: Bool) throws(SocketError)

// Peer credentials (Unix). Nested in SocketDescriptor. A view of the platform's struct, as Stat is.
@frozen struct PeerCredentials: RawRepresentable, Sendable {
  var rawValue: CInterop.PeerCredentials  // ucred (Linux, Android), sockpeercred (OpenBSD), xucred (Darwin, FreeBSD)
  init(rawValue: CInterop.PeerCredentials)
  var userID: UserID { get }              // uid; Darwin, FreeBSD: cr_uid
  var groupID: GroupID { get }            // gid; Darwin, FreeBSD: cr_groups[0]
  var processID: ProcessID { get }        // Linux, Android, OpenBSD, FreeBSD (cr_pid) only: recorded at connect
  var groups: [GroupID] { get }           // Darwin, FreeBSD only: cr_groups[0..<cr_ngroups]
}

extension CInterop {
  public typealias Linger = linger        // Windows: LINGER (u_short fields). Proposed; see above
  public typealias PeerCredentials = ucred  // Linux, Android; OpenBSD sockpeercred; Darwin, FreeBSD xucred
}
```

**Linger (Settled):**
- `nil` is off (`l_onoff = 0`).
- `.zero` is an abortive close (`l_onoff = 1, l_linger = 0`): `close` resets the connection and discards unsent data. The doc says so.
- Positive values round up to whole seconds and clamp to the platform maximum, as the timeouts do: about 327 s on Darwin (the kernel stores a 16-bit count of 1/100 s, and larger values wrap silently before macOS 27; macOS 27 rejects `SO_LINGER` above 32767 with `EDOM`, an intentional change per Apple DTS, developer.apple.com/forums/thread/849180; the clamp stays below it), 32767 s on FreeBSD and OpenBSD, any positive `Int32` on Linux, and 65535 s on Windows.
- Negative values are a precondition failure.
- The getter returns `nil` when lingering is off, `.zero` for an abortive close.
- The parameter is `duration`, not `timeout`, because it isn't one.
- Platform facts (not doc-comment content): on Linux, `close` blocks for the linger time even on a non-blocking socket; on Windows, a linger that runs out resets the connection, while the other platforms keep sending in the background. The Windows `close` that fails with `.wouldBlock` and leaves the handle open is a footgun, noted on `close` (§8).

Alternatives considered: throwing on a value too large, as rustix does (not chosen: clamping matches the timeouts); truncating to whole seconds (not chosen: 0.5 s would become an abortive close); Go's `SetLinger(sec int)`, with a negative value meaning the system default and 0 meaning abortive (not chosen: `Duration?` says "off" with `nil` and keeps units in the type).

**Multicast (Settled):**

> **Note: the multicast semantics need confirmation.** The signatures are settled, but what each form does on each platform needs review: what a `nil` interface selects, whether a join by index and a join by address behave the same on an interface with several addresses, and how the two IPv4 interface setters interact with the address-only getter.

- **`interface: NetworkInterface? = nil`.** `nil` passes index 0 (or `INADDR_ANY`) in C: the kernel joins on the interface its routing table picks for the group (Linux `ip_mc_find_dev`; Darwin `inp_lookup_mcast_ifp`). To leave, pass what the join passed. This removes the magic value from call sites, while §6.8 keeps 0 meaning "none".
- **IPv4 joins by index** use `MCAST_JOIN_GROUP` (`group_req`) where it exists (Darwin, Linux, Android, FreeBSD); `ip_mreqn` with `IP_ADD_MEMBERSHIP` on OpenBSD (which has no `MCAST_JOIN_GROUP`; Darwin would read `ip_mreqn` as `ip_mreq` and drop the index); and on Windows `ip_mreq` with the index written as 0.x.x.x in network byte order, a 24-bit index (Microsoft's IP_MREQ page; its GROUP_REQ page lists no supported client version). See §3.
- **IPv4 joins by address** (`interfaceAddress:`) use `IP_ADD_MEMBERSHIP`/`IP_DROP_MEMBERSHIP` with `ip_mreq`, the one join form every platform accepts. NIO joins this way (`SocketChannel.swift:1266-1285`); switching it to an index would change behavior on an interface with several addresses.
- **`setIPv4MulticastInterface(_: NetworkInterface)`** sits beside the address form, for symmetry with IPv6. Every platform has an index form: `ip_mreqn` on Linux, FreeBSD and OpenBSD; `IP_MULTICAST_IFINDEX` on Darwin; a `DWORD` index on Windows, in network byte order as 0.x.x.x (Windows' getter returns the index in host byte order). The getter returns an address and is unavailable on Windows (Settled 2026-12-11, Michael). What `IP_MULTICAST_IF` reports: Linux the address it was given (0.0.0.0 after the index setter); Darwin and FreeBSD an address of the interface; OpenBSD the interface's first address, even when another was set; Windows an index. An index getter can't work on Linux, whose `IP_MULTICAST_IF` getter reports only the stored address (`ip_sockglue.c`, `mc_addr`), although the setter stores the index too (`mc_index`). A Windows-only index getter could be added later; no caller needs it (swift-nio's `getIPMulticastIF()` wants an address).
- **IPv6** uses `ipv6_mreq`, which takes an index everywhere.
- **`ipv6MulticastInterface()` returns `NetworkInterface?` (Settled 2026-12-11, Michael):** `nil` for 0, which every platform reports when unset (the kernel then routes by destination; Windows calls it the default interface). The setter stays non-optional: Darwin rejects `IPV6_MULTICAST_IF` 0 with `EINVAL` (`in6p_set_multicast_if`, `IF_INDEX_IN_RANGE`), and making the parameter optional later doesn't break callers.
- **Ranges (Proposed):** TTL is 0...255, a precondition, since OpenBSD's 1-byte form can't hold more; hops are -1...255, and -1 ("the kernel default") is passed through.

Alternatives considered:
- Deferring multicast entirely, as the January draft did. NIO, the main adopter, joins groups, and the IPv4 join differs on every platform.
- Joins by index only. NIO joins by address, and `ip_mreq` by address is the one form every platform accepts.
- Joins by address only, as Rust's std does for IPv4 (`join_multicast_v4(&multiaddr, &interface)`). An address doesn't name one interface when several share it, and IPv6 needs an index anyway.
- Both forms, as .NET's `MulticastOption` has (a local address or an interface index): the shape chosen here.
- One join mechanism everywhere. `ip_mreqn` everywhere: Darwin drops the index. `MCAST_JOIN_GROUP` everywhere: OpenBSD has none, and Windows doesn't document client support.
- `interface: NetworkInterface = NetworkInterface(rawValue: 0)`, or a static `NetworkInterface.unspecified`. The first puts a magic value at every call site; the second adds a constant whose 0 contradicts §6.8's "none".

**Peer credentials (Settled 2026-12-10: per platform, not unified; the short-reply rule is open):**
- Michael: System is below the standard library, so it exposes what each kernel records rather than a unified abstraction that would leak.
- What each kernel records: Linux, Android, OpenBSD record uid, gid and pid at connect (Linux: a listener reports its own credentials; -1 when none; pid 0 for a peer outside the caller's pid namespace). FreeBSD records those plus the group list (`xucred`, `cr_pid`). Darwin records uid and the group list (`xucred`, no pid); its `LOCAL_PEERPID`/`LOCAL_PEEREPID` report the peer socket's most recent user (`last_pid`, updated as processes use the socket; `e_pid` if delegated), read at the call and failing with `ENOTCONN` once the peer is gone.
- `PeerCredentials` is `Stat`-shaped: `rawValue: CInterop.PeerCredentials`, Swift-named `userID` and `groupID` everywhere, `processID` only where recorded at connect, `groups` only where the struct has a list. Darwin's pid is separate calls with their own names. Nothing is reinterpreted: Linux's -1 and pid 0 pass through.
- `ProcessID` is proposed in SYS-0024 (`Proposals/0024-process-id.md`; SYS-0023's header lists it under "Depends on"; implementation draft in `system-next/pitch-process-id`); SYS-0023 no longer adds `CInterop.ProcessID`.
- Open (pitch "Open question"): Darwin and FreeBSD `SOL_LOCAL` is 0 = `IPPROTO_IP` and `LOCAL_PEERCRED` is 1 = `IP_OPTIONS`, so an IPv4 socket gets a 0-byte success. Draft: `PeerCredentials?` on those two platforms, `nil` for a reply that isn't a whole `xucred` (too short, another `cr_version`, or `cr_ngroups` < 1).
- Future directions: Linux `SO_PEERGROUPS`, `SO_PEERPIDFD` (an owned pidfd); Darwin `LOCAL_PEERTOKEN`; Windows `SIO_AF_UNIX_GETPEERPID` (pid only; SDK `afunix.h`, no Microsoft Learn page).

Alternatives considered (pitch "Peer credentials" subsection): one unified call with System's own family, type and connection checks (not chosen: errors the Linux kernel doesn't report, rejects sockets the kernels accept, up to three more system calls, and the pid still differs on Darwin); `PeerCredentials?` with `nil` for every "no credentials" (not chosen: which sockets give `nil` or throw still differs, and Linux's answer is reinterpreted); an optional `processID` everywhere (not chosen: hides that Darwin's is live); throwing, trapping or zero-filling on a short reply; the bytes form only; deferring. Evidence: project doc `claude/sockets-0023-open-items-research.md`.

**Windows `SIO_UDP_CONNRESET` and `SIO_UDP_NETRESET` (Settled 2026-12-11, Michael): no API; named in SYS-0023's Future directions.** On Windows a UDP receive fails with `WSAECONNRESET` after an ICMP port unreachable, connected or not (KB 263823); `SIO_UDP_NETRESET` does the same for network unreachable; both report by default. Go switches both off on every UDP socket (`net/fd_windows.go`); libuv, quinn and CPython's asyncio ignore the error on receive; .NET and mio do neither. Not chosen: a Windows-only method (System wraps no other `WSAIoctl` control in this pitch); turning reporting off at `open`, as Go does (changes what Winsock reports).

## 11. Non-blocking [P3, layer 2] (Settled)

```swift
func setNonBlocking(_ enabled: Bool) throws(SocketError)   // fcntl(F_GETFL/F_SETFL) on Unix; ioctlsocket(FIONBIO) on Windows
func isNonBlocking() throws(SocketError) -> Bool           // Unix only; Windows can't report it
static func open(_ domain: Domain, _ type: ConnectionType, protocol: ProtocolID = .default,
                 options: OpenOptions = [], nonBlocking: Bool) throws(SocketError) -> SocketDescriptor
func accept(nonBlocking: Bool, retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor
func accept(client: inout SocketAddress, nonBlocking: Bool, retryOnInterrupt: Bool = true) throws(SocketError) -> SocketDescriptor
```

- **Fused forms:** they use `SOCK_NONBLOCK` where it exists, and otherwise `fcntl` or `ioctlsocket` right after creation (Windows `open`: `WSASocketW`, then `ioctlsocket` with `FIONBIO`).
- **The fused `accept` never relies on inheritance** (§13). Where `accept4` exists it passes `SOCK_NONBLOCK` or not, which fixes the mode either way. On Darwin and Windows it sets the requested mode explicitly after accepting. Plain `accept` inherits the listener's mode on Darwin, FreeBSD, OpenBSD and Windows, and not on Linux or Android.
- **Platform behavior:** the fused forms are two steps on Darwin and Windows. `WSAEventSelect` and `WSAAsyncSelect` force non-blocking mode, and while either is active, `setNonBlocking(false)` fails with `WSAEINVAL` (`winsock-ioctls.md`, FIONBIO). An accepted socket inherits the listener's selection, so it starts the same way.
- **Failure after creation (Proposed):** on Darwin and Windows, if setting the mode fails, `open(…, nonBlocking:)` and `accept(nonBlocking:)` close the new socket and throw, so callers don't write their own cleanup. NIO does the same (`BaseSocket.swift:193-200`, `ServerSocket.swift:128-135`).
- **Darwin:** `fcntl(F_SETFL)` on a socket can fail with `EINVAL`. NIO works around this; the implementation should check its handling.
- **`nonBlocking:` and `options:`:** `nonBlocking:` has no default, so it never competes with the plain overloads. It decides the mode: where `SOCK_NONBLOCK` exists, System sets or clears it in `options` to match.

## 12. Messages [P4] (design Settled; details Proposed)

The pitch 4 design is Settled as a whole: Windows ships for datagram and raw sockets only, without descriptor passing; the names `sendMessage`/`receiveMessage` rather than more `send`/`receive` overloads; the ancillary message type as a (level, type) pair; an owning copy-on-write buffer (the January draft's) plus an unsafe view over memory System doesn't own; batches only where the OS has them; credentials deferred. Rationale, alternatives and adopter impact: the messages rationale notes (see Sources).

On `SocketDescriptor`. Every operation `throws(SocketError)`. Types nest under `SocketDescriptor` (Design decisions: nesting).

**Assumes** (each is restated where it applies):
- One member maps to different C names per platform (Proposed in §3; used for `AncillaryMessageType`).
- Memory-safety marking follows the Notation rule (SE-0458), and pointer overloads use §8's labels.
- A receive into `OutputRawSpan` advances by at most the free capacity, and the result reports the kernel's count (§8). `receive(into:)` needs nonzero free capacity, which 12.1 contrasts with.
- The generic load, `unsafeValue(as:)`, is `@unsafe` and length-checked (12.3).
- Would-block stays a thrown error (§8).
- `MSG_CMSG_CLOEXEC`/`MSG_CMSG_CLOFORK` keep the names posted in pitch 1.
- Windows per-message segmentation stays out on send, because `UDP_SEND_MSG_SIZE` is a known constant not included (§3, 12.6).
- Startup is §5's (Settled): these calls run the same once-guard as every Winsock call, which does nothing once Winsock is started (12.6).
- Availability: the Notation rule, as for §8.

**Spans:** the `RawSpan` and `OutputRawSpan` operations, and the `bytes` members of `AncillaryMessageBuffer` and its `Message`, follow the Notation availability rule, as §8's span operations do.

### 12.1 Message operations [layer 1] (names Settled)

```swift
// Send with ancillary data (sendmsg)
func sendMessage(_ bytes: RawSpan, ancillary: AncillaryMessageBuffer,
                 flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
func sendMessage(_ bytes: RawSpan, to address: SocketAddress, ancillary: AncillaryMessageBuffer,
                 flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
    // msg_iov = one iovec over bytes; msg_name/msg_namelen from address (NULL/0 without);
    // msg_control/msg_controllen from the buffer (NULL/0 when empty). Returns bytes sent.

// Receive with flags out, with or without ancillary data (recvmsg)
func receiveMessage(into buffer: inout OutputRawSpan,
                    flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> ReceivedMessage
func receiveMessage(into buffer: inout OutputRawSpan, sender: inout SocketAddress,
                    flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> ReceivedMessage
func receiveMessage(into buffer: inout OutputRawSpan, ancillary: inout AncillaryMessageBuffer,
                    flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> ReceivedMessage
func receiveMessage(into buffer: inout OutputRawSpan, sender: inout SocketAddress,
                    ancillary: inout AncillaryMessageBuffer,
                    flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> ReceivedMessage
    // flags is the recvmsg flags argument; ReceivedMessage.flags is msg_flags on return.
    // The ancillary buffer's contents are replaced: the kernel writes into its whole capacity,
    // and its byteCount becomes the returned msg_controllen. Reserve capacity first
    // (AncillaryMessageBuffer.space(...)); a buffer with zero capacity passes NULL/0.
    // The span advances by min(byteCount, free capacity) (§8). Zero free capacity is allowed
    // here, unlike receive(into:), because zero-length datagrams and control-only receives are valid.

public struct ReceivedMessage: Sendable, Hashable {
  public var byteCount: Int            // recvmsg's return value; with Linux MSG_TRUNC as an input flag,
                                       // the datagram's full length, which can exceed what was written
  public var flags: MessageFlags       // msg_flags: .dataTruncated, .controlTruncated, .endOfRecord, .outOfBand, ...
  public var ancillaryByteCount: Int   // msg_controllen on return
  public init(byteCount: Int, flags: MessageFlags, ancillaryByteCount: Int)
}
```

Unsafe forms (`@unsafe` per Notation; labels per §8):

```swift
// Scatter-gather plus optional address and raw control bytes
@unsafe func sendMessage(buffers: UnsafeBufferPointer<UnsafeRawBufferPointer>,
                         to address: UnsafePointer<CInterop.SockAddr>?, addressLength: CInterop.SocketLength,
                         ancillary: UnsafeRawBufferPointer?,
                         flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
@unsafe func receiveMessage(intoBuffers buffers: UnsafeBufferPointer<UnsafeMutableRawBufferPointer>,
                            sender: UnsafeMutablePointer<CInterop.SockAddr>?, senderLength: inout CInterop.SocketLength,
                            ancillary: UnsafeMutableRawBufferPointer?,
                            flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> ReceivedMessage
    // System builds the iovec (Windows: WSABUF) array in temporary storage
    // (withUnsafeTemporaryAllocation); more than maximumBufferCount buffers fails with .messageTooLong.
    // ancillary must be aligned to MemoryLayout<CInterop.CMsgHdr>.alignment (precondition).
    // senderLength is in-out, as §8: capacity in, length out.

// Header-level escape hatch (NIO, IORing, mmsg setups)
@unsafe func sendMessage(_ header: UnsafePointer<CInterop.MsgHdr>,
                         flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
@unsafe func receiveMessage(_ header: UnsafeMutablePointer<CInterop.MsgHdr>,
                            flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
    // Passes the header through unchanged. On Windows, header is a WSAMSG; receiveMessage moves
    // flags into dwFlags before WSARecvMsg (see 12.6).
```

C mapping: `sendmsg`, `recvmsg`. Windows: `WSASendMsg`, `WSARecvMsg` (12.6).

```swift
extension SocketDescriptor {
  /// The most buffers one vectored call accepts: IOV_MAX (1024) on every Unix platform,
  /// and System's own limit (1024) on Windows. More fail with .messageTooLong.
  public static var maximumBufferCount: Int { get }   // (Proposed)
}
```

`maximumBufferCount` (Proposed) publishes the limit the vectored forms here and in 12.2 already enforce, so callers that cap batches (NIO reads `UIO_MAXIOV` from libc, `System.swift:458-499`, with a placeholder of 64 on Windows) need no C import.

**Implementation note:** never pass a non-NULL `msg_control` with length 0 (Darwin `EINVAL`, `uipc_syscalls.c:1340-1344`). The unsafe forms map an empty `ancillary` to NULL/0. The safe forms always pass one `iovec`, even for an empty span, and the pointer forms here and in 12.2 turn an empty `buffers` into one zero-length `iovec` (Windows: `WSABUF`), because Darwin rejects zero iovecs with `EMSGSIZE` (12.8). The docs say that for portable control-only receives, the caller should leave at least one byte of free capacity: OpenBSD's `recv(2)` warns that implementations differ when the buffer is missing or empty.

### 12.2 Vectored send and receive without control data [layer 1]

```swift
@unsafe func send(buffers: UnsafeBufferPointer<UnsafeRawBufferPointer>,
                  flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
@unsafe func send(buffers: UnsafeBufferPointer<UnsafeRawBufferPointer>, to address: SocketAddress,
                  flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
@unsafe func receive(intoBuffers buffers: UnsafeBufferPointer<UnsafeMutableRawBufferPointer>,
                     flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
@unsafe func receive(intoBuffers buffers: UnsafeBufferPointer<UnsafeMutableRawBufferPointer>,
                     sender: inout SocketAddress,
                     flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
```

- **Unix:** `sendmsg`/`recvmsg` with `msg_control = NULL`. Not `writev`/`readv`: those take no flags and no address.
- **Windows:** `WSASend`, `WSASendTo`, `WSARecv`, `WSARecvFrom`, called with `lpOverlapped = NULL`. These take `WSABUF` arrays on **any** socket type, stream included, so this group is the vectored path for streams on Windows. It's also why the group is separate from `sendMessage`/`receiveMessage` (12.6).
- **No safe span form.** `RawSpan` is non-escapable, so there's no `[RawSpan]` or `Span<RawSpan>` to pass. Future direction: a span-of-spans form once the language allows non-escapable elements in a container.
- **Pointer addresses (Design decisions: layout equivalence):** the pointer-based `sendMessage(buffers:to:addressLength:ancillary:)` and `receiveMessage(intoBuffers:sender:senderLength:ancillary:)` in 12.1, with `ancillary: nil`, are the pointer-address forms of this group. On Windows they are datagram and raw only, which is where an address matters.

### 12.3 Ancillary data [layer 1]

#### `AncillaryMessageType`

```swift
@frozen public struct AncillaryMessageType: Hashable, Sendable, Codable, CustomStringConvertible {
  public let level: OptionLevel      // cmsg_level
  public let rawValue: CInt          // cmsg_type
  public init(level: OptionLevel, rawValue: CInt)
}
```

This is a (level, type) pair, because `cmsg_type` values collide across levels: Linux `SCM_RIGHTS` (socket) and `IP_TOS` (ip) are both 1. It departs from the single `CInt` raw value of constant types (Design decisions), because one type number means different things at different levels (Settled). The member names are proposals, and one member maps to different C constants per platform (Proposed in §3). Members, with the payload each carries:

| Member | Level | Darwin | Linux (glibc, musl, Android) | FreeBSD | OpenBSD | Windows | Payload | Enabled by |
|---|---|---|---|---|---|---|---|---|
| `rights` | socket | `SCM_RIGHTS` 1 | 1 | 1 | 1 | -- | `int[]` | (send) |
| `timestamp` | socket | `SCM_TIMESTAMP` 2 | `SCM_TIMESTAMP` 29 (63 with 32-bit time64) | `SCM_TIMESTAMP` 2 | `SCM_TIMESTAMP` 4 | -- | `timeval` | `SocketOption.timestamp` |
| `timestampNanoseconds` | socket | -- | `SCM_TIMESTAMPNS` 35 (64) | -- | -- | -- | `timespec` | `SO_TIMESTAMPNS`: not included (no adopter; Proposed) |
| `ipv4PacketInfo` | ip | `IP_RECVPKTINFO` 26 | `IP_PKTINFO` 8 | -- | -- | `IP_PKTINFO` 19 | `in_pktinfo` (Windows layout differs, 12.5) | `IPOption.receivePacketInfo` |
| `ipv4TypeOfService` (send) | ip | `IP_TOS` 3 | `IP_TOS` 1 | `IP_TOS` 3 | -- | -- | Darwin `int`; Linux `int` or `u8`; FreeBSD `u_char` only | |
| `ipv4ReceivedTypeOfService` | ip | `IP_RECVTOS` 27 | `IP_TOS` 1 | `IP_RECVTOS` 68 | -- | `IP_TOS` 3 | `u_char`; Windows width not documented | `IPOption.receiveTypeOfService`; Windows `IP_RECVTOS` 40 (`SOCK_DGRAM` only) |
| `ipv4ReceivedDestinationAddress` | ip | `IP_RECVDSTADDR` 7 | -- | `IP_RECVDSTADDR` 7 | `IP_RECVDSTADDR` 7 | -- | `in_addr` | `IPOption.receiveDestinationAddress` (addition, 12.10) |
| `ipv4SourceAddress` (send) | ip | -- | -- | `IP_SENDSRCADDR` 7 | `IP_SENDSRCADDR` 7 | -- | `in_addr` | |
| `ipv4ReceivedInterface` | ip | `IP_RECVIF` 20 | -- | `IP_RECVIF` 20 | `IP_RECVIF` 30 | -- | `sockaddr_dl` | `IPOption.receiveInterface` (addition, 12.10) |
| `ipv4ExplicitCongestionNotification` | ip | -- | -- | -- | -- | `IP_ECN` 50 | `INT` (ECN codepoint; `nf-ws2tcpip-wsasetrecvipecn.md:45`) | `IPOption.receiveExplicitCongestionNotification` (addition, 12.10) |
| `ipv6PacketInfo` | ipv6 | 46\* | `IPV6_PKTINFO` 50 | `IPV6_PKTINFO` 46 | `IPV6_PKTINFO` 46 | `IPV6_PKTINFO` 19 | `in6_pktinfo` (same layout everywhere) | `IPv6Option.receivePacketInfo` |
| `ipv6TrafficClass` | ipv6 | `IPV6_TCLASS` 36 | 67 | 61 | 61 | `IPV6_TCLASS` 39, enabled by `IPV6_RECVTCLASS` 40 (`ipproto-ipv6-socket-options.md:40`) | `int`; Windows width not documented | `IPv6Option.receiveTrafficClass` |
| `ipv6ExplicitCongestionNotification` | ipv6 | -- | -- | -- | -- | `IPV6_ECN` 50 | `INT` (ECN codepoint) | `IPv6Option.receiveExplicitCongestionNotification` (addition, 12.10) |
| `udpSegmentSize` (send) | udp | -- | `UDP_SEGMENT` 103 | -- | -- | -- | `u16`, exactly | |
| `udpReceivedSegmentSize` | udp | -- | `UDP_GRO` 104 | -- | -- | `UDP_COALESCED_INFO` 3 | Linux `int`; Windows `DWORD` | `UDPOption.receiveOffload`; Windows `UDP_RECV_MAX_COALESCED_SIZE` |

\*Darwin delivers `IPV6_PKTINFO` as the RFC 3542 value 46 (`IPV6_3542PKTINFO`) to a socket that enabled `IPV6_RECVPKTINFO` (61): `ip6_input.c:1877, 1907, 1927` picks the RFC 2292 value 19 only for sockets in 2292 mode. The Darwin module imports neither `IPV6_PKTINFO` nor `IPV6_3542PKTINFO`: both are defined only under `__APPLE_USE_RFC_2292`/`__APPLE_USE_RFC_3542` (`in6.h:534-536, 614, 621`). So System supplies 46 itself, as it does for 61 (§3). NIO gets it from a C shim compiled in 3542 mode (`CNIODarwin/shim.c:92`, `System.swift:549`).

**Shared (level, type) values:** on Linux, `ipv4TypeOfService` and `ipv4ReceivedTypeOfService` are both (ip, 1). On FreeBSD and OpenBSD, `ipv4SourceAddress` and `ipv4ReceivedDestinationAddress` are both (ip, 7). As in §2, `description` prints one name for a shared value: the member listed first above (`ipv4TypeOfService`, `ipv4ReceivedDestinationAddress`).

#### `AncillaryMessageBuffer` (owning, copy-on-write)

```swift
public struct AncillaryMessageBuffer: Sendable, Equatable, Collection {
  public init()
  public init(minimumCapacity: Int)
  public var capacity: Int { get }                 // bytes
  public var byteCount: Int { get }                // encoded bytes (what msg_controllen will be)
  public mutating func reserveCapacity(_ minimumCapacity: Int)
  public mutating func removeAll(keepingCapacity: Bool = false)

  // Sizing, CMSG_SPACE and CMSG_LEN per platform (12.4)
  public static func space(forPayloadByteCount count: Int) -> Int      // CMSG_SPACE
  public static func length(forPayloadByteCount count: Int) -> Int     // CMSG_LEN

  // Building (send)
  public mutating func appendMessage(_ type: AncillaryMessageType, bytes: RawSpan)
  public mutating func appendMessage<E: Error>(_ type: AncillaryMessageType, capacity: Int,
      initializingWith body: (inout OutputRawSpan) throws(E) -> Void) throws(E)
      // cmsg_len covers what body initialized; padding is zeroed
  @unsafe public mutating func appendMessage<T: BitwiseCopyable>(_ type: AncillaryMessageType, value: T)   // copies T's padding bytes too

  // Whole-buffer access
  public var bytes: RawSpan { get }
  @safe public func withUnsafeBytes<R, E: Error>(_ body: (UnsafeRawBufferPointer) throws(E) -> R) throws(E) -> R
  @unsafe public mutating func withUnsafeUninitializedCapacity<R, E: Error>(
      _ body: (UnsafeMutableRawBufferPointer, inout Int) throws(E) -> R) throws(E) -> R
      // Replaces the contents: body gets the whole (aligned) capacity, sets the byte count it filled.
      // For receives this API doesn't drive (IORing, raw recvmsg).

  // Iteration (receive)
  public struct Index: Comparable, Hashable { }
  public var startIndex: Index { get }
  public var endIndex: Index { get }
  public func index(after i: Index) -> Index
  public subscript(position: Index) -> Message { get }

  public struct Message {
    public var type: AncillaryMessageType { get }
    public var bytes: RawSpan { get }               // payload, clamped to what is present
    public var isTruncated: Bool { get }            // cmsg_len claimed more than the buffer holds (a partial
                                                    // copy, Darwin and OpenBSD only; see below)
    @safe public func withUnsafeBytes<R, E: Error>(_ body: (UnsafeRawBufferPointer) throws(E) -> R) throws(E) -> R
    @unsafe public func unsafeValue<T: BitwiseCopyable>(as: T.Type) -> T?   // nil unless the payload is exactly
                                                                             // MemoryLayout<T>.size; unaligned load (12.4);
                                                                             // name Settled
  }
}
```

- **`isTruncated` (Proposed):** reports only a partial copy, which Darwin and OpenBSD make. Linux and FreeBSD never set it (Linux rewrites `cmsg_len`; FreeBSD copies whole messages), so the portable truncation test is `flags.contains(.controlTruncated)` on the `ReceivedMessage`. The doc says so.
- **Equality (Proposed):** `==` compares `byteCount`, the bytes in `0..<byteCount`, and the peek record (12.5). Capacity doesn't count.
- **Storage:** a `ManagedBuffer` whose elements are word-sized, so the start is aligned for `cmsghdr`. The January draft calls for COW. swift-system main has `_RawBuffer` (`Internals/RawBuffer.swift:11`), but it's `internal`, not `@usableFromInline`, so `@_alwaysEmitIntoClient` code needs a `@usableFromInline` storage class.
- **Receives** (`receiveMessage(…, ancillary:)`) follow four rules:
  1. Before the call the storage is made unique. A shared buffer gets a fresh allocation of the same capacity, not a copy, because the contents are about to be replaced.
  2. `msg_controllen` (Windows: `Control.len`) is the storage's real capacity.
  3. After a successful call, `byteCount` is `min(msg_controllen, capacity)`. After a thrown error, it is 0.
  4. `Message` holds a reference to the storage, and `Message.bytes` is `@_lifetime(borrow self)`.

#### `UnsafeAncillaryMessages` (non-owning view)

```swift
@unsafe public struct UnsafeAncillaryMessages: Collection {
  public init(_ bytes: UnsafeRawBufferPointer)                 // a control buffer and its filled length
  public init(_ header: UnsafePointer<CInterop.MsgHdr>)        // msg_control / msg_controllen (Windows: Control)
  public struct Index: Comparable, Hashable { }
  @unsafe public struct Message {
    public var type: AncillaryMessageType { get }
    public var bytes: UnsafeRawBufferPointer { get }
    public var isTruncated: Bool { get }
    @unsafe public func unsafeValue<T: BitwiseCopyable>(as: T.Type) -> T?   // same name as the owning buffer's
  }
  // startIndex, endIndex, index(after:), subscript
}
```

This is for caller-owned memory: the header-level forms, `receiveMessages` (12.7), and IORing completions. It gets the typed decoders except the descriptor ones (12.5), and the buffer-level IPv4 packet-info search.

#### `UnsafeMutableAncillaryMessages` (non-owning writer) (Proposed)

```swift
@unsafe public struct UnsafeMutableAncillaryMessages {
  public init(_ bytes: UnsafeMutableRawBufferPointer)   // precondition: aligned to MemoryLayout<CInterop.CMsgHdr>.alignment
  public var byteCount: Int { get }                      // encoded so far; what msg_controllen will be
  public var encodedBytes: UnsafeMutableRawBufferPointer { get }   // the encoded prefix, for MsgHdr.ancillary
  public mutating func appendMessage(_ type: AncillaryMessageType, bytes: RawSpan)   // precondition: fits
  // plus 12.5's typed appends, with the same availability
}
```

The encoding counterpart of `UnsafeAncillaryMessages`, for control data in memory the caller owns. NIO's `sendmmsg` path writes each message's control data into its own slot of a pooled slab, with up to 1024 slots alive at once (`PendingDatagramWritesManager.swift:154-156`), so one owning buffer per message doesn't fit. Without a writer it would lose the typed appends that pick the TOS width per platform (NIO's 4-byte TOS is the one FreeBSD rejects, 12.5). A message that doesn't fit is a precondition failure, as in NIO (`ControlMessage.swift:355`); callers size the memory with `AncillaryMessageBuffer.space(forPayloadByteCount:)`. Alternatives considered: one owning buffer per message (not chosen: doesn't fit pooled memory); writing `CInterop.CMsgHdr.type` and `.length` by hand (not chosen: gives up the per-platform widths).

#### Iteration rules (both collections)

System never calls the C macros. It does the arithmetic itself (12.4) and reads every header field with an unaligned load (`loadUnaligned`), so `UnsafeAncillaryMessages` accepts memory at any alignment. From each offset:

1. Stop if fewer than `sizeof(cmsghdr)` bytes remain.
2. Stop if `cmsg_len < sizeof(cmsghdr)`.
3. Otherwise yield the message, even a truncated one, so descriptors in it stay reachable. The payload starts at the platform's data offset and runs to `min(offset + cmsg_len, end)`, and `isTruncated` is `offset + cmsg_len > end`. Then advance by the aligned `cmsg_len`.

Rule 3 matters because kernels truncate differently (12.8). Darwin and OpenBSD copy a partial message without fixing `cmsg_len` (`uipc_syscalls.c:2104-2110` in xnu; `:1129-1135` in OpenBSD). On Darwin a truncated `SCM_RIGHTS` message therefore carries descriptors the caller must close. On OpenBSD a rights message is never partial: externalizing fails with `EMSGSIZE` first (12.8). Linux rewrites `cmsg_len` to the truncated length (`scm.c:276-281`, `put_cmsg`). FreeBSD copies only whole control mbufs (`uipc_syscalls.c:1010-1021`).

### 12.4 Layout per platform (implementation facts)

Verified against each platform's headers (cited per row).

The `CMSG_*` macros are function-like, so Swift doesn't import them. NIO wraps them in C shims on every platform (`CNIODarwin.h:57-62`, `CNIOLinux.h:124-129`, `CNIOOpenBSD.h:74-79`, `CNIOWindows.h:100-107`). System computes them in Swift from three per-platform facts:

| Platform (64-bit) | `cmsghdr` size | `cmsg_len` type | Header alignment (`CMSG_ALIGN`) | Data offset (`CMSG_DATA`) | `CMSG_SPACE(4)` / `CMSG_LEN(4)` | Source |
|---|---|---|---|---|---|---|
| Darwin | 12 | `socklen_t` | 4 (`__DARWIN_ALIGN32`) | 12 | 16 / 16 | `socket.h:652-656, 687-718`; `arm/_param.h:20-21`, `i386/_param.h:44-45`. `CMSG_ALIGN` itself is `#ifdef KERNEL` (`socket.h:720-722`) |
| glibc | 16 | `size_t` | `sizeof(size_t)` | 16 | 24 / 20 | `bits/socket.h:285, 307-311` |
| musl | 16 | `socklen_t` plus padding | `sizeof(size_t)` | 16 | 24 / 20 | `sys/socket.h:45-51, 362-364` |
| Android | 16 | `size_t` | `sizeof(long)` | 16 | 24 / 20 | `sys/socket.h:98, 106-109` |
| FreeBSD | 12 | `socklen_t` | `sizeof(void *)` | 16 | 24 / 20 | `socket.h:497, 588-593`; `_align.h:29` |
| OpenBSD | 12 | `socklen_t` | `sizeof(long)` | 16 | 24 / 20 | `socket.h:536-564`; `amd64/include/_types.h:48-50` |
| Windows x64/arm64 | 16 | `SIZE_T` | `TYPE_ALIGNMENT(WSACMSGHDR)` = 8 | `WSA_CMSGDATA_ALIGN(16)` = 16 (`MAX_NATURAL_ALIGNMENT` = 8) | 24 / 20 | mingw `mswsock.h:175-191`; `winnt.h:126`; windows-sys `CMSGHDR { cmsg_len: usize, .. }` |

On 32-bit Linux and Android (armv7), everything is 4 bytes wide: a header of 12, an offset of 12, and 16 / 16.

Consequences:
- **Darwin payloads are only 4-byte aligned** (offset 12), so `timeval` and other 8-byte payloads need an unaligned load. `unsafeValue(as:)` and every typed decoder load unaligned.
- **Header fields differ in width** (`socklen_t` vs `size_t`; musl pads). `cmsghdr.length` (12.9) normalizes them to `Int`.
- **`msghdr` field types differ:**
  - `msg_iovlen` is `int` on Darwin, FreeBSD and musl (musl pads it to 8 bytes on 64-bit), `unsigned int` on OpenBSD (`sys/socket.h:493`), and `size_t` on glibc and bionic.
  - `msg_controllen` is `socklen_t` or `size_t` (musl pads it).
  - Windows `WSAMSG` uses `INT namelen`, `DWORD dwBufferCount`, `WSABUF Control` (a `u_long` length) and `DWORD dwFlags` (mingw `winsock2.h:866-873`).

  System fills the fields itself, starting from a zeroed header (musl's padding must be zero; musl's `sendmmsg` notes the kernel's view of these types, `src/network/sendmmsg.c:10-13`).
- **`iovec` vs `WSABUF`:** `iovec` is `{iov_base, iov_len (size_t)}`. `WSABUF` is `{len (u_long), buf}`, which reverses the field order and narrows the length to 32 bits (mingw `winsock2.h:386-389`; windows-sys `WSABUF { len: u32, buf }`). So no single Swift struct is layout-equivalent to both, and the unsafe vectored forms take `UnsafeRawBufferPointer`s and convert. Windows lengths over `UInt32.max` are a precondition failure. (§8's clamp to `Int32.max` applies to single-buffer calls. A vectored call can't clamp one `WSABUF` without skipping bytes, so it uses the precondition instead.)
- **The macros disagree at the edges.** musl's `CMSG_NXTHDR` uses `>=` where Darwin and glibc use `>` (`musl sys/socket.h:357-359`). System's own rules in 12.3 apply on all platforms instead.

### 12.5 Typed ancillary messages [layer 2]

These are extensions on `AncillaryMessageBuffer` and `UnsafeMutableAncillaryMessages` (appends), on `AncillaryMessageBuffer` and `UnsafeAncillaryMessages` (buffer-level searches), and on both `Message` types (decoders), except that the descriptor decoder and `closeReceivedDescriptors()` exist only on the owning buffer (below). Each decoder returns `nil` when the message is a different type or the wrong size. P2 host types are §6.4's `SocketAddress.IPv4.Address` and `SocketAddress.IPv6.Address`. `IPv4PacketInfo`, `IPv6PacketInfo` and `ExplicitCongestionNotification` nest under `SocketDescriptor`, like every §12 type. `IPv4PacketInfo.destination` is named for its role (it is receive-only and sits beside `localAddress`); `IPv6PacketInfo.address` is the destination when received and the source when sent. Both packet-info structs get public memberwise initializers (Proposed), as `ResolvedAddress` does (§7.1): a public struct's implicit initializer is internal, so outside System `appendIPv6PacketInfo(_:)` couldn't be called (compile check). The same applies to every public struct whose fields are public (Proposed).

**Decoders exist on every platform (Settled 2026-12-09, Michael).** Every decoder except `rawTimestamp` and `descriptors` (not on Windows) is declared everywhere and returns `nil` where the platform never delivers its message (12.3's table shows where each arrives); message types and appends exist only where the platform has the message. A decoder only reads, so a cross-platform receive loop (swift-nio's `ControlMessageParser`) needs no `#if`. `rawTimestamp` stays Unix-only because Windows delivers a timestamp counter it doesn't read (12.6). Widening availability later would have been compatible; narrowing it would not. Alternatives considered: decoders only where their message exists, as before (the pitch 4 Motivation example then didn't compile on Darwin, FreeBSD or OpenBSD).

**`appendIPv4SourceAddress` interface (Settled 2026-12-09, Michael):** `interfaceIndex: NetworkInterface? = nil`, where `nil` names no interface and the system sends on the one its routing table picks, as §10's multicast calls take `NetworkInterface? = nil`. Alternatives considered: `NetworkInterface = NetworkInterface(rawValue: 0)`, the magic value §10 rejects (6.8: 0 means "none"). `IPv6PacketInfo.interfaceIndex` stays non-optional, mirroring `in6_pktinfo`; 0 there means the kernel chooses when sending (RFC 3542 section 6.1). On Darwin, a nonzero `ipi_ifindex` takes precedence and the kernel ignores `ipi_spec_dst`, sending from an address on that interface (xnu `udp_usrreq.c:1530-1545`); Linux uses both fields. The doc comment says so.

```swift
// Descriptor passing (SCM_RIGHTS)
mutating func append(descriptors: some Collection<FileDescriptor>)     // Unix
static func space(forDescriptorCount n: Int) -> Int                     // reserve before receiving
var descriptors: [FileDescriptor]? { get }                              // AncillaryMessageBuffer.Message only;
                                                                        // includes a truncated message's complete
                                                                        // entries; nil after a peek on Darwin or FreeBSD
@discardableResult
mutating func closeReceivedDescriptors() -> Int                          // AncillaryMessageBuffer only: closes every descriptor in every
                                                                        // rights message, truncated ones included,
                                                                        // then removes those messages; returns the
                                                                        // count; ignores close errors; skips rights
                                                                        // after a Darwin or FreeBSD peek

// IPv4 packet info
struct IPv4PacketInfo: Hashable, Sendable {
  var destination: SocketAddress.IPv4.Address       // ipi_addr
  var localAddress: SocketAddress.IPv4.Address?     // ipi_spec_dst (Unix); nil on Windows
  var interfaceIndex: NetworkInterface              // ipi_ifindex (6.8)
  public init(destination: SocketAddress.IPv4.Address, localAddress: SocketAddress.IPv4.Address? = nil,
              interfaceIndex: NetworkInterface)     // public memberwise initializer (Proposed)
}
var ipv4PacketInfo: IPv4PacketInfo? { get }         // Message: delivered on Darwin, Linux, Windows
var ipv4ReceivedDestinationAddress: SocketAddress.IPv4.Address? { get }   // Message: delivered on Darwin, FreeBSD, OpenBSD
var ipv4ReceivedInterfaceIndex: NetworkInterface? { get }   // Message: sockaddr_dl.sdl_index; delivered on Darwin, FreeBSD, OpenBSD
var ipv4PacketInfo: IPv4PacketInfo? { get }         // buffer: the message above, or on FreeBSD and OpenBSD the
                                                    // combination of RECVDSTADDR and RECVIF
mutating func appendIPv4SourceAddress(_ address: SocketAddress.IPv4.Address, interfaceIndex: NetworkInterface? = nil)
    // in_pktinfo (ipi_spec_dst, ipi_ifindex) on Darwin and Linux; in_pktinfo (ipi_addr, ipi_ifindex) on Windows;
    // IP_SENDSRCADDR on FreeBSD and OpenBSD, where interfaceIndex must be nil (precondition)

// IPv6 packet info (in6_pktinfo, the same layout everywhere)
struct IPv6PacketInfo: Hashable, Sendable {
  var address: SocketAddress.IPv6.Address            // ipi6_addr: destination received, source to send
  var interfaceIndex: NetworkInterface               // ipi6_ifindex (6.8)
  public init(address: SocketAddress.IPv6.Address, interfaceIndex: NetworkInterface)
      // public memberwise initializer (Proposed): without it, appendIPv6PacketInfo can't be called
}
var ipv6PacketInfo: IPv6PacketInfo? { get }
mutating func appendIPv6PacketInfo(_ info: IPv6PacketInfo)

// TOS, traffic class and ECN
@frozen struct ExplicitCongestionNotification: RawRepresentable, Sendable, Hashable, Codable, CustomStringConvertible {
  let rawValue: CInt                                 // the low 2 bits: IPTOS_ECN_*
  init(rawValue: CInt)
  static var notCapable: Self { get }                // 0b00 (Not-ECT)
  static var capable1: Self { get }                  // 0b01 (ECT(1))
  static var capable0: Self { get }                  // 0b10 (ECT(0))
  static var congestionExperienced: Self { get }     // 0b11 (CE)
}
var typeOfService: UInt8? { get }                    // ipv4ReceivedTypeOfService (1 byte)
var trafficClass: UInt8? { get }                     // ipv6TrafficClass (int)
var explicitCongestionNotification: ExplicitCongestionNotification? { get }
                                                     // from TOS, traffic class, or Windows IP_ECN/IPV6_ECN
mutating func appendTypeOfService(_ tos: UInt8)      // Darwin int, Linux int, FreeBSD u_char
mutating func appendTrafficClass(_ tclass: UInt8)    // int; Unix
mutating func appendExplicitCongestionNotification(_ ecn: ExplicitCongestionNotification,
                                                   for domain: Domain)
    // precondition: domain is .ipv4 or .ipv6; on OpenBSD, .ipv6 only (Proposed).
    // ipv4: IP_TOS (Unix except OpenBSD) or IP_ECN (Windows); ipv6: IPV6_TCLASS (Unix) or IPV6_ECN (Windows).
    // Sends the ECN bits with DSCP 0, as NIO does; use appendTypeOfService to set DSCP too.

// Timestamps. Decoder name Settled: rawTimestamp, as released Stat gives its
// timespec properties C-flavored names (st_mtim) to keep plain names free for a future clock type.
var rawTimestamp: timespec? { get }                     // Unix: SCM_TIMESTAMP (timeval, widened) or
                                                     // Linux SCM_TIMESTAMPNS (timespec)

// UDP segmentation offload
mutating func appendUDPSegmentSize(_ size: UInt16)   // Linux UDP_SEGMENT
var udpReceivedSegmentSize: Int? { get }             // Linux UDP_GRO; Windows UDP_COALESCED_INFO
```

Platform facts the implementation handles (verified; not doc-comment content):
- **TOS byte width on send differs:**
  - Darwin requires `CMSG_LEN(sizeof(int))` and silently ignores any other length (`in_tclass.c:1031-1039`).
  - FreeBSD requires `CMSG_LEN(sizeof(u_char))` (`udp_usrreq.c:1243-1248`).
  - Linux takes either (`ip_sockglue.c:308-314`).
  - OpenBSD's UDP output reads only `IP_SENDSRCADDR` and `IP_IPSECFLOWINFO` (`udp_usrreq.c:999-1005`), and there's no per-message IPv4 TOS.

  NIO sends a 4-byte `int` (`ControlMessage.swift:394-400`), which FreeBSD's check rejects with `EINVAL`. The typed append picks the width per platform.
- **Received TOS type differs:** Linux delivers `IP_TOS` (`ip_sockglue.c:71`), while Darwin and FreeBSD deliver `IP_RECVTOS` (xnu `ip_input.c:3542`; FreeBSD `ip_input.c:1297`). All three carry 1 byte. Windows delivers `IP_TOS` (3) once `IP_RECVTOS` (40) is set, with an undocumented width (`ipproto-ip-socket-options.md:42`). NIO distinguishes Darwin only (`ControlMessage.swift:211-215`), so its FreeBSD path misses `IP_RECVTOS`.
- **The IPv4 `in_pktinfo` layout differs on Windows.** Unix is `{ipi_ifindex, ipi_spec_dst, ipi_addr}` (Linux `uapi/linux/in.h:250-254`, xnu `in.h:654-658`). Windows is `{ipi_addr, ipi_ifindex}` (windows-sys `IN_PKTINFO`). FreeBSD and OpenBSD have no `in_pktinfo`: they use `IP_RECVDSTADDR` plus `IP_RECVIF` (FreeBSD `ip_input.c:1233, 1291`; OpenBSD `ip_input.c:1879, 1912-1915`).
- **`IP_RECVIF` payloads vary in length** (`sdl_len`): one can be as short as `offsetof(sockaddr_dl, sdl_data)` = 8 bytes. `ipv4ReceivedInterfaceIndex` reads the `u_short sdl_index` at offset 2 when at least 4 bytes are present, not via `unsafeValue(as: sockaddr_dl.self)`, which would return `nil` (FreeBSD `ip_input.c:1263-1295`; OpenBSD `ip_input.c:1909-1915`).
- **glibc hides `in6_pktinfo` behind `__USE_GNU`** (`inet/netinet/in.h:558-563`), which Swift's Glibc module doesn't define. NIO declares its own copy (`CNIOLinux.h:101-104`). System declares a layout-equivalent internal struct. glibc's `in_pktinfo` is under `__USE_MISC` (`bits/in.h:141-158`) and imports.
- **Darwin `timeval`:** the kernel rewrites `SCM_TIMESTAMP` into the caller's `timeval` layout (`uipc_syscalls.c:2056-2091`).
- **32-bit Linux timestamps:** type 63 (`SO_TIMESTAMP_NEW`) carries `__kernel_sock_timeval` (two `s64`, 16 bytes), and type 29 carries the old `timeval` (`net/socket.c:1009-1018`). The decoder picks the width by type. musl's `recvmsg` converts an old message by appending a new one (`src/network/recvmsg.c:10-45`).
- **FreeBSD `SO_TS_CLOCK`** can switch the `SO_TIMESTAMP` message to `SCM_REALTIME`/`SCM_MONOTONIC` (`timespec`) or `SCM_BINTIME` (`ip_input.c:1157-1213`). The decoder handles `SCM_TIMESTAMP` and `SCM_REALTIME`, which are wall-clock time. It returns `nil` for `SCM_MONOTONIC` (a different clock) and `SCM_BINTIME`; read those through the raw message.
- **Windows timestamps** are counters, not wall time. They're enabled by the `SIO_TIMESTAMPING` ioctl, not `setsockopt` (`winsock-timestamping.md:18-20`). `rawTimestamp` is unavailable on Windows, and this pitch has no decoder for the counter (12.6).
- **`UDP_SEGMENT`** must be exactly `CMSG_LEN(sizeof(__u16))` (`udp.c:1223-1226`). `UDP_GRO` delivers an `int` (`include/linux/udp.h:192`).
- **Windows ECN on send:** "Your application isn't allowed to specify the Congestion Encountered (CE) code point when sending datagrams. The send will return with error WSAEINVAL." (`winsock-ecn.md:18`).
- **OpenBSD `append(descriptors:)`:** OpenBSD `AF_UNIX` accepts exactly one control message, of type `SCM_RIGHTS`, per send. A second rights message or any other cmsg is `EINVAL` (`uipc_usrreq.c:1226-1231`). System doesn't merge rights messages: pass every descriptor in one `append(descriptors:)` call.
What the doc comments state (System's own behavior, and the descriptor pitfalls):
- **Peeked rights.** `receiveMessage` records in the buffer whether `.peek` was passed. After a peek, Darwin delivers zeroed payloads and FreeBSD delivers kernel pointers instead of descriptors (12.8), so on those platforms `descriptors` returns `nil` and `closeReceivedDescriptors()` skips rights messages. A Linux peek delivers real duplicates, which must be closed like any received descriptor; OpenBSD omits the message. Contents written through `withUnsafeUninitializedCapacity` carry no record: the caller is responsible for them.
- **Descriptors only on the owning buffer (Settled).** The owning buffer records whether `.peek` was passed; `UnsafeAncillaryMessages` can't know, and closing the numbers a Darwin or FreeBSD peek delivers closes unrelated descriptors (standard input, or whatever a kernel pointer's low bits name). So the view gives raw bytes for rights messages, as the January draft did for every message. Alternatives considered: the decoder on the view, documented as the caller's responsibility; the decoder on the view with a required `peeked:` argument, which can be added later.
- **One owner per descriptor.** `descriptors` returns plain numbers. `closeReceivedDescriptors()` removes the rights messages it closed, so calling it again closes nothing. Copies of a buffer share the numbers: close through one copy only, and don't call `closeReceivedDescriptors()` after adopting numbers from `descriptors`.

**Deferred: credentials** (Settled) (`SCM_CREDENTIALS` on Linux, `SCM_CREDS`/`SCM_CREDS2` on FreeBSD). Raw access still works through `AncillaryMessageType(level:rawValue:)`. Linux needs `SO_PASSCRED` and a `struct ucred` that glibc hides behind `__USE_GNU`; FreeBSD has two schemes; Darwin hides `struct cmsgcred`; OpenBSD has none. §10's peer credentials cover the common need.

### 12.6 Windows

**Ships with P4 (Settled):**

| API | Windows call | Notes |
|---|---|---|
| `sendMessage` (all forms) | `WSASendMsg` (exported from Ws2_32.dll; linked directly) | `SOCK_DGRAM` and `SOCK_RAW` only. Flags may only be `doNotRoute` or `outOfBand` (Winsock also accepts `MSG_PARTIAL`, a known constant not included, 12.10); others fail with `.notSupportedOnSocket` (`WSAEOPNOTSUPP`) |
| `receiveMessage` (all forms) | `WSARecvMsg` (extension pointer) | `SOCK_DGRAM` and `SOCK_RAW` only. The only input flag is `peek`. Output flags: `dataTruncated`, `controlTruncated`, plus `MSG_BCAST`/`MSG_MCAST` bits (no members) |
| `send(buffers:)`, `receive(intoBuffers:)` | `WSASend`/`WSASendTo`/`WSARecv`/`WSARecvFrom` | any socket type |
| `AncillaryMessageBuffer`, `UnsafeAncillaryMessages`, `UnsafeMutableAncillaryMessages` | `WSACMSGHDR` layout (12.4) | |
| `ipv4PacketInfo`, `ipv6PacketInfo`, `explicitCongestionNotification`, `udpReceivedSegmentSize`, `typeOfService`, `trafficClass` | `IP_PKTINFO`, `IPV6_PKTINFO`, `IP_ECN`/`IPV6_ECN`, `UDP_COALESCED_INFO`, `IP_TOS` (via `IP_RECVTOS`), `IPV6_TCLASS` (via `IPV6_RECVTCLASS`) | |
| `appendIPv4SourceAddress`, `appendIPv6PacketInfo`, `appendExplicitCongestionNotification` | `IP_PKTINFO` (`IN_PKTINFO`), `IPV6_PKTINFO`, `IP_ECN`/`IPV6_ECN` | send control data per the WSAMSG remarks |

**Lags or never ships:**

| API | Status | Reason |
|---|---|---|
| `rights`, `append(descriptors:)`, `descriptors`, `closeReceivedDescriptors` | unavailable | Windows has no `SCM_RIGHTS` (absent from windows-sys and mingw). `WSADuplicateSocket` is the analog: a future direction |
| `appendTypeOfService`, `appendTrafficClass` | unavailable | the documented Windows control data for send is `IP_ECN`/`IPV6_ECN` (WSAMSG remarks table); `IP_TOS` is "do not use" (Microsoft's IPPROTO_IP table, `ipproto-ip-socket-options.md`, the `IP_TOS` row) |
| per-message segmentation on send | unavailable | Windows documents `UDP_SEND_MSG_SIZE` only as a socket option, and it is a known constant not included (§3) |
| `sendMessages`/`receiveMessages` | unavailable | no batch call |
| the timestamp counter (`SO_TIMESTAMP` message, 0x300A) | future direction (Settled) | see below |
| messages on `AF_UNIX` | n/a | §2: no ancillary data on Windows `AF_UNIX` (not re-verified here) |

**Windows timestamp counter: future direction (Settled).** Windows delivers receive timestamps as an `SO_TIMESTAMP` (0x300A) control message carrying a `UINT64` counter, enabled by the `SIO_TIMESTAMPING` `WSAIoctl` code. Pitch 4 has no `AncillaryMessageType` member or decoder for it. Raw access still works through `AncillaryMessageType(level:rawValue:)`. A future direction: a `timestampCounter` decoder, together with a way to enable it through System. Alternatives considered: shipping `AncillaryMessageType.timestampCounter` and a `timestampCounter: UInt64?` decoder now, enabled through WinSDK's `WSAIoctl`. Not chosen, because it is not simple and high-confidence enough to include:
  - enabling it needs `WSAIoctl` with `SIO_TIMESTAMPING`, which System doesn't wrap;
  - the counter's unit depends on whether it is `QueryPerformanceCounter` time or the network adapter's clock;
  - no surveyed package reads it.

Adding it later is additive.

Behavior (verified unless marked):
- **Datagram and raw only, for both calls.** "The **WSARecvMsg** function can only be used with datagrams and raw sockets" (`nc-mswsock-lpfn_wsarecvmsg.md:170`). `WSASendMsg` says the same (`nf-winsock2-wsasendmsg.md:330`).
- **`WSASendMsg` is exported, but its doc page disagrees with itself.** The requirements list Ws2_32.dll and Ws2_32.lib (`nf-winsock2-wsasendmsg.md:25-26`), mingw declares it (`winsock2.h:1251`), and windows-sys links it from `ws2_32.dll` (`WinSock/mod.rs:151`). The remarks on the same page say the pointer "must be obtained at run time" with `SIO_GET_EXTENSION_FUNCTION_POINTER` and `WSAID_WSASENDMSG` (`:333-337`; GUID `a441e712-754f-43ca-84a7-0dee44cf606d`, mingw `mswsock.h:239`). NIO follows the remarks (`BSDSocketAPIWindows.swift:367-398`, swift-nio `b440f7b`); its comment that Winsock doesn't export `WSASendMsg` is contradicted by ws2_32's import library (mingw `ws2_32.def.in:86`) and windows-sys. System links it directly. A call to the export still reaches the socket's own provider: `SIO_BSP_HANDLE` exists so that "the provider intercept the WSASendMsg function" (`winsock-ioctls.md:136`), and the Provider-Specific Extension Mechanism page lists `WSASendMsg` among the extension functions "exported from Ws2_32.dll". If a provider turns out to need the run-time lookup, System looks up `WSAID_WSASENDMSG` per call, like `WSARecvMsg`; the API doesn't change.
- **`WSARecvMsg`** comes from `WSAIoctl(SIO_GET_EXTENSION_FUNCTION_POINTER, WSAID_WSARECVMSG)` (GUID `f689d7c8-6f1f-436b-8a53-e54fe351c322`; mingw `mswsock.h:212`; windows-sys `WSAID_WSARECVMSG`). The pointer belongs to "the associated service provider" (`winsock-ioctls.md:191`).
  - **Per call (Settled 2026-12-03, Michael; was once per process):** `receiveMessage` looks it up on every call, on the socket it reads, and keeps nothing; a failed lookup throws its `SocketError`. No internal state, so no exception to the emission rule. The pitch has a discussion section, "Looking up `WSARecvMsg`", and flags the wider question (whether a library can keep extension pointers at all) as open; Michael will raise it separately.
  - Why not cache: the pointer belongs to the socket's provider and is called "directly without passing through the Ws2_32.dll" (Provider-Specific Extension Mechanism). quinn-udp's once-per-process pointer, looked up on an `AF_INET` helper socket, crashed Firefox in a startup loop with the `SC2WSP.dll` layered provider installed (Mozilla bug 2068899; fixed by quinn commit `5c138a84`, "resolve WSARecvMsg per socket", in quinn-udp 0.6.2). Per (family, type, protocol), as .NET does, is unsound for adopted sockets and needs a `getsockopt` per call to learn the key. Per socket needs storage `SocketDescriptor` doesn't have, and a handle-keyed table breaks on handle reuse.
  - Who does what (verified in source): swift-nio per call (`BSDSocketAPIWindows.swift:168-173, 310-337`); quinn-udp per socket since 0.6.2; .NET per triple (`DynamicWinsockMethods.cs`); Go (`loadWSASendRecvMsg`, `connectExFunc`), msquic (`datapath_winuser.c:404`) and CPython (`overlapped.c:192`) per process on an `AF_INET` helper socket.
  - Cost of the per-call `WSAIoctl`: unmeasured. Full research: project doc `claude/sockets-wsarecvmsg-cache-research.md`.
- **Flags in.** `WSARecvMsg` takes its input flags in `WSAMSG.dwFlags`, not as a parameter. The only one is `MSG_PEEK`, which is "valid only for non-overlapped sockets" (`nc-mswsock-lpfn_wsarecvmsg.md:218-230`). System's sockets are overlapped (§8), but a call with `lpOverlapped` and `lpCompletionRoutine` both `NULL` "is treated as a non-overlapped socket" (same page, remarks). So `peek` should work. Unverified on a running system. **Kept (Settled 2026-12-09, Michael)**, with a note in the pitch that it needs testing on Windows; more research or a Windows run is still wanted. Alternatives: keep the TODO until tested; throw `.notSupportedOnSocket` for `peek` on Windows.
- **Truncation is an error on Windows.** If the datagram or the control data is truncated, the call fails with `WSAEMSGSIZE`, and "it is up to the application to determine what was truncated by checking for MSG_TRUNC and/or MSG_CTRUNC" (`ns-ws2def-wsamsg.md:175-176`).
  - `receiveMessage` turns `WSAEMSGSIZE` into a normal `ReceivedMessage` whose flags include `.dataTruncated` and/or `.controlTruncated`, matching Unix and §2's note. That makes these the only Windows calls where `WSAEMSGSIZE` is not thrown.
  - Unverified: whether `lpdwNumberOfBytesRecvd` is set when the call fails with `WSAEMSGSIZE`. Design (Proposed 2026-12-09): System sets the count to 0 before the call and advances by what Winsock reports (at most the free capacity), which is memory-safe whether or not it's set. Evidence it is set: socket2's Windows CI asserts the truncated count from `WSARecv`/`WSARecvFrom` (`recv_vectored_truncated`, `recv_from_vectored_truncated`); .NET's synchronous `ReceiveMessageFrom` returns `WSARecvMsg`'s count on `MessageSize` (`Socket.cs`), untested on Windows. Alternatives considered: throwing `.messageTooLong`, as `receive` does (not chosen: drops the datagram); zero-filling the free capacity and advancing by all of it (not chosen: wrong length when only control data is truncated).
  - `receive(intoBuffers:)` (`WSARecv`) keeps throwing, as `receive` does (Appendix B).
- **`WSAMSG` doc vs header.** The WSAMSG page shows `UINT cmsg_len` (`ns-ws2def-wsamsg.md:199`), but the header and metadata use `SIZE_T`. The layout follows the header.
- **Startup:** like every Winsock call, these run §5's once-guard first. On a socket System opened, Winsock is already started, so it does nothing.

### 12.7 Batches: `sendmmsg`/`recvmmsg` [layer 1]

```swift
// Linux (glibc, musl), Android, FreeBSD, OpenBSD
@unsafe func sendMessages(_ messages: UnsafeMutableBufferPointer<CInterop.MMsgHdr>,
                          flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
@unsafe func receiveMessages(_ messages: UnsafeMutableBufferPointer<CInterop.MMsgHdr>,
                             flags: MessageFlags = [], retryOnInterrupt: Bool = true) throws(SocketError) -> Int
    // Returns the number of messages; each one's msg_len is set. An empty buffer returns 0 without a call.
    // An error after the first message ends the call short. Linux recvmmsg stores it (except EAGAIN) as the socket's pending error, so the next call or SO_ERROR reports it; elsewhere it is dropped and recurs only if the next call hits it again.
    // No timeout parameter: recvmmsg checks its timeout only after each datagram arrives
    // (net/socket.c:3090-3100), so it can't bound the wait for the first one (FreeBSD's libc does the opposite: it bounds only the first). Use MSG_WAITFORONE (.waitForOne, an addition listed in 12.10),
    // a receive timeout, or a non-blocking socket.
```

| Platform | Availability | Mechanism | `msg_len` type | Count type | Source |
|---|---|---|---|---|---|
| Linux, Android | yes | syscalls; `sendmmsg` clamps the count to `UIO_MAXIOV` (1024), `recvmmsg` doesn't (bionic: in the base `LIBC` version with no `__INTRODUCED_IN`, so available at every supported API level) | `unsigned int` | `unsigned int` | `include/linux/socket.h:108-111`; `net/socket.c:2827-2828`; bionic `socket.h:92-94, 288-290` |
| musl | yes | on 64-bit, `sendmmsg` loops over `sendmsg` and clamps the count to `IOV_MAX`; on 32-bit, and for `recvmmsg` everywhere, it's the syscall | `unsigned int` | `unsigned int` (flags `unsigned int`) | `sys/socket.h:63-71`; `src/network/sendmmsg.c:7-28` |
| FreeBSD | yes (FreeBSD 11.0+) | **libc loop** over `sendmsg`/`recvmsg`, not a syscall | **`ssize_t`** | `size_t` | `socket.h:680-682, 722-731`; `lib/libsys/sendmmsg.c`; `send.2`/`recv.2` HISTORY |
| OpenBSD | yes (OpenBSD 7.2+) | syscalls 116/117 | `unsigned int` | `unsigned int` | `socket.h:499-502, 583-588`; `syscalls.master:244-247`; `send.2`/`recv.2` HISTORY |
| Darwin | **unavailable** | `sendmsg_x`/`recvmsg_x` exist (syscalls 480/481) but are declared only in the private `socket_private.h` | | | `syscalls.master:735-736`; `socket_private.h:397-414` |
| Windows | unavailable | no such call | | | |

- **`CInterop.MMsgHdr` is System's own layout-equivalent struct** (`{ msghdr, msg_len }`, with `msg_len` typed per platform). glibc declares `struct mmsghdr` and both functions only under `__USE_GNU` (`socket/sys/socket.h:88-90, 195, 235`), so Swift's Glibc module can't see them. That's NIO's SR-6772 workaround (`CNIOLinux.h:81-99`). The implementation calls them through System's C shim.
- **Batches are unavailable on Darwin and Windows rather than emulated** (Settled): emulation would hide the per-message system call the batch exists to avoid, and Darwin's batch calls are private.

### 12.8 Per-platform behavior

Verified against kernel sources (cited per row).

**Descriptors and truncation.** What happens to passed descriptors when the control buffer is too small:

| Platform | Behavior | Source |
|---|---|---|
| Darwin | **Leaks.** Every passed descriptor is installed in the receiver's table before the copy-out. The copy-out then truncates and sets `MSG_CTRUNC`, so descriptors that didn't fit stay open with no number visible to the caller. A partially copied message keeps its full `cmsg_len` | `uipc_socket.c:3040-3070` (externalize first); `uipc_syscalls.c:2028-2110` (`copyout_control`) |
| Linux | installs only the descriptors that fit, releases the rest, sets `MSG_CTRUNC`, and writes a `cmsg_len` that covers what it installed | `scm.c:391-439` |
| FreeBSD | copies whole control mbufs while they fit; for the rest, sets `MSG_CTRUNC` and **closes** the descriptors (`m_dispose_extcontrolm`) | `uipc_syscalls.c:1010-1021, 1538-1580` |
| OpenBSD | if the space can't hold every descriptor, externalizing fails with `EMSGSIZE` and the descriptors are discarded | `uipc_usrreq.c:1060-1068, 1199-1206`; `uipc_socket.c:1026-1033` |

**Receiving with no control buffer.** Darwin still installs every passed descriptor, then frees the message, so all of them leak (xnu `uipc_syscalls.c:2223`, NULL `controlp`; `uipc_socket.c:3049-3070`, externalize runs whatever `controlp` is, then `m_free`). This covers every receive that passes no control buffer: plain `receive`/`recv`/`read`, `receive(intoBuffers:)`, `receiveMessage` without `ancillary:`, and `receiveMessage` with a zero-capacity buffer, which passes NULL. Linux sets `MSG_CTRUNC` and releases them (`scm.c:549-555`). FreeBSD and OpenBSD dispose of them (FreeBSD `uipc_usrreq.c:3820-3823`; OpenBSD `uipc_socket.c:1035-1043`).

The doc for `space(forDescriptorCount:)` must say to reserve for the most descriptors a peer may send. On `.controlTruncated`, call `closeReceivedDescriptors()`. On Darwin that still can't reach the descriptors that didn't fit, and received descriptors arrive without close-on-exec, because Darwin has no `MSG_CMSG_CLOEXEC` (through xnu-12377.121.6, macOS 26). System documents both; it adds no workaround before the separate file-control effort.

**Other receive behavior:**

| Behavior | Darwin | Linux, Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|
| `MSG_PEEK` with `SCM_RIGHTS` | descriptors not created; the payload is zeroed (`uipc_socket.c:2936-2948`) | **duplicates the descriptors** into the receiver ("clone fds", `af_unix.c:2647-2660, 3093-3095`) | descriptors not created; the message is copied un-externalized, so its payload holds kernel pointers (8 bytes each on 64-bit), not `int`s (`uipc_usrreq.c:1690-1704, 2276-2284`) | the `SCM_RIGHTS` message is omitted (`uipc_socket.c:1010-1015`) | n/a |
| Close-on-exec for received descriptors | **no `MSG_CMSG_CLOEXEC`** (absent from `socket.h:612-641`): a race with fork and exec | `MSG_CMSG_CLOEXEC` (`scm.c:395`) | `MSG_CMSG_CLOEXEC`; `MSG_CMSG_CLOFORK` 15.0+ | `MSG_CMSG_CLOEXEC`; `MSG_CMSG_CLOFORK` 7.8+ (`uipc_usrreq.c:1150-1153`) | n/a |
| Most descriptors in one message | 254 (all send control is at most 1030 bytes on 64-bit; more is `EINVAL`, `uipc_syscalls.c:3292-3307`) | 253 (`SCM_MAX_FD`, `scm.h:18`; more is `EINVAL`, `scm.c:81-82`) | 254 on 64-bit (internalized as pointers; `CMSG_SPACE(8n) > MCLBYTES` is `EMSGSIZE`, `uipc_usrreq.c:4025-4038`) | one `SCM_RIGHTS` cmsg per send and nothing else (`EINVAL`); `E2BIG` past one mbuf cluster; `EMFILE` past `maxfiles / 10` in flight (`uipc_usrreq.c:1226-1251`) | n/a |
| Most `iovec`s | 1024 (`UIO_MAXIOV`, `uio.h:258`); **0 is also `EMSGSIZE`** (`uipc_syscalls.c:1541-1545, 2406-2410`) | 1024; more is `EMSGSIZE` (`socket.c:2630-2631`) | 1024 (`syslimits.h:63`) | 1024 (`syslimits.h:64`; `uipc_syscalls.c:586`) | not documented |
| Data truncated | `MSG_TRUNC`, truncated length | `MSG_TRUNC`; with it as an input flag, the full length (§13) | as Darwin | as Darwin | `WSAEMSGSIZE`, normalized (12.6) |

### 12.9 `CInterop` and members on C structs [layer 1]

```swift
extension CInterop {
  public typealias MsgHdr = msghdr          // Windows: WSAMSG
  public typealias CMsgHdr = cmsghdr        // Windows: WSACMSGHDR (January draft)
  public typealias IOVec = iovec            // Windows: WSABUF (different field order). MsgHdr's initializer and
                                            // `buffers` member take it, for callers who fill a MsgHdr for the header-level forms (12.1)
  public typealias MMsgHdr = /* System's own struct */  // Linux, Android, FreeBSD, OpenBSD only
}

// Swift-named members on the C structs (no view type covers these headers)
extension CInterop.CMsgHdr {
  public var length: Int { get set }                     // cmsg_len, normalized
  public var type: SocketDescriptor.AncillaryMessageType { get set }   // cmsg_level, cmsg_type
}
extension CInterop.MsgHdr {
  /// Every field set; everything else, including musl's padding, zero.
  @unsafe public init(name: UnsafeMutableRawPointer?, nameLength: CInterop.SocketLength,
                      buffers: UnsafeMutablePointer<CInterop.IOVec>?, bufferCount: Int,
                      ancillary: UnsafeMutableRawBufferPointer?,
                      flags: SocketDescriptor.MessageFlags = [])
  @unsafe public var name: UnsafeMutableRawPointer? { get set }               // msg_name; Windows: name
  public var nameLength: CInterop.SocketLength { get set }                     // msg_namelen; Windows: namelen
  @unsafe public var buffers: UnsafeMutablePointer<CInterop.IOVec>? { get set } // msg_iov; Windows: lpBuffers
  public var bufferCount: Int { get set }                                      // msg_iovlen; Windows: dwBufferCount
  @unsafe public var ancillary: UnsafeMutableRawBufferPointer? { get set }     // msg_control + msg_controllen; Windows: Control
  public var flags: SocketDescriptor.MessageFlags { get set }   // msg_flags / dwFlags
  public var ancillaryByteCount: Int { get set }               // msg_controllen / Control.len
}
extension CInterop.IOVec {
  @unsafe public init(_ buffer: UnsafeMutableRawBufferPointer)   // iov_base/iov_len; Windows WSABUF (precondition: count <= UInt32.max)
  @unsafe public var buffer: UnsafeMutableRawBufferPointer { get set }
}
extension CInterop.MMsgHdr {   // Linux, Android, FreeBSD, OpenBSD
  public init(header: CInterop.MsgHdr)          // length 0
  public var header: CInterop.MsgHdr { get set } // msg_hdr
  public var length: Int { get set }             // msg_len: unsigned int, or ssize_t on FreeBSD
}
```

**Header members (Proposed):** NIO builds `msghdr` by hand in four places and keeps a Windows shim that renames `WSAMSG` fields. It builds with `MemberImportVisibility` (SE-0444), under which a typealias such as `CInterop.MsgHdr` names the type but its C fields need the C module's import (tested with Swift 6.1.3). This one gap is 85 of the 97 NIO references the additions move (from a mapping of swift-nio's socket code onto this spec). Pointer-typed members are `@unsafe` (Notation, rules 1 and 5). An all-null header is `MsgHdr(name: nil, nameLength: 0, buffers: nil, bufferCount: 0, ancillary: nil)`. Alternatives considered: leaving them out, so callers keep a C import or their own shims (not chosen: `MemberImportVisibility` is on in NIO).

System never redeclares `init()` on a C struct: a file that imports both System and the C module would get an ambiguous `init()` (swift-nio mapping, tested with Swift 6.1.3 under `MemberImportVisibility`). Zero values come from labeled initializers or static properties.

### 12.10 Additions this section needs elsewhere [P1 v2] (declared in pitch 1 v2; Settled)

Only §12's typed decoders need these, and no surveyed package uses them (NIO uses none), so they meet the constants guideline only if System's own typed API counts as the adopter (Settled with the pitch 4 design). Pitch 1 v2 declares them (Settled).

`SO_TIMESTAMPNS` (Linux 35 / 64, `asm-generic/socket.h:110, 114, 164, 171`) is left out (Proposed): no surveyed package uses it, and the typed API doesn't need it. The `rawTimestamp` decoder still reads `SCM_TIMESTAMPNS` when a caller enables the option through §9's raw form.

| Section | Member | C | Availability | Reason |
|---|---|---|---|---|
| §2 `MessageFlags` | `waitForOne` | `MSG_WAITFORONE` | Linux and Android 0x10000 (kernel `include/linux/socket.h:336`; glibc `bits/socket.h:245`, musl `sys/socket.h:346`, bionic `sys/socket.h:236`), FreeBSD 0x80000 (`socket.h:480`), OpenBSD 0x1000 (`socket.h:518`) | the only way to make a blocking `recvmmsg` return after the first datagram |
| §3 `IPOption` | `receiveDestinationAddress` | `IP_RECVDSTADDR` | Darwin 7, FreeBSD 7, OpenBSD 7 | the only IPv4 packet-info path on FreeBSD and OpenBSD |
| §3 `IPOption` | `receiveInterface` | `IP_RECVIF` | Darwin 20, FreeBSD 20, OpenBSD 30 | as above; not on Windows (see below) |
| §3 `IPOption` | `receiveExplicitCongestionNotification` | `IP_RECVECN` | Windows 50 (windows-sys; `ipproto-ip-socket-options.md:43`) | Windows's documented ECN receive path (NIO's ECN feature) |
| §3 `IPv6Option` | `receiveExplicitCongestionNotification` | `IPV6_RECVECN` | Windows 50 (`ipproto-ipv6-socket-options.md:41`) | as above |

**`receiveInterface` on Windows (Settled):** unavailable. Windows documents the option (24) but not its control message, and reports the interface through `receivePacketInfo`'s `IN_PKTINFO`.

Known constants not included: `MSG_DONTWAIT`, `MSG_ERRQUEUE`, `MSG_ZEROCOPY`, `MSG_CONFIRM`, `MSG_MORE` (Linux; Windows also defines `MSG_ERRQUEUE`); `MSG_BCAST`, `MSG_MCAST`, `MSG_PARTIAL`, `MSG_PUSH_IMMEDIATE`, `MSG_INTERRUPT` (Windows); `SCM_CREDENTIALS`, `SCM_SECURITY`, `SCM_PIDFD`, `SO_PASSCRED`, `SO_PASSRIGHTS`, `SO_RIGHTS_NOTRUNC` (85; in today's mainline, the release isn't checked), `SO_TIMESTAMPNS` (Linux); `SCM_CREDS`, `SCM_CREDS2`, `SCM_BINTIME`, `SCM_REALTIME`, `SCM_MONOTONIC`, `SCM_TIME_INFO`, `IP_ORIGDSTADDR`, `IP_FLOWID`, `SO_PASSRIGHTS` (0x40000; rights are dropped when it's cleared, `uipc_usrreq.c:3820-3823`) (FreeBSD); `SCM_TIMESTAMP_MONOTONIC`, `SCM_TIMESTAMP_CONTINUOUS` (private, `socket_private.h:573`), `IP_RECVTTL` (Darwin); `IPV6_HOPLIMIT`, `IP_TTL` cmsgs; `IP_ORIGINAL_ARRIVAL_IF`, `SO_TIMESTAMP_ID`, `WSAID_WSASENDMSG` (Windows).

### 12.11 Availability summary

| Member | Darwin | glibc | Musl | Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|---|---|
| `sendMessage`, `receiveMessage` | Y | Y | Y | Y | Y | Y | Y (datagram and raw only) |
| `send(buffers:)`, `receive(intoBuffers:)` | Y | Y | Y | Y | Y | Y | Y |
| `AncillaryMessageBuffer`, `UnsafeAncillaryMessages`, `UnsafeMutableAncillaryMessages`, `ReceivedMessage` | Y | Y | Y | Y | Y | Y | Y |
| `sendMessages`, `receiveMessages`, `CInterop.MMsgHdr` | -- | Y | Y | Y | Y | Y | -- |
| rights (typed) | Y | Y | Y | Y | Y | Y | -- |
| `ipv4PacketInfo` (message) | Y | Y | Y | Y | Y | Y | Y |
| `ipv4ReceivedDestinationAddress`, `ipv4ReceivedInterfaceIndex` | Y | Y | Y | Y | Y | Y | Y |
| `ipv4PacketInfo` (buffer), `appendIPv4SourceAddress` | Y | Y | Y | Y | Y | Y | Y |
| `ipv6PacketInfo`, `appendIPv6PacketInfo` | Y | Y | Y | Y | Y | Y | Y |
| `typeOfService` | Y | Y | Y | Y | Y | Y | Y |
| `appendTypeOfService` | Y | Y | Y | Y | Y | -- | -- |
| `trafficClass` | Y | Y | Y | Y | Y | Y | Y |
| `appendTrafficClass` | Y | Y | Y | Y | Y | Y | -- |
| `explicitCongestionNotification`, `appendExplicitCongestionNotification` | Y | Y | Y | Y | Y | IPv6 only | Y (enabled by the 12.10 addition `IP_RECVECN`/`IPV6_RECVECN`) |
| `rawTimestamp` | Y | Y | Y | Y | Y | Y | -- |
| `appendUDPSegmentSize` | -- | Y | Y | Y | -- | -- | -- |
| `udpReceivedSegmentSize` | Y | Y | Y | Y | Y | Y | Y (enabled by `UDP_RECV_MAX_COALESCED_SIZE`, a known constant not included in §3: via §9's raw form) |

### 12.12 Errors (extends Appendix B)

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| `sendMessage` | as `send`, plus: `EMSGSIZE` (over `IOV_MAX` iovecs); `EINVAL` (malformed control, wrong payload size, or Linux over 253 descriptors); FreeBSD `EMSGSIZE` (over 254 descriptors on 64-bit, `uipc_usrreq.c:4036-4038`); `EBADF` (a bad descriptor in rights); Linux `ETOOMANYREFS` (too many in-flight descriptors, `af_unix.c:1944`); `ENXIO` (Darwin pktinfo with an unknown interface, `udp_usrreq.c:1519-1530`); Darwin `EINVAL` (control over 1030 bytes on 64-bit, or non-NULL control shorter than a `cmsghdr`, `uipc_syscalls.c:1340-1344, 3288-3307`) and `EMSGSIZE` (zero iovecs, `uipc_syscalls.c:1541-1545`); musl 64-bit `ENOMEM` (`msg_controllen` over `sizeof chbuf`, 1056 bytes, because musl copies control onto the stack to zero the padding, `src/network/sendmsg.c:13-23`); OpenBSD `AF_UNIX` `EINVAL` (a second control message, or one that isn't `SCM_RIGHTS`), `E2BIG` (past one mbuf cluster) and `EMFILE` (past `maxfiles / 10` in flight) (`uipc_usrreq.c:1226-1251`) | `WSAEOPNOTSUPP` (bad flags; a stream socket), `WSAEMSGSIZE`, `WSAEFAULT`, `WSAEINVAL`, `WSAEWOULDBLOCK`, `WSAECONNRESET`, `WSAENETRESET` |
| `receiveMessage` | as `receive`; OpenBSD `EMSGSIZE` when passed descriptors don't fit | `WSAEOPNOTSUPP` (`MSG_PEEK` on a non-datagram socket), `WSAEINVAL` (not bound), `WSAECONNRESET`, `WSAENETRESET`, `WSAEWOULDBLOCK`, `WSAETIMEDOUT`; `WSAEMSGSIZE` becomes flags (12.6) |
| `sendMessages`, `receiveMessages` | as above, per message; an error after the first message ends the call short. Linux (`net/socket.c:2876-2878, 3113-3127`) and OpenBSD (`sys_recvmmsg`, `so->so_error = error`) `recvmmsg` keep it (except `EAGAIN`) as the socket's pending error. FreeBSD's library `recvmmsg` and every `sendmmsg` drop it, and it recurs only if the next call hits it again | n/a |

---

## 13. Per-platform behavior

Verified against kernel sources and Microsoft's docs.

| Behavior | Darwin | Linux, Android | FreeBSD | OpenBSD | Windows |
|---|---|---|---|---|---|
| `accept` inherits the listener's mode | yes: all file status flags | no | yes: non-blocking and async | yes: non-blocking only | yes ("same properties") |
| `accept4(…, 0)` | n/a | blocking | blocking | blocking | n/a |
| Non-blocking `connect` | `.nowInProgress` | `.nowInProgress`; `AF_UNIX` to a full backlog gives `.wouldBlock` | `.nowInProgress` | `.nowInProgress` | `.wouldBlock`; `select` reports failure in exceptfds |
| Finishing a connect | wait for writability, then read `SO_ERROR` | same | same | same | same, but a failure shows in exceptfds |
| Broken connection on send | `.brokenPipe`; before macOS 11 and iOS 14, `SIGPIPE` unless `noSigPipe` is set | `.connectionReset` if the peer reset the connection and that hasn't been reported yet (`sk_stream_error`, `net/core/stream.c:193-200`), otherwise `.brokenPipe` | `.brokenPipe` | `.brokenPipe` | `.connectionReset`, `.connectionAbort`, `.networkReset` or `.socketShutdown`; no signal |
| `close` and `EINTR` | possible while lingering; the descriptor is released anyway. If the signal handler has `SA_RESTART`, the sleep returns `ERESTART` (xnu `kern_synch.c:224-228`), `close` doesn't convert it, and the restarted `close` throws `EBADF` (the descriptor was released first, `kern_descrip.c:1778`) | never | possible while lingering; the descriptor is released anyway; `ERESTART` becomes `EINTR` (`kern_descrip.c:1422-1428`) | as Darwin (`kern_descrip.c:759-762`, `kern_synch.c:490-493`) | non-blocking with linger: `.wouldBlock` and the handle stays open, so call `closesocket` again |
| `connect` under `SA_RESTART` | never restarted | restarted, unless `SO_SNDTIMEO` is set | never restarted | never restarted | n/a |
| `accept`, `send`, `recv` under `SA_RESTART` | restarted | restarted, unless `SO_RCVTIMEO`/`SO_SNDTIMEO` is set (then `EINTR`) | restarted | restarted | n/a |
| Datagram larger than the buffer | truncated silently; `receiveMessage` reports `.dataTruncated` (§12) | same; with `MSG_TRUNC` as an input flag, returns the full length | same as Linux (`uipc_socket.c` `report_real_len`; `recv.2`) | same as Darwin | buffer filled, then `WSAEMSGSIZE` |
| `SO_ERROR` read | clears the error | clears | clears | clears | clears the socket's error; this per-socket error is separate from `WSAGetLastError`'s per-thread value, and a later successful call doesn't clear it (`nf-winsock-getsockopt.md`, SO_ERROR remark) |
| Unbound `listen` / `getsockname` | autobinds; wildcard | autobinds; wildcard | as Darwin | as Darwin | `WSAEINVAL` for both |
| UDP receive after ICMP port unreachable | connected sockets only: `.connectionRefused` | same | same | same | `.connectionReset`, connected or not |

**A second `connect` while one is in progress:**

What a second `connect` on the same socket returns:

| Platform | still in progress, blocking socket | still in progress, non-blocking socket | after the connection completes | Source |
|---|---|---|---|---|
| Linux | blocks again until done (0 or error) | `EALREADY` | `0` the first time, then `EISCONN` | `net/ipv4/af_inet.c:663-672,699-716` |
| Darwin | `EISCONN` (from `soconnectlock`) | `EALREADY` | `EISCONN` | `uipc_syscalls.c:1023-1025`; `uipc_socket.c:1541-1544` |
| FreeBSD | `EALREADY` | `EALREADY` | `EISCONN` | `uipc_syscalls.c:508` (`kern_connectat`, FreeBSD HEAD) |
| OpenBSD | `EALREADY` | `EALREADY` | `EISCONN` | `uipc_syscalls.c:416-418` |
| Windows | n/a | `WSAEALREADY`; the docs say to treat `WSAEINVAL` and `WSAEWOULDBLOCK` the same way | `WSAEISCONN` | sdk-api `nf-winsock2-connect.md:99-104` |

The settled "no `retryOnInterrupt`" on `connect` follows from this table: a retry gets a different result on each platform. The way to finish an interrupted or non-blocking connect is to wait for writability and read `SO_ERROR`. On Windows, `select` reports a failed connect in exceptfds, not writefds, and after `WSAECONNREFUSED`, `WSAENETUNREACH` or `WSAETIMEDOUT` the application may call `connect` again on the same socket.

**SIGPIPE mechanisms (behind §8's `SIGPIPE` rule):**

| Platform | `MSG_NOSIGNAL` | `SO_NOSIGPIPE` | Other |
|---|---|---|---|
| Darwin | macOS 11+ | yes | `fcntl(F_SETNOSIGPIPE / F_GETNOSIGPIPE)` (73/74) sets the same `SO_NOSIGPIPE` (`bsd/sys/fcntl.h:337-338`; `bsd/kern/kern_descrip.c:2944-2975`) |
| Linux, Android | yes (`include/linux/socket.h:334`; bionic `sys/socket.h:234`) | no | `SIGPIPE` is raised in `sk_stream_error` unless `MSG_NOSIGNAL` is set (`net/core/stream.c:193-194`) |
| FreeBSD | yes (`sys/sys/socket.h:476`) | yes | checked together in `sosend` (`uipc_socket.c:2688-2689`) |
| OpenBSD | yes (`sys/sys/socket.h:516`) | **no** | no per-socket mechanism: only `MSG_NOSIGNAL` per call (`uipc_syscalls.c:790`), or ignoring the signal process-wide |
| Windows | n/a | n/a | no signal |

POSIX also says EPIPE "shall still be returned" when `MSG_NOSIGNAL` suppresses the signal.

## 14. Out of scope

Separate efforts:
- `IORing` socket requests;
- file control (`fcntl`);
- ownership.

Not planned for now:
- readiness polling, and with it a helper that finishes a connect in progress;
- vsock and Hyper-V addresses;
- `TCP_INFO`-style typed structs;
- `sendfile`/`TransmitFile`;
- overlapped I/O (AcceptEx, ConnectEx);
- WASI;
- the January draft's future directions: async/await, an `InputSpan` send, `SO_BINDTODEVICE`, `AF_NETLINK`, `IPPROTO_ICMPV6`/`IPPROTO_SCTP`;
- the descriptor protocol from the forum thread: severable, and future work;
- string literals for IP addresses (future direction, §6.7): the January draft's design, accepting only numeric IPv6 zones;
- the Windows timestamp counter (future direction, 12.6).

## 15. Departures from the January draft

The proposals record the ones reviewers need in Alternatives considered.

1. [P3] **`open`:** loses `retryOnInterrupt`, because POSIX `socket()` lists no `EINTR`. Gains `options:`.
2. [P3] **`accept(options:)`:** new (`accept4`); available wherever the OS has `accept4` (§8).
3. [P5] **`setNoDelay(_:)` and `setReuseAddress(_:)`:** replaced by §9's `Bool` overloads.
4. [P1] **`SocketOption.dontRoute`:** renamed `doNotRoute`, to match `MessageFlags.doNotRoute`.
5. [P5] **Raw generic `getOption<T>(_ level:, _ option: CInt) -> T`:** becomes the bytes-based raw form plus the typed per-level calls.
6. [P5] **`getSocketOption -> CInt`:** becomes the `Bool`, integer and bytes forms (§9); there are no generic forms over arbitrary `T`.
7. [P5] **Platform details in the January draft's doc comments:** dropped (see Guidelines, "Doc comments"). Some were also wrong:
   - `TCP_KEEPALIVE` is in seconds on Darwin, not milliseconds.
   - `TCP_KEEPINTVL`/`TCP_KEEPCNT` exist on Darwin.
   - `SO_REUSEADDR` doesn't allow two listeners on the BSDs.
   - `SO_REUSEPORT` does have a same-user rule on BSD.
8. [P1] **`MessageFlags.none`:** dropped (`[]` instead), following released System.
9. [P2] **`SocketAddress.Unix`:** stores `FilePath`, not `String` (released System preferred over the January draft; see Guidelines).
10. [P2] **`IPv4`/`IPv6`:** gain `Address` host types, a settable `port` and `rawValue`.
11. [P2] **`addressString`:** becomes `address.description`, printed by System per RFC 5952.
12. [P2] **`ExpressibleByStringLiteral`:** deferred to a future direction (§6.7), with only numeric IPv6 zones.
13. [P2] **`AddressResolutionError`:** a typealias per platform (a struct with `rawValue`, `systemError` and named members on Unix), not a struct with a bare `code`/`message`; this follows released `Errno`'s `rawValue` shape.
14. [P2] **`resolve` and `reverseLookup`:** use `throws(AddressResolutionError)`.
15. [P2] **`ReverseLookupResult`:** fields are non-optional (the addresses rationale notes, section 1.10).
16. [P2] **Flag members:** unavailable where the platform rejects or ignores them (7.2).
17. [P2] **`withUnsafePointer`:** gets a mutable twin for in-place edits, and `init(unsafeUninitializedCapacity:)` fills a new address from a C call.
18. [P2] **New API:** `NetworkInterface` and the layer 2 `resolve(hostname:port:)`.
19. [P2] **`Unix.maxPathLength`:** 103 on Darwin and the BSDs and 107 on Linux, Android and Windows, not the January draft's 104 and 108. OpenBSD rejects a path that fills `sun_path`, and FreeBSD rejects one when the length counts the NUL, as System's lengths do.
20. [P4] **`AncillaryMessageBuffer.Message`:** `level: ProtocolID` and `type: Option` become one `type: AncillaryMessageType` (a level and type pair), because the January draft's single `Option` type is replaced by per-level option types (§3).
21. [P4] **Appending:** `appendMessage` takes an `AncillaryMessageType`; the closure form uses typed throws instead of `rethrows`; `removeAll()` gains `keepingCapacity:`.
22. [P4] **New API:** the message operations the January draft listed as a future direction (12.1, 12.2, 12.7), `UnsafeAncillaryMessages`, `ReceivedMessage`, and the typed decoders (12.5).
23. [P2] **`CInterop.SockLen`:** renamed `CInterop.SocketLength`, and the new `sa_family_t` alias is `CInterop.AddressFamily` (not `SAFamily`), following released `CInterop`'s descriptive scalar names.
24. [P3] **`getLocalAddress(into:)` and `getPeerAddress(into:)`:** become `localAddress()` and `peerAddress()`, returning values, as released System's `stat()` does (the released-System and getters guidelines).
25. [P5] **Multicast:** The January draft deferred it; this series includes it (§10).

---

## Appendix A. Winsock errors (windows-sys 0.61.2 metadata; values match the Windows SDK)

windows-rs main (0.100) moved these bindings; every windows-sys `mod.rs` line number in this spec is from 0.61.2.

| WSA code | Value | BSD errno | `Errno` member (swift-system main) | Note |
|---|---|---|---|---|
| `WSABASEERR` | 10000 | n/a | n/a | base value, not an error |
| `WSAEINTR` | 10004 | `EINTR` | `interrupted` | means `WSACancelBlockingCall`, not a signal. That function was removed in Winsock 2.2, and the 2.2 docs name no other source |
| `WSAEBADF` | 10009 | `EBADF` | `badFileDescriptor` | |
| `WSAEACCES` | 10013 | `EACCES` | `permissionDenied` | |
| `WSAEFAULT` | 10014 | `EFAULT` | `badAddress` | |
| `WSAEINVAL` | 10022 | `EINVAL` | `invalidArgument` | |
| `WSAEMFILE` | 10024 | `EMFILE` | `tooManyOpenFiles` | |
| `WSAEWOULDBLOCK` | 10035 | `EWOULDBLOCK` | `wouldBlock` | |
| `WSAEINPROGRESS` | 10036 | `EINPROGRESS` | `nowInProgress` | |
| `WSAEALREADY` | 10037 | `EALREADY` | `alreadyInProcess` | |
| `WSAENOTSOCK` | 10038 | `ENOTSOCK` | `notSocket` | |
| `WSAEDESTADDRREQ` | 10039 | `EDESTADDRREQ` | `addressRequired` | |
| `WSAEMSGSIZE` | 10040 | `EMSGSIZE` | `messageTooLong` | |
| `WSAEPROTOTYPE` | 10041 | `EPROTOTYPE` | `protocolWrongTypeForSocket` | |
| `WSAENOPROTOOPT` | 10042 | `ENOPROTOOPT` | `protocolNotAvailable` | |
| `WSAEPROTONOSUPPORT` | 10043 | `EPROTONOSUPPORT` | `protocolNotSupported` | |
| `WSAESOCKTNOSUPPORT` | 10044 | `ESOCKTNOSUPPORT` | `socketTypeNotSupported` | |
| `WSAEOPNOTSUPP` | 10045 | `EOPNOTSUPP` | `notSupportedOnSocket` | see §4: Windows `Errno.notSupported` already holds 10045 |
| `WSAEPFNOSUPPORT` | 10046 | `EPFNOSUPPORT` | `protocolFamilyNotSupported` | |
| `WSAEAFNOSUPPORT` | 10047 | `EAFNOSUPPORT` | `addressFamilyNotSupported` | |
| `WSAEADDRINUSE` | 10048 | `EADDRINUSE` | `addressInUse` | |
| `WSAEADDRNOTAVAIL` | 10049 | `EADDRNOTAVAIL` | `addressNotAvailable` | |
| `WSAENETDOWN` | 10050 | `ENETDOWN` | `networkDown` | |
| `WSAENETUNREACH` | 10051 | `ENETUNREACH` | `networkUnreachable` | |
| `WSAENETRESET` | 10052 | `ENETRESET` | `networkReset` | |
| `WSAECONNABORTED` | 10053 | `ECONNABORTED` | `connectionAbort` | |
| `WSAECONNRESET` | 10054 | `ECONNRESET` | `connectionReset` | |
| `WSAENOBUFS` | 10055 | `ENOBUFS` | `noBufferSpace` | |
| `WSAEISCONN` | 10056 | `EISCONN` | `socketIsConnected` | |
| `WSAENOTCONN` | 10057 | `ENOTCONN` | `socketNotConnected` | |
| `WSAESHUTDOWN` | 10058 | `ESHUTDOWN` | `socketShutdown` | |
| `WSAETOOMANYREFS` | 10059 | `ETOOMANYREFS` | `tooManyReferences` | |
| `WSAETIMEDOUT` | 10060 | `ETIMEDOUT` | `timedOut` | |
| `WSAECONNREFUSED` | 10061 | `ECONNREFUSED` | `connectionRefused` | |
| `WSAELOOP` | 10062 | `ELOOP` | `tooManySymbolicLinkLevels` | Microsoft: "Cannot translate name" |
| `WSAENAMETOOLONG` | 10063 | `ENAMETOOLONG` | `fileNameTooLong` | Microsoft: "A name component or a name was too long" |
| `WSAEHOSTDOWN` | 10064 | `EHOSTDOWN` | `hostIsDown` | |
| `WSAEHOSTUNREACH` | 10065 | `EHOSTUNREACH` | `noRouteToHost` | |
| `WSAENOTEMPTY` | 10066 | `ENOTEMPTY` | `directoryNotEmpty` | |
| `WSAEPROCLIM` | 10067 | `EPROCLIM` | `tooManyProcesses` | Errno member is Darwin-only (`#if SYSTEM_PACKAGE_DARWIN`); no member on Windows. Meaning: too many apps using Winsock (WSAStartup) |
| `WSAEUSERS` | 10068 | `EUSERS` | `tooManyUsers` | |
| `WSAEDQUOT` | 10069 | `EDQUOT` | `diskQuotaExceeded` | |
| `WSAESTALE` | 10070 | `ESTALE` | `staleNFSFileHandle` | Microsoft: "Stale file handle reference" |
| `WSAEREMOTE` | 10071 | `EREMOTE` | `tooManyRemoteLevels` | Microsoft: "Item is remote" |
| `WSASYSNOTREADY` | 10091 | none | Windows-only | WSAStartup: network subsystem unavailable |
| `WSAVERNOTSUPPORTED` | 10092 | none | Windows-only | WSAStartup: version out of range |
| `WSANOTINITIALISED` | 10093 | none | Windows-only | WSAStartup not performed |
| `WSAEDISCON` | 10101 | none | Windows-only | graceful shutdown in progress (WSARecv) |
| `WSAENOMORE` | 10102 | none | Windows-only | no more results (WSALookupServiceNext) |
| `WSAECANCELLED` | 10103 | none (nominally `ECANCELED`, `canceled`) | Windows-only | WSALookupServiceEnd during a lookup; not the POSIX condition |
| `WSAEINVALIDPROCTABLE` | 10104 | none | Windows-only | provider procedure table invalid |
| `WSAEINVALIDPROVIDER` | 10105 | none | Windows-only | provider invalid |
| `WSAEPROVIDERFAILEDINIT` | 10106 | none | Windows-only | provider failed to initialize |
| `WSASYSCALLFAILURE` | 10107 | none | Windows-only | system call failure |
| `WSASERVICE_NOT_FOUND` | 10108 | none | Windows-only | service not found |
| `WSATYPE_NOT_FOUND` | 10109 | none | Windows-only | class type not found; `EAI_SERVICE` on Windows; `serviceNotSupported` (Proposed, §7.3) |
| `WSA_E_NO_MORE` | 10110 | none | Windows-only | no more results |
| `WSA_E_CANCELLED` | 10111 | none | Windows-only | lookup cancelled |
| `WSAEREFUSED` | 10112 | none | Windows-only | database query refused |
| `WSAHOST_NOT_FOUND` | 11001 | none (h_errno `HOST_NOT_FOUND`) | Windows-only | `EAI_NONAME` on Windows; `unknownName` (Proposed, §7.3) |
| `WSATRY_AGAIN` | 11002 | none (h_errno `TRY_AGAIN`) | Windows-only | `EAI_AGAIN`; `temporaryFailure` (Proposed, §7.3) |
| `WSANO_RECOVERY` | 11003 | none (h_errno `NO_RECOVERY`) | Windows-only | `EAI_FAIL`; `nonRecoverableFailure` (Proposed, §7.3) |
| `WSANO_DATA` | 11004 | none (h_errno `NO_DATA`) | Windows-only | `EAI_NODATA` in mingw only (§7.3); `noAddress` (Proposed, §7.3) |
| `WSA_QOS_*` (27 codes) | 11005-11031 | none | Windows-only | RECEIVERS 11005, SENDERS 11006, NO_SENDERS 11007, NO_RECEIVERS 11008, REQUEST_CONFIRMED 11009, ADMISSION_FAILURE 11010, POLICY_FAILURE 11011, BAD_STYLE 11012, BAD_OBJECT 11013, TRAFFIC_CTRL_ERROR 11014, GENERIC_ERROR 11015, ESERVICETYPE 11016, EFLOWSPEC 11017, EPROVSPECBUF 11018, EFILTERSTYLE 11019, EFILTERTYPE 11020, EFILTERCOUNT 11021, EOBJLENGTH 11022, EFLOWCOUNT 11023, EUNKOWNPSOBJ 11024 (SDK misspelling; mingw also defines EUNKNOWNPSOBJ), EPOLICYOBJ 11025, EFLOWDESC 11026, EPSFLOWSPEC 11027, EPSFILTERSPEC 11028, ESDMODEOBJ 11029, ESHAPERATEOBJ 11030, RESERVED_PETYPE 11031 |
| `WSA_SECURE_HOST_NOT_FOUND` | 11032 | none | Windows-only | |
| `WSA_IPSEC_NAME_POLICY_ERROR` | 11033 | none | Windows-only | |

There are no `WSAE*` codes in 10001-10003, 10005-10008, 10010-10012, 10015-10021, 10023, 10025-10034, 10072-10090, 10094-10100. mingw `winerror.h` matches the metadata set except for the extra `WSA_QOS_EUNKNOWNPSOBJ` spelling. `EAI_*` mapping is from mingw `ws2tcpip.h:153-163` (metadata has no `EAI_*`).

Low `WSA_*` aliases (WinSock2.h `#define WSA_x (ERROR_x)`; mingw `winsock2.h:371-384`):

| Alias | Value | Win32 code | Is an error |
|---|---|---|---|
| `WSA_INVALID_HANDLE` | 6 | `ERROR_INVALID_HANDLE` | yes |
| `WSA_NOT_ENOUGH_MEMORY` | 8 | `ERROR_NOT_ENOUGH_MEMORY` | yes (also `EAI_MEMORY`; `noMemory`, proposed, §7.3) |
| `WSA_INVALID_PARAMETER` | 87 | `ERROR_INVALID_PARAMETER` | yes |
| `WSA_OPERATION_ABORTED` | 995 | `ERROR_OPERATION_ABORTED` | yes |
| `WSA_IO_INCOMPLETE` | 996 | `ERROR_IO_INCOMPLETE` | yes |
| `WSA_IO_PENDING` | 997 | `ERROR_IO_PENDING` | yes (overlapped in progress) |
| `WSA_WAIT_EVENT_0` | 0 | `WAIT_OBJECT_0` | no (typed `WSA_ERROR` in metadata) |
| `WSA_WAIT_IO_COMPLETION` | 192 | `WAIT_IO_COMPLETION` | no (typed `WSA_ERROR`) |
| `WSA_WAIT_TIMEOUT` | 258 | `WAIT_TIMEOUT` | no (typed `u32`) |
| `WSA_WAIT_FAILED`, `WSA_INFINITE` | 0xFFFFFFFF | `WAIT_FAILED`, `INFINITE` | no (`u32`) |

## Appendix B. Error codes per operation

The Unix column is the POSIX ERRORS list, filtered to the codes adopters branch on, plus kernel extras where noted. The Windows column comes from each function's sdk-api page. Swift names follow §4's naming rule.

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| `open` (socket) | `EAFNOSUPPORT`, `EPROTONOSUPPORT`, `EPROTOTYPE`, `EMFILE`, `ENFILE`, `ENOBUFS`, `EACCES` | `WSASYSNOTREADY`, `WSAEAFNOSUPPORT`, `WSAEPROTONOSUPPORT`, `WSAEPROTOTYPE`, `WSAESOCKTNOSUPPORT`, `WSAEMFILE`, `WSAENOBUFS`, `WSAEINVAL` |
| `pair` | `EAFNOSUPPORT`, `EOPNOTSUPP`, `EPROTONOSUPPORT`, `EMFILE`, `ENFILE` | n/a |
| `bind` | `EADDRINUSE`, `EADDRNOTAVAIL`, `EACCES`, `EINVAL` (already bound); `AF_UNIX`: `ENOENT`, `EROFS`, `ENAMETOOLONG`, `EADDRINUSE` (path exists); Linux and FreeBSD `AF_UNIX`: `EINTR` | `WSAEADDRINUSE`, `WSAEADDRNOTAVAIL`, `WSAEACCES`, `WSAEINVAL`, `WSAEFAULT`, `WSAENOBUFS` |
| `listen` | `EINVAL`, `EOPNOTSUPP`, `EDESTADDRREQ`; Linux also `EADDRINUSE` (autobind at listen, `inet_connection_sock.c:1364`) | `WSAEINVAL` (**not bound**: Windows does not autobind on listen, `nf-winsock2-listen.md:74-76`), `WSAEADDRINUSE`, `WSAEISCONN`, `WSAEOPNOTSUPP`, `WSAEMFILE`, `WSAENOBUFS` |
| `connect` | `EINPROGRESS`, `EALREADY`, `EISCONN`, `ECONNREFUSED`, `ETIMEDOUT`, `ENETUNREACH`, `EHOSTUNREACH`, `EADDRINUSE`, `EADDRNOTAVAIL`, `ECONNRESET`, `EINTR`, `EACCES`; Linux `AF_UNIX`: `EAGAIN` | `WSAEWOULDBLOCK`, `WSAEALREADY`, `WSAEISCONN`, `WSAECONNREFUSED`, `WSAETIMEDOUT`, `WSAENETUNREACH`, `WSAEHOSTUNREACH`, `WSAEADDRINUSE`, `WSAEADDRNOTAVAIL`, `WSAEACCES` |
| `accept` | `EAGAIN`, `ECONNABORTED`, `EINTR`, `EMFILE`, `ENFILE`, `ENOBUFS`, `EINVAL` (not listening), `EPROTO` | `WSAEWOULDBLOCK`, `WSAECONNRESET` (peer gave up before accept, `nf-winsock2-accept.md:72-73`), `WSAEINVAL` (`listen` not called), `WSAEMFILE`, `WSAENOBUFS` |
| `send`, `sendto` | `EAGAIN`, `EPIPE`, `ECONNRESET`, `EMSGSIZE`, `ENOBUFS`, `ENOTCONN`, `EDESTADDRREQ`, `EINTR`, `EACCES`, `ENETUNREACH`, `EHOSTUNREACH` | `WSAEWOULDBLOCK`, `WSAECONNRESET`, `WSAECONNABORTED`, `WSAENETRESET`, `WSAESHUTDOWN`, `WSAEMSGSIZE`, `WSAENOBUFS`, `WSAENOTCONN`, `WSAETIMEDOUT`, `WSAEHOSTUNREACH`, `WSAEACCES` |
| `receive`, `receive(sender:)` | `EAGAIN`, `ECONNRESET`, `ECONNREFUSED` (connected UDP only: an earlier send drew ICMP port unreachable; FreeBSD `udp_common_ctlinput` and OpenBSD `udp_ctlinput` look up the exact four-tuple, and map port unreachable to `ECONNREFUSED`; checked 2026-12-07), `ENOTCONN`, `ETIMEDOUT`, `EINTR`, `ENOBUFS` | `WSAEWOULDBLOCK`, `WSAECONNRESET` (on UDP: an earlier send drew ICMP port unreachable, `nf-winsock-recvfrom.md:105-106`), `WSAECONNABORTED`, `WSAENETRESET`, **`WSAEMSGSIZE` (datagram truncated; Unix instead returns the truncated length)** (`nf-winsock-recv.md:92-93`), `WSAESHUTDOWN`, `WSAETIMEDOUT`, `WSAENOTCONN` |
| `shutdown` | `ENOTCONN`, `EINVAL` | `WSAENOTCONN`, `WSAEINVAL`, `WSAECONNABORTED`, `WSAECONNRESET` |
| `close` | `EBADF` (also on Darwin and OpenBSD when an interrupted linger is restarted under `SA_RESTART`); `EINTR` (Darwin, FreeBSD, OpenBSD only, while lingering; descriptor released); `EIO` | `WSAENOTSOCK`, `WSAEWOULDBLOCK` (handle still open, §13), `WSAEINTR` |
| `localAddress` | `EBADF`, `ENOTSOCK`, `ENOBUFS`, `EINVAL` | `WSAEINVAL` (**not bound**, `nf-winsock2-getsockname.md:76-78`; Unix returns a wildcard address; the page also lists it for a socket bound to `ADDR_ANY` that isn't connected yet, not tested), `WSAEFAULT` |
| `peerAddress` | `ENOTCONN`, `EINVAL` | `WSAENOTCONN`, `WSAEFAULT` |
| option get/set | `ENOPROTOOPT`, `EINVAL`, `EDOM` (timeouts), `EISCONN`, `ENOBUFS` | `WSAENOPROTOOPT`, `WSAEINVAL`, `WSAEFAULT` (optlen too small), `WSAENOTCONN`, `WSAENETRESET` |
| `setNonBlocking` | `EBADF` (`fcntl` F_GETFL/F_SETFL: POSIX lists EINTR only for F_SETLKW/F_OFD_SETLKW) | `WSAEINVAL` (`setNonBlocking(false)` while `WSAEventSelect`/`WSAAsyncSelect` is active), `WSAENOTSOCK`, `WSAEFAULT` |
| `isNonBlocking` | `EBADF` (`fcntl` F_GETFL) | n/a (Unix only) |
| `readableByteCount`, `isAtOutOfBandMark` (Proposed) | n/a (Windows only) | `WSAENETDOWN`, `WSAEINPROGRESS`, `WSAENOTSOCK`, `WSAEFAULT` (the `ioctlsocket` sdk-api page) |

Can each operation fail with EINTR?

| Operation | POSIX | Darwin | Linux | FreeBSD | OpenBSD |
|---|---|---|---|---|---|
| socket, socketpair, listen, shutdown, get/setsockopt, getsockname | no | no | no | no | no |
| bind | no | no | `AF_UNIX` only | `AF_UNIX` only (`uipc_usrreq.c:662`, `V_PCATCH`) | no (OpenBSD `uipc_usrreq.c` has no `PCATCH`; verified 2026-12-03) |
| accept / accept4 | yes | yes | yes | yes | yes |
| connect | yes (async continue) | yes, never restarted | yes; restarted under SA_RESTART unless `SO_SNDTIMEO` | yes, never restarted | yes, never restarted |
| send, sendto, recv, recvfrom | yes (only before any data) | yes | yes | yes | yes |
| close | unspecified (EINTR leaves it open; EINPROGRESS closes it) | linger only, fd released | **never** | linger only, fd released | linger only, fd released |
| fcntl F_GETFL/F_SETFL | no | no | no | no | no |

## Sources

- Platform sources cited inline: kernel and libc sources (xnu, Linux, FreeBSD, OpenBSD, glibc, musl, Bionic), Microsoft's Winsock documentation and the windows-sys metadata, swift-system, swift-nio (at `b440f7b`), and other language runtimes where named.
- An options survey of socket option, non-blocking and `SIGPIPE` use across 23 packages, cited as "the options survey".
- Rationale notes for addresses and resolution (§6, §7), for messages (§12), and for memory safety and `ioctlsocket` (Notation, §8), cited as "the addresses rationale notes" and "the messages rationale notes". Where this spec decided differently, the spec wins.
- A compile check of the listings with Swift 6.1.3 on Linux, cited as "compile check"; a recheck of 110 Windows claims; and a symbol-by-symbol mapping of swift-nio's socket code onto this spec.

Rationale notes and evidence are available on request.
