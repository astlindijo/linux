# 04 · From power-on to userspace

[Study guide](README.md) · [Architecture](03-kernel-architecture.md) · [Reproduce a guest boot](18-build-system.md)

Boot begins with a CPU in its reset state and platform-specific firmware. Firmware initializes enough of the machine to select a boot target. On a PC this can be legacy BIOS or UEFI; an Arm64 machine may start through UEFI, a board loader, or a virtual platform's direct load path. CPU reset firmware, common external bootloaders such as GRUB and U-Boot, distributions' initramfs logic, and service managers such as systemd have their own implementations. Linux contains boot protocol code, EFI stub support, architecture entry code, and the kernel initialization sequence.

```mermaid
sequenceDiagram
    participant CPU as CPU / firmware
    participant Loader as Bootloader or EFI stub
    participant Arch as Linux architecture setup
    participant Main as start_kernel
    participant Init as kernel_init / PID 1
    participant Kth as kthreadd / PID 2
    participant User as Userspace init
    CPU->>Loader: Select boot entry and launch image loader
    Loader->>Arch: Pass kernel, boot parameters and optional initrd
    alt x86 bzImage compressed boot
        Arch->>Arch: Set temporary tables, extract kernel, enter proper image
    else Arm64 Image
        Arch->>Arch: Preserve FDT, configure translation, enable MMU
    end
    Arch->>Main: Enter generic C initialization
    Main->>Main: Initialize memory, scheduler, IRQs and time
    Main->>Init: rest_init starts kernel_init first
    Main->>Kth: rest_init creates kernel thread manager
    Main-->>Init: Publish kthreadd and signal kthreadd_done
    Init->>Init: Run initcalls, initialize devices, wait for initramfs
    alt Initramfs init available
        Init->>User: kernel_execve initramfs init
        User->>User: Optional discovery and switch to final root
    else Kernel prepares final root
        Init->>Init: prepare_namespace
        Init->>User: kernel_execve configured or fallback init
    end
    User->>User: Start services, login and applications
```

The completion synchronizes availability of the kernel thread manager. Its signaling site is in the boot task's `rest_init()`. A diagram arrow expresses the dependency, and the source identifies which task signals it.

## Firmware, loaders, and architecture entry

A bootloader locates and loads the image and optional early userspace archive and hands the kernel memory, command line, and platform information through the architecture's boot protocol. The Linux EFI stub is part of the repository and can provide a loader-like entry from UEFI. Some virtual machines pass an image and hardware description directly. A **flattened device tree** (FDT) is a serialized hardware description. ACPI is another standardized firmware interface used on supported platforms.

### x86-64 compressed bzImage route

For the traditional setup path, 16-bit setup code obtains or prepares BIOS-mode boot information, then arranges entry to protected-mode boot code. Supported boot protocols also let loaders enter later points directly. The compressed image startup establishes an execution environment and hands off to the extractor, which decompresses and loads the kernel and applies relevant relocation work. The uncompressed image has its own entry and early page-table/runtime setup. That entry eventually hands off from architecture setup to generic initialization. At this revision the compressed stage calls `extract_kernel()` and jumps to the returned address. The decompressed `startup_64` reaches `common_startup_64`, then the boot CPU runs `x86_64_start_kernel()` and `x86_64_start_reservations()` before `start_kernel()`. The x86 path can differ for EFI entry, memory randomization, and virtualization features. Compression and the boot stub belong to the boot image layout.

### Arm64 Image route

The Arm64 boot protocol describes the entry state and passes the device-tree address in `x0`. A normal direct boot uses the uncompressed `Image`. When using a compressed image, the bootloader generally supplies decompression or another image wrapper. The kernel's primary entry preserves boot information, sets up translation and CPU execution state, and enters the kernel's virtual mapping before branching to `start_kernel()`. Secondary CPUs have additional bring-up entry paths. The inspected primary path is `primary_entry → record_mmu_state / preserve_boot_args → __pi_create_init_idmap → init_kernel_el → __cpu_setup → __primary_switch → __primary_switched → start_kernel`. The switch stage establishes translation and the virtual kernel mapping. `__primary_switched` also installs the vector table and stores the FDT pointer before generic entry. The same generic initialization is shared with x86, but its calls into architecture-specific operations discover the machine differently.

## Generic initialization and PID 1

