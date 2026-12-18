# 23 · Linux kernel interview questions

[Study index](README.md) · [Roadmap](21-learning-roadmap.md) · [Glossary](22-glossary.md) · [Practical projects](24-practical-projects.md)

## How to answer

Begin with the observable behavior. Name the kernel objects and execution context. Explain a common path, then name an error or configuration-dependent branch. End with an observation that would test your explanation.

```mermaid
flowchart LR
    A[Describe the symptom or call] --> B[Identify objects and execution context]
    B --> C[Walk the common path]
    C --> D[Account for an alternative path]
    D --> E[Name evidence and its limits]
```

## Foundations

[ARM64 syscall dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/syscall.c#L138-L145) · [Context switch and memory context](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L5545-L5610)

1. **What happens when a user process issues a system call on ARM64?** A wrapper places the syscall number and arguments according to the ABI and executes `svc`. Kernel entry identifies the exception, saves the state needed for return, and dispatches an allowed syscall. Return handling may include work such as signal handling before re-entering user space. As a follow-up, identify where user space reads the result.
2. **What is the difference between a system call and a library call?** A syscall reaches a kernel interface through the syscall ABI. Library calls can operate in user space, wrap syscalls, or use mechanisms such as the vDSO. Trace a particular call to learn what it used on your system.
3. **What does `fork` share, and what does `execve` replace?** In the usual `fork` case, the child begins with a logically separate address space implemented using copy-on-write, and inherited descriptors refer to the same open file descriptions. A successful `execve` replaces the program image. Descriptors marked close-on-exec close during the transition.
4. **Why does a shell implement `cd` as a builtin?** A process has an effective working directory through its filesystem context. The shell must change that context for subsequent commands. A separately launched child only changes its own context in the ordinary shell case.
5. **What changes when `dup` succeeds?** The process gains another descriptor referring to the same open file description. Advancing the shared file offset through either descriptor affects the other.
6. **What does `waitpid` accomplish for a child that has exited?** It can collect the exit status and release the retained process state. Its behavior when progress is unavailable depends on the options, such as `WNOHANG`.
7. **What is a page fault?** An access can cause a fault because a translation or permission needs attention. The kernel may populate a mapping, perform copy-on-write, or deliver a signal when the access cannot be resolved.
8. **What happens when a CPU switches tasks?** The kernel updates scheduler and current-task state, saves and restores architectural execution state, and changes memory context when required. A single system call may return to its caller without a task switch.
9. **What is the difference between a namespace and a cgroup?** A namespace alters the resource view for participating processes. A cgroup organizes tasks for controllers and accounting, with effects depending on which controllers are active.
10. **What kernel objects are involved in opening a path?** Path lookup walks names and mounts with dentries and inodes. A successful open yields a file object associated with the operation table and a descriptor referring to the open instance.

## Intermediate questions

11. **Why might `read` return fewer bytes than requested?** EOF, partial availability, or interruption after some bytes were obtained can produce a short result. Describe what the caller must do for its specific protocol and descriptor type.
12. **Why might a read leave a process waiting?** For a blocking descriptor, a required condition such as data availability may be false. The task can sleep until the subsystem makes progress and wakes it. Wakeup marks it eligible for execution subject to scheduling.
13. **When would you use a mutex or a spinlock?** Determine whether the execution context can sleep and which contexts share the state. Also consider hold time, interrupts, lock ordering, and PREEMPT_RT semantics.
14. **Why does an atomic increment fail to protect an entire linked list?** Atomicity applies to the operation specified by its API. The list has other pointers, publication order, and object lifetime invariants that need a coordinated protocol.
15. **What does RCU guarantee when a reference is removed?** Reclamation can be deferred until readers that were already in their protected read-side sections have passed through a grace period. A design still needs rules for updates, reference acquisition, and use outside the protected interval.
16. **How can a driver safely transfer kernel data to a userspace buffer?** Use the user-access APIs appropriate to the call and context. Honor partial-copy behavior and maintain offsets as required by the file operation.
17. **How does the kernel decide which device driver to probe?** A device and driver register with the relevant bus. Matching is handled according to that bus and platform configuration, often using an ID table or Device Tree compatible string.
18. **Why use a workqueue in a driver?** A driver can defer work out of a constrained path. Ordinary workqueue callbacks run in worker-thread context, which can support operations that need to sleep under the callback's actual contract.
19. **Where does the data go after a buffered write?** Typically it enters the page cache and marks state dirty. Writeback and explicit synchronization determine when data is sent toward backing storage. Filesystem and device semantics matter for durability.
20. **What is the difference between a physical page allocation and an object allocation?** The page allocator manages physically contiguous blocks at page granularity. Object allocators use pages to serve allocations at suitable sizes and alignment.

## Advanced and debugging questions

21. **A low-CPU task has high wall-clock latency. How do you frame the investigation?** Separate time waiting on a resource, time runnable while waiting for CPU, and time executing. Compare timestamps from task scheduling events and any I/O or application markers available in the guest.
22. **A trace has more wakeups than observed switches into a task. What could explain it?** Capture boundaries, task state changes, CPU selection, and trace filters can produce such an observation. Use event definitions and task IDs to establish what was captured before reconstructing a timeline.
23. **Why can a clean kernel image build fail to boot?** Boot also depends on the target architecture, boot protocol, machine model, console, enabled drivers, and initial user-space path. Use the serial log and progressively establish the last phase known to run.
24. **How do you reason about cleanup after partial initialization?** Enumerate acquired resources at each step, release the owned resources in the corresponding failure paths, and ensure callbacks and concurrent users cannot access freed objects.
25. **What if a kernel module builds successfully yet fails to load?** Compare running release, build metadata, symbol versions, dependency availability, signature policy, and the kernel log. A successful compile demonstrates that the compilation path completed.
26. **How would you measure the effect of changing a guest scheduler workload?** Keep kernel build, CPU count, input duration, instrumentation, and CPU affinity fixed where applicable. Repeat and report distributions as well as the workload parameters.
27. **How would you debug a high rate of page faults?** Identify whether accesses are first-touch, copy-on-write, or backed by data needing I/O. Compare mapping types, access patterns, and observations such as minor and major fault counts.
28. **How do two CPUs safely publish a pointer and initialize its referent?** Choose a framework with an explicit publication and lifetime contract, such as a lock or the relevant RCU accessors and grace-period mechanisms. Explain the acquire and release ordering and the destruction condition.
29. **What evidence supports a kernel patch review?** Supply the symptom, scope, baseline, exact reproduction or code path, bounded change, and tests or checks performed. Make it possible to inspect and reproduce the rationale.
30. **How do you choose a tracepoint versus source-level instrumentation?** Select an existing event if its arguments and timing answer the question. If the observation requires a different location, identify what additional source-level context is needed and record its dependency on your pinned revision.

## Terms and misconceptions

- **Execution context** carries constraints on what can run, including whether sleeping is allowed.
- **Observation window** is the time interval represented by the available logs or trace.
- **Short read** is a successful read that returns fewer bytes than requested.
- A scheduler trace field is an event-specific value. Inspect its event format before treating it as a generic process-state snapshot.
- The guest's release string helps identify a running build. A commit ID and build configuration complete the provenance.

## Practice and takeaways

Use the [execution traces](16-execution-traces.md) to check your answers against an end-to-end path.

1. Explain a dropped or overwritten trace record without assuming the scheduler lost a task.
2. Draw the lifetime of a device file from registration through open, I/O, close, and removal.
3. Trace `fork` and `exec` in a simple shell and explain when the parent can collect the child's status.

A strong answer states what a specific path guarantees and what evidence would show that the path ran.
