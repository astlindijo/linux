# 21 · A 90-day Linux kernel learning roadmap

[Study index](README.md) · [Glossary](22-glossary.md) · [Interview questions](23-interview-questions.md) · [Practical projects](24-practical-projects.md)

## How to work through the plan

Use each day to predict an outcome, run or read the smallest example that tests the prediction, and record the evidence. For C exercises, save the build command, inputs, outputs, and exit status. For source-reading exercises, save the commit, file path, symbol, and line range. For VM exercises, record the guest architecture and kernel release. Pace the work to your experience and use the weekly milestones as checks before proceeding.

On the Apple Silicon M4 host, perform Linux-specific exercises in an ARM64 Linux guest. Keep the active source and build inside a guest filesystem with case-sensitive paths. The host has 16 GB of RAM and a nominal 256 GB SSD. Start with a guest budget such as 4 GB RAM and two vCPUs, check the host and guest free space before building, and adjust the budget based on observed resource use. The examples assume access to a Linux guest and its relevant tools. Setup, package installation, and snapshots depend on your environment.

```mermaid
flowchart LR
    A[C and data structures] --> B[ARM64 and OS concepts]
    B --> C[Linux user space]
    C --> D[Kernel source and tracing]
    D --> E[Modules and drivers]
    E --> F[Kernel boot and patch review]
    F --> G[Capstone]
```

For advanced practice, repeat one measurement under a single changed condition. Compare its result with the original and explain what caused it. Examples include a changed timer interval, a different workload size, or a different guest kernel build.

## Week 1 · C fundamentals

| Day | Objective | Exercise |
| --- | --- | --- |
| 1 | Build and run a C program | Print a line, capture the process exit status, and fix one compiler warning. |
| 2 | Understand integer representation | Print sizes and limits for fixed-width integers. Predict a conversion from signed to unsigned. |
| 3 | Use control flow | Write a bounded input loop that rejects malformed input and handles EOF. |
| 4 | Decompose a program into functions | Move a parser into another translation unit and compile it with its header. |
| 5 | Work with arrays and strings | Write a bounded tokenizer and test an empty string, a single token, and an overlong token. |
| 6 | Manage resources and error paths | Read a file and exercise successful open, missing file, and empty file cases. |
| 7 | Build a tested command-line program | Assemble the preceding exercises into a line counter with deterministic fixtures. |

**Milestone.** Build the line counter with warnings enabled and explain the exit status of each fixture.

## Week 2 · Pointers and data structures

| Day | Objective | Exercise |
| --- | --- | --- |
| 8 | Trace pointer and object lifetime | Draw stack and heap objects from a small program and mark the validity interval of each pointer. |
| 9 | Understand arrays and pointer arithmetic | Iterate over a byte buffer using both offsets and pointers, then explain the one-past-the-end rule. |
| 10 | Understand structures and alignment | Print member offsets with `offsetof` and compare an alignment prediction with the result. |
| 11 | Implement a linked list | Insert and remove nodes at both ends and test the empty and singleton cases. |
| 12 | Build a ring buffer | Wrap both indices in a fixed-capacity queue and verify FIFO order. |
| 13 | Build a hash table | Insert colliding keys and measure lookup steps for two load factors. |
| 14 | Model memory allocation | Implement the first-fit simulator from Project 4 and record its block layout. |

**Milestone.** Explain one ownership rule per data structure and demonstrate the transition from empty to full and back.

## Week 3 · Architecture and ARM64 assembly

