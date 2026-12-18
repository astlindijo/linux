# 17. Source-code analysis

A useful code reading starts by defining the function's contract. Identify
what enters the function, which objects it owns, what it assumes its caller
holds, and what its return value promises. Then follow the branches in
source order. This chapter applies that method to a write syscall helper, a
scheduler wrapper, a virtual memory lookup, and an input-device entry point.

The pinned source ranges define each excerpt. Table entries cover the
signature, declarations, executable statements, and scope boundaries.
Blank lines have no behavior. Pseudocode omits kernel syntax while retaining
the decisions that matter to the function's contract.

## 1. Write through a file descriptor with `ksys_write`

**Beginner view.** A file descriptor is a handle. Resolving the handle
finds the open file and the state shared by users of that open file.
`ksys_write` arranges that lookup and maintains the current file
position where the file has one. It passes the write itself to VFS.

**Contract.** `fd` is the numeric descriptor. `buf` is a userspace
pointer annotated `__user`. The kernel accesses it through user-memory
access mechanisms. `count` is the number of bytes requested. The
signed return value carries the count accepted or a negative kernel
error. The underlying write can accept fewer bytes than requested.

[`fs/read_write.c:708–725`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L708-L725) · [Write syscall caller](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L727-L731) · [VFS callee](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L647-L678)

| Lines | Behavior |
| --- | --- |
| 708–709 | Declare the descriptor, userspace buffer, byte count, and signed return type, then enter function scope. |
| 710 | Create the scope-managed descriptor object `f` using the position-aware acquisition and release helpers. |
| 711 | Initialize `ret` to `-EBADF` so an empty descriptor naturally takes the error return. |
| 713–714 | For a nonempty descriptor, obtain the offset pointer with `file_ppos`. For a stream, this pointer is null. |
| 715–718 | If there is an offset, copy it to local `pos` and point `ppos` at the local copy. This lets the helper publish the new offset only after checking the result. |
| 719 | Pass the open file, user buffer, byte count, and optional position to `vfs_write`. Save its result in `ret`. |
| 720–722 | Commit the updated offset for a nonnegative result when a position exists. Close the valid-descriptor branch. |
| 724–725 | Return `ret`. Function-scope cleanup applies the descriptor release rules. |

