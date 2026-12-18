# 08. System calls

A system call lets a user task request a kernel operation. A runtime wrapper translates a function call into the kernel's application binary interface (ABI). The kernel uses the syscall number to select a handler and register values to carry arguments. Pointer arguments refer to userspace memory. Handlers validate the arguments, access user memory through appropriate helpers, and can sleep when the operation and context permit.

## Native x86-64 and Arm64 entry

| ABI | Request instruction | Number | Arguments one through six | Return |
| --- | --- | --- | --- | --- |
| x86-64 | `syscall` | `rax` | `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9` | `rax` |
| Arm64 | `svc #0` | `x8` | `x0` to `x5` | `x0` |

On x86-64 the native entry assembly saves the user state, switches to the kernel stack, constructs a register frame, and calls the C dispatcher. `syscall` uses `rcx` and `r11` to hold the return address and flags, so its argument convention uses `r10` for argument four. The return path can use `SYSRET` when conditions permit with the interrupt-return path available for other register states.

On Arm64, `SVC` from EL0 reaches an EL1 synchronous exception vector. Assembly saves the register frame, the C entry identifies the syndrome as a native syscall, and dispatch uses the number from `x8`. Exception return restores the userspace execution state. Compatibility ABIs have their own entry and argument rules.

Entry handling can apply tracing, filtering, and audit work as configured. Return-to-user handling can deliver a signal or trigger scheduling. Linux typically reports syscall errors as negative error codes in the ABI return register, and a libc wrapper converts those to the function's error convention, commonly `-1` with `errno` set. Some wrappers use another syscall, and certain operations can use a userspace vDSO implementation without the usual trap.

```mermaid
flowchart LR
    A["Application or libc"] --> B["Populate ABI registers"]
    B --> C["Architecture entry and saved register frame"]
    C --> D["Number-based dispatch"]
    D --> E["Subsystem validates and performs operation"]
    E --> F["Return-to-user work"]
    F --> G["Caller observes result"]
```

## Dispatch by operation

| Syscall | Kernel work |
| --- | --- |
| `read` | Resolves the descriptor, checks read mode, and reaches VFS read dispatch. The selected implementation can access cached pages, initiate I/O, read a pipe, or perform socket work. Reads can legally return fewer bytes than requested. |
| `write` | Resolves the descriptor, checks write mode, and reaches VFS write dispatch. Buffered file writes can complete after the kernel updates cached pages. |
| `openat` | Interprets a pathname relative to a directory descriptor or `AT_FDCWD` for a relative path. Resolves the path and installs the opened file in the caller's descriptor table. |
| `close` | Removes the descriptor and drops its reference. Other descriptors or active operations can keep the open file alive. |
| `clone` | Builds a task and shares or copies resources according to the flags. The legacy syscall's argument ordering can vary across architectures. `clone3` passes an extensible structure. |
| `execve` | Loads an executable image through a binary-format handler and starts it with the argument and environment data. A successful call transfers control to the new image. |
| `mmap` | Installs a virtual memory mapping. Accesses can fault afterward to resolve translations. Architecture wrapper and offset details depend on the syscall ABI. |
| `socket` | Creates a socket using the selected family, type, and protocol, then installs a descriptor through the socket file layer. |

## Source in the pinned tree

Start at the architecture entries, then jump from the native dispatchers to a syscall definition and follow the referenced subsystem functions.

[x86-64 entry assembly](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/entry/entry_64.S#L87-L202) · [x86-64 dispatch and return decisions](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/entry/syscall_64.c#L37-L132) · [Arm64 syscall exception](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/entry-common.c#L791-L813) · [Arm64 dispatch and return-value setup](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/syscall.c#L38-L149)

[Read handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L703-L711) · [Write handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L727-L735) · [Openat handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/open.c#L1466-L1479) · [Close handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/open.c#L1590-L1615) · [Clone3 handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/fork.c#L3085-L3128) · [Execve handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/exec.c#L2030-L2040) · [Generic mapping handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/mmap.c#L626-L641) · [Socket handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/socket.c#L1831-L1839)


The legacy clone wrapper assembles `kernel_clone_args` from the architecture-selected parameter order before calling `kernel_clone()`. [Legacy clone wrapper and dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/fork.c#L2911-L2946)

The x86 native dispatcher selects a generated case from the syscall list. Arm64 uses the native syscall table. Both architectures have native `mmap` wrappers that handle a byte offset before passing a page offset into common mapping machinery. [x86 mmap wrapper](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/kernel/sys_x86_64.c#L89-L109) · [Arm64 mmap wrapper](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kernel/sys.c#L21-L41)

## Practical example

On a Linux guest with `strace`, trace selected calls made by a shell reading a local file. The shell itself and its loader can also issue calls.

```sh
strace -f -e trace=execve,openat,read,write,close,mmap \
    sh -c 'printf "%s\n" "$(cat /etc/hostname)"'
```

`-f` follows the child that runs `cat`. Use the descriptor returned by `openat` for `/etc/hostname` to find the corresponding `read` and `close`. Match both the descriptor number and the traced process.

## Key terms

**ABI** specifies the binary-level contract. **Register frame** stores execution state across entry. **Syscall dispatcher** selects the numbered operation. **uaccess** is the kernel's interface for access to userspace memory.

## Common misconception

Library functions and syscalls are different interfaces. One library call may use no syscall, one syscall with a different name, or several syscalls.

## Takeaway

Read syscall traces as interface events. Use the architecture entry and kernel dispatcher to connect those events to the subsystem that performs the work.

## Practice

Pick one successful `openat` and one failing `openat` from a trace. Identify the directory argument, pathname, returned descriptor or error, and the corresponding cases in the kernel handler.

## Further reading

[Kernel architecture](03-kernel-architecture.md) · [Filesystems](09-file-systems.md) · [Execution traces](16-execution-traces.md)