The boot CPU starts with early allocation and limited execution infrastructure. `start_kernel()` calls architecture setup, parses early parameters, establishes memory and per-CPU structures, and initializes scheduling before enabling interrupts. Interrupt dispatch and timekeeping become usable in stages. Preemption, console support, workqueues, timers, interrupt controllers, and platform discovery have ordering dependencies. `memblock` tracks early usable and reserved ranges before normal allocation is ready. On this tree, the representative early sequence is `setup_arch → mm_core_init_early → mm_core_init → sched_init → early_irq_init → init_IRQ → timekeeping_init → local_irq_enable → console_init`. These are selected ordered calls inside `start_kernel()`. Linux then transfers more initialization to a schedulable context.

`rest_init()` calls `kernel_clone()` with `kernel_init` as its entry function so the new task receives PID 1, starts `kthreadd`, and releases the dependency on the thread manager. The original boot task enters the idle path. Initcall levels organize built-in setup for subsystems and drivers. `kernel_init_freeable()` brings up workers and secondary CPUs, runs `do_basic_setup()`, and waits for initramfs unpacking before opening the console and testing whether the early init exists. Driver matching, firmware, buses, probe deferral, and asynchronous initcalls determine when individual devices become usable. A linked-in or externally supplied initramfs can populate the in-memory initial root. When early userspace init exists, it can unlock volumes, load modules, and arrange the final root. Otherwise, the kernel's root preparation code selects and mounts an available root filesystem under the configured rules. `kernel_execve()` replaces the PID 1 task's program image with the selected init executable. The selection tries early init, an explicit `init=`, the configured default, and then standard fallback paths, with panic behavior for an explicitly requested init failure or exhaustion of the fallbacks. PID 1 can then start services, launch a login or graphical session, and reap orphaned children in its PID namespace. Initramfs and final init may be different executables within the same PID 1 lifetime.

**Exercise.** Boot the serial guest in [Build system](18-build-system.md) and keep its console log. Identify the first kernel messages, the driver for the console, and the first line from your init script. Predict the result if the archive contains `/init` with the wrong executable mode or wrong interpreter path.

**Common misconception.** The bootloader always starts the shell. Firmware or a loader transfers control to the kernel. The kernel starts init, and userspace policy decides which services to start, including any shell.

## Source reading at the studied revision

- Linux x86 boot protocol. [`Documentation/arch/x86/boot.rst:4–44`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/arch/x86/boot.rst#L4-L44)
- Legacy x86 setup C entry. [`arch/x86/boot/main.c:133–179`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/boot/main.c#L133-L179)
- Compressed x86 entry calls the extractor and jumps to the result. [`arch/x86/boot/compressed/head_64.S:473–514`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/boot/compressed/head_64.S#L473-L514)
- Compressed image extraction. [`arch/x86/boot/compressed/misc.c:407–496`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/boot/compressed/misc.c#L407-L496)
- x86-64 early C startup. [`arch/x86/kernel/head64.c:222–294`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/kernel/head64.c#L222-L294)
- Arm64 decompression contract. [`Documentation/arch/arm64/booting.rst:28–52`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/arch/arm64/booting.rst#L28-L52)
- Arm64 primary entry and early setup. [`arch/arm64/kernel/head.S:85–126`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/head.S#L85-L126)
- Arm64 handoff to generic startup. [`arch/arm64/kernel/head.S:245–254`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/head.S#L245-L254)
- Arm64 architecture setup. [`arch/arm64/kernel/setup.c:281–335`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/setup.c#L281-L335)
- Generic memory, scheduler, IRQ, clocks and final handoff. [`init/main.c:1057–1203`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L1057-L1203)
- PID 1 and kthreadd creation and idle handoff. [`init/main.c:751–793`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L751-L793)
- Select and execute the first userspace init. [`init/main.c:1624–1675`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L1624-L1675)
- Do initcalls, wait for initramfs, and prepare root as needed. [`init/main.c:1571–1655`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L1571-L1655)
- Initramfs unpacking. [`init/initramfs.c:747–793`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/initramfs.c#L747-L793)
- Final root preparation within the kernel. [`init/do_mounts.c:457–496`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/do_mounts.c#L457-L496)
- Uncompressed x86-64 entry and page-table handoff. [`arch/x86/kernel/head_64.S:38–143`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/kernel/head_64.S#L38-L143)
- x86 handoff to generic startup. [`arch/x86/kernel/head64.c:294–311`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/kernel/head64.c#L294-L311)
- Kernel exec of init. [`init/main.c:1542–1558`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L1542-L1558)
- Driver model and built-in initcalls. [`init/main.c:1523–1546`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/init/main.c#L1523-L1546)
- EFI stub loads early userspace, seeds the kernel, and runs the boot handoff. [`drivers/firmware/efi/libstub/efi-stub.c:161–202`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/firmware/efi/libstub/efi-stub.c#L161-L202)
