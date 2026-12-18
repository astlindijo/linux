# 24 · Ten practical Linux projects

[Study index](README.md) · [Roadmap](21-learning-roadmap.md) · [Glossary](22-glossary.md) · [Interview questions](23-interview-questions.md)

Run the Linux-specific projects in an ARM64 Linux guest on the M4 Mac. See [Virtualization and containers](14-virtualization-containers.md) and [Build system](18-build-system.md). Use a guest filesystem for the build tree and a disposable guest or QEMU instance for experiments that load code into the kernel. Budget memory within the host's 16 GB and check available disk space against the nominal 256 GB SSD before building. Begin with two compilation jobs and record the elapsed time and output-tree size before increasing parallelism. Examples assume tools such as a C compiler are already available in the relevant environment. Command outputs here are expected results, with version-dependent values indicated in prose.

```mermaid
flowchart TD
    A[User-space C and Linux ABI] --> B[Explorer, shell, monitor]
    A --> C[Allocator, scheduler, filesystem models]
    B --> D[Guest tracing]
    C --> E[Module and character device]
    E --> F[Custom ARM64 kernel boot]
    D --> F
```

Keep each project in its own guest directory. For portable C excerpts with a `main`, use `cc -std=c11 -Wall -Wextra -Werror -o demo demo.c`. Fragments with helper functions specify what the surrounding test driver needs to provide. Record command lines, observed results, and the guest release alongside the code.

## 1 · System call explorer

**Prerequisites and architecture.** C, file descriptors, and Linux `strace`. Send a system call through the libc `syscall()` helper and compare the successful and failing paths seen by the process and tracer.

1. Save the program as `explore.c` and build it with the C command above, naming the executable `explore`.
2. Run it directly and then under `strace -e trace=write ./explore`.
3. Correlate the two explicit calls with the output and record the syscall result and `errno` observed at each boundary.

```c
#define _GNU_SOURCE
#include <errno.h>
#include <stdio.h>
#include <sys/syscall.h>
#include <unistd.h>

int main(void)
{
    const char message[] = "hello from write\n";
    long count = syscall(SYS_write, STDOUT_FILENO, message, sizeof message - 1);
    if (count != (long)(sizeof message - 1))
        return 1;

    errno = 0;
    long bad_count = syscall(SYS_write, -1, message, sizeof message - 1);
    int failure = errno;
    printf("success=%ld bad_fd=%s\n", count,
           bad_count == -1 && failure == EBADF ? "EBADF" : "unexpected");
    return bad_count == -1 && failure == EBADF ? 0 : 1;
}
```

**Tests and result.** Direct execution prints `hello from write` followed by `success=17 bad_fd=EBADF` and exits 0. The trace includes a successful descriptor 1 write and a failed descriptor -1 write. Standard I/O may add a write for the final line. The explorer demonstrates how userspace and a tracer represent the same result. As an extension, compare a libc call that might use the vDSO against this forced syscall.

## 2 · A minimal shell

**Prerequisites and architecture.** C strings, `fork`, `execvp`, and `waitpid`. Read input with `getline`, split on whitespace, and dispatch either an external command or the builtins `cd` and `exit`.

1. Make the line loop handle EOF, empty input, and input interrupted by a signal. Put a limit on the number of argument pointers and terminate the vector with a null pointer.
2. Run `cd` in the parent using `chdir`. Use one argument for a destination and report invalid argument counts. Let `exit` leave the loop with the last command status.
3. Use the helper below for external commands. After it works, implement a pipeline as a separate step. Close unused pipe descriptors in each process and reap both children.

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

