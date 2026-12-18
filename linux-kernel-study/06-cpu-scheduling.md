# 06. CPU scheduling

Scheduling answers two questions. Which runnable task should execute next, and which CPU should execute it? A task blocked on I/O drops out of the runnable competition until something wakes it. The scheduler then considers CPU affinity, available capacity, policy, and urgency.

## Classes and policies

Scheduling classes implement different policies. Internal stop tasks serve rare CPU-control operations. The deadline class handles admitted `SCHED_DEADLINE` reservations. The real-time class handles `SCHED_FIFO` and `SCHED_RR`. The fair class handles ordinary policies such as `SCHED_OTHER` and `SCHED_BATCH`. The per-CPU idle task runs when work is unavailable. A configured, active `sched_ext` scheduler can manage supported tasks through BPF-defined policy. `SCHED_IDLE` policy still represents a userspace task.

| Policy family | How it chooses work |
| --- | --- |
| Fair | Weight determines the long-term share. Eligibility and virtual deadlines select which task gets that share next. |
| FIFO real-time | Higher fixed priority wins. A runnable task can keep its CPU until it blocks, yields, or is preempted by higher-priority work, subject to applicable throttling. |
| Round-robin real-time | Fixed-priority selection with a time quantum for rotation among runnable peers at the same priority. |
| Deadline | Earliest absolute deadline among eligible reservation tasks. Runtime, relative deadline, and period describe a reservation. Admission control limits aggregate demand and budget exhaustion can defer execution. |

The transition from Completely Fair Scheduler selection to EEVDF began in Linux 6.6. Historical CFS selected largely by minimum virtual runtime. EEVDF stands for Earliest Eligible Virtual Deadline First, and this checkout uses it for fair selection. Virtual runtime still records weighted service. EEVDF additionally uses lag to determine if an entity is owed service and a virtual deadline to choose an eligible entity. The virtual deadline depends on the request size expressed in weighted virtual time. Nice values influence fair weights. They give no direct time or latency guarantee.

## SMP, preemption, and switching

Linux maintains per-CPU runqueues. Wakeups choose a permitted CPU while considering factors such as locality and capacity. Balancing can migrate work between CPUs in scheduler domains. An affinity mask constrains this choice. A CPU migrating a task transfers its scheduling state under the appropriate runqueue synchronization.

A wakeup, tick, or policy change may request rescheduling. A request can be acted on at a return-to-user boundary or at other permitted points depending on the preemption model and current context. A voluntary block can call into the scheduler directly. When a different task wins, the scheduler changes address-space context as needed and invokes architecture-specific stack and register switching. A user-to-kernel transition by the current task, such as a syscall, can complete without a task switch.

```mermaid
flowchart TD
    A["Task wakes or current task blocks"] --> B["Choose or update a CPU runqueue"]
    B --> C["Enter scheduler at a permitted point"]
    C --> D["Pick runnable task by class and policy"]
    D --> E{"Same task?"}
    E -->|yes| F["Continue current task"]
    E -->|no| G["Switch memory context as needed"]
    G --> H["Switch kernel stack and saved state"]
```

## Source in the pinned tree

Start with the scheduler entry and task picker, then compare the fair, real-time, and deadline choices.

[Scheduler core](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L7248-L7358) · [Address-space and architecture context switch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L5547-L5624) · [EEVDF selection](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/fair.c#L1132-L1232) · [Real-time task selection](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/rt.c#L1704-L1755) · [Deadline task selection](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/deadline.c#L2847-L2912) · [EEVDF model](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/scheduler/sched-eevdf.rst#L5-L31)

The EEVDF picker checks eligibility and searches the runqueue's ordering by virtual deadline. The implementation accounts for special cases such as a lone fair entity and deferred dequeue. These details explain why a simplified minimum-deadline sketch cannot predict every individual dispatch.

## Practical example

```sh
ps -eLo pid,tid,psr,cls,rtprio,ni,stat,comm | head -30
chrt -p "$$"
taskset -pc "$$"
```

On a Linux guest, compare distinct TIDs under a common PID and inspect the CPU affinity reported for your shell. `PSR` is a snapshot of the last or current CPU used by a task. An allowed CPU may be absent in a small sample, and a sleeping task can retain its last CPU value.

## Key terms

**Runqueue** holds a CPU's runnable scheduling state. **Virtual runtime** accounts for weighted service. **Lag** expresses the difference between ideal and received service. **Preemption** lets a permitted scheduling decision interrupt ongoing execution. **Affinity** constrains the CPUs a task may run on.

## Common misconception

A process changing CPU mode during a syscall can remain the current task throughout. A context switch instead transfers CPU execution to a different task.

## Takeaway

Trace runnable-state transitions first. Then use the task's policy, runnable peers, and allowed CPUs to explain its opportunity to execute.

## Practice

Consider two fair tasks on one CPU, one continuously runnable and one that wakes for short bursts. Explain how long-term weighted service and virtual deadlines can influence different scheduling decisions. Then repeat with the bursty task using higher-priority FIFO and identify what could starve.

## Further reading

[Process management](05-process-management.md) · [Interrupts and concurrency](12-interrupts-concurrency.md) · [Execution traces](16-execution-traces.md)
