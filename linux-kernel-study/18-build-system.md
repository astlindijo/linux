# 18 · Build an Arm64 kernel and boot it in QEMU

[Study guide](README.md) · [Practical projects](24-practical-projects.md) · [Boot sequence](04-boot-process.md)

A compiler turns one source file into an **object** containing machine code and information the linker needs to resolve references. A linker script arranges the compiled pieces and special sections at their expected addresses. Linux's linked ELF executable is commonly called **vmlinux**. The bootloader consumes an architecture-specific **boot image** such as Arm64 `Image` or x86 `bzImage`. A **module** is separately loadable kernel code, normally represented by a `.ko` file. An **initramfs** is an optional early userspace archive. It supplies things such as `/init` or drivers needed before the final root filesystem is accessible.

```mermaid
flowchart LR
    A["Kconfig options"] --> B[".config and generated config"]
    B --> C["Kbuild selects objects"]
    D["C, Rust and assembly"] --> C
    C --> E["Built-in objects and archives"]
    C --> F["Module objects"]
    E --> G["vmlinux ELF"]
    F --> H["modpost and .ko modules"]
    G --> I["Arm64 Image"]
    I --> J["QEMU guest boot"]
    K["Early initramfs"] --> J
```

## What GNU Make, Kconfig, and Kbuild do

GNU Make resolves target dependencies and reruns commands when inputs or build commands change. Kconfig is a language and a set of tools for expressing features, dependencies, defaults, and choices. Configuration targets such as `defconfig` seed the output directory's `.config`. Kbuild uses these selections. A declaration such as `obj-$(CONFIG_EXAMPLE) += example.o` chooses built-in code for `y`, module code for `m`, and skips it for an unset symbol. Kconfig dependencies may force an option off, so verify the final `.config` after `olddefconfig`. Kbuild also runs native host programs to generate tables and metadata even when the target is a different architecture.

For source-level debugging, keep the exact `vmlinux`, `.config`, and built modules from that build. Debug information provides source and variable metadata to debuggers. Enable an appropriate DWARF option if needed and budget extra space. Stripping or converting an image can remove those symbols while preserving executable code. `System.map` is a symbol-address listing. BTF, when enabled and supported by the build tools, is type metadata used by workflows including BPF.

## Apple Silicon M4 workflow

Use a disposable Arm64 Linux guest for the compilation. Native architectures match, so a GNU build in an Arm64 guest needs no cross prefix. Use a case-sensitive guest filesystem for the source and output. On a 16 GB Mac, start with 4 guest vCPUs, 6 GB guest memory, and a build at `-j4`. Keep host applications and disk pressure in mind, and dial down jobs when the guest swaps. An expandable disk with a 30–40 GiB ceiling is a reasonable starting allocation for a lightweight distribution, source, build products, and a few rebuilds. Its host footprint depends on actual writes, and separate snapshots or debug builds can be large. Check real free space before provisioning. The workspace preflight reported 15 GiB free **before** the clone. An external SSD or more available internal space is a better fit for maintaining a separate build VM. No host installation, guest creation, or kernel activation was performed for this guide.

Use a supported Linux distribution with GNU Make, a C compiler and binutils, shell and core utilities, flex, bison, OpenSSL and ELF development headers where the config needs them, and ncurses development headers for `menuconfig`. Optional features may need tools such as `pahole`, `pkg-config`, Rust, or Clang and LLVM. Check this revision's minimum versions before choosing packages. This revision's requirements give GNU Make 4.0, GCC 8.1, GNU binutils 2.30, and LLVM 17.0.1 as baseline minimums, with feature and toolchain constraints documented by the tree. Verify `uname -m` reports `aarch64` in the guest. Use your existing guest and organize working files on its Linux disk.

### Native build inside the guest

```sh
src="$HOME/linux"
out="$HOME/linux-build-arm64"
mkdir -p "$out"
make -C "$src" O="$out" ARCH=arm64 defconfig
"$src/scripts/config" --file "$out/.config" \
  -e BLK_DEV_INITRD -e DEVTMPFS \
  -e SERIAL_AMBA_PL011 -e SERIAL_AMBA_PL011_CONSOLE
make -C "$src" O="$out" ARCH=arm64 olddefconfig
make -C "$src" O="$out" ARCH=arm64 -j4 Image
file "$out/vmlinux" "$out/arch/arm64/boot/Image"
```

