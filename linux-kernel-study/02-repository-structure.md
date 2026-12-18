# 02 · Repository structure

[Study guide](README.md) · [Architecture](03-kernel-architecture.md) · [Build system](18-build-system.md)

The source tree is organized around subsystems, architecture ports, and tools. A single operation usually crosses several directories. For a file read, first locate the system call in the VFS, then follow the filesystem and page-cache branch. Continue into block and driver code only when data must be fetched from a block device. Use the build configuration and registered operation tables to choose a concrete implementation.

## Tracked top-level inventory

```text
linux/
├── .clang-format
├── .clippy.toml
├── .cocciconfig
├── .editorconfig
├── .get_maintainer.ignore
├── .gitattributes
├── .gitignore
├── .mailmap
├── .pylintrc
├── .rustfmt.toml
├── AGENTS.md
├── COPYING
├── CREDITS
├── Documentation/
├── Kbuild
├── Kconfig
├── LICENSES/
├── MAINTAINERS
├── Makefile
├── README
├── arch/
├── block/
├── certs/
├── crypto/
├── drivers/
├── fs/
├── include/
├── init/
├── io_uring/
├── ipc/
├── kernel/
├── lib/
├── mm/
├── net/
├── rust/
├── samples/
├── scripts/
├── security/
├── sound/
├── tools/
├── usr/
└── virt/
```

## What each directory does

