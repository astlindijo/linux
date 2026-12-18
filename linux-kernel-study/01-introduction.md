# 01 · What Linux is

[Study guide](README.md) · [Next: repository map](02-repository-structure.md)

Open a text file while music plays. Your editor and audio player compete for CPU time and memory. They need access to shared hardware, and a failure in either application should leave the other running. The **kernel** is the privileged core that makes those decisions and provides controlled access. A **system call** is one defined way to request a service. A **driver** knows how to operate a class of devices or a particular device. An **operating system** in the everyday sense also includes components such as libraries, a shell, service managers, and a user interface.

```mermaid
flowchart LR
    A["Editor · browser · player"] --> B["Userspace libraries"]
    B --> C["System call interface"]
    C --> D["Linux kernel"]
    D --> E["CPU · memory · devices"]
```

The application commonly calls a library function. The library can do work itself, or use the CPU's system-call instruction. Once in privileged execution, Linux validates the request, checks applicable policy, and invokes the implementation for the object involved. If the operation waits for a device, the scheduler can give that CPU to another runnable thread. This explains why one programming interface can work across storage technologies while keeping exclusive device access inside driver-managed code. See [System calls](08-system-calls.md) and [Device drivers](10-device-drivers.md).

## Origin and development

Linus Torvalds began Linux in 1991 as a free, Unix-like kernel for the Intel 386-compatible PC he used. His early work grew from experimentation with Minix and learning the hardware. The public release invited other people to try, improve, and port it. GNU had already produced much of the compiler, C library, shell, and command-line environment that made a free Unix-like system usable. Linux 1.0 shipped in 1994. Portability expanded beyond x86, broad hardware support accumulated, and kernel development moved to Git in 2005. The mainline Git repository represents that development history from the 2005 import onward. [Linux 0.01 notes](https://mirror.math.princeton.edu/pub/oldlinux/Linux.old/Linux-0.01/docs/Linux.pdf#page=1) · [Torvalds's account of early Linux](https://mirror.math.princeton.edu/pub/oldlinux/Linux.old/docs/lu8-All_You_Need_to_Know_About-Linux_History_part_1.pdf#page=3) · [Linux Foundation kernel report](https://www.linuxfoundation.org/hubfs/Reports/LinuxKernelReport_2017.pdf?hsLang=en#page=4)

Subsystem maintainers triage and review changes, run or coordinate testing, and stage accepted patches in their trees. Subsystem pull requests feed Torvalds's mainline during the merge window. Release candidates emphasize integration fixes. Stable maintainers select fixes for stable branches, and distributors may maintain additional patches and configurations. The public GitHub tree is a convenient source browser and mirror of mainline development. Follow the subsystem's instructions and review channels when learning the upstream process. [Kernel development process](https://docs.kernel.org/process/2.Process.html)

## Related names

| Name | What it describes |
|---|---|
| Linux | The kernel studied here. In everyday speech the same word often refers to a complete Linux-based operating system. |
| GNU/Linux | A Linux-based system with GNU userspace components. The name recognizes the separate GNU project. |
| Unix | A historical OS lineage and, in certification contexts, a trademark. Linux adopts Unix-like interfaces and design ideas through its own implementation. |
| Ubuntu | A distribution that packages a Linux kernel with a userspace, package repositories, installers, updates, and support. Its running kernel may include distribution-specific changes. |
| Android | A mobile platform with a Linux-derived kernel, Android-specific integration, Binder IPC, and a distinct userspace with components such as Bionic and Android Runtime. [AOSP kernel overview](https://source.android.com/docs/core/architecture/kernel) |
| Windows | Microsoft's operating-system family, with the NT kernel architecture, Windows driver facilities, and Windows userspace APIs. [Windows components](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/overview-of-windows-components) |
| macOS | Apple's operating system, based on the XNU kernel within Darwin. XNU combines Mach and BSD components with I/O Kit. [Apple XNU](https://github.com/apple-oss-distributions/xnu) |

## Why so many systems use Linux

Servers and cloud deployments need predictable networking, resource accounting, storage, and automation. Supercomputers benefit from architecture ports, large-scale process and memory management, and a userspace ecosystem that can integrate specialized interconnects. Embedded devices and robotics can use a tailored Kconfig and device-tree description, with timing and driver choices tailored to the product. Android combines Linux process and driver infrastructure with phone-specific software and hardware. AI systems combine Linux's CPU, virtual memory, storage, and networking with GPU runtimes and device drivers. Training algorithms and cluster schedulers usually live in userspace. In each case Linux supplies reusable mechanisms and allows distribution or vendor customization.

## Monolithic, microkernel, and hybrid

A **monolithic kernel** runs major OS services such as virtual memory, filesystems, network protocols, and many drivers in privileged kernel space. Linux can call across these subsystems directly and load some components as modules at runtime. A module runs with kernel privilege, so a defective driver can affect the whole system. A **microkernel** typically keeps low-level scheduling, address spaces, and IPC privileged, and places more service implementations in isolated user processes that communicate through messages. A **hybrid kernel** combines ideas from both. The words describe where services execute and how they communicate. Implementation details matter more than a product's architectural label.

## License and source

Linux's top-level licensing notice points to GPL-2.0-only with the Linux syscall exception; individual files carry SPDX identifiers and may have compatible or alternative licensing. The syscall exception preserves the boundary for ordinary userspace programs using normal system calls. The per-file identifier, exceptions, and text in `LICENSES/` explain the terms readers should follow. The user-visible interfaces and in-kernel module interfaces sit on different sides of that boundary. [Kernel licensing rules](https://docs.kernel.org/process/license-rules.html)

**Practice.** Suppose a new storage driver is built as a module for one distribution. Which parts of an application's `read()` contract should survive a change of storage driver? Which device and kernel choices might change observed latency? Explain why module loading changes the deployment unit while leaving its execution privilege intact.

**Takeaway.** Learn to identify the contract at each boundary. Follow the [architecture](03-kernel-architecture.md) from a userspace call to the kernel and [the process chapter](05-process-management.md) to see what the kernel schedules.

## Source reading at the studied revision

- Kernel license notice. [`COPYING:3–16`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/COPYING#L3-L16)
- Mainline development cycle. [`Documentation/process/2.Process.rst:13–57`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/2.Process.rst#L13-L57)
- Maintainer directory fields. [`MAINTAINERS:4–43`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/MAINTAINERS#L4-L43)
- Upstream README guidance for coding assistants. [`README:148–158`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/README#L148-L158)
