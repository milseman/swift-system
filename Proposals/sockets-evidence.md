# Sockets: platform evidence

Compacted on 2026-12-13 from `sockets-spec.md` as of `e19ab95`, the last commit that has it (`git show e19ab95:Proposals/sockets-spec.md`). This file keeps the spec's sourced platform facts and the facts the implementation needs, grouped by the pitch they bear on. Design, API listings and decisions live in the pitches only. Nothing here is kept in step with the pitches: where the two differ, the pitch is right, and every fact here is a lead to re-check against its cited source before relying on it.

Citations: kernel and libc paths are relative to each project's source tree (xnu, Linux, FreeBSD, OpenBSD, glibc, musl, bionic). Microsoft pages are named by their file in Microsoft's Windows docs repositories (for example `nf-winsock2-socket.md`). windows-sys line numbers are from 0.61.2. swift-nio is at `b440f7b` unless a row says otherwise. "The options survey" is `Artifacts/pitch-sockets/research/options-survey.md` in system-next. "Compile check" means a check with Swift 6.1.3 on Linux. Section numbers inside copied rows (§3, 12.5 and so on) refer to that spec.

## SYS-0019 Socket Descriptors

### Descriptors and constants

- Windows `SOCKET`: Microsoft allows socket handles with `ReadFile`/`WriteFile` (at a cost for non-IFS providers) but says not to use `DuplicateHandle` on them (`socket-handles-2.md`). Sockets from `socket()` are overlapped, so the C runtime's read and write can report completion while the kernel still owns the buffer.
- `keyManagement` on FreeBSD: built in through `IPSEC_SUPPORT` in GENERIC (`sys/conf/files:4618`, `keysock.c:356`); `ipsec.ko` doesn't contain it. Checked from source, not on a running system.
- `vsock` on Darwin: macOS 11+ (xnu-7195). Windows `AF_HYPERV` uses different addresses.
- `mptcp`: Linux 5.6+ with `CONFIG_MPTCP`. Android's headers define `IPPROTO_MPTCP`, but no Android GKI kernel enables MPTCP, and it can't be a vendor module.
- `SOCK_RDM`: Linux and Android via TIPC. Windows defines it, but only the optional Reliable Multicast provider supports it. `SOCK_SEQPACKET`: Windows defines it (5), but no in-box provider supports it; Darwin's `AF_UNIX` handles only stream and datagram.
- `MSG_NOSIGNAL` on Darwin: macOS 11 and later (xnu-7195); earlier kernels ignore it.
- `MSG_DONTROUTE`: Windows: "A Windows Sockets service provider can choose to ignore this flag" (`send` docs). OpenBSD defines it (`sys/socket.h:508`), but no kernel code reads it.
- `MSG_TRUNC`/`MSG_CTRUNC` on Windows: result flags from `WSARecvMsg` only. `MSG_WAITALL` on Windows: blocking stream sockets only.
- `MSG_CMSG_CLOFORK` and `SOCK_CLOFORK`: FreeBSD 15.0+, OpenBSD 7.8+.
- `OpenOptions` on Darwin: the newest published xnu (xnu-12377.121.6, a macOS 26 release) has no `SOCK_CLOEXEC`, `SOCK_NONBLOCK` or `SOCK_CLOFORK`. The macOS 27 SDK added `dup3`, `pipe2` and `O_CLOFORK` (released System uses them from 1.8.0) but not `accept4` or `SOCK_NONBLOCK`: two independent builds against it report both missing (heavycircle/dionysus issue 191; tosnetwork/tos PR 501, macOS 27.2.1 with SDK 27.2). `SOCK_CLOEXEC`, `SOCK_CLOFORK` and `MSG_CMSG_CLOEXEC` on macOS 27 aren't individually confirmed, and macOS 27's source isn't published. POSIX.1-2024 has these flags; if a later SDK adds them, Darwin gets these members from that release, as `PipeOptions` did. The same check decides `accept(options:)` (`accept4`, §8) and `MSG_CMSG_CLOEXEC` (§12.8) on Darwin. On Windows its only member is `closeOnExec`.
- `WSASocketW` takes `WSA_FLAG_NO_HANDLE_INHERIT` (0x80; Windows 7 SP1 and later), which makes the socket non-inheritable atomically. `socket` and `WSASocketW` create inheritable sockets by default. Go, Rust's standard library, CPython (since 3.4), .NET, APR and libuv all pass the flag. Released System maps `FileDescriptor.OpenOptions.closeOnExec` to `O_NOINHERIT` on Windows.
- MPTCP options: no C library defines `MPTCP_INFO` or `struct mptcp_info` (only Linux's uapi `linux/mptcp.h`); glibc defines `SOL_MPTCP` only from 2.36, and musl and bionic not at all; both constants need Linux 5.16. swift-nio hard-codes 284 and 1 and ships its own `mptcp_info` copy (`BSDSocketAPI.swift:340,556`, `CNIOLinux.h:61`).

### Option levels and names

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
| `sendBufferSize` | `SO_SNDBUF` | Y 0x1001 | Y 7 | Y 7 | Y 7 | Y 0x1001 | Y 0x1001 | Y 0x1001 | int / DWORD |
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
| `timeToLive` | `IP_TTL` | Y 4 | Y 2 | Y 2 | Y 2 | Y 4 | Y 4 | Y 4 | int (Windows DWORD). xnu, FreeBSD and OpenBSD in.h; Linux uapi in.h; windows-sys. Microsoft: "IP_TTL support is not required"; a provider without it fails `getsockopt`. Rust std, Go x/net/ipv4 and .NET expose it |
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

Per-platform notes that follow from the tables:

- **Windows:**
  - `sendLowWaterMark` and `receiveLowWaterMark` are unavailable: both get and set fail with `WSAEINVAL`.
  - `exclusiveAddressUse` exists only on Windows.
  - `timestamp` is unavailable: on Windows, `SO_TIMESTAMP` names only a control message, which the `SIO_TIMESTAMPING` ioctl enables (the meaning differs).
  - `doNotRoute` is available with a doc note: Microsoft providers accept it and silently ignore it.
  - `maxSegmentSize`: Microsoft's `getsockopt` page documents `TCP_MAXSEG` for Windows 10 and later; the `setsockopt` page and the IPPROTO_TCP table don't list it. Its doc comment says it can only be read there.
  - IPv6 `doNotFragment` is unavailable: it's missing from Microsoft's IPPROTO_IPV6 table, and is mentioned only in the `IPV6_USER_MTU` row.
- **Linux:** `sendLowWaterMark` is get-only and always returns 1; setting it fails.
- **Darwin:** `IPV6_RECVPKTINFO` (61) and `IPV6_DONTFRAG` (62) are defined only under `__APPLE_USE_RFC_3542`, so the Darwin module doesn't import them. System supplies the values itself, as NIO does. Darwin also delivers IPv6 packet info as message type 46 (`IPV6_3542PKTINFO`), which the module doesn't import either.
- **glibc (implementation):** `UDP_SEGMENT` and `UDP_GRO` (`<netinet/udp.h>`) are not visible through `import Glibc`, because `SwiftGlibc.h` doesn't include those headers (compile check, Swift 6.1.3). The implementation hard-codes 103 and 104, as it does for `EAI_NODATA` (-5).
- **32-bit Linux and Android (implementation):** `SO_RCVTIMEO`, `SO_SNDTIMEO` and `SO_TIMESTAMP` are `sizeof`-conditional macros (values 66/67/63) that Swift can't import. The implementation hard-codes them, as NIO does.
- **`mtuDiscover` (IPv4 and IPv6):** the value is an enum whose numbering differs between Linux and Windows (`DO` is 2 on Linux, 1 on Windows). The value goes through §9's integer forms; there's no typed value, because no package uses the option (§10's inclusion rule). A typed accessor can be added later.

Platform behavior:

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

Doc-comment facts the January draft had wrong:

   - `TCP_KEEPALIVE` is in seconds on Darwin, not milliseconds.
   - `TCP_KEEPINTVL`/`TCP_KEEPCNT` exist on Darwin.
   - `SO_REUSEADDR` doesn't allow two listeners on the BSDs.
   - `SO_REUSEPORT` does have a same-user rule on BSD.

### Errors

- **Capture rule:** System reads `WSAGetLastError()` immediately after the failing call. `WSAStartup` and `GetAddrInfoW`/`GetNameInfoW` return their error code directly; System uses that return value, not `WSAGetLastError()`.
- **Same names, not the same values (fact):** on Windows, System's `Errno` already mixes domains. Ten `Errno` constants hold Winsock values: `socketTypeNotSupported`, `notSupported` (10045), `protocolFamilyNotSupported`, `socketShutdown`, `tooManyReferences`, `hostIsDown`, `tooManyUsers`, `diskQuotaExceeded`, `staleNFSFileHandle` and `tooManyRemoteLevels`. The rest, including `wouldBlock` and `connectionReset`, hold C runtime values. So on Windows:
  - `Errno.socketShutdown` equals `SocketError.socketShutdown`, but `Errno.connectionReset` does not equal `SocketError.connectionReset`.
  - Under the naming rule, `WSAEOPNOTSUPP` is `.notSupportedOnSocket`, while Windows `Errno.notSupported` already holds 10045.

  The naming rule shares names, not values.
- Windows-only codes this series' calls can return that `Win32.SocketError` doesn't name: the provider codes `WSAEINVALIDPROVIDER`, `WSAEINVALIDPROCTABLE` and `WSAEPROVIDERFAILEDINIT` (from `socket`/`WSASocketW`, `nf-winsock2-socket.md:172-184`) and `WSAEDISCON` (from `WSARecv` on a message-oriented socket, `nf-winsock2-wsarecv.md:84-85`). `WSAECANCELLED` has no BSD counterpart.
- Conversions between `CInt` and `DWORD` are lossless only as bit-pattern conversions. A value-preserving conversion traps at or above `0x80000000`, which includes the synthesized codes of SYS-0010 (`Win32Error`, in apple/swift-system#392).

### Windows startup and linkage

- **Linkage (verified):** importing the Winsock module autolinks `WS2_32.Lib`. The module is `WinSDK.WinSock2` in Swift 6.1, 6.2 and 6.3 and `WinSDK.UM.WinSock2` on main. Importing `WinSDK` links every non-explicit submodule's libraries, because Clang exports all non-explicit submodules (`clang/lib/Basic/Module.cpp`, `getExportedModules`) and Swift collects link libraries along that graph (`lib/AST/Module.cpp`, `collectLinkLibraries`). That covers `WS2_32.Lib` and `iphlpapi.lib` (`WinSDK.core.iphlp`, or `WinSDK.UM.core.iphlp` on main). System imports `WinSDK`, not a submodule, so the same code builds with both layouts. This is what every Windows file on swift-system main does (for example `ErrnoWindows.swift:12`, `Internals/Constants.swift:18`), and swift-nio imports from `WinSDK` too (`BSDSocketAPIWindows.swift:22-32`).
- `WSAStartup` must come before any Winsock call, `getaddrinfo` included (which fails with `WSANOTINITIALISED` otherwise), and it is reference-counted with `WSACleanup`. `WSAStartup` isn't thread-safe under Wine.
- Precedent for a lazy start and no cleanup: Rust's standard library (`library/std/src/sys/pal/windows/winsock.rs`: lazy `call_once_force`; cleanup is a no-op, because "exiting the process will cause the OS to clean everything for us, which is faster"). Rust asserts inside `call_once_force`, which runs again after a panic, so it tries again on the next call. Go never cleans up, but isn't lazy: `net` calls `poll.InitWSA()` from a package `init()` (`src/net/fd_windows.go`). Chromium (`net/base/winsock_init.cc`): a lazy singleton that never cleans up. swift-corelibs-foundation (`CFSocket.c`): lazy, once.
- swift-nio starts Winsock at load time (`Sources/CNIOWindows/WSAStartup.c`, a `.CRT$XCU` initializer) and calls `_exit` when startup fails. Microsoft's `WSAStartup` page says it "should not be called from the DllMain function", and a DLL's C runtime initializers run inside `DllMain`.

### Winsock error codes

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
| `WSATYPE_NOT_FOUND` | 10109 | none | Windows-only | class type not found; `EAI_SERVICE` on Windows; `serviceNotSupported` |
| `WSA_E_NO_MORE` | 10110 | none | Windows-only | no more results |
| `WSA_E_CANCELLED` | 10111 | none | Windows-only | lookup cancelled |
| `WSAEREFUSED` | 10112 | none | Windows-only | database query refused |
| `WSAHOST_NOT_FOUND` | 11001 | none (h_errno `HOST_NOT_FOUND`) | Windows-only | `EAI_NONAME` on Windows; `unknownName` |
| `WSATRY_AGAIN` | 11002 | none (h_errno `TRY_AGAIN`) | Windows-only | `EAI_AGAIN`; `temporaryFailure` |
| `WSANO_RECOVERY` | 11003 | none (h_errno `NO_RECOVERY`) | Windows-only | `EAI_FAIL`; `nonRecoverableFailure` |
| `WSANO_DATA` | 11004 | none (h_errno `NO_DATA`) | Windows-only | `EAI_NODATA` in mingw only (§7.3); `noAddress` |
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

## SYS-0020 Socket Addresses and Name Resolution

### Address structs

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

- NIO imports `struct WinSDK.sockaddr_un` (`SocketAddresses.swift:37`) and defines its own `in_port_t` and `sa_family_t` aliases on Windows (`SocketAddresses.swift:43-44`).
- The largest address a kernel returns for a supported family is a Linux `AF_UNIX` name at 2 + 108 + 1 = 111 bytes (`af_unix.c:369`). `socklen_t` is `int32_t` on 32-bit Android (bionic `sys/types.h:111-113`).

- **`BitwiseCopyable`:** `IPv4`, `IPv4.Address` and `Unix` declare it, so they work with §12.3's `unsafeValue(as:)` and `appendMessage(_:value:)`. `IPv6` and `IPv6.Address` don't, because `in6_addr`'s only field is a C union on every platform and Swift doesn't infer `BitwiseCopyable` for imported unions or for structs that contain one (compile check; the rule is the same on swiftlang/swift `release/6.2` and `main`, `lib/Sema/TypeCheckBitwise.cpp`). For the same reason the IPv4 conformance is Unix only: Windows `IN_ADDR` holds its address in a union (`S_un`). C structs that contain `in6_addr` (`sockaddr_in6`, `ipv6_mreq`, `in6_pktinfo`) can't go through `unsafeValue(as:)`; §10's IPv6 join and §12.5's IPv6 packet info copy bytes internally.
- NIO's address equality: IPv4 ignores `sin_zero` and `sin_len`; IPv6 compares family, port, the whole `sin6_flowinfo`, address and scope ID (`SocketAddresses.swift:618-660`). NIO's `isMulticast`: `SocketAddresses.swift:722-746`.
- Windows:
  - `in_addr` holds its address in a union (`S_un.S_addr`) and `in6_addr` in `u.Byte`/`u.Word`; `sin6_scope_id` is in an anonymous union with `SCOPE_ID` (windows-sys `SOCKADDR_IN6_0`).
  - The views' members hide all of it. NIO needs `#if os(Windows)` at every `s_addr` access (`SocketAddresses.swift:621-629, 704-711, 728-738`); converting to a view (`SocketAddress.IPv4(rawValue:)`), it needs none.

### Unix-domain addresses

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
- **Equality:** `Unix` compares `sun_family` and the `sun_path` bytes up to the first NUL or the capacity, and ignores `sun_len` and any bytes after the NUL. This is NIO's rule (`strncmp` over `sun_path`, `SocketAddresses.swift:643-666`; `strnlen` hash, `:680-697`). It's needed because Darwin's `getsockname` returns the address as the binder passed it, with `sun_len` set to their `socklen_t` (xnu `uipc_syscalls.c:3383`), so bytes after the NUL are whatever they sent. FreeBSD keeps a copy of the address as passed too (`uipc_usrreq.c:698`, `sodupsockaddr`).
- **Path encoding:**
  - On Unix, `FilePath`'s bytes are copied unchanged.
  - On Windows, `sun_path` holds UTF-8. `FilePath` there holds `UInt16` code units, which may include unpaired surrogates, so `init?(_:)` returns `nil` for a path that can't be encoded as UTF-8 (as Rust's standard library fails with "path must be valid UTF-8"). Windows accepts abstract addresses and does not autobind.
- **Windows:** 10 version 1803 or later, stream sockets only (as `Domain.unix` in §2). Same 108-byte `sun_path`, no `sun_len`.
- **Abstract names** (`length > offsetof(sun_path)` and `sun_path[0] == 0`) are detected on Linux and Android only. Darwin, FreeBSD and OpenBSD return a 16-byte `sun_noname` whose path is all zeros (xnu `uipc_usrreq.c:193`; FreeBSD `:126-127`; OpenBSD `:114`). It must read as unnamed, not abstract. Windows: Microsoft's AF_UNIX announcement says Windows accepts abstract addresses but doesn't autobind; System doesn't detect them there (untested), so `unix` reads one as unnamed.
- **`unix` copies `MemoryLayout<sockaddr_un>.size` bytes** from the storage, never `length` bytes. Linux reports 111 for a 108-byte path, one more than `sizeof(sockaddr_un)` = 110 (`af_unix.c:369`).

### Text forms

- The C functions disagree on IP text: for example, `010.1.1.1` is accepted by `inet_pton` on Darwin, OpenBSD and Android and rejected by glibc, musl and FreeBSD. `inet_aton` reads a leading 0 as octal (`010` is 8; glibc `inet_addr.c:128-133`). Go and Python reject leading zeros for that reason (CVE-2021-29923, CVE-2021-29921).

- **Windows:** the same Swift code runs. No `InetPtonW` (which needs `ws2_32`), no `WSAStartup`. An interface-name zone is looked up with `NetworkInterface(named:)` (6.8), which takes the NDIS interface name (such as `ethernet_32768`), not the friendly name. Windows displays numeric zones (`fe80::1%12`), and System both prints and accepts them.

### Network interfaces

- **Optional, not throwing:**
  - Windows `if_nametoindex` documents that "it is not possible to determine an error code" (`nf-netioapi-if_nametoindex.md`).
  - On Linux and Android, glibc, musl and bionic open a socket to `ioctl(SIOCGIFINDEX)` (`if_index.c:39-46`; musl `if_nametoindex.c:13-15`; bionic `net_if.cpp:56-63`), so a 0 can mean `EMFILE` as well as "no such interface".
- **Name check:** `init?(named:)` returns `nil` without calling `if_nametoindex` when the name's UTF-8 count is `>= IF_NAMESIZE` (16 on Unix) or the name contains a NUL. musl copies it with an unterminated `strncpy` (`if_nametoindex.c:14`), and the kernel cuts it at 15 bytes (`dev_ioctl.c:704`); bionic cuts it at 15 bytes itself (`net_if.cpp:56-63`). Either way, a long name can match a *different* interface. glibc already rejects it (`if_index.c:33-37`, `ENODEV`). The `%zone` parsing in 6.7 goes through this initializer, so it gets the same check. On Windows the `String` form skips the length check and checks only for a NUL: `ConvertInterfaceNameToLuidW` returns `ERROR_INVALID_NAME` for a name longer than the maximum (`nf-netioapi-convertinterfacenametoluidw`), and that maximum counts wide characters, not UTF-8 bytes.
  - **Windows:** the `String` forms can't pass UTF-8 to Windows' `if_nametoindex`, which takes the active code page, so they call the wide-character functions: `ConvertInterfaceNameToLuidW` then `ConvertInterfaceLuidToIndex`, and `ConvertInterfaceIndexToLuid` then `ConvertInterfaceLuidToNameW`. The C-string forms keep `if_nametoindex`/`if_indextoname`. Windows wide strings are not guaranteed to be valid UTF-16 (they can hold unpaired surrogates), so `name()` returns `nil` for one that isn't.
    - Same names (verified): Microsoft's `if_nametoindex` page says it can be replaced by `ConvertInterfaceNameToLuidA` plus `ConvertInterfaceLuidToIndex` and that the ConvertInterface functions are preferred; the `if_indextoname` page says the same for `ConvertInterfaceIndexToLuid` plus `ConvertInterfaceLuidToNameA`; the W pages describe the same conversion for wide strings. Wine's `iphlpapi_main.c` implements it that way (commit 259f7c7c, `if_nametoindex` via the ConvertInterface functions; 363fc54a, the A forms call the W forms).
    - Not chosen: ASCII only. Windows-generated names are ASCII in practice (`ethernet_32768`, `wireless_32768`, `loopback_0`; JDK-8303477, which moved JDK 21 to them), but no Microsoft document says so. The ANSI functions depend on the active code page.
    - Friendly names ("Ethernet", user-renamed, possibly localized) go through `ConvertInterfaceAliasToLuid`, which System doesn't call. swift-nio's Windows `NIONetworkInterface.name` is the adapter's `FriendlyName` (`Interfaces.swift` at b440f7b), so passing it to `init?(named:)` returns `nil` on Windows. Not in the pitch.
    - Unverified: whether the ConvertInterface functions need `WSAStartup` (they're IP Helper functions, like `if_nametoindex`, which doesn't).
- **Windows:**
  - `if_nametoindex`/`if_indextoname` live in `Iphlpapi.dll` (windows-sys `IpHelper/mod.rs:294-295`), Vista and later, ANSI names. They don't need `WSAStartup`.
  - `withName(_:)` uses a 257-byte buffer and `name()` a 257-element `WCHAR` one (`ConvertInterfaceLuidToNameW` counts its length in characters): `IF_NAMESIZE` is `NDIS_IF_MAX_STRING_SIZE` (256), the maximum length "without the terminating NULL" (`nf-netioapi-if_indextoname.md:83`). Unix uses 16.
  - Importing `WinSDK` autolinks `iphlpapi.lib` (§5).
- **Android:** `if_nametoindex`/`if_indextoname` are available at every API level (`net/if.h:48-49`).
- **Deferred to a later pitch (the addresses rationale notes, section 1.7):** enumeration (`getifaddrs`, `GetAdaptersAddresses`), interface flags, link-layer addresses, and `gethostname`. Facts for that pitch: Android gates `getifaddrs` at API 24, and `gethostname` has three Windows mappings.

### Name resolution

- **Strings:**
  - Unix passes `hostname` and `service` as UTF-8 C strings, with no IDN encoding (glibc's `AI_IDN` is not offered).
  - A `hostname` or `service` that contains a NUL byte throws `.unknownName` before any lookup; passing it on would cut it at the NUL and resolve a different name. `NetworkInterface(named:)` returns `nil` for the same reason (6.8).
  - Windows calls the wide-character `GetAddrInfoW`/`GetNameInfoW`, as NIO (`GetaddrinfoResolver.swift:138-150`) and swift-corelibs-foundation (`Host.swift:215-270`) do. The ANSI `getaddrinfo` would use the active code page.
- **Buffers:**
  - `reverseLookup` always requests both the host and the service, into `NI_MAXHOST` = 1025 and `NI_MAXSERV` = 32 byte buffers. Those are the sizes on Darwin, glibc, bionic, FreeBSD and Windows; musl defines 255 and OpenBSD 256 (`musl netdb.h:148`; `openbsd netdb.h:179`), so 1025 is safe everywhere.
  - **Length:** for IP families `reverseLookup` passes `sizeof(sockaddr_in)`/`sizeof(sockaddr_in6)`, not the stored length: OpenBSD's `getnameinfo` fails with `EAI_FAIL` unless `sa_len` is exactly that (`lib/libc/asr/getnameinfo_async.c`, the `sa_len != sizeof` check); FreeBSD clamps.
  - **Text out:** `hostname`, `service`, `canonicalName`, `description`, and `Unix.path` on Windows repair invalid text with U+FFFD (swift-corelibs-foundation's `Host` uses `String(cString:)` and `String(decodingCString:as:)`, which repair). `NetworkInterface.name()` stays strict (6.8).
  - bionic's `getnameinfo` takes `size_t` buffer lengths, an "Android ABI error" (`netdb.h:205-206`; swift-corelibs-foundation shims it at `Host.swift:27-30`), and so do FreeBSD's and OpenBSD's (`netdb.h:252-253`, `netdb.h:319-320`). System hides it.
- **Flags of zero mean different things:**
  - Darwin treats `ai_flags == 0` as `AI_DEFAULT` (`AI_V4MAPPED_CFG | AI_ADDRCONFIG`; `libinfo.c:2468`, `netdb.h:230-234`). `AI_DEFAULT`'s `AI_V4MAPPED_CFG` is then rewritten to `AI_V4MAPPED` (`si_getaddrinfo.c:1518-1522`), so `family: .ipv6, flags: []` returns IPv4-mapped addresses for a name with no IPv6 address (`si_getaddrinfo.c:924`: mapped entries are kept only when `v6_count == 0` or `AI_ALL`), on Darwin only.
  - glibc, musl, the BSDs and Windows treat it as no flags.
  - System passes `flags.rawValue` unchanged and documents the difference: layer 1 keeps each platform's C behavior. On Darwin, a caller who wants no defaults passes `ResolutionFlags(rawValue: 0x1000_0000)`, the value of `AI_UNUSABLE` (Libinfo `netdb.h:234`). `AI_UNUSABLE` is a known constant not included (7.2), so the C name needs `import Darwin`.
- **Blocking and threads:**
  - Both calls block, possibly for seconds, and can't be cancelled. They're thread-safe (POSIX).
  - They take no `retryOnInterrupt`, because they don't fail with `EINTR`. An `EAI_SYSTEM` carries whatever `errno` the resolver hit.
  - The docs tell callers to run them off latency-sensitive threads. NIO offloads to a dispatch queue (`GetaddrinfoResolver.swift:103-118`).
- **Windows startup:** both calls run System's lazy, once-per-process `WSAStartup` first (§5), since `GetAddrInfoW` otherwise fails with `WSANOTINITIALISED` (`nf-ws2tcpip-getaddrinfow.md`, error table).

Flag values: SYS-0020's Appendix table (every value checked against seven platforms' headers on 2026-12-11) is the reference; the spec's copy isn't repeated here. Its sources and exceptions:

- Windows `AI_NUMERICSERV` (8): "not supported by Microsoft providers" (`nf-ws2tcpip-getaddrinfow.md:636`).
- Android `AI_V4MAPPED` and `AI_ALL`: not in `AI_MASK`, so `EAI_BADFLAGS` (`dns/net/getaddrinfo.c:622-623`). OpenBSD doesn't define either.

Sources: Libinfo `netdb.h:211-254`; glibc `netdb.h:596-646`; musl `netdb.h:27-41`; bionic `netdb.h:159-188`; FreeBSD `netdb.h:190-220`; OpenBSD `netdb.h:159-175`; windows-sys `mod.rs:594-621, 3037-3043`. Darwin's `AI_MASK` omits `AI_V4MAPPED`/`AI_ALL` too, but Libinfo never checks it and honors both flags (`si_getaddrinfo.c:1518-1533`).

All seven `AI_*` and the five `NI_*` are POSIX. POSIX's `NI_NUMERICSCOPE` is left out (the addresses rationale notes, section 1.9). Known constants not included: `AI_V4MAPPED_CFG`, `AI_DEFAULT` (Darwin, Android, FreeBSD); `AI_UNUSABLE` (Darwin); `AI_IDN`, `AI_CANONIDN`, `NI_IDN` (glibc); `AI_EXT`, `AI_FQDN` (OpenBSD); `NI_WITHSCOPEID` (Darwin, Android); Windows `AI_FQDN`, `AI_FILESERVER`, `AI_RETURN_PREFERRED_NAMES`, `AI_SECURE`, `AI_NON_AUTHORITATIVE`, `AI_DISABLE_IDN_ENCODING`, `AI_BYPASS_DNS_CACHE`, `AI_EXTENDED`, `AI_RESOLUTION_HANDLE` and the others in windows-sys `mod.rs:594-621`.

The layer 2 `resolve(hostname:port:)` adds `.numericService` everywhere except Windows. On Windows the numeric service string works without it. On Darwin, when `hints.flags` is empty, it sends `AI_DEFAULT | AI_NUMERICSERV`, so it gets the same defaults as layer 1 called with empty flags (`libinfo.c:2468`).

Error codes:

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

- **Membership:** POSIX's ten codes plus `EAI_NODATA`. glibc, musl, Android and OpenBSD return `EAI_NODATA` (glibc `nss/getaddrinfo.c:862, 1011`; musl `getaddrinfo.c:97`, `lookup_ipliteral.c:18, 37`; bionic `dns/net/getaddrinfo.c:422, 728`; OpenBSD `asr/getaddrinfo_async.c:165`), and Windows returns `WSANO_DATA` (`nf-ws2tcpip-getaddrinfow.md`, error table). Darwin's Libinfo and FreeBSD's libc never return it: Libinfo never sets `SI_STATUS_EAI_NODATA`, and FreeBSD returns `EAI_NONAME` where it "used to be EAI_NODATA" (`getaddrinfo.c:562`). Known codes not included (reachable via `rawValue`): `EAI_ADDRFAMILY` (returned by glibc, `nss/getaddrinfo.c:937`), `EAI_BADHINTS`, `EAI_PROTOCOL`, glibc's `EAI_INPROGRESS`...`EAI_IDN_ENCODE`.
- **`EAI_SYSTEM` on Unix:** `errno` is captured immediately after the call and stored. `AddressResolutionError` is its own type, separate from `Errno`. System sets `errno` to 0 before the call, so an `EAI_SYSTEM` that leaves it at 0 keeps `systemError == nil`.
- **Equality, hashing and coding:** `==` and `hash(into:)` use `rawValue` and `systemError`, so equal values are interchangeable. These are written explicitly: for a `RawRepresentable` struct, the standard library's defaults would compare, hash and encode `rawValue` alone and drop `systemError`, and the compiler doesn't synthesize over them (compile check: two values with different `systemError` compared equal and encoded as the bare raw value). `catch AddressResolutionError.system` still matches any `EAI_SYSTEM`, because `~=` compares `rawValue` only. `Codable` encodes both fields, so decoding gives back an equal value; `init(rawValue:)` gives `systemError == nil`.
- **Darwin (platform facts):** the synchronous `getaddrinfo` maps errno-class failures to `EAI_FAIL` (`libinfo.c:2480-2482`) and returns `EAI_SYSTEM` only from the Mach async entry points (`libinfo.c:2776-2796`). It rejects an unsupported socket type or protocol with `EAI_BADHINTS` (12), not `EAI_SOCKTYPE` (`si_getaddrinfo.c:1477-1508`). It never returns `EAI_BADFLAGS`, since unknown flags are ignored. There is no `badHints` member (not POSIX, no adopter use); `EAI_BADHINTS` is reachable through `rawValue`.
- **Windows:** the `EAI_*` codes are Winsock codes. The function's other failures (`WSANOTINITIALISED`, a `WSAStartup` failure) are Winsock codes too. So the typealias is `Win32.SocketError` itself. `.system`, `.bufferOverflow`, `systemError` and `init(systemError:)` are Unix only. Don't use the `EAI_NODATA` macro on Windows: mingw defines it as 11004, while Wine's header, which follows the Windows SDK, defines it as `EAI_NONAME` (11001). The implementation uses `WSANO_DATA`.
  - The seven names marked "new" or "alias" above are static members of `Win32.SocketError`, declared in pitch 1 v2, so `catch AddressResolutionError.unknownName` compiles and matches on all platforms. These are the Windows-only lookup codes §4 names.
  - `description` uses `FormatMessageW` (§4) with a buffer of its own, never `gai_strerrorA`, which Microsoft documents as not thread-safe (`nf-ws2tcpip-getaddrinfow.md:140-145`): the SDK defines it inline in `WS2tcpip.h` to format into one `static` 1,025-byte buffer shared by all threads. NIO calls `gai_strerrorA` (`SocketAddresses.swift:555`; `GetaddrinfoResolver.swift:155`).
- **Unix `description`:** `gai_strerror` returns static strings on Darwin (`si_getaddrinfo.c:180-200`) and musl (`gai_strerror.c:4-25`).

## SYS-0021 Socket Operations

### Operations

- Windows `open`: `WSASocketW(…, WSA_FLAG_OVERLAPPED | WSA_FLAG_NO_HANDLE_INHERIT)`. `WSA_FLAG_OVERLAPPED` matches `socket()`'s default; without it, `SO_RCVTIMEO`/`SO_SNDTIMEO` silently never take effect.
- `listen` backlog: every platform caps it at its own maximum, and negative values also mean the maximum on Linux, Darwin, FreeBSD and OpenBSD. Windows `SOMAXCONN` is 0x7fffffff (Winsock 2 `winsock2.h`; windows-sys reports the old `winsock.h` value 5).
- `accept4`: Linux, Android, FreeBSD, OpenBSD. Not Darwin through macOS 26 (xnu-12377.121.6), and the macOS 27 SDK doesn't declare it either. Windows has none.

- Windows `accept`: an accepted socket inherits the listener's non-blocking mode (documented) and keeps the no-inherit state its listener was created with (behavioral evidence: two independent tests, and .NET, Rust std and APR rely on it), so `accept` on a listener from `open` gives a non-inheritable socket.
- **`retryOnInterrupt` on `bind`:** both forms take it. Linux `AF_UNIX` bind can fail with `EINTR` (`mutex_lock_interruptible` in `af_unix.c`), and so can FreeBSD's (`vn_start_write` with `V_PCATCH`, `uipc_usrreq.c:662`). A retry is safe: Linux removes the inode on that error path. Released System already takes `retryOnInterrupt` where POSIX lists no `EINTR` (`stat`; POSIX does list `EINTR` for `dup2`). Alternatives considered: no `retryOnInterrupt`, restating pitch 3's rule as "operations POSIX lists with `EINTR`". Callers would have to loop on `.interrupted` themselves on two platforms.
- swift-nio: its `accept` asks for no address and reads the peer's later with `getpeername` (`ServerSocket.swift:107-139`, `BaseSocketChannel.swift:553`); its datagram read loop reuses one `sockaddr_storage` and converts each result to a value (`SocketChannel.swift:806-824`, at `b440f7b`). Here, `accept()` followed by `peerAddress()` already gives NIO's shape, by value.
- `receive`: with Linux `MSG_TRUNC` as an input flag, the kernel's count is the datagram's full length. On Windows, a datagram larger than the buffer throws `WSAEMSGSIZE` after Winsock has filled the buffer.

- **Passed descriptors on Darwin:** a `receive` on a Unix-domain socket whose peer sent descriptors (`SCM_RIGHTS`) installs them all and then discards their numbers, so they leak until the process exits. Linux, FreeBSD and OpenBSD discard them without installing (12.8). When a peer may pass descriptors, receive with `receiveMessage` and an ancillary buffer.
- `SIGPIPE`: POSIX says `EPIPE` is still returned when `MSG_NOSIGNAL` suppresses the signal. swift-nio, BlueSocket, swifter and FlyingFox all opt out of the signal, as do Rust (`SIGPIPE` ignored before `main`; `MSG_NOSIGNAL` on Linux and the BSDs, `SO_NOSIGPIPE` on Darwin), Python and Go. `SO_NOSIGPIPE` doesn't exist on Linux, Android or OpenBSD. Evidence: project doc `claude/sockets-0021-open-questions-research.md`.

- **Windows:**
  - All lengths are 32-bit `int`, so buffers are clamped to `Int32.max`.
  - `pair` is unavailable: Winsock has no `socketpair`.
  - `close` on a non-blocking socket with a nonzero linger can fail with `.wouldBlock` while the handle stays open (§13). System doesn't retry, as `FileDescriptor.close()` doesn't; `close()`'s doc comment says it must then be called again, as Microsoft's `closesocket` page does.
  - **Inheritance:** sockets from `socket` and `WSASocketW` are inheritable by child processes by default. `open` always passes `WSA_FLAG_NO_HANDLE_INHERIT` (0x80; Windows 7 SP1 and later), which turns this off atomically. An accepted socket keeps the inheritability its listener was created with. Microsoft documents only that it has "the same properties as socket s"; .NET's Windows tests (`CreateSocketTests.cs:128-218`, dotnet/runtime `4c3c15c`), Rust's standard library and APR rely on this, while CPython and socket2 clear inheritance again after `accept`. So `accept` on a listener from `open` gives a non-inheritable socket; on a listener System didn't create, the result depends on how that listener was created. Evidence: `claude/sockets-windows-inheritance-report.md` in the system-next project.
  - **`ioctlsocket` (evidence: project doc `claude/sockets-0021-open-questions-research.md`):** two typed Windows-only methods, `readableByteCount()` (`FIONREAD`) and `isAtOutOfBandMark()` (`SIOCATMARK`), and no raw wrapper; `FIONBIO` stays behind §11's `setNonBlocking`. The C signature is `int ioctlsocket(SOCKET s, long cmd, u_long *argp)`, with commands `FIONBIO` (`u_long` in), `FIONREAD` (`u_long` out; for datagram sockets, all queued bytes) and `SIOCATMARK` (BOOL out). `FIOASYNC` is defined in the headers, but `ioctlsocket` doesn't support it. `SIOCATMARK` is its only socket-level command.

### Non-blocking

- **The fused `accept` never relies on inheritance** (§13). Where `accept4` exists it passes `SOCK_NONBLOCK` or not, which fixes the mode either way. On Darwin and Windows it sets the requested mode explicitly after accepting. Plain `accept` inherits the listener's mode on Darwin, FreeBSD, OpenBSD and Windows, and not on Linux or Android.
- **Platform behavior:** the fused forms are two steps on Darwin and Windows. `WSAEventSelect` and `WSAAsyncSelect` force non-blocking mode, and while either is active, `setNonBlocking(false)` fails with `WSAEINVAL` (`winsock-ioctls.md`, FIONBIO). An accepted socket inherits the listener's selection, so it starts the same way.
- **Failure after creation:** on Darwin and Windows, if setting the mode fails, `open(…, nonBlocking:)` and `accept(nonBlocking:)` close the new socket and throw, so callers don't write their own cleanup. NIO does the same (`BaseSocket.swift:193-200`, `ServerSocket.swift:128-135`).
- **Darwin:** `fcntl(F_SETFL)` on a socket can fail with `EINVAL`. NIO works around this; the implementation should check its handling.

### Per-platform behavior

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

System's "no `retryOnInterrupt`" on `connect` follows from this table: a retry gets a different result on each platform. The way to finish an interrupted or non-blocking connect is to wait for writability and read `SO_ERROR`. On Windows, `select` reports a failed connect in exceptfds, not writefds, and after `WSAECONNREFUSED`, `WSAENETUNREACH` or `WSAETIMEDOUT` the application may call `connect` again on the same socket.

**SIGPIPE mechanisms (behind §8's `SIGPIPE` rule):**

| Platform | `MSG_NOSIGNAL` | `SO_NOSIGPIPE` | Other |
|---|---|---|---|
| Darwin | macOS 11+ | yes | `fcntl(F_SETNOSIGPIPE / F_GETNOSIGPIPE)` (73/74) sets the same `SO_NOSIGPIPE` (`bsd/sys/fcntl.h:337-338`; `bsd/kern/kern_descrip.c:2944-2975`) |
| Linux, Android | yes (`include/linux/socket.h:334`; bionic `sys/socket.h:234`) | no | `SIGPIPE` is raised in `sk_stream_error` unless `MSG_NOSIGNAL` is set (`net/core/stream.c:193-194`) |
| FreeBSD | yes (`sys/sys/socket.h:476`) | yes | checked together in `sosend` (`uipc_socket.c:2688-2689`) |
| OpenBSD | yes (`sys/sys/socket.h:516`) | **no** | no per-socket mechanism: only `MSG_NOSIGNAL` per call (`uipc_syscalls.c:790`), or ignoring the signal process-wide |
| Windows | n/a | n/a | no signal |

POSIX also says EPIPE "shall still be returned" when `MSG_NOSIGNAL` suppresses the signal.

### Error codes per operation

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
| `readableByteCount`, `isAtOutOfBandMark` | n/a (Windows only) | `WSAENETDOWN`, `WSAEINPROGRESS`, `WSAENOTSOCK`, `WSAEFAULT` (the `ioctlsocket` sdk-api page) |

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

## SYS-0022 Socket Messages

### Message calls

`maximumBufferCount` publishes the limit the vectored forms here and in 12.2 already enforce, so callers that cap batches (NIO reads `UIO_MAXIOV` from libc, `System.swift:458-499`, with a placeholder of 64 on Windows) need no C import.

**Implementation note:** never pass a non-NULL `msg_control` with length 0 (Darwin `EINVAL`, `uipc_syscalls.c:1340-1344`). The unsafe forms map an empty `ancillary` to NULL/0. The safe forms always pass one `iovec`, even for an empty span, and the pointer forms here and in 12.2 turn an empty `buffers` into one zero-length `iovec` (Windows: `WSABUF`), because Darwin rejects zero iovecs with `EMSGSIZE` (12.8). The docs say that for portable control-only receives, the caller should leave at least one byte of free capacity: OpenBSD's `recv(2)` warns that implementations differ when the buffer is missing or empty.

- **Windows:** `WSASend`, `WSASendTo`, `WSARecv`, `WSARecvFrom`, called with `lpOverlapped = NULL`. These take `WSABUF` arrays on **any** socket type, stream included, so this group is the vectored path for streams on Windows. It's also why the group is separate from `sendMessage`/`receiveMessage` (12.6).

### Ancillary message types

`cmsg_type` values collide across levels: Linux `SCM_RIGHTS` (socket) and `IP_TOS` (ip) are both 1.

| Member | Level | Darwin | Linux (glibc, musl, Android) | FreeBSD | OpenBSD | Windows | Payload | Enabled by |
|---|---|---|---|---|---|---|---|---|
| `rights` | socket | `SCM_RIGHTS` 1 | 1 | 1 | 1 | -- | `int[]` | (send) |
| `timestamp` | socket | `SCM_TIMESTAMP` 2 | `SCM_TIMESTAMP` 29 (63 with 32-bit time64) | `SCM_TIMESTAMP` 2 | `SCM_TIMESTAMP` 4 | -- | `timeval` | `SocketOption.timestamp` |
| `timestampNanoseconds` | socket | -- | `SCM_TIMESTAMPNS` 35 (64) | -- | -- | -- | `timespec` | `SO_TIMESTAMPNS`: not included (no adopter) |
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

- **`isTruncated`:** reports only a partial copy, which Darwin and OpenBSD make. Linux and FreeBSD never set it (Linux rewrites `cmsg_len`; FreeBSD copies whole messages), so the portable truncation test is `flags.contains(.controlTruncated)` on the `ReceivedMessage`. The doc says so.
- Implementation: swift-system main has `_RawBuffer` (`Internals/RawBuffer.swift:11`), but it's `internal`, not `@usableFromInline`, so `@_alwaysEmitIntoClient` code needs a `@usableFromInline` storage class.
- NIO's `sendmmsg` path writes each message's control data into its own slot of a pooled slab, with up to 1024 slots alive at once (`PendingDatagramWritesManager.swift:154-156`); a message that doesn't fit is a precondition failure (`ControlMessage.swift:355`).

Rule 3 matters because kernels truncate differently (12.8). Darwin and OpenBSD copy a partial message without fixing `cmsg_len` (`uipc_syscalls.c:2104-2110` in xnu; `:1129-1135` in OpenBSD). On Darwin a truncated `SCM_RIGHTS` message therefore carries descriptors the caller must close. On OpenBSD a rights message is never partial: externalizing fails with `EMSGSIZE` first (12.8). Linux rewrites `cmsg_len` to the truncated length (`scm.c:276-281`, `put_cmsg`). FreeBSD copies only whole control mbufs (`uipc_syscalls.c:1010-1021`).

### Layout per platform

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

### Typed ancillary messages

- On Darwin, a nonzero `ipi_ifindex` takes precedence and the kernel ignores `ipi_spec_dst`, sending from an address on that interface (xnu `udp_usrreq.c:1530-1545`); Linux uses both fields. In `in6_pktinfo`, interface index 0 means the kernel chooses when sending (RFC 3542 section 6.1).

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

- **Peeked rights.** `receiveMessage` records in the buffer whether `.peek` was passed. After a peek, Darwin delivers zeroed payloads and FreeBSD delivers kernel pointers instead of descriptors (12.8), so on those platforms `descriptors` returns `nil` and `closeReceivedDescriptors()` skips rights messages. A Linux peek delivers real duplicates, which must be closed like any received descriptor; OpenBSD omits the message. Contents written through `withUnsafeUninitializedCapacity` carry no record: the caller is responsible for them.

**Deferred: credentials** (`SCM_CREDENTIALS` on Linux, `SCM_CREDS`/`SCM_CREDS2` on FreeBSD). Raw access still works through `AncillaryMessageType(level:rawValue:)`. Linux needs `SO_PASSCRED` and a `struct ucred` that glibc hides behind `__USE_GNU`; FreeBSD has two schemes; Darwin hides `struct cmsgcred`; OpenBSD has none. §10's peer credentials cover the common need.

### Windows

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
| the timestamp counter (`SO_TIMESTAMP` message, 0x300A) | future direction | see below |
| messages on `AF_UNIX` | n/a | §2: no ancillary data on Windows `AF_UNIX` (not re-verified here) |

- Windows delivers receive timestamps as an `SO_TIMESTAMP` (0x300A) control message carrying a `UINT64` counter, enabled by the `SIO_TIMESTAMPING` `WSAIoctl` code. The counter's unit depends on whether it is `QueryPerformanceCounter` time or the network adapter's clock.

Behavior (verified unless marked):

- **Datagram and raw only, for both calls.** "The **WSARecvMsg** function can only be used with datagrams and raw sockets" (`nc-mswsock-lpfn_wsarecvmsg.md:170`). `WSASendMsg` says the same (`nf-winsock2-wsasendmsg.md:330`).
- **`WSASendMsg` is exported, but its doc page disagrees with itself.** The requirements list Ws2_32.dll and Ws2_32.lib (`nf-winsock2-wsasendmsg.md:25-26`), mingw declares it (`winsock2.h:1251`), and windows-sys links it from `ws2_32.dll` (`WinSock/mod.rs:151`). The remarks on the same page say the pointer "must be obtained at run time" with `SIO_GET_EXTENSION_FUNCTION_POINTER` and `WSAID_WSASENDMSG` (`:333-337`; GUID `a441e712-754f-43ca-84a7-0dee44cf606d`, mingw `mswsock.h:239`). NIO follows the remarks (`BSDSocketAPIWindows.swift:367-398`, swift-nio `b440f7b`); its comment that Winsock doesn't export `WSASendMsg` is contradicted by ws2_32's import library (mingw `ws2_32.def.in:86`) and windows-sys. System links it directly. A call to the export still reaches the socket's own provider: `SIO_BSP_HANDLE` exists so that "the provider intercept the WSASendMsg function" (`winsock-ioctls.md:136`), and the Provider-Specific Extension Mechanism page lists `WSASendMsg` among the extension functions "exported from Ws2_32.dll". If a provider turns out to need the run-time lookup, System looks up `WSAID_WSASENDMSG` per call, like `WSARecvMsg`; the API doesn't change.
- **`WSARecvMsg`** comes from `WSAIoctl(SIO_GET_EXTENSION_FUNCTION_POINTER, WSAID_WSARECVMSG)` (GUID `f689d7c8-6f1f-436b-8a53-e54fe351c322`; mingw `mswsock.h:212`; windows-sys `WSAID_WSARECVMSG`). The pointer belongs to "the associated service provider" (`winsock-ioctls.md:191`).
  - **Per call:** `receiveMessage` looks it up on every call, on the socket it reads, and keeps nothing; a failed lookup throws its `SocketError`. No internal state, so no exception to the emission rule.
  - Why not cache: the pointer belongs to the socket's provider and is called "directly without passing through the Ws2_32.dll" (Provider-Specific Extension Mechanism). quinn-udp's once-per-process pointer, looked up on an `AF_INET` helper socket, crashed Firefox in a startup loop with the `SC2WSP.dll` layered provider installed (Mozilla bug 2068899; fixed by quinn commit `5c138a84`, "resolve WSARecvMsg per socket", in quinn-udp 0.6.2). Per (family, type, protocol), as .NET does, is unsound for adopted sockets and needs a `getsockopt` per call to learn the key. Per socket needs storage `SocketDescriptor` doesn't have, and a handle-keyed table breaks on handle reuse.
  - Who does what (verified in source): swift-nio per call (`BSDSocketAPIWindows.swift:168-173, 310-337`); quinn-udp per socket since 0.6.2; .NET per triple (`DynamicWinsockMethods.cs`); Go (`loadWSASendRecvMsg`, `connectExFunc`), msquic (`datapath_winuser.c:404`) and CPython (`overlapped.c:192`) per process on an `AF_INET` helper socket.
  - Cost of the per-call `WSAIoctl`: unmeasured. Full research: project doc `claude/sockets-wsarecvmsg-cache-research.md`.
- **Flags in.** `WSARecvMsg` takes its input flags in `WSAMSG.dwFlags`, not as a parameter. The only one is `MSG_PEEK`, which is "valid only for non-overlapped sockets" (`nc-mswsock-lpfn_wsarecvmsg.md:218-230`). System's sockets are overlapped (§8), but a call with `lpOverlapped` and `lpCompletionRoutine` both `NULL` "is treated as a non-overlapped socket" (same page, remarks). So `peek` should work. Unverified on a running system. **Kept**, with a note in the pitch that it needs testing on Windows; more research or a Windows run is still wanted. Alternatives: keep the TODO until tested; throw `.notSupportedOnSocket` for `peek` on Windows.
- **Truncation is an error on Windows.** If the datagram or the control data is truncated, the call fails with `WSAEMSGSIZE`, and "it is up to the application to determine what was truncated by checking for MSG_TRUNC and/or MSG_CTRUNC" (`ns-ws2def-wsamsg.md:175-176`).
  - `receiveMessage` turns `WSAEMSGSIZE` into a normal `ReceivedMessage` whose flags include `.dataTruncated` and/or `.controlTruncated`, matching Unix and §2's note. That makes these the only Windows calls where `WSAEMSGSIZE` is not thrown.
  - Unverified: whether `lpdwNumberOfBytesRecvd` is set when the call fails with `WSAEMSGSIZE`. Design: System sets the count to 0 before the call and advances by what Winsock reports (at most the free capacity), which is memory-safe whether or not it's set. Evidence it is set: socket2's Windows CI asserts the truncated count from `WSARecv`/`WSARecvFrom` (`recv_vectored_truncated`, `recv_from_vectored_truncated`); .NET's synchronous `ReceiveMessageFrom` returns `WSARecvMsg`'s count on `MessageSize` (`Socket.cs`), untested on Windows. Alternatives considered: throwing `.messageTooLong`, as `receive` does (not chosen: drops the datagram); zero-filling the free capacity and advancing by all of it (not chosen: wrong length when only control data is truncated).
  - `receive(intoBuffers:)` (`WSARecv`) keeps throwing, as `receive` does (Appendix B).
- **`WSAMSG` doc vs header.** The WSAMSG page shows `UINT cmsg_len` (`ns-ws2def-wsamsg.md:199`), but the header and metadata use `SIZE_T`. The layout follows the header.

### Batches

- `recvmmsg` checks its timeout only after each datagram arrives (`net/socket.c:3090-3100`), so it can't bound the wait for the first one; FreeBSD's libc does the opposite and bounds only the first.
- An error after the first message ends the call short. Linux `recvmmsg` stores it (except `EAGAIN`) as the socket's pending error, so the next call or `SO_ERROR` reports it; elsewhere it is dropped and recurs only if the next call hits it again.

| Platform | Availability | Mechanism | `msg_len` type | Count type | Source |
|---|---|---|---|---|---|
| Linux, Android | yes | syscalls; `sendmmsg` clamps the count to `UIO_MAXIOV` (1024), `recvmmsg` doesn't (bionic: in the base `LIBC` version with no `__INTRODUCED_IN`, so available at every supported API level) | `unsigned int` | `unsigned int` | `include/linux/socket.h:108-111`; `net/socket.c:2827-2828`; bionic `socket.h:92-94, 288-290` |
| musl | yes | on 64-bit, `sendmmsg` loops over `sendmsg` and clamps the count to `IOV_MAX`; on 32-bit, and for `recvmmsg` everywhere, it's the syscall | `unsigned int` | `unsigned int` (flags `unsigned int`) | `sys/socket.h:63-71`; `src/network/sendmmsg.c:7-28` |
| FreeBSD | yes (FreeBSD 11.0+) | **libc loop** over `sendmsg`/`recvmsg`, not a syscall | **`ssize_t`** | `size_t` | `socket.h:680-682, 722-731`; `lib/libsys/sendmmsg.c`; `send.2`/`recv.2` HISTORY |
| OpenBSD | yes (OpenBSD 7.2+) | syscalls 116/117 | `unsigned int` | `unsigned int` | `socket.h:499-502, 583-588`; `syscalls.master:244-247`; `send.2`/`recv.2` HISTORY |
| Darwin | **unavailable** | `sendmsg_x`/`recvmsg_x` exist (syscalls 480/481) but are declared only in the private `socket_private.h` | | | `syscalls.master:735-736`; `socket_private.h:397-414` |
| Windows | unavailable | no such call | | | |

- **`CInterop.MMsgHdr` is System's own layout-equivalent struct** (`{ msghdr, msg_len }`, with `msg_len` typed per platform). glibc declares `struct mmsghdr` and both functions only under `__USE_GNU` (`socket/sys/socket.h:88-90, 195, 235`), so Swift's Glibc module can't see them. That's NIO's SR-6772 workaround (`CNIOLinux.h:81-99`). The implementation calls them through System's C shim.

### Per-platform behavior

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

### C structs

- swift-nio builds `msghdr` by hand in four places and keeps a Windows shim that renames `WSAMSG` fields. Under `MemberImportVisibility` (SE-0444), a typealias such as `CInterop.MsgHdr` names the type, but its C fields need the C module's import (tested with Swift 6.1.3).

System never redeclares `init()` on a C struct: a file that imports both System and the C module would get an ambiguous `init()` (swift-nio mapping, tested with Swift 6.1.3 under `MemberImportVisibility`). Zero values come from labeled initializers or static properties.

### Constants used only by the typed decoders

`SO_TIMESTAMPNS` (Linux 35 / 64, `asm-generic/socket.h:110, 114, 164, 171`) is left out: no surveyed package uses it, and the typed API doesn't need it. The `rawTimestamp` decoder still reads `SCM_TIMESTAMPNS` when a caller enables the option through §9's raw form.

| Section | Member | C | Availability | Reason |
|---|---|---|---|---|
| §2 `MessageFlags` | `waitForOne` | `MSG_WAITFORONE` | Linux and Android 0x10000 (kernel `include/linux/socket.h:336`; glibc `bits/socket.h:245`, musl `sys/socket.h:346`, bionic `sys/socket.h:236`), FreeBSD 0x80000 (`socket.h:480`), OpenBSD 0x1000 (`socket.h:518`) | the only way to make a blocking `recvmmsg` return after the first datagram |
| §3 `IPOption` | `receiveDestinationAddress` | `IP_RECVDSTADDR` | Darwin 7, FreeBSD 7, OpenBSD 7 | the only IPv4 packet-info path on FreeBSD and OpenBSD |
| §3 `IPOption` | `receiveInterface` | `IP_RECVIF` | Darwin 20, FreeBSD 20, OpenBSD 30 | as above; not on Windows (see below) |
| §3 `IPOption` | `receiveExplicitCongestionNotification` | `IP_RECVECN` | Windows 50 (windows-sys; `ipproto-ip-socket-options.md:43`) | Windows's documented ECN receive path (NIO's ECN feature) |
| §3 `IPv6Option` | `receiveExplicitCongestionNotification` | `IPV6_RECVECN` | Windows 50 (`ipproto-ipv6-socket-options.md:41`) | as above |

**`receiveInterface` on Windows:** unavailable. Windows documents the option (24) but not its control message, and reports the interface through `receivePacketInfo`'s `IN_PKTINFO`.

Known constants not included: `MSG_DONTWAIT`, `MSG_ERRQUEUE`, `MSG_ZEROCOPY`, `MSG_CONFIRM`, `MSG_MORE` (Linux; Windows also defines `MSG_ERRQUEUE`); `MSG_BCAST`, `MSG_MCAST`, `MSG_PARTIAL`, `MSG_PUSH_IMMEDIATE`, `MSG_INTERRUPT` (Windows); `SCM_CREDENTIALS`, `SCM_SECURITY`, `SCM_PIDFD`, `SO_PASSCRED`, `SO_PASSRIGHTS`, `SO_RIGHTS_NOTRUNC` (85; in today's mainline, the release isn't checked), `SO_TIMESTAMPNS` (Linux); `SCM_CREDS`, `SCM_CREDS2`, `SCM_BINTIME`, `SCM_REALTIME`, `SCM_MONOTONIC`, `SCM_TIME_INFO`, `IP_ORIGDSTADDR`, `IP_FLOWID`, `SO_PASSRIGHTS` (0x40000; rights are dropped when it's cleared, `uipc_usrreq.c:3820-3823`) (FreeBSD); `SCM_TIMESTAMP_MONOTONIC`, `SCM_TIMESTAMP_CONTINUOUS` (private, `socket_private.h:573`), `IP_RECVTTL` (Darwin); `IPV6_HOPLIMIT`, `IP_TTL` cmsgs; `IP_ORIGINAL_ARRIVAL_IF`, `SO_TIMESTAMP_ID`, `WSAID_WSASENDMSG` (Windows).

### Error codes

| Operation | Unix (commonly returned) | Windows (commonly returned) |
|---|---|---|
| `sendMessage` | as `send`, plus: `EMSGSIZE` (over `IOV_MAX` iovecs); `EINVAL` (malformed control, wrong payload size, or Linux over 253 descriptors); FreeBSD `EMSGSIZE` (over 254 descriptors on 64-bit, `uipc_usrreq.c:4036-4038`); `EBADF` (a bad descriptor in rights); Linux `ETOOMANYREFS` (too many in-flight descriptors, `af_unix.c:1944`); `ENXIO` (Darwin pktinfo with an unknown interface, `udp_usrreq.c:1519-1530`); Darwin `EINVAL` (control over 1030 bytes on 64-bit, or non-NULL control shorter than a `cmsghdr`, `uipc_syscalls.c:1340-1344, 3288-3307`) and `EMSGSIZE` (zero iovecs, `uipc_syscalls.c:1541-1545`); musl 64-bit `ENOMEM` (`msg_controllen` over `sizeof chbuf`, 1056 bytes, because musl copies control onto the stack to zero the padding, `src/network/sendmsg.c:13-23`); OpenBSD `AF_UNIX` `EINVAL` (a second control message, or one that isn't `SCM_RIGHTS`), `E2BIG` (past one mbuf cluster) and `EMFILE` (past `maxfiles / 10` in flight) (`uipc_usrreq.c:1226-1251`) | `WSAEOPNOTSUPP` (bad flags; a stream socket), `WSAEMSGSIZE`, `WSAEFAULT`, `WSAEINVAL`, `WSAEWOULDBLOCK`, `WSAECONNRESET`, `WSAENETRESET` |
| `receiveMessage` | as `receive`; OpenBSD `EMSGSIZE` when passed descriptors don't fit | `WSAEOPNOTSUPP` (`MSG_PEEK` on a non-datagram socket), `WSAEINVAL` (not bound), `WSAECONNRESET`, `WSAENETRESET`, `WSAEWOULDBLOCK`, `WSAETIMEDOUT`; `WSAEMSGSIZE` becomes flags (12.6) |
| `sendMessages`, `receiveMessages` | as above, per message; an error after the first message ends the call short. Linux (`net/socket.c:2876-2878, 3113-3127`) and OpenBSD (`sys_recvmmsg`, `so->so_error = error`) `recvmmsg` keep it (except `EAGAIN`) as the socket's pending error. FreeBSD's library `recvmmsg` and every `sendmmsg` drop it, and it recurs only if the next call hits it again | n/a |

## SYS-0023 Socket Options

### Option value widths

Facts behind the width table (verified against kernel sources). What happens when the value has the wrong width:

| Platform | Set an 8-byte value on an `int` option | Get into an 8-byte buffer |
|---|---|---|
| Linux | accepted, first 4 bytes read (wrong on big-endian) | writes 4 bytes and reports 4; the upper bytes stay unwritten |
| Darwin, FreeBSD | accepted, first 4 bytes read | |
| OpenBSD | `SOL_SOCKET` and TCP accept it; `IPPROTO_IP` and `IPPROTO_IPV6` reject it with `EINVAL`; multicast TTL and loop take exactly 1 byte | |
| Windows | fails only when the length is too small (docs); larger lengths are undocumented | |

- OpenBSD `IP_MULTICAST_TTL`/`IP_MULTICAST_LOOP` take exactly 1 byte (`ip_output.c:1497`); an `int` is rejected with `EINVAL`.
- FreeBSD `IP_TOS` as a send control message is 1 byte (`udp_usrreq.c:1243-1248`).
- Windows accepts an integer timeout for `SO_RCVTIMEO`/`SO_SNDTIMEO`.
- swift-nio passes an 8-byte `Int` for integer options on glibc Linux (`ChannelOption.swift:21-28`).
- Compile checks: a generic setter beside an `Int` overload makes a `CInt` or `UInt8` argument pick the generic and send its own width, with no diagnostic. A getter with both `T: BinaryInteger` and a loadable-type protocol under `as:` is ambiguous for `Int.self`.

### Typed accessors

| Accessor | Value | Per-platform handling |
|---|---|---|
| `receiveTimeout`, `sendTimeout` | `Duration?` (`nil`: no timeout) | `timeval` on Unix (`_NEW` layout on 32-bit Linux); `DWORD` milliseconds on Windows. C's zero ("never time out") maps to `nil` both ways. Setting zero or a negative value is a precondition failure. Positive values round up to the platform unit and clamp to its maximum. On Windows, a timed-out receive leaves the connection indeterminate, and it should be closed |
| `linger` | `Duration?` | `SO_LINGER_SEC` on Darwin, because `SO_LINGER` counts ticks; Windows `linger` has `u_short` fields (65535 s at most). Values: see "Linger" below |
| `pendingError()` (a method) | `SocketError?` | `SO_ERROR`; 0 is `nil`. Reading it clears it, so it is a method, not a property |
| `peerCredentials` | `PeerCredentials`, a view of the platform's struct; `PeerCredentials?` on Darwin and FreeBSD | Per platform, not unified: `SO_PEERCRED` on Linux, Android (`ucred`: pid, uid, gid) and OpenBSD (`sockpeercred`: uid, gid, pid); `LOCAL_PEERCRED` on Darwin and FreeBSD (`xucred`, a different layout on each; FreeBSD's has `cr_pid`). Darwin's pid is separate calls, `peerProcessID()` and `peerEffectiveProcessID()`. See "Peer credentials" below |
| multicast join and leave, IPv4 and IPv6 | P2 host types plus a `NetworkInterface?` (6.8), or an IPv4 interface address | see "Multicast" below |
| multicast interface, TTL/hops, loop | P2 host types or `NetworkInterface`; `Int`; `Bool` | OpenBSD takes a 1-byte TTL and loop; Windows takes a `DWORD` |

- On Windows, `SO_REUSEADDR` lets one socket take over a port another socket is using, unless that socket set `SO_EXCLUSIVEADDRUSE`.
- swift-nio's public `NIOLinger` is `linger` (`SocketOptionProvider.swift:178, 201, 209`).
- Linger:
  - Positive values round up to whole seconds and clamp to the platform maximum, as the timeouts do: about 327 s on Darwin (the kernel stores a 16-bit count of 1/100 s, and larger values wrap silently before macOS 27; macOS 27 rejects `SO_LINGER` above 32767 with `EDOM`, an intentional change per Apple DTS, developer.apple.com/forums/thread/849180; the clamp stays below it), 32767 s on FreeBSD and OpenBSD, any positive `Int32` on Linux, and 65535 s on Windows.
  - On Linux, `close` blocks for the linger time even on a non-blocking socket; on Windows, a linger that runs out resets the connection, while the other platforms keep sending in the background.

### Multicast

- **`interface: NetworkInterface? = nil`.** `nil` passes index 0 (or `INADDR_ANY`) in C: the kernel joins on the interface its routing table picks for the group (Linux `ip_mc_find_dev`; Darwin `inp_lookup_mcast_ifp`). To leave, pass what the join passed. This removes the magic value from call sites, while §6.8 keeps 0 meaning "none".
- **IPv4 joins by index** use `MCAST_JOIN_GROUP` (`group_req`) where it exists (Darwin, Linux, Android, FreeBSD); `ip_mreqn` with `IP_ADD_MEMBERSHIP` on OpenBSD (which has no `MCAST_JOIN_GROUP`; Darwin would read `ip_mreqn` as `ip_mreq` and drop the index); and on Windows `ip_mreq` with the index written as 0.x.x.x in network byte order, a 24-bit index (Microsoft's IP_MREQ page; its GROUP_REQ page lists no supported client version). See §3.
- **IPv4 joins by address** (`interfaceAddress:`) use `IP_ADD_MEMBERSHIP`/`IP_DROP_MEMBERSHIP` with `ip_mreq`, the one join form every platform accepts. NIO joins this way (`SocketChannel.swift:1266-1285`); switching it to an index would change behavior on an interface with several addresses.
- **`setIPv4MulticastInterface(_: NetworkInterface)`** sits beside the address form, for symmetry with IPv6. Every platform has an index form: `ip_mreqn` on Linux, FreeBSD and OpenBSD; `IP_MULTICAST_IFINDEX` on Darwin; a `DWORD` index on Windows, in network byte order as 0.x.x.x (Windows' getter returns the index in host byte order). The getter returns an address and is unavailable on Windows. What `IP_MULTICAST_IF` reports: Linux the address it was given (0.0.0.0 after the index setter); Darwin and FreeBSD an address of the interface; OpenBSD the interface's first address, even when another was set; Windows an index. An index getter can't work on Linux, whose `IP_MULTICAST_IF` getter reports only the stored address (`ip_sockglue.c`, `mc_addr`), although the setter stores the index too (`mc_index`). A Windows-only index getter could be added later; no caller needs it (swift-nio's `getIPMulticastIF()` wants an address).
- **IPv6** uses `ipv6_mreq`, which takes an index everywhere.
- **`ipv6MulticastInterface()` returns `NetworkInterface?`:** `nil` for 0, which every platform reports when unset (the kernel then routes by destination; Windows calls it the default interface). The setter stays non-optional: Darwin rejects `IPV6_MULTICAST_IF` 0 with `EINVAL` (`in6p_set_multicast_if`, `IF_INDEX_IN_RANGE`), and making the parameter optional later doesn't break callers.
- **Ranges:** TTL is 0...255, a precondition, since OpenBSD's 1-byte form can't hold more; hops are -1...255, and -1 ("the kernel default") is passed through.

### Peer credentials

- What each kernel records: Linux, Android, OpenBSD record uid, gid and pid at connect (Linux: a listener reports its own credentials; -1 when none; pid 0 for a peer outside the caller's pid namespace). FreeBSD records those plus the group list (`xucred`, `cr_pid`). Darwin records uid and the group list (`xucred`, no pid); its `LOCAL_PEERPID`/`LOCAL_PEEREPID` report the peer socket's most recent user (`last_pid`, updated as processes use the socket; `e_pid` if delegated), read at the call and failing with `ENOTCONN` once the peer is gone.
- Open (pitch "Open question"): Darwin and FreeBSD `SOL_LOCAL` is 0 = `IPPROTO_IP` and `LOCAL_PEERCRED` is 1 = `IP_OPTIONS`, so an IPv4 socket gets a 0-byte success. Draft: `PeerCredentials?` on those two platforms, `nil` for a reply that isn't a whole `xucred` (too short, another `cr_version`, or `cr_ngroups` < 1).
- Future directions: Linux `SO_PEERGROUPS`, `SO_PEERPIDFD` (an owned pidfd); Darwin `LOCAL_PEERTOKEN`; Windows `SIO_AF_UNIX_GETPEERPID` (pid only; SDK `afunix.h`, no Microsoft Learn page).

### Windows UDP reset reporting

**Windows `SIO_UDP_CONNRESET` and `SIO_UDP_NETRESET`:** On Windows a UDP receive fails with `WSAECONNRESET` after an ICMP port unreachable, connected or not (KB 263823); `SIO_UDP_NETRESET` does the same for network unreachable; both report by default. Go switches both off on every UDP socket (`net/fd_windows.go`); libuv, quinn and CPython's asyncio ignore the error on receive; .NET and mio do neither. Not chosen: a Windows-only method (System wraps no other `WSAIoctl` control in this pitch); turning reporting off at `open`, as Go does (changes what Winsock reports).

## Implementation

- New API is `@available(System 199, *)`, the placeholder swift-system main uses for unreleased API (`Package.swift:66`, mapped to OS 9999); `StatFS` went from 199 to 1.9.0 (swift-system commit `443e03c`, 2026-11-04). CI builds with `-require-explicit-availability=error`.

## Differences from the pitches noticed while compacting

Only what was noticed while copying; no full comparison was made, and nothing was changed in the pitches.

- `SO_SNDBUF`/`SO_RCVBUF`: the spec's option table said "Linux doubles the value.", and its corner-case table had a row "Linux doubles `SO_RCVBUF`/`SO_SNDBUF`: set 4096, get 8192". Both are left out here: on 2026-12-12 simple doubling was found inexact (Linux caps the value, then doubles it, with a minimum). SYS-0023 line 733 still has a "Linux doubles" row.
- Resolution flags: the spec's table mixed hex and decimal. Only SYS-0020's Appendix table is kept as the reference.
- `closeReceivedDescriptors()` and `descriptors`: the spec says that after a peek on Darwin or FreeBSD, `descriptors` returns `nil` and `closeReceivedDescriptors()` skips rights messages. SYS-0022's doc comment on `descriptors` says so (line 728); its doc comment on `closeReceivedDescriptors()` doesn't. The evidence is the `MSG_PEEK` row under SYS-0022's per-platform behavior above.
- FreeBSD `MSG_PEEK` with `SCM_RIGHTS`: the copied row says the payload holds kernel pointers. SYS-0022 line 1241 is more specific: kernel pointers through FreeBSD 15.0, and -1 for each descriptor on FreeBSD's development branch. The pitch is the newer statement.
- `sin6_flowinfo` byte order (table above): SYS-0020 dropped its row on 2026-12-14. Linux (`__be32`) and Windows (Microsoft's `SOCKADDR_IN6_LH` page: all data except the family is in network byte order) are documented. The Darwin and BSD cells rest only on `ip6.h`'s `IPV6_FLOWINFO_MASK`/`IPV6_FLOWLABEL_MASK`, which apply to the IPv6 header, not the sockaddr field; the implementation still has to settle `flowLabel`'s byte order there.