Use `make ... modules` separately for module labs and preload the matching modules in the guest if needed. A full kernel build supplies `Module.symvers` for external module workflows that need symbol version data. Keep `O=`, `ARCH=` and toolchain variables consistent throughout. An x86-64 Linux guest can instead use GNU cross tools with `ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-`. A Clang/LLVM build typically uses `ARCH=arm64 LLVM=1`; check whether any architecture tools or optional features in your configuration still need external packages. [Official LLVM build guide](https://www.kernel.org/doc/html/latest/kbuild/llvm.html)

### Minimal early userspace inside the guest

For an initial smoke test, use an AArch64 **statically linked** BusyBox binary from your guest distribution and the kernel's `gen_init_cpio` archive generator. Build the helper explicitly from the same output tree. Confirm it with `file`; a dynamic executable requires its loader and shared libraries in the archive. This sequence assumes workspace paths without spaces because the archive specification uses whitespace separators.

```sh
make -C "$src" O="$out" ARCH=arm64 scripts_gen_init_cpio
busybox="$(command -v busybox)"
file "$busybox"
lab="$HOME/arm64-boot-lab"
mkdir -p "$lab"
cat >"$lab/init" <<'INIT'
#!/bin/busybox sh
/bin/busybox mount -t devtmpfs devtmpfs /dev
echo "Booted Linux guest"
exec /bin/busybox sh
INIT
cat >"$lab/cpio.list" <<EOF_CPIO
dir /bin 0755 0 0
dir /dev 0755 0 0
nod /dev/console 0600 0 0 c 5 1
file /bin/busybox $busybox 0755 0 0
file /init $lab/init 0755 0 0
EOF_CPIO
"$out/scripts/gen_init_cpio" "$lab/cpio.list" > "$lab/initramfs.cpio"
```

Copy `Image` and `initramfs.cpio` to your Mac through the VM's existing artifact-transfer method. The following launches a separate experiment VM using a previously available QEMU binary. It needs no writable guest disk. QEMU's `virt` board provides a PL011 serial device used by `ttyAMA0`. [QEMU Arm virt](https://www.qemu.org/docs/master/system/arm/virt.html) · [Direct kernel boot](https://www.qemu.org/docs/master/system/linuxboot.html)

```sh
qemu-system-aarch64 -machine virt -accel hvf -cpu host -smp 2 -m 1024 \
  -nographic -nic none -kernel ./Image -initrd ./initramfs.cpio \
  -append 'console=ttyAMA0 rdinit=/init'
```

If the available QEMU build lacks HVF, try `-accel tcg -cpu cortex-a72` for emulation. Expected output includes the kernel log, `Booted Linux guest`, and a shell prompt. Use `/bin/busybox uname -a` to verify the booted version. Keep PID 1 running and use QEMU's `Ctrl-a x` to exit the serial session. A silent boot makes the serial configuration and kernel command line the first checks. An init error makes the archive contents, executable mode, line ending, binary architecture, and dynamic linkage the first checks. This procedure is source-checked where noted. The build and boot commands were prepared for a future guest experiment.

**Practice.** Trace one symbol from Kconfig to a Kbuild declaration. Compare the object type reported by `file` for `vmlinux` and `Image`. Explain why an independent initramfs can be changed without changing the kernel image.

**Common misconception.** Passing `ARCH=arm64` supplies a cross-compiler. The target architecture selects build rules; the compiler and binutils still must support that target. Keep the boot artifact, debug ELF, and early userspace archive together as distinct parts of the experiment.

## Source reading at the studied revision

- Release inputs and GNU Make minimum. [`Makefile:2–16`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Makefile#L2-L16)
- Kbuild object selection. [`Documentation/kbuild/makefiles.rst:100–125`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/kbuild/makefiles.rst#L100-L125)
- Selected built-in and module targets. [`scripts/Makefile.build:9–30`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/scripts/Makefile.build#L9-L30)
- Final kernel ELF link. [`scripts/link-vmlinux.sh:49–98`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/scripts/link-vmlinux.sh#L49-L98)
- Arm64 boot image generation. [`arch/arm64/boot/Makefile:22–46`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/boot/Makefile#L22-L46)
- Minimum versions and optional dependencies. [`Documentation/process/changes.rst:17–74`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/process/changes.rst#L17-L74)
- LLVM configuration and cross compilation. [`Documentation/kbuild/llvm.rst:28–62`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/kbuild/llvm.rst#L28-L62)
- Initramfs host helper target. [`Makefile:1524–1530`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Makefile#L1524-L1530)
