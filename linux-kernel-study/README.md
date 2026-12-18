# Linux kernel study guide

Start with what an operating system does, then follow the same request from an application through the kernel, drivers, and hardware. The study uses Linux **7.4.0-rc7** on upstream **master**, commit [`93204efc930bd7e1d6c4ac323e77b7d1bd856023`](https://github.com/torvalds/linux/commit/93204efc930bd7e1d6c4ac323e77b7d1bd856023). Each source citation names this revision so that its line numbers can be found again.

## Read in order

| Part | Chapters |
|---|---|
| Foundations and boot | [01 Introduction](01-introduction.md), [02 Repository structure](02-repository-structure.md), [03 Architecture](03-kernel-architecture.md), [04 Boot](04-boot-process.md) |
| Program execution | [05 Processes](05-process-management.md), [06 Scheduling](06-cpu-scheduling.md), [07 Memory](07-memory-management.md), [08 System calls](08-system-calls.md) |
| Files, hardware, and interaction | [09 Filesystems](09-file-systems.md), [10 Device drivers](10-device-drivers.md), [11 Networking](11-networking.md), [12 Interrupts and concurrency](12-interrupts-concurrency.md) |
| Isolation and storage | [13 Security](13-security.md), [14 Virtualization and containers](14-virtualization-containers.md), [15 Storage and I/O](15-storage-and-io.md) |
| Connect the subsystems | [16 Execution traces](16-execution-traces.md), [17 Source walkthroughs](17-source-code-analysis.md), [18 Build system](18-build-system.md), [19 Design principles and additional subsystems](19-engineering-principles.md), [20 Repository statistics](20-repository-statistics.md) |
| Learn by doing | [21 Ninety-day roadmap](21-learning-roadmap.md), [22 Glossary](22-glossary.md), [23 Interview questions](23-interview-questions.md), [24 Practical projects](24-practical-projects.md) |

## Work with the source

A chapter link ending in `#L<start>-L<end>` refers to the committed file. Reproduce the view from the workspace with `git -C linux show HEAD:init/main.c | nl -ba | sed -n '1,100p'`. Search code with `git -C linux grep -n 'start_kernel' HEAD -- init arch`. Git's committed view is also useful on hosts where any source paths differ only in case.

### Local source on the Mac

The full clone is available as `linux`. It points to a case-sensitive APFS image mounted at `linux-source-volume`. Git history and branch state live next to the image in the workspace's hidden `.linux-git` directory. Keep the image and Git directory with the workspace. If macOS unmounts the image, run this from the workspace root before using the checkout:

```sh
hdiutil attach -nobrowse -mountpoint "$PWD/linux-source-volume" linux-kernel-source.sparseimage
git -C linux status --short --branch
```

The committed object store can also be read directly with `git --git-dir=.linux-git show HEAD:init/main.c` if the image is detached. A static trace establishes the branches, calls, and data structures in the pinned tree. A runtime trace establishes what one executable, kernel configuration, device, and workload actually used. Many chapter diagrams show an explicitly chosen route through those options.

```mermaid
flowchart LR
    A["Read the model"] --> B["Locate an entry point"]
    B --> C["Trace the relevant branch"]
    C --> D["Try a guest observation"]
    D --> E["Compare the result with the source"]
```

**First exercise.** Pick one command you run often and name an operation it can perform entirely in userspace and an operation that needs a system call. Then use [the syscall chapter](08-system-calls.md) to check your reasoning. Treat a subsystem as a cooperating part of the kernel and an ABI as a binary contract. A diagram is a route to investigate. Hardware support and configuration determine which branches are present.

[Evidence and references](REFERENCES.md) · [Progress and limitations](ANALYSIS_PROGRESS.md) · [Diagram index](diagrams/README.md)