| Day | Objective | Exercise |
| --- | --- | --- |
| 15 | Read compiler output | Compile a leaf function with `-S` in the guest and identify its input, output, and return instruction. |
| 16 | Read registers and stack frames | Compare assembly for a function at two optimization levels and locate saved registers where present. |
| 17 | Distinguish calling conventions | Follow six ordinary arguments in generated AArch64 assembly, then label the syscall argument and number registers using the kernel entry code. |
| 18 | Reason about exceptions | Draw the transition from an EL0 system call to the kernel handler and back to EL0. |
| 19 | Work with virtual addresses | Split a sample virtual address into offset and page number using the guest page size from `getconf PAGESIZE`. |
| 20 | Connect caches and memory access | Time row-major and column-major traversals over the same matrix and compare repeated results. |
| 21 | Read atomic code generation | Compile a C11 atomic increment for AArch64 and inspect the generated operation or library call. |

**Milestone.** Annotate a function and a syscall transition, including the register or memory location of each important value.

## Week 4 · Operating systems and the Linux CLI

| Day | Objective | Exercise |
| --- | --- | --- |
| 22 | Navigate and inspect a Linux system | Use `pwd`, `find`, `stat`, and `df` to describe a small practice tree. |
| 23 | Understand ownership and permissions | Use `chmod` on disposable files and verify read and write behavior under your own account. |
| 24 | Understand processes and threads | Compare two commands using `ps -eLf` and match process IDs to thread IDs. |
| 25 | Understand pipes and descriptors | Pipe a producer to a consumer and redirect stdout and stderr to separate files. |
| 26 | Read process state from procfs | Compare `/proc/self/status` with a known child process and record inherited properties. |
| 27 | Read a process memory map | Locate one file-backed mapping and the stack mapping in a sample process. |
| 28 | Model dispatch and waiting | Simulate the same workload using FIFO and round robin and compare wait times. |

**Milestone.** Explain a pipeline from descriptor inheritance through exit status and account for each interval in a scheduling timeline.

## Week 5 · Linux systems programming

| Day | Objective | Exercise |
| --- | --- | --- |
| 29 | Observe syscall boundaries | Implement Project 1 and explain the call, its result, and its error case. |
| 30 | Work with file descriptors | Compare two descriptors obtained with `dup` and show how they share a file offset. |
| 31 | Launch programs | Use `fork`, `execvp`, and `waitpid` to observe successful exit and command lookup failure. |
| 32 | Handle signals | Install a `sigaction` handler that sets a `sig_atomic_t` flag and verify a clean exit. |
| 33 | Implement a shell loop | Use Project 2 to implement an external command and the `cd` parent-side builtin. |
| 34 | Parse process metrics | Use Project 3 on a running child and on a PID that has exited. |
| 35 | Debug user space | Break on your shell child-launch routine in a debugger and trace one successful command and one failed command. |

**Milestone.** Keep build commands and observed outputs for the syscall explorer, shell, and process monitor.

## Week 6 · Kernel repository and boot path

Read [Repository structure](02-repository-structure.md), [Boot](04-boot-process.md), and [Build system](18-build-system.md). [Boot initialization](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L1056-L1083)

| Day | Objective | Exercise |
| --- | --- | --- |
| 36 | Navigate the source tree | Record the kernel commit and find each of the architecture, memory, filesystem, and driver directories. |
| 37 | Use a symbol-first search | Follow a declaration, a definition, and one caller using `git grep -n`. |
| 38 | Read Kconfig and Kbuild | Follow one feature from a `config` entry to its object in a Makefile. |
| 39 | Trace initial setup | Start in `arch/arm64/kernel/head.S` and identify the branch into kernel initialization. |
| 40 | Read kernel initialization ordering | Find `start_kernel()` and identify a setup step that must occur before being used by another subsystem. |
| 41 | Connect guest boot logs to boot phases | Annotate a boot log and correlate three messages with source. |
| 42 | Outline a QEMU boot | Draw the path from kernel image through initramfs to PID 1 using the files described in Project 10. |

**Milestone.** Trace one configuration symbol into the built image and explain the purpose of the kernel image, initramfs, and PID 1.

## Week 7 · Scheduler and memory management

Read [Scheduling](06-cpu-scheduling.md) and [Memory management](07-memory-management.md).

