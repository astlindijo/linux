# References and evidence

[Study guide](README.md) · [Progress and limitations](ANALYSIS_PROGRESS.md)

## How to read a source reference

A pinned URL names a Git commit, a file, and a line span. Read the surrounding function, then use Git to find callers and check any configuration guard. A call graph is a set of possibilities until runtime evidence identifies the path a particular workload followed. An ABI reference describes what callers may rely on across the userspace boundary.

```mermaid
flowchart LR
    A["Question about behavior"] --> B["Pinned source and build settings"]
    B --> C["Possible branch or callback"]
    C --> D["Expected observation"]
    D --> E["Measure in a Linux guest"]
```

For example, search `git -C linux grep -n 'rest_init' HEAD -- init/` to find the definition and call site, then open `git -C linux show HEAD:init/main.c`. Practice by finding the code that handles a requested init program and the branch that selects a fallback. See [Boot](04-boot-process.md).

## Primary references

The study uses the full upstream Git clone on `master` at `93204efc930bd7e1d6c4ac323e77b7d1bd856023`. The project's AGENTS.md is a tracked symlink to README. Its coding-assistant section links to the separate guidance on contributions and generated content. This is an educational study outside the source tree and has no kernel change to submit. [Repository README](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/README#L148-L158) · [Coding assistants](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/coding-assistants.rst#L1-L43) · [Generated content](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/generated-content.rst#L52-L88)

- Official upstream Linux repository and project documentation. [Torvalds Linux tree](https://github.com/torvalds/linux), [Linux kernel documentation](https://docs.kernel.org/), [development process](https://docs.kernel.org/process/2.Process.html).
- Historical origin and licensing context. [Torvalds's October 1991 Linux 0.01 documentation](https://mirror.math.princeton.edu/pub/oldlinux/Linux.old/Linux-0.01/docs/Linux.pdf#page=1), [Torvalds's account of early Linux](https://mirror.math.princeton.edu/pub/oldlinux/Linux.old/docs/lu8-All_You_Need_to_Know_About-Linux_History_part_1.pdf#page=3).
- Product comparisons. [Android Common Kernels](https://source.android.com/docs/core/architecture/kernel), [Apple XNU](https://github.com/apple-oss-distributions/xnu), [Windows kernel and user-mode components](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/overview-of-windows-components).
- Guest tooling. [QEMU Arm emulator](https://www.qemu.org/docs/master/system/target-arm), [Arm virt board](https://www.qemu.org/docs/master/system/arm/virt.html), [direct Linux boot](https://www.qemu.org/docs/master/system/linuxboot.html), [HVF on Apple Silicon](https://www.qemu.org/2021/12/14/qemu-6-2-0/), [Clang and LLVM build documentation](https://www.kernel.org/doc/html/latest/kbuild/llvm.html).

**Common misconception.** Reading a function definition proves it handled the operation on a running machine. Dispatch tables, configuration, filesystem type, and runtime state decide which implementation runs. Verify the call site and its conditions first, then use the [execution traces](16-execution-traces.md) and [practical projects](24-practical-projects.md) to practice correlating source with a guest observation.
