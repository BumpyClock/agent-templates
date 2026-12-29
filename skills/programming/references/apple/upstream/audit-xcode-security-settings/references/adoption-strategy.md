# Adoption Strategy

Adding Enhanced Security enables cascaded settings together. Choose validation based on the target's languages, dependencies, and runtime behavior.
An audit identifies gaps. Changes to settings, code, or deployment require authorization for the affected scope.

## Build and platform protections

| Feature | Expected effect | Reference |
|---------|----------|-----------|
| **Security Compiler Warnings** | Compile-time only. Zero runtime cost. Identifies real bugs. | `security-compiler-warnings.md` |
| **Stack Zero Initialization** | Reduces exposure of uninitialized stack data. | `stack-zero-init.md` |
| **Read-Only Platform Memory** | No impact on well-behaved code. Blocks post-exploitation. | `readonly-platform-memory.md` |

Check new diagnostics against the affected code. A clean build does not establish runtime compatibility.

## Runtime protections

| Feature | Effort | Reference |
|---------|--------|-----------|
| **Runtime Restrictions** | No changes if using XPC or no IPC. Review needed only for raw Mach IPC. | `runtime-restrictions.md` |
| **Typed Allocators** | No changes for standard `malloc`/`free`. Update custom allocator wrappers if present. | `typed-allocators.md` |

Exercise the affected IPC and allocation paths. For raw Mach IPC, check the Mach IPC conformance requirements.

## Annotation and code hardening

| Feature | Effort | Reference |
|---------|--------|-----------|
| **Pointer Authentication** | Add `__ptrauth` qualifiers to security-critical function/data pointers. Review pointer casts. | `pointer-authentication.md` |
| **C++ Stdlib Hardening** | Fix out-of-bounds container access and unsafe buffer operations. | `cpp-hardening.md` |

Prioritize affected parsers, network handlers, IPC, and authorization logic.

For separately authorized C bounds-safety adoption, read the [C bounds-safety guide](../../adopt-c-bounds-safety/guide.md).

## Hardware-dependent protections

These require specific hardware and OS versions.

| Feature | Requirement | Reference |
|---------|------------|-----------|
| **Hardware Memory Tagging** | iPhone/iPad with an A19 chip or later; Mac/Vision Pro with an M5 chip or later | `hardware-memory-tagging.md` |

For an authorized rollout, test in soft mode on supported hardware before enforcement.
Soft mode produces simulated crash reports without terminating the app. Address reported issues before disabling soft mode.
Do not claim enforcement while soft mode is active.

## Decision Matrix

Use this to decide which features to prioritize based on your codebase:

| If your app... | Prioritize |
|---|---|
| Is pure Swift | Applicable build and platform protections, runtime restrictions |
| Has C code | Build, platform, runtime, and pointer protections; scope C bounds-safety adoption separately |
| Has C++ code | Applicable build and runtime protections, especially C++ hardening |
| Processes untrusted input | All features, prioritize bounds checking and memory tagging |
| Uses Mach IPC | Review runtime restrictions carefully before enabling |
| Targets MTE-capable hardware (iPhone/iPad with A19+, Mac/Vision Pro with M5+) | Consider hardware memory tagging (start with soft mode) |
| Is a DriverKit extension | All applicable features because of the extension's elevated privilege |