| Day | Objective | Exercise |
| --- | --- | --- |
| 43 | Locate task state | Find `task_struct` and identify representative fields for task state, CPU scheduling, and memory. |
| 44 | Locate a scheduling decision | Follow `schedule()` into the core scheduler and label the point that changes execution context. |
| 45 | Distinguish a sleeping task from a runnable task | Observe a timed sleep with tracing in the guest and locate a wakeup. |
| 46 | Follow first access to a mapping | Read the ARM64 fault entry and trace into the generic fault handling interface. |
| 47 | Relate memory models to real allocators | Compare Project 4 with a physical page allocator and a kernel object allocator. |
| 48 | Observe copy-on-write effects | Compare a process before and after touching private pages in a mapping. Record the chosen metrics. |
| 49 | Explain a scheduling and memory interaction | Walk through a task that sleeps, wakes, and faults after resuming. |

**Milestone.** Produce one annotated scheduler trace and one annotated virtual-memory path.

## Week 8 · Filesystems, I/O, and concurrency

| Day | Objective | Exercise |
| --- | --- | --- |
| 50 | Explain VFS objects | Draw a descriptor, file, dentry, inode, and mount for opening a sample pathname. |
| 51 | Follow an ordinary read | Start from a read syscall and identify where the selected file operations become relevant. |
| 52 | Distinguish cache from persistence | Read a small file twice and explain why elapsed time alone is insufficient to prove storage activity. |
| 53 | Implement a filesystem model | Complete Project 6 and verify creation, EOF, duplicate names, and out-of-space errors. |
| 54 | Compare synchronization primitives | Map a mutex, spinlock, and completion to three small execution-context scenarios. |
| 55 | Trace object ownership | Choose a kernel object and mark where its reference is acquired and released. |
| 56 | Analyze a concurrent update | Draw two interleaved readers and writers and choose shared state that requires synchronization. |

**Milestone.** Explain a file read in terms of objects, operations, and data ownership.

## Week 9 · Debugging and tracing

Read [Execution traces](16-execution-traces.md) and [Source walkthroughs](17-source-code-analysis.md).

| Day | Objective | Exercise |
| --- | --- | --- |
| 57 | Read kernel messages | Correlate timestamp, severity, and subsystem in a guest kernel log. |
| 58 | Understand tracing controls | List the scheduler tracing events exposed by the guest and read an event format file. |
| 59 | Trace scheduler activity | Run Project 9, capture the event count, and associate a line with its tracepoint. |
| 60 | Compare controls and baselines | Trace the same workload in two runs with one setting changed and explain the difference. |
| 61 | Follow a kernel error path | Read a function with cleanup labels and diagram resources released on each return. |
| 62 | Interpret a backtrace | Resolve a function and offset from a sample backtrace against the matching build symbols. |
| 63 | Practice reproducible debugging | Write a short report with expected behavior, actual behavior, reproduction, and evidence. |

**Milestone.** Hand someone a trace procedure that they can repeat from a clean guest plus a report that states the limits of the evidence.

## Week 10 · Modules and drivers

| Day | Objective | Exercise |
| --- | --- | --- |
| 64 | Build an external module | Use the prepared build tree for the running guest kernel and inspect the resulting module metadata. |
| 65 | Observe module lifecycle | Run Project 7 in the guest and match init and exit messages to callbacks. |
| 66 | Explain devices and drivers | Locate a driver's match table and trace its probe and remove paths in source. |
| 67 | Implement a character-device read | Build Project 8 and trace open, read, EOF, and close. |
| 68 | Reason about user copies | Find the user-buffer boundary and compare how short reads and copy failures are represented. |
| 69 | Verify driver lifetime | Test repeated loads, reads, and unloads in the guest. Check the open-file lifecycle. |
| 70 | Review error propagation | Annotate the module initialization and unwind paths, including failure to register a device. |

