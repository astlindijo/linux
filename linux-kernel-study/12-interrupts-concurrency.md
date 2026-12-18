# 12. Interrupts and concurrency

A device can signal completion while the CPU is executing unrelated code. Hardware interrupt delivery enters a kernel handler without waiting for the currently executing instruction stream to request service. A synchronous exception arises from instruction execution, such as a page fault or a syscall instruction. Whether code may sleep depends on its execution context and the protections it holds.

## Interrupt and deferred execution paths

A typical interrupt controller and architecture entry select a Linux IRQ descriptor, whose flow handler coordinates acknowledgement or masking and calls the registered device actions. A hard IRQ handler does bounded work such as recording or acknowledging completion and scheduling a follow-up. A device can also use polling, and NMI-class events have special entry and nesting constraints. IRQ-thread handlers run in schedulable context. Kernel configuration, particularly PREEMPT_RT, affects interrupt threading.

Softirqs run deferred categories of work such as network transmit or receive processing. They can run around interrupt return or through a per-CPU `ksoftirqd` thread, with softirq-context restrictions still applying to portable code. A normal threaded workqueue provides process context via kworkers and can support sleeping work. Workqueues with bottom-half execution have different restrictions.

```mermaid
flowchart TD
    A["Device event"] --> B["Interrupt controller and IRQ entry"]
    B --> C["Hard IRQ handler performs bounded work"]
    C --> D["Softirq or NAPI poll"]
    C --> E["Wake an IRQ thread"]
    C --> F["Queue threaded work"]
    D --> G["Finish nonblocking deferred work"]
    E --> H["Run schedulable handler"]
    F --> I["Run work in kworker context"]
```

## Shared data and ordering

| Mechanism | Suitable role |
| --- | --- |
| Mutex | Exclusive access in sleepable context. Contention can block the caller. |
| Spinlock | A short critical section whose callers obey the lock's context and IRQ rules. Lock types and sleep behavior differ on PREEMPT_RT. A raw spinlock retains spinning semantics. |
| Atomic operation | An indivisible update to a supported memory object. The operation's documented ordering decides how related loads and stores are observed. |
| Memory barrier | Orders selected accesses according to the relevant CPU or device memory model. Mutual exclusion and resource lifetime must be ensured separately. |
| RCU | Lets readers traverse published objects under RCU's read-side rules. Writers unlink or replace objects and defer destruction until pre-existing readers have passed through a grace period. Writers still coordinate competing updates. |

A lock can serialize code on different CPUs. Disabling local interrupts only affects the current CPU. Task context that shares a lock with a hard handler has to account for that handler interrupting the same CPU. Otherwise the handler can wait for a lock whose owner cannot resume. A consistent lock order prevents cycles across CPUs. Avoid a synchronous cancellation or flush while holding a lock the callback needs. Lockdep can help detect inconsistent lock relationships in a suitably configured kernel.

Release/acquire ordering is a common pattern for publishing a result with its data. The writer initializes data before the release operation. A reader that observes the publication with the matching acquire operation can then consume the initialized state. RCU has its own publication and dereference primitives. DMA and MMIO may require device-specific barriers or accessor semantics under the DMA and device I/O APIs.

## Source in the pinned tree

Compare IRQ action registration, softirq execution and workqueue callbacks. Then read the locking, RCU and memory model documentation together.

[Threaded IRQ registration](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/irq/manage.c#L2137-L2206) · [Softirq processing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/softirq.c#L625-L735) · [Work callback execution](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/workqueue.c#L3400-L3520) · [Lock context and PREEMPT_RT](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/locking/locktypes.rst#L342-L422) · [RCU grace period and lifetime](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/RCU/whatisRCU.rst#L202-L245) · [Memory-barrier pairing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/memory-barriers.txt#L939-L1031)

## Practical example

In a Linux guest, compare CPU counters while a normal local workload is active.

```sh
head -n 16 /proc/interrupts
cat /proc/softirqs
sleep 2
head -n 16 /proc/interrupts
cat /proc/softirqs
```

Compare per-CPU deltas in rows present on your guest. With `ping` available, running `ping -c 20 127.0.0.1` concurrently creates loopback traffic. It does not require a physical NIC interrupt. Counters include unrelated work and can vary by guest and kernel configuration.

## Key terms

**IRQ** is a hardware or software-routed interrupt request in the kernel's IRQ subsystem. **Softirq** is a deferred execution class with context constraints. **Workqueue** runs queued callbacks using a specified execution context. **Grace period** lets RCU wait for relevant older readers to finish. **Deadlock** is a cycle of tasks or contexts waiting for one another.

## Common misconception

An atomic counter protects updates to that counter. A larger data structure or a multi-step invariant still needs its own synchronization and memory-ordering design.

## Takeaway

Choose a synchronization mechanism by checking execution context, mutual exclusion, visibility, and lifetime. Device completion paths often need all four.

## Practice

A driver submits work while holding a lock. Its completion handler acquires the same lock. Explain why waiting synchronously for completion with the lock held can deadlock. Sketch how to release the lock and retain the request's lifetime until completion.

## Further reading

[CPU scheduling](06-cpu-scheduling.md) · [Device drivers](10-device-drivers.md) · [Networking](11-networking.md)
