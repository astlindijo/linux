# 22 · Linux kernel glossary

[Study index](README.md) · [Roadmap](21-learning-roadmap.md) · [Interview questions](23-interview-questions.md) · [Practical projects](24-practical-projects.md)

## Start with a scenario

A program reads bytes from a file. Its descriptor refers to an open file. The kernel enters the read path, consults the selected file operations, and supplies bytes or an error to the caller. A cache miss or device request may cause the caller to wait. When its wait completes, the task can become runnable and compete for a CPU again.

```mermaid
flowchart LR
    A[User task] --> B[System call]
    B --> C[File descriptor]
    C --> D[VFS file operations]
    D --> E[Cached data or I/O]
    E --> F[Return value and userspace buffer]
```

Read from left to right to connect a user-visible call to kernel objects. In a trace, also account for scheduler transitions, signals, errors, and architecture-specific entry.

## Processes and execution

See [Process management](05-process-management.md), [Scheduling](06-cpu-scheduling.md), and [System calls](08-system-calls.md). [Task structure](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/sched.h#L836-L860)

| Term | Meaning |
| --- | --- |
| ABI | Binary interface covering details such as registers, data layouts, and argument or result conventions. |
| EL0 / EL1 | ARM64 exception levels commonly used for applications and the kernel, respectively, in the guest setup used here. |
| System call | Application request for a kernel service through the platform's syscall ABI. |
| Exception | Architectural transfer to exception handling. A synchronous exception is tied to the instruction stream, as with a fault or a system call. ARM64 exception handling also covers asynchronous interrupts. |
| Interrupt | Asynchronous event delivered to a CPU, commonly by a device or timer. |
| Task | Kernel representation of a schedulable execution context, associated with a `task_struct`. |
| Process / thread | Common user-space distinction between a resource-owning program instance and its execution streams. Linux task relationships and shared resources model both. |
| PID / TGID | Identifier of a task and identifier of its thread group, as viewed in a PID namespace. |
| Runnable | Eligible to be scheduled. Linux's running state also covers tasks executing on a CPU. |
| Runqueue | Scheduler state maintained for a CPU, including runnable workload organized by scheduling class. |
| Context switch | Transfer of CPU execution from one task to another, with relevant execution state restored for the new task. |
| Preemption | Interruption of current task execution so another eligible task can run. |
| Scheduling class | Group of scheduler operations that implement a family of policies. |
| CPU affinity | Set of CPUs on which a task is allowed to execute. |
| Wait queue | Kernel mechanism for managing tasks waiting for a condition to become true. |
| Signal | A mechanism for delivering asynchronous notices or certain synchronous exceptions to a task or group. |
| Softirq | Deferred kernel execution context used for work such as networking and timers, with constraints on sleeping. |
| Workqueue | Mechanism for scheduling work items, commonly processed by kernel worker threads. Consult the workqueue type for execution-context restrictions. |

## Memory, concurrency, and lifetime

See [Memory management](07-memory-management.md) and [Interrupts and concurrency](12-interrupts-concurrency.md).

| Term | Meaning |
| --- | --- |
| Virtual address | Address in an address space which hardware and software translate under the active memory configuration. |
| Page table | Hierarchy of entries used to describe address translation and access attributes. |
| TLB | Processor cache of address-translation information. |
| VMA | Virtual memory area, an interval with shared mapping properties within an address space. |
| Page fault | Exception associated with a memory access that needs fault handling because of translation state or permissions. |
| Copy-on-write | Deferral of a private copy until a writer needs its own version of shared underlying data. |
| Folio | Kernel abstraction for one or more contiguous base pages managed together with alignment and lifetime rules. |
| Buddy allocator | Physical page allocator built around power-of-two blocks that can be split and coalesced. |
| Slab allocator | Allocator that organizes reusable kernel objects in caches backed by pages. |
| Reclaim | Recovery of memory for reuse, for example through eligible cache eviction or swap activity. |
| RSS | A process accounting measure for resident pages. Shared pages can contribute to several processes' RSS. |
| Mutex | Sleepable mutual-exclusion primitive that requires an appropriate execution context. |
| Spinlock | Lock with atomic-context semantics in traditional configurations. PREEMPT_RT changes the behavior of ordinary spinlock types. |
| Atomic operation | Operation with an atomicity guarantee under its API and memory-ordering rules. |
| Memory barrier | Primitive enforcing specific ordering guarantees for observed memory operations. |
| RCU | Read-copy-update, which supports read-side access under a defined contract and delays reclamation until pre-existing readers have passed a grace period. |
| Reference count | Count of active ownership references that helps decide when an object may be destroyed. |
| Lockdep | Kernel facility for tracking lock classes and diagnosing certain incorrect locking dependencies when enabled. |
| Completion | Synchronization primitive for waiting until a specific event is signaled. |

## Files, devices, and I/O

See [Filesystems](09-file-systems.md), [Device drivers](10-device-drivers.md), and [Storage and I/O](15-storage-and-io.md). [Read syscall](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L685-L706) · [VFS read dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L534-L563)

| Term | Meaning |
| --- | --- |
| VFS | Virtual Filesystem layer providing common objects and interfaces for filesystem implementations. |
| File descriptor | Process-visible integer indexing an open descriptor table entry. |
| Open file description | Kernel record of an open instance and details such as file offset and status flags, often shared after descriptor duplication. |
| Inode | Filesystem object representation containing metadata and filesystem-specific associations. |
| Dentry | Cache object representing a name within a directory lookup context. A negative dentry can represent absence. |
| Superblock | VFS representation of a filesystem instance. |
| Mount | Attachment of a filesystem tree in a mount namespace. |
| Page cache | Kernel cache for file-backed data, using folios in the current source. |
| Writeback | Transfer of dirty cached data or metadata toward backing storage. |
| Block device | Device exposing block-oriented storage operations. |
| Character device | Device typically accessed as a stream or via operation-specific interfaces through file operations. |
| DMA | Device access to memory under mappings and coherency rules supplied by the relevant APIs. |
| IOMMU | Hardware translation and protection for device memory accesses when supported and configured. |
| Device Tree | Structured description of hardware and platform data used for device discovery and configuration. |
| MMIO | Device registers or regions made accessible through mapped address ranges and architecture-aware I/O accessors. |
| Probe / remove | Driver lifecycle callbacks run for a matching device and on its removal or unbinding, when defined by the bus and driver. |
| `copy_to_user` | Kernel API for transferring data to user memory, returning a count of bytes that were not copied. |

## Configuration, isolation, and observability

| Term | Meaning |
| --- | --- |
| Kconfig | Configuration language and tools used to select kernel features and dependencies. |
| Kbuild | Kernel build system that constructs images, modules, and related objects based on configuration and make rules. |
| `Image` / `vmlinux` | In the ARM64 build used here, the bootable kernel image and the linked ELF artifact, respectively. |
| Initramfs | Archive unpacked into the early root filesystem, which can supply an initial user-space program. |
| Module | Kernel object that can be loaded or built in, according to configuration and implementation. |
| Built-in | Code linked into the kernel image, commonly selected with a Kconfig value of `y`. |
| Namespace | Mechanism controlling which instance of certain resources a process observes. |
| Cgroup | Hierarchical mechanism for organizing processes and applying controllers for accounting or resource management. |
| Tracepoint | Instrumentation site with a defined event interface when the relevant instrumentation is enabled. |
| tracefs | Filesystem interface used for tracing controls and output. |
| procfs | Virtual filesystem exposing process and kernel information, usually mounted at `/proc`. |
| sysfs | Virtual filesystem reflecting kernel objects and selected attributes, usually mounted at `/sys`. |
| QEMU system emulation | Virtual machine model supplying CPU, memory, and virtual devices to a guest kernel. |
| Guest | Operating system running inside a virtual machine, with its own kernel and configuration. |

## Advanced distinctions

| Pair | Practical check |
| --- | --- |
| Context switch and privilege transition | Look for a task identity change when explaining a syscall entry. A privilege transition alone can occur within the same task. |
| Reachability and ownership | Identify what keeps an object valid across the entire interval in which another task can remove it. |
| Visibility and ordering | State the guarantees for an operation and the order in which another CPU may observe related operations. |
| Successful write and durable storage | Explain where data resides after the call and which interfaces and filesystem guarantees support persistence. |
| Tracepoint and internal function | Record which interface your analysis depends on and whether the symbol has an externally supported stability contract. |

## Misconceptions, questions, and takeaways

- A task waiting for a condition consumes elapsed time even when it consumes little CPU time.
- Several descriptors can refer to the same open file description and share its offset.
- Module state depends on kernel configuration and guest policy. A filesystem listing of modules alone gives an incomplete picture of built-in functionality.

1. What objects connect a path string to an inode, and which object is reached directly from a descriptor?
2. What additional context is needed before choosing a synchronization primitive?
3. How would you distinguish a page fault, an interrupt, and a context switch in a narrative of one read?

Use the glossary to name the object, execution context, and lifetime at every step of a source path. The pinned code gives these terms their exact meaning for this study.
