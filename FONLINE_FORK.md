# FOnline fork of AngelScript

This is a fork of AngelScript maintained for the FOnline engine and Last Frontier. It is not the
official AngelScript. Do not report problems with it to Andreas Jonsson; use this repository's tracker.
The original library is at https://github.com/anjo76/angelscript (https://www.angelcode.com/angelscript/).

`LICENSE.md` and the copyright headers of the sources are unchanged (zlib-style license,
Copyright (c) 2003-2025 Andreas Jönsson). Altered files are plainly marked as such by this document and
the git history.

## Base

- Upstream: `anjo76/angelscript`, commit `0e6b5503` (2026-08-17, "2.39.0 WIP").
- Upstream moved on after the base (2.39.0 release `cd01f495`, 2026-11-09). Merging upstream into this
  fork is expected work, not an exception.

## Why this is a fork

Upstream pull requests are the preferred route for fixes that do not depend on our design, and those
are sent separately. This fork exists because the changes below alter the language, the bytecode format
and the native-call ABI; upstream cannot accept them as they are, and keeping them as a patch set on a
vendored copy (about 400 locally marked regions) made every upstream update a manual port.

## What differs from upstream

All changes are in `sdk/angelscript/`; most regions carry a `(FOnline Patch)` comment.

1. **Language extensions.** Nullable handles `T?` with smart-cast narrowing, an opt-in
   `disallowNullableToNonNullable` engine property, implicit handle types, a changed
   `disallowValueAssignForRefType` meaning, separate template instances for nullable subtypes, a
   no-return function trait (`asTRAIT_NORETURN`), and the `asBC_RefCpyChk` bytecode (opcode 201, which
   shifts `asBC_MAXBYTECODE`).
2. **VM stack and native calls.** 8-byte alignment of values on the VM stack, per-type alignment,
   member and init-list element alignment, and a platform-uniform "even argument slot" layout with
   platform-neutral bytecode serialization, so bytecode saved on 64-bit loads on 32-bit and WebAssembly.
   Native-call code for x86, x64 (GCC and MSVC ABIs) and arm64 copies only a value's own bytes.
3. **Threading.** `AS_MODERN_THREADS` replaces the platform threading code with standard C++
   mutexes, `thread_local` storage and atomics; `gcFlag` is atomic; GC list lengths and the lazily
   assigned type id are read under the engine locks.
4. **Context hooks.** `BeginScriptCall` / `EndScriptCall` callbacks on `asCContext`.
5. **Fixes that also apply to upstream** (to be offered upstream separately, kept here until merged):
   type id re-read after taking the exclusive lock, init-list heap overflow for value types under
   4 bytes, garbage in the upper bytes of `bool` arguments, `SubString` clamping, null `memcpy`/`memset`
   of size zero, `asCAtomic` assertions, shutdown GC drain, `ANGELSCRIPT_LIBRARY_NAME` handling in CMake,
   and a missing assembler now stops the CMake configuration (`FATAL_ERROR` instead of `FATAL ERROR`).

The FOnline engine consumes this fork as a trimmed vendored copy (`ThirdParty/AngelScript/` of the
engine repository, without `add_on`, `docs`, `samples` and `tests`). The script preprocessor and the
engine build glue stay in the engine repository.

## Branches, tags and upstream tracking

- `master` is the fork. `upstream-master` mirrors upstream `master` at the time of the last sync and is
  never modified; upstream changes are merged into `master`, not copied.
- Tags use `<upstream-version>-fo.<n>`, for example `2.39.0-wip-fo.1`; the upstream base is in the tag
  message.
- Before tagging, run the upstream `sdk/tests/test_feature` suite plus the engine script and VM
  regression tests.
- Upstream accepts contributions through GitHub issues and pull requests, but states that contributions
  that are obviously AI generated are rejected. Anything sent upstream must be written, tested and
  explained by a person.
