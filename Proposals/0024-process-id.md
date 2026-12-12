# ProcessID

* Proposal: [SYS-0024](0024-process-id.md)
* Authors: [Michael Ilseman](https://github.com/milseman)
* Review Manager: TBD
* Status: **Draft**
* Implementation: TBD
* Review: TBD

#### Revision history

* **v1** Initial version

## Introduction

We propose adding `ProcessID` to Swift System: a type for process IDs, with `current` and `parent` accessors. On Unix it wraps the C `pid_t` type; on Windows, the `DWORD` that Windows uses for process IDs.

## Motivation

Packages that put process IDs in their API either name a C type or define a wrapper of their own:

* swift-subprocess defines a public `ProcessIdentifier` per platform. Its `value` is a `pid_t` on [Darwin](https://github.com/swiftlang/swift-subprocess/blob/8f099c6ee12d9b31e1050e9b25daf96bfd7afae4/Sources/Subprocess/Platforms/Subprocess+Darwin.swift#L624) and the [other Unix platforms](https://github.com/swiftlang/swift-subprocess/blob/8f099c6ee12d9b31e1050e9b25daf96bfd7afae4/Sources/Subprocess/Platforms/Subprocess+Unix.swift#L889), and a `DWORD` on [Windows](https://github.com/swiftlang/swift-subprocess/blob/8f099c6ee12d9b31e1050e9b25daf96bfd7afae4/Sources/Subprocess/Platforms/Subprocess+Windows.swift#L964), so its public API names a C type.
* grpc-swift-nio-transport defines [`UnixDomainSocketCredentials.ProcessID`](https://github.com/grpc/grpc-swift-nio-transport/blob/ab9fd93b1352f0cb720573ac03acf3ba997df017/Sources/GRPCNIOTransportCore/UnixDomainSocketCredentials.swift#L42), its own wrapper over an `Int32`.

System itself needs one next: the Socket Options proposal ([SYS-0023](0023-socket-options.md)) returns process IDs from peer credentials, in `PeerCredentials.processID` and, on Darwin, `peerProcessID()` and `peerEffectiveProcessID()`.

Released System wraps `uid_t` and `gid_t` as `UserID` and `GroupID`. A `ProcessID` in System gives these packages one shared type and lets them drop the C import from their API.

## Proposed solution

```swift
import System

let me = ProcessID.current
#if !os(Windows)
let myParent = ProcessID.parent
#endif

// Code that still calls C converts through the raw value.
let raw: CInterop.ProcessID = me.rawValue
let same = ProcessID(raw)
```

`ProcessID` follows the shape of `UserID` and `GroupID`: a `@frozen` `RawRepresentable` struct over a `CInterop` typealias, with both a labeled and an unlabeled initializer.

## Detailed design

On Unix:

```swift
@available(System 199, *)
extension CInterop {
  /// The C `pid_t` type for process and process group IDs.
  public typealias ProcessID = pid_t
}

/// A Swift wrapper of the C `pid_t` type.
@frozen
@available(System 199, *)
public struct ProcessID: RawRepresentable, Sendable, Hashable, Codable {
  /// The raw C `pid_t`.
  public var rawValue: CInterop.ProcessID

  /// Creates a strongly-typed `ProcessID` from the raw C value.
  public init(rawValue: CInterop.ProcessID)

  /// Creates a strongly-typed `ProcessID` from the raw C value.
  public init(_ rawValue: CInterop.ProcessID)
}

#if !os(WASI)
@available(System 199, *)
extension ProcessID {
  /// The process ID of the calling process.
  ///
  /// The corresponding C function is `getpid`.
  public static var current: ProcessID { get }

  /// The process ID of the parent of the calling process.
  ///
  /// If the parent process exits,
  /// the system gives the calling process a new parent,
  /// typically the system's init process,
  /// so this value can change over the life of the process.
  ///
  /// On Linux, a process whose parent is outside its PID namespace, such as a
  /// container's first process, gets 0.
  ///
  /// The corresponding C function is `getppid`.
  public static var parent: ProcessID { get }
}
#endif
```

On Windows:

```swift
@available(System 199, *)
extension CInterop {
  /// The C type of a process ID, which Windows spells `DWORD`.
  public typealias ProcessID = DWORD
}

/// A Swift wrapper of a Windows process ID, a `DWORD`.
///
/// An ID names a process from its creation until the last handle to it
/// closes, even after the process exits. After that, Windows can give the ID
/// to a new process, so to refer to one process, keep a handle to it open.
@frozen
@available(System 199, *)
public struct ProcessID: RawRepresentable, Sendable, Hashable, Codable {
  /// The raw C process ID.
  public var rawValue: CInterop.ProcessID

  /// Creates a strongly-typed `ProcessID` from the raw C value.
  public init(rawValue: CInterop.ProcessID)

  /// Creates a strongly-typed `ProcessID` from the raw C value.
  public init(_ rawValue: CInterop.ProcessID)
}

@available(System 199, *)
extension ProcessID {
  /// The process ID of the calling process.
  ///
  /// The corresponding C function is `GetCurrentProcessId`.
  public static var current: ProcessID { get }
}
```

All members are `@_alwaysEmitIntoClient`. The type exists on every platform System supports, including WASI; `current` exists everywhere except WASI, and `parent` everywhere except Windows and WASI.

## Source compatibility

This proposal is additive. Code that imports System and another module that declares a top-level `ProcessID` may need to qualify the name.

## ABI compatibility

This proposal is additive and ABI-compatible with existing code; `ProcessID` is `@frozen` and its members are `@_alwaysEmitIntoClient`.

## Implications on adoption

This feature can be freely adopted and un-adopted in source code without affecting source or ABI compatibility. Packages can replace their own wrappers with it, or keep them and convert through `rawValue`.

## Future directions

* A type for a process descriptor or handle (a pidfd on Linux and Android, a process descriptor from `pdfork` on FreeBSD, a process `HANDLE` on Windows), which refers to one process for as long as it's open.
* Process group IDs. On Unix, `CInterop.ProcessID` is already documented as the type for both process and process group IDs.

## Alternatives considered

### `CInterop.ProcessID` alone

We considered adding only `CInterop.ProcessID`, with no wrapper type. That would leave a bare integer in API that already uses `UserID` and `GroupID` beside it, and packages would keep defining wrappers of their own.

### A fixed integer raw value

We considered a fixed integer raw value, `Int32` or `Int`. But the C type differs by platform (`pid_t` on Unix, `DWORD` on Windows), so a fixed integer type would need a conversion at every call into C. `CInterop.ProcessID` matches the platform exactly.

### One type for IDs and handles

We considered one type that also carries a process descriptor or handle, as swift-subprocess's `ProcessIdentifier` does: it holds a pidfd on Linux and Android, a process descriptor on FreeBSD, and process and thread `HANDLE`s on Windows, which it must close. But a process ID is a plain value that anyone can copy, and the system can give it to a new process once the old one is gone, while a descriptor or handle refers to one process for as long as it's open. Keeping `ProcessID` a plain value lets it be `Sendable`, `Hashable` and `Codable` with no cleanup, and leaves ownership to a separate type.