| Directory | Purpose | Areas and concepts to study | When it runs and how it connects | Source entry |
|---|---|---|---|---|
| `Documentation/` | Contracts, explanations, and procedures | `core-api/`, `admin-guide/`, `driver-api/`, `process/`; inspect reStructuredText and examples | The Sphinx documentation build consumes these files. For example, a developer checks which context may invoke a DMA API. | [Documentation/core-api/index.rst](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/core-api/index.rst#L1-L55) |
| `LICENSES/` | Texts for SPDX license identifiers and exceptions | `preferred/`, `dual/`, `deprecated/`, `exceptions/` | Supports source licensing review and tooling. Its files document license terms and have no runtime callbacks. | [LICENSES/exceptions/Linux-syscall-note](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/LICENSES/exceptions/Linux-syscall-note#L1-L25) |
| `arch/` | Architecture ports and low-level entry | `x86/entry/`, `arm64/kernel/`, `riscv/`; inspect syscall entry and boot assembly | Uses register frames such as `pt_regs` to bridge CPU exception and boot state to generic code; runs at reset handoff, traps, switches, and interrupt dispatch. A native system call enters through this layer. | [`entry_SYSCALL_64`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/entry/entry_64.S#L87-L128) |
| `block/` | Block I/O queueing and device abstraction | `partitions/`, `blk-mq.c`, scheduler implementations; inspect `bio`, `request` and hardware queues | Submits filesystem or raw block I/O to storage drivers and receives completion. An SSD read miss can create a request. | [`blk_mq_submit_bio`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/block/blk-mq.c#L3115-L3162) |
| `certs/` | Kernel trust material and certificate handling | Flat sources and build rules; inspect trusted-key initialization and revocation handling | Build rules select certificates and early init populates trusted keyrings. Module or integrity checks can query them later. | [`system_trusted_keyring_init`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/certs/system_keyring.c#L226-L263) |
| `crypto/` | Kernel cryptographic algorithms and transform API | Algorithm sources and registration interfaces; follow `crypto_alg` and skcipher APIs | Consumers request named transforms and operate on request buffers. Encrypted storage or network protocols can use a selected implementation. | [`crypto_alg_mod_lookup`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/crypto/api.c#L338-L375) |
| `drivers/` | Hardware, buses, bridge drivers and virtual devices | `base/`, `pci/`, `usb/`, `net/`, `gpu/`, `nvme/`; inspect `struct device` and driver matching | Buses and device descriptions identify devices. Probe and remove run around binding, and operation callbacks and interrupts handle I/O. | [`really_probe`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/base/dd.c#L653-L700) |
| `fs/` | VFS and filesystem implementations | `ext4/`, `btrfs/`, `xfs/`, `proc/`; `namei.c`, `open.c`, and `read_write.c` | Path resolution uses dentries and inodes, mount resolution selects a filesystem, and file operations reach page cache or drivers. | [`do_file_open`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/namei.c#L5046-L5068) |
| `include/` | Shared kernel headers and userspace ABI declarations | `linux/`, `uapi/`, `asm-generic/`, `trace/`; inspect `task_struct` and UAPI header export | Preprocessing and header installation consume declarations and inline code. Internal types and exported interfaces serve different audiences. | [`task_struct`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/sched.h#L836-L883) |
| `init/` | Generic boot initialization and root setup | `main.c`, initramfs handling, and root mounting; follow `start_kernel` and `kernel_init` | Connects early architecture code to the core, brings up subsystems, and starts the first userspace program. | [`start_kernel`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L1057-L1096) |
| `io_uring/` | Shared-ring asynchronous I/O | Submission/completion logic alongside operation-specific files; inspect `io_ring_ctx`, requests, SQEs and CQEs | Userspace submissions invoke operations across files, networking, and timers. Completion delivers a result into the ring. | [`io_uring_enter`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/io_uring/io_uring.c#L2849-L2890) |
| `ipc/` | Core System V IPC and POSIX message queues | `msg.c`, `sem.c`, `shm.c`, `mqueue.c`; review namespace visibility and permission structures | Execution follows IPC syscalls and lifecycle events, allowing tasks to coordinate or share data. | [`newseg`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/ipc/shm.c#L702-L747) |
| `kernel/` | Core runtime infrastructure | `sched/`, `irq/`, `time/`, `trace/`, `bpf/`, `cgroup/`; inspect task creation and lifecycle | Runs from boot through operation and teardown. Fork uses core task creation, scheduler, memory, security, and namespace services. | [`kernel_clone`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/fork.c#L2749-L2803) |
| `lib/` | Reusable kernel algorithms and low-level helpers | Libraries, data structures, tests, and decompression helpers; inspect red-black tree utilities | Linked kernels and modules call these from many contexts. A subsystem can organize ordered work using `rb_root` and `rb_node`. | [`rb_insert_color`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/lib/rbtree.c#L434-L454) |
| `mm/` | Virtual memory, allocation, and reclaim | `memory.c`, `page_alloc.c`, mapping and reclaim code; look for `mm_struct`, VMA, folio, GFP flags | Faults, `mmap()`, anonymous growth and pressure all reach this subsystem. It coordinates with architectures, filesystems and cgroups. | [`handle_mm_fault`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/memory.c#L6976-L7025) |
| `net/` | Sockets and network protocol implementations | `core/`, `ipv4/`, `ipv6/`, `netfilter/`; inspect socket operations, `sk_buff` and `net_device` | Processes traffic from syscalls or device receive paths, and sends via routes, queueing policy and drivers. | [`__dev_queue_xmit`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/core/dev.c#L4993-L5037) |
| `rust/` | Rust support and kernel abstractions | `kernel/`, `macros/`, bindings and build inputs; inspect the kernel crate | Rust compilation and binding generation happen at build time. Rust code linked into the kernel is invoked through the same configured subsystems and driver callbacks. | [`kernel crate`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/rust/kernel/lib.rs#L3-L32) |
| `samples/` | Demonstrations and starting points | `rust/`, `kfifo/`, `kprobes/`, and `bpf/`; follow Kconfig from example selection to registration | Selected examples build and run when explicitly configured or loaded. They help isolate a programming technique before reading a production caller. | [`SAMPLES`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/samples/Kconfig#L2-L31) |
| `scripts/` | Build-time tools, generators, and engineering checks | `kconfig/`, compilation helpers and maintainer tooling; inspect `Makefile.build` and syscall table generators | Scripts run during configuration, builds, or development checks. Generated files and objects affect the selected kernel image. | [`selected build targets`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/scripts/Makefile.build#L596-L616) |
| `security/` | Policy framework and security implementations | `selinux/`, `apparmor/`, `integrity/`; inspect LSM dispatch and policies | Called during object, credential and integrity operations. An LSM policy can deny a file open even when mode bits allow it. | [`security_file_open`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/security/security.c#L2767-L2788) |
| `sound/` | Audio subsystems and drivers | `core/`, `soc/`, USB and other audio drivers; inspect `snd_pcm` | PCM requests create and configure streams. A driver and interrupts advance device audio or DMA buffers. | [`snd_pcm_new`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/sound/core/pcm.c#L771-L796) |
| `tools/` | Userspace tools, self-tests, and development support | `perf/`, `testing/selftests/`, `bpf/`; inspect selftest build targets | Runs in developer/administrator userspace. Tests, tracing, and counters exercise or observe configured kernel features. | [`run_tests`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/tools/testing/selftests/Makefile#L252-L275) |
| `usr/` | Early user-visible ABI packaging and initramfs build inputs | `include/`, `initramfs_data.S`, and `default_cpio_list`; follow initramfs archive construction and exported ABI-related targets | Build rules construct data consumed at boot, enabling early userspace to prepare a final root filesystem. | [`initramfs_data.cpio`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/usr/Makefile#L73-L82) |
| `virt/` | Common virtualization infrastructure | `kvm/` and shared code with architecture-specific counterparts; inspect `kvm` and `kvm_vcpu` | Userspace VM monitors use ioctl interfaces to create virtual machines and run vCPUs, which enter hardware virtualization paths. | [`kvm_dev_ioctl`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/virt/kvm/kvm_main.c#L5661-L5708) |

## Root files

| File | Purpose |
|---|---|
| [.clang-format](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.clang-format#L1-L40) | Formatting policy for C-family source and supported tooling. |
| [.clippy.toml](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.clippy.toml#L1-L21) | Clippy policy for Rust linting. |
| [.cocciconfig](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.cocciconfig#L1-L3) | Coccinelle search and semantic patch defaults. |
| [.editorconfig](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.editorconfig#L1-L27) | Editor whitespace and file formatting defaults. |
| [.get_maintainer.ignore](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.get_maintainer.ignore#L1-L12) | Addresses excluded by the maintainer lookup tool. |
| [.gitattributes](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.gitattributes#L1-L5) | Git path attributes, including binary or language-related hints where specified. |
| [.gitignore](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.gitignore#L1-L40) | Patterns for generated and local files excluded from normal Git discovery. |
| [.mailmap](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.mailmap#L1-L40) | Maps historical author identities to standardized identities for Git reports. |
| [.pylintrc](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.pylintrc#L1-L2) | Python linting policy for repository tools. |
| [.rustfmt.toml](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/.rustfmt.toml#L1-L12) | Formatting options for Rust source. |
| [AGENTS.md](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/AGENTS.md#L1-L1) | Repository instructions for coding assistants. |
| [COPYING](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/COPYING#L1-L20) | Top-level license notice and links into LICENSES. |
| [CREDITS](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/CREDITS#L1-L40) | Named contributors and areas of work in the project's historical credits. |
| [Kbuild](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Kbuild#L1-L40) | Top-level generation and kernel build inputs. |
| [Kconfig](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Kconfig#L1-L34) | Root Kconfig menu that sources architecture and subsystem choices. |
| [MAINTAINERS](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/MAINTAINERS#L1-L40) | Ownership, status, review channels and path patterns for kernel code. |
| [Makefile](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Makefile#L1-L40) | Release inputs, tool selection, targets and overall build orchestration. |
| [README](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/README#L1-L40) | Project entry point and pointers into the documentation. |

## Languages and representations

C holds most subsystem code and works well for low-level control, ABI interoperation, and a wide range of architectures. Headers define interfaces and layouts. Assembly handles entry sequences, register saves, processor startup, and specialized instructions requiring exact control. Rust support lets some kernel code express ownership and borrowing and adds build-time checking where APIs can encode those guarantees; foreign calls and hardware semantics still require careful review. Shell, Python, Perl and other languages support tools, tests and code generation. Kconfig expresses feature constraints, Makefile and Kbuild rules turn those choices into artifacts, device-tree source describes hardware, and reStructuredText describes APIs and behavior. See [measured language counts and methodology](20-repository-statistics.md).

```mermaid
flowchart LR
    A["Read from a disk-backed file"] --> B["arch: syscall entry"]
    B --> C["fs: VFS and filesystem"]
    C --> D["mm: page cache"]
    D --> E["block: request dispatch"]
    E --> F["drivers: storage controller"]
    F --> G["kernel and arch: completion and wakeup"]
```

**Navigation exercise.** Run `git -C linux ls-tree --name-only HEAD`. Then use `git -C linux grep -n 'struct file_operations' HEAD -- include fs`. Pick one operation table and identify which build rules select its implementation.

**Common misconception.** The deepest directory always contains the entry point. ABI entry, generic object dispatch, and the final device operation live at different layers. Read the caller, the operation selection, and the concrete implementation together. Continue with [System calls](08-system-calls.md) and [the execution traces](16-execution-traces.md).
