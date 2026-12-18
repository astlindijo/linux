# 05. Process management

A Linux task is an execution context the scheduler can run. A single-threaded program has one task. A multithreaded program has several tasks, often sharing an address space and open file table, with one instruction stream and kernel stack per task. A blocked task still exists. It has stopped competing for CPU time while it waits for an event.

## From creation to reaping

A `task_struct` ties together scheduling state, identifiers, signals, credentials, and references to resources such as an address space and a file table. The resource objects have independent lifetimes. This is what lets two tasks share one object while retaining separate scheduling states.

- **Create.** `fork` creates a child with a distinct virtual address space. Its private writable pages can initially share physical storage under copy-on-write. `clone` and `clone3` expose sharing choices, including `CLONE_VM` for the address space and `CLONE_FILES` for the descriptor table. `CLONE_THREAD` joins the caller's thread group. Kernel creation validates combinations, builds the child, and makes it eligible for scheduling. Parent and child continue independently, with different syscall return values.
- **Run and wait.** Linux uses `TASK_RUNNING` for both runnable and currently executing tasks. A task may block in interruptible or uninterruptible sleep. A corresponding wakeup makes it runnable again. An interruptible wait can respond to a pending unblocked signal. The scheduler chooses when and where the woken task runs.
- **Replace the image.** `execve` selects a binary-format handler, installs a new address space and executable image, and sets up the initial userspace stack. A successful call starts the new program without returning to the old code. In a multithreaded process, exec reduces the group to the executing thread. The process identity survives, though a nonleader exec takes over the leader's identity. Descriptors marked close-on-exec close during the transition.
- **Exit and reap.** Exit releases resources, publishes an exit status, and notifies the parent when appropriate. A waitable child may remain a zombie until its parent or a designated reaper collects the status. Its identity and exit information survive long enough for that handoff. Some exit configurations permit automatic reaping.

```mermaid
flowchart LR
    A["Parent task"] -->|fork or clone| B["Runnable child"]
    B -->|dispatch| C["Running"]
    C -->|blocks| D["Sleeping"]
    D -->|wakeup| B
    C -->|preemption| B
    C -->|execve succeeds| E["New program image"]
    E --> C
    C -->|exit| F["Waitable exit status"]
    F -->|wait or automatic reaping| G["Identity released"]
```

## PIDs, signals, and execution context

A thread's numeric ID (TID) identifies one task. `getpid()` returns the thread-group ID (TGID), which members share. Numeric PIDs can be recycled, and a task can have different visible numbers in nested PID namespaces. A pidfd is a stable reference for supported operations on a particular process identity.

Signals are pending notifications, with disposition and mask controlling delivery. A signal can target a specific thread or a group, and the kernel can choose an eligible thread for a group-directed signal. Delivery can run a handler, terminate, stop, continue, or ignore the signal according to its disposition and rules. Standard signals may coalesce while pending. `SIGKILL` and `SIGSTOP` cannot be caught or blocked.

A kernel thread executes a kernel function and normally lacks its own userspace address space. Both a syscall running on behalf of a user task and a kernel thread can run in sleepable task context when locks and other context rules allow. A hard interrupt has different rules even though kernel code can identify the task it interrupted.

## Source in the pinned tree

- Locate the task representation and the relationship among task, numeric identifiers, and linked resources.
- Trace the creation, executable replacement, exit, and signal paths.

[Task structure](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/sched.h#L836-L911) · [Creation and wakeup](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/fork.c#L2749-L2854) · [Exec syscall](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/exec.c#L2030-L2045) · [Task exit](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/exit.c#L900-L990) · [Signal selection and delivery preparation](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/signal.c#L2878-L2936) · [Kernel thread manager](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/kthread.c#L786-L841)

- In `kernel_clone()`, `copy_process()` constructs the task before `wake_up_new_task()` exposes it to scheduling. PID allocation records the identifier at each namespace level as it works outward. [PID allocation by namespace](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/pid.c#L159-L243)
- `do_execveat_common()` prepares the argument and environment data in a binary-parameter object before `bprm_execve()` calls the execution path. `do_wait()` performs a different lifetime transition by waiting for a reportable child state. [Executable and argument setup](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/exec.c#L1895-L1960) · [Wait loop](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/exit.c#L1715-L1752)

## Practical example

Run in a Linux shell. The child sleeps while the shell can inspect it. The shell then sends a signal and collects its exit status.

```sh
sleep 30 &
child=$!
ps -o pid,ppid,stat,comm -p "$child"
kill -TERM "$child"
wait "$child"
printf 'wait status: %s\n' "$?"
```

A shell may reap children internally before the explicit `wait`. In that case, the shell returns the recorded status even if the zombie state passed before inspection.

## Key terms

**Task** is a schedulable execution context. **Thread group** is the set sharing a TGID. **Zombie** is a waitable exited task. **Reaping** consumes the retained status and releases the remaining bookkeeping.

## Common misconception

A program can execute several different binaries under the same process identity over time. The shell commonly creates a child and the child then calls `execve` to load the requested binary.

## Takeaway

Follow the task's identity separately from its resources. Creation, sharing, execution-image replacement, and reaping each change a different part of that relationship.

## Practice

Sketch the task and descriptor-table relationships before and after `fork`, `clone(CLONE_FILES)`, and `execve` with one close-on-exec descriptor. Explain when the referenced open file could finally be released.

## Further reading

[CPU scheduling](06-cpu-scheduling.md) · [Memory management](07-memory-management.md) · [Virtualization and containers](14-virtualization-containers.md)