**Memory and concurrency.** The local position variable belongs to the
calling kernel thread's stack. The position helper supplies a usable
file for the operation with the descriptor's lifetime rules. The scoped
class initializes it via `fdget_pos` and releases it via `fdput_pos`. Any needed
file-position lock protects the shared offset across lookup, write, and
publication. I/O can block as allowed by the file operation. The
`__user` address is still a userspace address when passed to `vfs_write`.
[Position lock acquisition](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/file.c#L1390-L1421) · [Scoped release](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/file.h#L72-L90)

```text
get a descriptor reference with position handling
if the descriptor is invalid, return the bad-descriptor error
if the file has a position, pass a local copy to VFS
result = VFS write of up to count bytes
if the result is nonnegative and the file has a position, store the position
release the descriptor reference and position lock as required
return result
```

**Example.** If a sequential file operation starts at byte 40, accepts
5 bytes, and advances its supplied offset normally, the returned count
is 5 and the next sequential operation on the same open file can
start at byte 45. A stream may have no such position. Two independently
opened descriptions of the same inode can each have a separate offset.

## 2. Yield execution through `schedule`

**Beginner view.** A task that waits for a resource invokes scheduler
machinery. The scheduler can choose another runnable task for the CPU.
When the original task is chosen again, it resumes its saved execution
and can eventually return from `schedule`.

**Contract.** The function takes no parameters and returns no value.
It acts on the current execution context. The surrounding wait logic
determines task state before the call and checks its wait condition
after resumption. A task that enters while runnable can remain runnable.
Callers must use a context in which scheduling is allowed.

[`kernel/sched/core.c:7510–7523`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L7510-L7523) · [Core scheduler loop](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L7501-L7508) · [Example caller](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/time/sleep_timeout.c#L67-L101)

| Lines | Behavior |
| --- | --- |
| 7510–7512 | Declare the visible, no-argument scheduling entry point and bind local `tsk` to the current task. |
| 7514–7516 | With `CONFIG_RT_MUTEXES`, assert the task has no scheduler real-time mutex state. This is a lock-dependency assertion for this entry point. |
| 7518–7519 | If the task is no longer running, call `sched_submit_work` to run pre-sleep hooks required by applicable subsystems. |
| 7520 | Call the repeated scheduling loop with `SM_NONE`, the ordinary scheduling mode. |
| 7521–7522 | Update worker accounting when the task resumes, then return without a value. |
| 7523 | Export `schedule` for kernel module callers. |

**Memory and concurrency.** The local task pointer refers to
`current` in the caller's execution context. The scheduler core
coordinates CPU-local runqueue changes and switching, with explicit
rules for interrupts, preemption, and runqueue locking. The caller's
register state and kernel stack survive the switch and are needed when
it resumes. The pre-sleep hook notifies applicable worker pools and
submits plugged block I/O so a sleeping task can make I/O progress. The
post-schedule hook marks eligible workers as running. [Runqueue and switch handling](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L7248-L7434) · [Worker and I/O hooks](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L7454-L7499)

```text
identify the current task
with RT mutex checks enabled, assert valid scheduler mutex state
notify relevant subsystems if the task is about to sleep
schedule in voluntary mode and handle requested rescheduling
perform work-accounting updates when the caller resumes
```

**Example.** A blocking operation marks its task interruptible and
invokes the scheduler when it has no data to return. Another task or
device completion can make that task runnable again. Once dispatched,
the original caller rechecks whether data is ready or a signal requires
an early return.

## 3. Find a virtual memory area with `find_vma`

**Beginner view.** A process tracks intervals of virtual addresses that
share mapping properties. A lookup can use an address inside a region
or return the next region if the requested address falls in a gap.
That second behavior helps callers find neighboring mappings.

**Contract.** `mm` points to an address space represented by
`struct mm_struct`, and `addr` is the starting virtual address for
the search. A successful return points to a VMA whose exclusive end
exceeds the address. A null pointer means no eligible VMA was found.
The address belongs to the result only when it is also at or above
`vm_start`.

[`mm/mmap.c:910–925`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/mmap.c#L910-L925) · [Maple Tree lookup](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/lib/maple_tree.c#L6427-L6488) · [Example caller](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/mmap.c#L998-L1015)

| Lines | Behavior |
| --- | --- |
| 910–917 | Document the arguments and the distinction between a matching region, a region after the address, and no region. |
| 918–920 | Enter the function and copy the search start to local `index`. The callee accepts a pointer it can update. |
| 922 | Assert that the caller satisfies the mapping lock requirement. |
| 923–924 | Search `mm->mm_mt` with `mt_find` from `index` through `ULONG_MAX` and return the object or null. The updated local index is discarded. |
| 925 | Export `find_vma` for kernel module callers. |

**Memory and concurrency.** The local search index is stack state.
`mt_find` holds an internal RCU read-side lock while searching the address
space's Maple Tree. Its internal lock ends before `mt_find` returns. The lookup creates no
new VMA and returns an existing object. The caller must satisfy the
mapping lock precondition and must follow the appropriate lifetime
rules before keeping or dereferencing the result beyond the protected
interval. The lookup itself asserts the locking assumption.

```text
copy addr to a local search index
assert the address space mapping lock requirement
search the Maple Tree starting at the index, with ULONG_MAX as the limit
return the matching region, the next region, or null
```

**Example.** With two regions `[0x1000, 0x2000)` and
`[0x3000, 0x4000)`, the results for `0x1800` and `0x2000` are
the first and second regions respectively. An input of `0x2000`
identifies the second region without being contained in it. An input
of `0x4000` yields no region in this address space.

## 4. Report a device event with `input_event`

**Beginner view.** A driver reports a hardware-independent value once it
has decoded the device's input. The input core can update in-kernel state
and make events available to registered handlers such as evdev.

**Contract.** `dev` is the input device object. `type` selects
a family such as `EV_KEY` or `EV_REL`, `code` selects a specific
key or axis, and `value` is a signed quantity interpreted according to
that type and code. The function returns no value to its caller.
Supported event types and device state affect whether an event is used.

[`drivers/input/input.c:391–399`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/input.c#L391-L399) · [Example HID caller](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/hid-input.c#L1784-L1795) · [Input core callee](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/input.c#L315-L372) · [evdev handoff](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/evdev.c#L247-L315)

| Lines | Behavior |
| --- | --- |
| 391–393 | Take an input-device pointer, an event family, a code, and a signed value. The function has no return value. |
| 394 | Let `EV_SYN` through or check that the type is advertised in the device's event bitmap within `EV_MAX`. |
| 395 | Save interrupt state and acquire the device's `event_lock` with a scoped guard. |
| 396 | Forward the event to `input_handle_event` with the lock held for disposition and delivery. |
| 397–398 | At the end of the accepted-event block, the guard unlocks and restores interrupts. An unaccepted event bypasses the block. |
| 399 | Export `input_event` for kernel module drivers. |

**Memory and concurrency.** The caller provides a valid input device.
The per-device event lock serializes the state transition against other
reports for that device. Interrupt save and restore protects the locked
section against same-CPU interrupt reentry and preserves the caller's
interrupt state. The core can filter events or batch values for
handlers. At the evdev boundary, a distinct client buffer lock
protects the client queue shared with userspace-facing readers.

```text
if the type is EV_SYN or advertised, continue, otherwise return
save interrupt state and take the device event lock
handle the value and any required event delivery
drop the lock and restore the saved interrupt state
```

**Example.** A keyboard driver can report `EV_KEY`, code `KEY_A`,
value `1` for a press and report synchronization afterward. The
corresponding release uses value `0`. An evdev reader sees input
records. Its input stack can later interpret those records using a
keyboard layout, modifiers, and focus state.

## Key terms

| Term | Meaning here |
| --- | --- |
| Contract | Required caller state and the effects or result a function guarantees |
| Object lifetime | Interval during which a reference can safely be dereferenced |
| Lock assertion | A check of a synchronization assumption made by the implementation |
| Runqueue | Scheduler state for runnable tasks associated with a CPU |
| VMA | A contiguous virtual address range with common mapping properties |
| Interrupt state | Whether the CPU can currently take interrupts of the relevant class |

## Common misconceptions

- A short wrapper can encode essential lifetime or locking rules. Check
  the declaration syntax and cleanup before assuming it just passes through
  arguments.
- A successful VMA lookup can identify a region after the requested address.
  Read the containment condition at the call site.
- A scheduler call can return much later in the same task's saved context.
  Elapsed time is separate from the C function's return type.
- An input subsystem entry point receives driver-provided values. Hardware
  discovery, report decoding, and userspace reads can be elsewhere.

## Takeaway

Read a small function with its caller and callee reachable. Trace success
and failure separately, including cleanup at block boundaries. Check locks
and object lifetimes against the caller's context before connecting the
function to a higher-level trace.

## Exercises

1. Follow `ksys_write` into `vfs_write`. Identify one check performed
   before filesystem methods run and one place where a byte count changes
   observable state.
2. Compare `schedule` with a sibling scheduler entry point that invokes
   the core scheduling machinery. Record the caller-context assumptions and
   the scheduling mode used by each.
3. Choose an address before a VMA, inside it, and at its exclusive upper
   bound. Work out the result of `find_vma` and whether each address belongs
   to the returned VMA.
4. Track a key-release event from `input_event` to an evdev event buffer.
   Write down which objects are shared with readers and where code
   serializes access.

## Further reading

- [05. Process management](05-process-management.md)
- [06. CPU scheduling](06-cpu-scheduling.md)
- [07. Memory management](07-memory-management.md)
- [08. System calls](08-system-calls.md)
- [12. Interrupts and concurrency](12-interrupts-concurrency.md)
- [16. Execution traces](16-execution-traces.md)