static int run_external(char *const argv[])
{
    pid_t child = fork();
    if (child == -1) {
        perror("fork");
        return 1;
    }
    if (child == 0) {
        execvp(argv[0], argv);
        int failure = errno;
        perror(argv[0]);
        _exit(failure == ENOENT ? 127 : 126);
    }

    int status;
    while (waitpid(child, &status, 0) == -1) {
        if (errno == EINTR)
            continue;
        perror("waitpid");
        return 1;
    }
    if (WIFEXITED(status))
        return WEXITSTATUS(status);
    return WIFSIGNALED(status) ? 128 + WTERMSIG(status) : 1;
}
```

**Tests and result.** Run `printf '%s\n' 'cd /' pwd exit | ./studysh`. Expect `/` and an exit status of 0. Run `printf '%s\n' missing-program-1234 exit | ./studysh`. Expect a lookup error and status 127. Feed an empty line followed by EOF and verify it exits. This shell gives you a reproducible view of resource inheritance and child reaping. The whitespace tokenizer defines the base project grammar. Quoting, expansions, job control, and redirection each require a deliberate grammar or lifecycle extension.

## 3 · Process monitoring tool

**Prerequisites and architecture.** Linux procfs, file parsing, and process lifecycle. Pass a positive decimal PID to a C program that opens `/proc/<pid>/status`. Report selected fields with their original labels and units. [Procfs process status](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/proc/array.c#L438-L465)

1. Parse the PID with `strtol` in base 10, clearing `errno` first. Check that digits were consumed, the number is positive and within range, and the end pointer reaches the string terminator. Format a bounded path. Open the file once for each sample and report `fopen` and read errors.
2. Pass the stream to the filter below and close it. Treat absent optional fields as unavailable. Handle process exit between samples as a normal monitoring outcome.
3. For a timed monitor, use a monotonic clock for intervals. If you add CPU deltas from `/proc/<pid>/stat`, parse the parenthesized command field before splitting the remaining fields, record the start time to detect PID reuse, and use `sysconf(_SC_CLK_TCK)` for conversion.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static int show_status(FILE *status)
{
    char *line = NULL;
    size_t capacity = 0;
    while (getline(&line, &capacity, status) >= 0) {
        if (strncmp(line, "Name:", 5) == 0 ||
            strncmp(line, "State:", 6) == 0 ||
            strncmp(line, "VmRSS:", 6) == 0 ||
            strncmp(line, "Threads:", 8) == 0)
            fputs(line, stdout);
    }
    free(line);
    return ferror(status) || ferror(stdout);
}
```

**Tests and result.** Start `sleep 20 &` and run the monitor against its PID while it lives. Expect `Name:` containing `sleep` and `Threads:` containing `1`. Compare any `VmRSS:` value using the reported units. An argument like `abc` produces a usage error and an exited process produces an unavailable-process diagnostic unless that PID has been reused. The tool connects user-visible observations to task accounting.

## 4 · First-fit allocator simulator

**Prerequisites and architecture.** Pointers, arrays, and bookkeeping. Model 16 units in a byte array, with zero for free and one for allocated. Keep a separate allocation record storing a successful start and length. Use a sentinel outside the heap for failure.

1. Search increasing offsets for a free interval. Mark the interval on success.
2. Implement release by finding a matching active record and clearing exactly that interval. Reject invalid starts and repeat releases.
3. Print layouts using `.` for free and `#` for occupied. Add a first-fit policy test before trying best-fit or a free-extent list.

```c
#include <stddef.h>

enum { HEAP_SIZE = 16 };

static size_t first_fit(unsigned char occupied[HEAP_SIZE], size_t length)
{
    size_t run = 0;
    if (length == 0 || length > HEAP_SIZE)
        return HEAP_SIZE;

    for (size_t i = 0; i < HEAP_SIZE; ++i) {
        run = occupied[i] ? 0 : run + 1;
        if (run == length) {
            size_t start = i + 1 - length;
            for (size_t j = start; j <= i; ++j)
                occupied[j] = 1;
            return start;
        }
    }
    return HEAP_SIZE;
}
```

**Tests and result.** Allocate 5 then 3 units and expect starts 0 and 5. Free the first range and allocate 4 units to get start 0. A request for 9 units now fails even though 9 total units are free. Empty and over-capacity allocations fail. The resulting layout is `####.###........`. This models external fragmentation and uses a linear scan. An advanced implementation can compare scan cost and extent coalescing with the base model.

## 5 · Round-robin scheduling simulator

**Prerequisites and architecture.** Queues and integer times. Model CPU bursts on a single CPU in integer ticks with all tasks arriving at time zero, no blocking, and a quantum of two. Record the execution interval, completion time, and waiting time for each job.

1. Maintain arrays of remaining bursts and original burst lengths. Reject zero quantum and nonpositive bursts at input validation.
2. Iterate through ready jobs, running each for the minimum of its remaining time and quantum. Skip completed jobs and terminate at zero active jobs.
3. Add staggered arrivals as an extension using a FIFO queue. Fix tie-handling in the specification and model idle intervals explicitly.

