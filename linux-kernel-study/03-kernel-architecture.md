# 03 · Architecture and control flow

[Study guide](README.md) · [Repository map](02-repository-structure.md) · [System calls](08-system-calls.md)

A process has a virtual **address space**, a mapping from the addresses it sees to memory or devices. A CPU **privilege level** determines which instructions and mappings are permitted. Native application code executes at x86-64 CPL3 or Arm64 EL0. Typical kernel execution uses x86-64 CPL0 or Arm64 EL1. Arm64 virtualization and host configurations can involve EL2. A system call changes privilege through a controlled entry point in the same task. A subsequent scheduler decision can switch tasks. A timer interrupt, page fault, and system call all enter privileged code for different reasons.

```mermaid
flowchart TD
    App["Userspace process"] --> Lib["Library or language runtime"]
    Lib --> Entry["Architecture syscall or exception entry"]
    Entry --> Policy["Entry work and security checks"]
    Policy --> Core["Task, scheduler and memory management"]
    Policy --> VFS["VFS, filesystems and block I/O"]
    Policy --> Net["Sockets and network protocols"]
    Policy --> IPC["IPC, namespaces and virtualization"]
    VFS --> Drivers["Bus and device drivers"]
    Net --> Drivers
    Drivers --> IO["MMIO, DMA and device queues"]
    Device["Physical or virtual hardware"] --> IRQ["Interrupt controller and handlers"]
    IO --> Device
    IRQ --> Deferred["Deferred completion and runnable tasks"]
    Deferred --> Core
    Core --> Return["Return to userspace"]
```

## What runs where

| Component | Role and boundary |
|---|---|
| System call entry | Assembly and low-level C save register state and arrange an architecture-specific dispatch. Entry and exit work may include tracing, filters, scheduling, or signal delivery. |
| Task management and scheduling | `task_struct` represents a schedulable execution context. Run queues keep runnable tasks available to scheduling classes. A process can contain multiple tasks sharing selected resources. |
| Memory management | VMAs (virtual memory areas) describe particular regions; page tables implement translations and permissions. A fault can materialize a page lazily, complete copy-on-write, or reject invalid access. |
| VFS | The Virtual File System handles file descriptors, paths, mounts, and common checks. An operation table transfers control to a filesystem or device's implementation. |
| Drivers and hardware model | Buses discover devices, match drivers, and manage resource lifetimes. A driver accesses registers through memory-mapped I/O and may configure direct memory access so a device can move data. |
| Interrupt and timer code | Architecture and interrupt-controller code deliver events. An interrupt handler can acknowledge an event and arrange deferred processing. Interruption by hardware can occur independently of the currently running task. |
| Networking | Sockets are file-backed handles. Protocol implementations track connections and packets. Network device operations communicate with link drivers and virtual interfaces. |
| IPC | Pipes, signals, event descriptors, message queues, shared memory, and futexes support communication or synchronization with different ownership and blocking rules. |
| Security | Credentials, ownership, capabilities, seccomp, and security hooks affect authorization at multiple points. Namespaces and cgroups provide isolation views and resource controls. |
| Virtualization | KVM supplies VM and vCPU interfaces; userspace creates the machine, configures its devices, and runs vCPU threads through ioctls. |
| Modules | Optional compiled kernel code can register a driver or another facility at runtime. Module callbacks still follow the applicable lifetime and concurrency rules within the shared kernel. |

## Follow a blocking operation end to end

Suppose an application reads an uncached range from a regular file on an NVMe SSD. The file descriptor identifies the open file for the current process. The VFS routes the read into a filesystem. On the selected buffered path the filesystem and page cache arrange a block request, and the driver sets device descriptors up and notifies the controller. The scheduler can run other work while the caller waits. Completion may arrive by interrupt, after DMA has transferred data. Completion handling records the result and wakes waiters. The resumed caller can copy data from cached pages and return to userspace. Cache hits can satisfy the read without hardware activity. Error, polling, readahead, and direct I/O change details. [Storage and I/O](15-storage-and-io.md) · [Execution traces](16-execution-traces.md)

A **callback** is a function invoked through a known interface, often a function pointer. An operation table such as `file_operations` allows uniform dispatch to filesystems, devices, and sockets. This explains why `read(fd, ...)` means a regular-file read for one descriptor and a stream read for another. An **interrupt context** is a hardware-event processing context and has restrictions on blocking. Sleepable process context and workqueues cover operations whose completion may require sleeping. A DMA buffer must obey the device's addressing and synchronization constraints even though it is also memory visible to the CPU.

**Exercise.** Sketch two timelines for the same file read, one for a page-cache hit and one for a miss. Mark where the application is in user mode, where the CPU can run another task, and how a completion eventually changes task state.

**Common misconception.** Every system call causes a context switch to a separate kernel process. A routine fast syscall can enter and return on behalf of the calling task without any scheduler switch. Use [interrupts and concurrency](12-interrupts-concurrency.md) and [CPU scheduling](06-cpu-scheduling.md) to practice distinguishing the two transitions.

## Source reading at the studied revision

- x86-64 SYSCALL entry and register frame. [`arch/x86/entry/entry_64.S:87–126`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/entry/entry_64.S#L87-L126)
- Arm64 EL0 syscall handler. [`arch/arm64/kernel/entry-common.c:791–804`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/entry-common.c#L791-L804)
- VFS operation table. [`include/linux/fs.h:1925–1956`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/fs.h#L1925-L1956)
- Scheduler context switch. [`kernel/sched/core.c:5547–5588`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L5547-L5588)
- NVMe request dispatch. [`drivers/nvme/host/pci.c:1663–1698`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/nvme/host/pci.c#L1663-L1698)
