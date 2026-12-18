# 19 · Engineering design and additional subsystems

[Study guide](README.md) · [Architecture](03-kernel-architecture.md) · [Source walkthroughs](17-source-code-analysis.md)

A system this large is easier to understand by following contracts. Some contracts describe the userspace ABI, some describe a driver operation table, and others specify who owns a reference or holds a lock. The important design question is what can change independently and what conditions permit that change.

```mermaid
flowchart LR
    App["Application using an ABI"] --> Contract["Common Linux subsystem contract"]
    Contract --> Concrete["Architecture, device or filesystem implementation"]
    Concrete --> Resource["Hardware or kernel object"]
    Resource --> Fault["Event, fault or completion"]
    Fault --> Trace["Counters and tracepoints"]
    Trace --> Evidence["Validate the contract under workload"]
```

## Principles you can find in code

| Principle | Source-level behavior and trade-off |
|---|---|
| Modular architecture and portability | VFS operation tables separate general file operations from filesystem behavior. Shared kernel code calls architecture hooks for CPU-specific entry and memory work. Abstractions help when they preserve constraints such as alignment, blocking context, and ordering. |
| Performance and scalability | Per-CPU scheduler queues and multiqueue block dispatch divide shared state. Scaling improves when independent CPUs avoid a single hot lock, and cross-CPU balancing still needs coordinated updates. |
| Backward compatibility | The system call ABI and many UAPI structures carry long-lived contracts. Compatibility paths translate different argument layouts where necessary. Kernel-internal interfaces can change across revisions, so compile and test out-of-tree modules against the target kernel. |
| Memory efficiency | Page-cache reuse, lazy allocation, and slab caches reduce repeated work. The corresponding costs are reclaim, accounting, fragmentation, and lifetime rules that are often visible under load. |
| Hardware independence | Device matching, regmap or MMIO helpers, and DMA APIs centralize platform-specific details. Drivers still need to respect hardware-specific semantics and failure modes. |
| Reliability and fault handling | Lookup, probe, I/O, and allocation paths often return error codes or unwind acquired resources. Once an object becomes visible across threads, publication, references, and teardown must agree. |
| Security | Copy helpers validate address-space transitions, permission checks rely on object and credentials, and independently configured policies participate at explicit hooks. |
| Concurrency | Spinlocks protect small critical sections, sleeping locks protect longer sections where blocking is legal, and RCU lets readers use published objects while writers coordinate reclamation. Correctness depends on execution context and a complete lifetime argument. |
| Maintainability | Kconfig represents dependencies, MAINTAINERS identifies ownership, regression tests exercise userspace behavior, and documentation records contracts. A small patch is easier to assess when it preserves known callers and existing configurations. |

## Additional subsystems

| Subsystem | Where to begin and what runs |
|---|---|
| Cryptography | `crypto/` registers algorithms and exposes constant contracts for requesting transforms. Kernel consumers can include storage or networking. CPU features and drivers can select accelerated implementations; asynchronous APIs may defer completion. |
| Power management | `kernel/power/` and `drivers/base/power/` coordinate system sleep and device callbacks. Runtime PM can suspend an idle device without suspending the whole system. Device ordering and outstanding operations affect correctness. |
| Audio | `sound/core/` implements ALSA's reusable interfaces, including PCM stream handling. A ring buffer exchanges sample frames with a driver or DMA engine. A userspace mixer or audio server handles higher-level routing. |
| Graphics | `drivers/gpu/drm/` supplies DRM device, modesetting and buffer infrastructure. GPU memory management, render submission, display scanout and vendor compute interfaces have distinct paths. Desktop compositors and compute runtimes are userspace programs. |
| Timers and timekeeping | `kernel/time/` distinguishes time sources that measure elapsed ticks from clock event devices that deliver scheduled interrupts. Hrtimers provide high-resolution deadline callbacks where supported. Clock selection and adjustment explain why monotonic and realtime clocks answer different questions. |
| Tracing and performance monitoring | `kernel/trace/` supplies ftrace and event infrastructure. `kernel/events/` implements perf event management and interacts with architecture PMUs. A **PMU** is a hardware performance monitoring unit. Tracepoints and counters provide different kinds of evidence. |
| Firmware interfaces | `drivers/firmware/efi/`, `drivers/acpi/`, and `drivers/of/` interface with boot services, ACPI, or device tree facilities. `drivers/base/firmware_loader/` supplies device firmware blobs to requesting drivers using its configured lookup paths. These interfaces connect Linux to data or software supplied outside the kernel. |
| Rust support | `rust/kernel/` exposes Rust-facing kernel interfaces, with C integration and build support under `rust/` and `scripts/`. Rust ownership and borrowing express some lifetime rules, while unsafe code and foreign interfaces still require explicit correctness arguments. |

## Inspect a callback and its cleanup

Read a driver's registration and removal paths alongside the callback that queues work. Identify where a reference is acquired, which context may invoke the callback, and what prevents it from using an object during teardown. Look for error returns that happen after partial setup. Then compare the trace events with the exact transition they measure. In the [driver chapter](10-device-drivers.md), apply the same approach to a PCI driver and a USB device.

**Practice.** Why is removing a device structure after unregistering an interface sometimes too early? How does a stable userspace syscall structure affect adding a field? Which clock would you use to measure scheduling latency across a wall-clock correction?

**Common misconception.** An abstraction makes hardware or concurrency details irrelevant. A good interface exposes the requirements its callers need, such as context, lifetime, alignment, and completion ordering. Follow the [interrupt and concurrency chapter](12-interrupts-concurrency.md) for those requirements and the [practical tracing project](24-practical-projects.md) to observe them.

## Source reading at the studied revision

- Internal interface and userspace distinctions. [`Documentation/process/stable-api-nonsense.rst:3–36`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/stable-api-nonsense.rst#L3-L36)
- Crypto lookup and implementation choice. [`crypto/api.c:338–376`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/crypto/api.c#L338-L376)
- Runtime power management. [`drivers/base/power/runtime.c:65–98`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/base/power/runtime.c#L65-L98)
- ALSA PCM hardware parameters. [`sound/core/pcm_native.c:796–837`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/sound/core/pcm_native.c#L796-L837)
- DRM atomic display state lifetime. [`drivers/gpu/drm/drm_atomic.c:251–279`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/drm_atomic.c#L251-L279)
- Monotonic clock read. [`kernel/time/timekeeping.c:995–1029`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/time/timekeeping.c#L995-L1029)
- Performance event ABI entry. [`kernel/events/core.c:14124–14168`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/events/core.c#L14124-L14168)
- Trace snapshot and read interface. [`kernel/trace/trace.c:3628–3652`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/trace/trace.c#L3628-L3652)
- Driver firmware request API. [`drivers/base/firmware_loader/main.c:941–960`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/base/firmware_loader/main.c#L941-L960)
- Rust kernel crate boundary. [`rust/kernel/lib.rs:3–22`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/rust/kernel/lib.rs#L3-L22)
- Review responsibilities for contributions using generated material. [`Documentation/process/generated-content.rst:63–107`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/generated-content.rst#L63-L107)