```c
#include <stdio.h>

int main(void)
{
    const int bursts[] = {5, 3, 1};
    int remaining[] = {5, 3, 1};
    int unfinished = 3;
    int now = 0;
    const int quantum = 2;

    while (unfinished > 0) {
        for (int job = 0; job < 3; ++job) {
            if (remaining[job] == 0)
                continue;
            int slice = remaining[job] < quantum ? remaining[job] : quantum;
            printf("%c %d..%d\n", 'A' + job, now, now + slice);
            now += slice;
            remaining[job] -= slice;
            if (remaining[job] == 0) {
                --unfinished;
                printf("wait %c=%d\n", 'A' + job, now - bursts[job]);
            }
        }
    }
    return 0;
}
```

**Tests and result.** The intervals are A 0–2, B 2–4, C 4–5, A 5–7, B 7–8, A 8–9. Expect waits C=4, B=5, and A=4. A quantum of 10 completes jobs in order A, B, C, with waits 0, 5, and 8. The simulator demonstrates the distinction between completion time and time waiting to run.

## 6 · In-memory filesystem simulator

**Prerequisites and architecture.** Arrays, bytes, and lookup. Represent one root directory as a name-to-inode table and an inode as a fixed-size data record. Use an open handle with a pointer to the inode and a per-open offset.

1. Implement create with distinct error statuses for duplicate name, invalid name, and a full directory. Initialize the inode before publishing the directory entry.
2. Implement a bounded write and fail the operation if the whole requested write would exceed capacity. Implement read and EOF with the excerpt below.
3. Add support for two names sharing one inode as an advanced exercise. Track how many links and open references keep the inode live.

```c
#include <stddef.h>
#include <string.h>

struct inode {
    unsigned char data[64];
    size_t size;
};

struct open_file {
    struct inode *inode;
    size_t offset;
};

static size_t read_bytes(struct open_file *file, void *destination, size_t request)
{
    if (file->offset >= file->inode->size || request == 0)
        return 0;

    size_t available = file->inode->size - file->offset;
    size_t count = request < available ? request : available;
    memcpy(destination, file->inode->data + file->offset, count);
    file->offset += count;
    return count;
}
```

**Tests and result.** Create `note`, write `abc`, open it at offset 0, and request two bytes three times. Expect `ab` (2), `c` (1), and EOF (0). A new independent open reads `ab` again. Test duplicate creation, a full directory, and a 65-byte write that would exceed capacity, verifying the existing bytes remain readable. This model demonstrates separate naming, contents, and per-open state.

## 7 · Hello kernel module