**Milestone.** Explain why the character device remains usable for an open file and show the behavior of a partial read.

## Week 11 · Build and boot an ARM64 kernel

| Day | Objective | Exercise |
| --- | --- | --- |
| 71 | Choose a build configuration | Record an ARM64 configuration, output directory, and essential console and initramfs settings. |
| 72 | Build the kernel image | Start Project 10 with bounded parallelism and verify the image and unstripped symbols exist. |
| 73 | Assemble an initramfs | Build the static init example and inspect the cpio archive for its executable and paths. |
| 74 | Boot in QEMU | Capture PL011 serial output and verify the custom release and init marker. |
| 75 | Practice failure diagnosis | Run with an intentionally incorrect `rdinit` argument in a disposable QEMU instance and compare both logs. |
| 76 | Connect build artifacts to runtime | Compare guest `uname -r` against `make kernelrelease` for the same output tree. |
| 77 | Document a clean rebuild | Write a short reproducible sequence and verify it from the configured output directory. |

**Milestone.** Boot an ARM64 kernel with a known release and show an init message on the serial console.

## Week 12 · Upstream contribution practice

[Patch submission guide](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/submitting-patches.rst#L399-L445) · [Tool-generated content](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/generated-content.rst#L63-L83) · [AI assistants and sign-off](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/coding-assistants.rst#L31-L41)

| Day | Objective | Exercise |
| --- | --- | --- |
| 78 | Understand upstream workflows | Read the development process and submission docs and summarize where review occurs. |
| 79 | Locate subsystem ownership | Read relevant MAINTAINERS entries and inspect local history for prior changes. |
| 80 | Classify a candidate change | Choose a small documentation fix and describe the reader problem it addresses. |
| 81 | Write and verify the edit | Make the change on a disposable branch and review its diff for unrelated churn. |
| 82 | Prepare a commit message | State the problem and change. A human contributor adds their own sign-off if they can certify the DCO, and describes material tool assistance in the submission notes. |
| 83 | Check and select recipients locally | Run `scripts/checkpatch.pl` and `scripts/get_maintainer.pl` on a local patch file. Review what each reports. |
| 84 | Rehearse review | Give the patch a second pass and draft a local revision that responds to one concrete review comment. |

**Milestone.** Have a local patch and a record of checks. The exercise ends before publication.

## Days 85–90 · Capstone

| Day | Objective | Exercise |
| --- | --- | --- |
| 85 | Pick a kernel question | Write a prediction for a scheduler, VFS, memory, or driver observation and name controls. |
| 86 | Establish a baseline | Capture build commit, guest configuration, exact commands, and a baseline run. |
| 87 | Measure a controlled change | Repeat the experiment with one input varied and preserve the raw output. |
| 88 | Read the corresponding source path | Identify the symbols linking the observation to an implementation decision. |
| 89 | Validate the explanation | Run a second input and explain any result your initial model missed. |
| 90 | Present the result | Write a one-page report with a path diagram, evidence, boundary conditions, and reproducible steps. |

**Milestone.** A reader can reproduce the capstone and distinguish what the experiment measured from what you inferred.

## Terms and misconceptions

- **Baseline** means the repeatable starting measurement used for comparison.
- **Control** means an input or environment condition held fixed to make a comparison interpretable.
- **Pinned source** means source addressed by its commit ID so line references remain meaningful.
- One guest boot demonstrates one build and configuration. Architectural or subsystem-wide claims need broader evidence.
- Traces come from a finite buffer. Inspect capture boundaries and available event metadata when interpreting absence.

## Review and takeaways

1. What command and output let a reviewer connect a running guest to a specific build?
2. What evidence distinguishes process state from scheduler policy?
3. Which weekly result would you repeat with a control, and which condition would you change?

Maintain a record that keeps the build, runtime, and source evidence together. The milestones are a progress measure you can revisit when a later experiment exposes a gap.