**Prerequisites and architecture.** A disposable ARM64 Linux guest, a module-enabled kernel, its matching prepared build tree, and the guest privileges required to load modules. Init and exit callbacks log messages at each lifecycle boundary. For a versioned module build, use the matching build artifacts including `Module.symvers`. [Kernel external modules guide](https://docs.kernel.org/kbuild/modules.html) · [External module command](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/kbuild/modules.rst#L43-L62)

1. Save this as `study_hello.c` and add a Makefile containing `obj-m += study_hello.o`.
2. Build with `make -C /lib/modules/"$(uname -r)"/build M="$PWD" modules` in the module directory. Inspect `modinfo ./study_hello.ko`.
3. In the guest, use `sudo insmod ./study_hello.ko`, check the kernel log, then use `sudo rmmod study_hello` and check again.

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/printk.h>

static int __init study_hello_init(void)
{
    pr_info("study_hello: loaded\n");
    return 0;
}

static void __exit study_hello_exit(void)
{
    pr_info("study_hello: unloaded\n");
}

module_init(study_hello_init);
module_exit(study_hello_exit);
MODULE_LICENSE("GPL");
```

**Tests and result.** Inspect `lsmod` between load and removal. Expect one `study_hello: loaded` and one `study_hello: unloaded` entry in guest logs for one completed cycle. Repeat the cycle and compare results. If policy blocks module loading, check the guest error and policy configuration and record that branch in your log. The project verifies external Kbuild and both module callbacks.

## 8 · Read-only character driver

**Prerequisites and architecture.** Project 7, VFS file operations, and a disposable guest with the misc-device interface. A dynamically allocated misc minor exposes a read-only device. `simple_read_from_buffer` implements offsets and copies to user space. [Kernel misc-device API](https://docs.kernel.org/driver-api/misc_devices.html) · [Misc device registration](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/char/misc.c#L197-L237) · [Buffer read offsets and user copy](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/libfs.c#L1105-L1141)

1. Save this as `study_char.c` and set `obj-m += study_char.o` in its directory's Makefile.
2. Build it using the command from Project 7. Load it in the guest with `sudo insmod ./study_char.ko`.
3. Inspect `/dev/study_char` and the guest device manager when appropriate. Read the device and unload after closing all handles.

```c
#include <linux/fs.h>
#include <linux/init.h>
#include <linux/miscdevice.h>
#include <linux/module.h>

static ssize_t study_read(struct file *file, char __user *out,
                          size_t count, loff_t *position)
{
    static const char message[] = "hello device\n";

    return simple_read_from_buffer(out, count, position,
                                   message, sizeof(message) - 1);
}

static const struct file_operations study_fops = {
    .owner = THIS_MODULE,
    .read = study_read,
};

static struct miscdevice study_device = {
    .minor = MISC_DYNAMIC_MINOR,
    .name = "study_char",
    .fops = &study_fops,
    .mode = 0444,
};

static int __init study_char_init(void)
{
    return misc_register(&study_device);
}

static void __exit study_char_exit(void)
{
    misc_deregister(&study_device);
}

module_init(study_char_init);
module_exit(study_char_exit);
MODULE_LICENSE("GPL");
```

**Tests and result.** `cat /dev/study_char` prints `hello device` once. `dd if=/dev/study_char bs=2 status=none` returns the same line and reaches EOF across repeated short reads. A second open starts at the beginning. Use `exec 3</dev/study_char` in a guest shell to hold a read handle open. Expect `sudo rmmod study_char` to report that the module is in use. Close the handle with `exec 3<&-` and unload, then verify the guest removes the device node. The project connects a device node, dispatch table, reference ownership, and user-copy path.

## 9 · Kernel tracing

**Prerequisites and architecture.** A guest with tracefs mounted at `/sys/kernel/tracing`, scheduler events enabled in the kernel, and guest permissions to access tracefs. A tracing instance limits the settings used for this capture. Scheduler tracepoints write records into its bounded buffer. [Kernel ftrace tracing instances](https://docs.kernel.org/trace/ftrace.html#instances) · [Scheduler switch event](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/trace/events/sched.h#L215-L256)

1. Inspect `events/sched/sched_switch/format` under tracefs to identify the meaning of fields.
2. Run the following in a guest shell with the required tracefs privileges. It creates an instance, traces a short workload, captures output, and removes the instance on exit.
3. Compare captured task IDs with the observed process and distinguish what happened inside and outside the capture window.

```sh
set -eu
trace=/sys/kernel/tracing/instances/study-$$
mkdir "$trace"
trap 'echo 0 > "$trace/tracing_on"; rmdir "$trace"' EXIT
echo 0 > "$trace/tracing_on"
: > "$trace/trace"
echo 1 > "$trace/events/sched/sched_switch/enable"
echo 1 > "$trace/tracing_on"
sleep 0.2
echo 0 > "$trace/tracing_on"
cat "$trace/trace" > study-trace.txt
```

**Tests and result.** `grep -c 'sched_switch:' study-trace.txt` is expected to produce a positive count in an active guest. Verify the instance directory is removed, and expect the global tracing settings to retain their original values. Compare a brief capture with two different workload durations across multiple runs. The output gives a concrete timestamped scheduler timeline with visible capture limits.

## 10 · Boot a custom ARM64 kernel in QEMU

**Prerequisites and architecture.** An ARM64 Linux build guest with a kernel checkout, build prerequisites, `cpio`, a toolchain with static libc support, and QEMU system emulation. Native compilation takes place in the guest. QEMU uses the `virt` machine and a PL011 serial console. The Linux kernel unpacks a cpio archive and starts its `/init`. [QEMU Arm virt board](https://www.qemu.org/docs/master/system/arm/virt.html) · [QEMU direct Linux boot](https://www.qemu.org/docs/master/system/linuxboot.html)

1. In the Linux guest, set `SRC` to the kernel checkout using an absolute path. Set `OUT` and `INITROOT` to new, separate absolute paths outside the source tree. Use a fresh `INITROOT` so the archive includes only project files.
2. Configure and build the image. Confirm the recorded values include `CONFIG_BLK_DEV_INITRD=y`, `CONFIG_SERIAL_AMBA_PL011=y`, and `CONFIG_SERIAL_AMBA_PL011_CONSOLE=y`. Record the release and keep the linked ELF artifact in `$OUT/vmlinux`.

```sh
mkdir -p "$OUT" "$INITROOT"
make -C "$SRC" O="$OUT" ARCH=arm64 defconfig
"$SRC/scripts/config" --file "$OUT/.config" --set-str LOCALVERSION -kernel-study
make -C "$SRC" O="$OUT" ARCH=arm64 olddefconfig
make -C "$SRC" O="$OUT" ARCH=arm64 -j2 Image
make -s -C "$SRC" O="$OUT" ARCH=arm64 kernelrelease
```

3. Save the following as `init.c`. Compile it from your project directory so the archive can supply an init executable without separate shared libraries. The program calls `uname()`, prints a marker through inherited console descriptors, and waits as PID 1.

```c
#include <stdio.h>
#include <sys/utsname.h>
#include <unistd.h>

int main(void)
{
    struct utsname info;

    if (uname(&info) == 0)
        printf("KERNEL_STUDY_INIT %s %s\n", info.release, info.machine);
    else
        perror("uname");
    fflush(stdout);
    for (;;)
        pause();
}
```

4. Create the archive with the kernel build’s `gen_init_cpio` helper, then boot the image. The manifest supplies the console node without creating a device node on the build guest. Use a manifest path and init executable path without whitespace because entries are space-delimited. Use QEMU’s Ctrl-A then lowercase x escape from the serial console to exit the disposable instance. [Kernel initramfs documentation](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html) · [QEMU console escape keys](https://www.qemu.org/docs/master/system/mux-chardev.html) · [Initramfs build rule](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/usr/Makefile#L60-L77)

```sh
cc -std=c11 -Wall -Wextra -Werror -static init.c -o "$INITROOT/init"
cat > "$OUT/study-initramfs.list" <<EOF_MANIFEST
dir /dev 0755 0 0
nod /dev/console 0600 0 0 c 5 1
file /init $INITROOT/init 0755 0 0
EOF_MANIFEST
"$OUT/scripts/gen_init_cpio" "$OUT/study-initramfs.list" > "$OUT/study-initramfs.cpio"
qemu-system-aarch64 -machine virt -cpu cortex-a57 -accel tcg -smp 2 \
  -m 768M -nographic -kernel "$OUT/arch/arm64/boot/Image" \
  -initrd "$OUT/study-initramfs.cpio" -append 'console=ttyAMA0 rdinit=/init'
```

**Tests and result.** Before launching QEMU, use `readelf -h -l "$INITROOT/init"` to check for AArch64 and verify that the static executable has no interpreter program header. List the archive with `cpio -it < "$OUT/study-initramfs.cpio"` and expect `init` and `dev/console` members. On serial output, expect `KERNEL_STUDY_INIT` followed by the release from `make kernelrelease` and `aarch64`. Compare with a disposable run using an invalid `rdinit` path and identify the failure in the log. The successful test demonstrates boot, discovery of the archive, execution of PID 1, and a userspace syscall on the custom build.

## Terms, misconceptions, and takeaways

- **Fixture** means a fixed input or state for a test.
- **Linking statically** places the required user-space library code in the executable so the initial archive can omit a separate dynamic loader and library files.
- **Misc device** is a kernel interface that manages character devices using a shared major number.
- The simulations define their own policies and are suitable for testing invariants. Read the pinned source when describing the corresponding Linux algorithms and special cases.
- Every runtime result belongs to a specific guest configuration. Capture the generated configuration file, kernel release, and trace metadata alongside expected outputs.

## Review questions

1. How can several file descriptors share state while independently opened handles start with separate offsets?
2. Which test tells you an allocator is fragmenting space, and what alternative measurement would diagnose scan cost?
3. Which boot artifacts demonstrate that the kernel ran and that it reached the intended init?
4. What can you infer from a positive scheduler event count, and which timing claims require event correlation?

Each project pairs a small implementation with an observable boundary. Carry that pairing into the broader [90-day roadmap](21-learning-roadmap.md).
