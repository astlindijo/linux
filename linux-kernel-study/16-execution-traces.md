# 16. Execution traces

A program issues an operation such as writing a file or opening a network
connection. The CPU enters the kernel when the program needs a service, and
devices can also signal the kernel independently. Following one concrete path
through these events makes the boundaries between a program, the kernel, and
hardware easier to see.

**How to read the diagrams.** Solid arrows show an operation or transfer.
Dashed arrows show a result, wakeup, or other notification. A linked source
range anchors a specific Linux step. Userspace library internals, external
services, firmware, and device behavior are described conceptually. The links
pin the checkout studied here. A diagram combines several verified steps with
context and may omit intermediate calls. Treat every example as conditional
on the selected architecture, kernel configuration, driver, filesystem, and
runtime choices. The examples are illustrations based on source inspection.

The system-call examples assume native x86-64 Linux using the
legacy entry path shown below. A conventional libc
wrapper supplies the syscall number and arguments, then the CPU's `syscall`
instruction enters `entry_SYSCALL_64`. The entry code saves user register state
and calls `do_syscall_64` to dispatch the request. The kernel selects a return
path and restores user execution. A libc wrapper commonly translates a
negative kernel error into the API's error sentinel and sets `errno`. The
same entry path applies to the examples that make native syscalls. [x86-64 entry and return](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/entry/entry_64.S#L87-L169) · [Syscall dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/entry/syscall_64.c#L57-L139)

## 1. Run a C Hello World program

**Example.** Compile a C program with `#include <unistd.h>` and a `main` that calls
`write(1, "Hello, world!\n", 14)`, then run it as `./hello > hello.txt`.
The launching shell sets up descriptor 1 before the example starts.
A program using `printf` instead first passes through userspace stdio
formatting and buffering. A successful call to `printf` can precede the
kernel write.

```mermaid
sequenceDiagram
    participant C as C program and libc
    participant K as x86 entry and VFS
    participant F as File system and RAM
    C->>K: write(1, buffer, 14)
    K->>K: Resolve fd and check write request
    K->>F: Invoke operation for redirected file
    F-->>K: Bytes accepted or error
    K-->>C: Return count or error
```

**Verified source.** `SYSCALL_DEFINE3(write)` calls `ksys_write`. That
function obtains a file from the descriptor and passes it and the user buffer
to `vfs_write`. `vfs_write` checks access and dispatches to the open file's
write operation. Scenario 5 follows one regular-file implementation.
[Syscall wrapper and ksys_write](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L708-L731) · [VFS write](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L647-L678)

**Context.** The CPU executes the actual call and loads data from RAM. In a
buffered regular-file implementation, data can stay in RAM after the call. A terminal destination goes through a
different file operation. Check the return value even for a short message,
since a write may fail or accept fewer bytes than requested.

## 2. Run a Python Hello World program

**Example.** In a terminal, run `python3 -u -c 'print("Hello, world!")'`.
Python's `-u` option changes buffering for standard output and error.
`print` constructs text in userspace, and the configured stream handles
encoding. One print call can result in several kernel writes.

```mermaid
sequenceDiagram
    participant P as Python and I/O layers
    participant K as VFS and TTY
    participant M as PTY master and emulator
    participant D as Display subsystem
    P->>K: write output bytes on stdout
    K->>K: Resolve file and process TTY output
    K->>M: Make output readable on PTY master
    K-->>P: Return write count or error
    M->>D: Render text
```

**Verified source.** For a terminal attached through a pseudoterminal
(PTY), the kernel can route the write to `tty_write` and the line
discipline's write operation. On a normal N_TTY PTY, `n_tty_write` uses
the driver write operation, and the PTY driver's `pty_write` feeds bytes
to the peer TTY. [TTY write routing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/tty/tty_io.c#L1037-L1078) · [Line discipline callback](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/tty/tty_io.c#L986-L1017) · [N_TTY write](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/tty/n_tty.c#L2335-L2423) · [PTY peer transfer](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/tty/pty.c#L109-L117)

**Context.** This example assumes the terminal emulator owns the PTY's
master side and reads the bytes. The emulator and display stack arrange
rendering, sometimes with GPU assistance. The Python write can return before
that rendering. Redirection, alternate streams, and encoding failures can
change the path substantially.

## 3. Open a file

**Example.** A C program calls `openat(AT_FDCWD, "notes.txt", O_RDONLY)`.
For this relative path, `AT_FDCWD` selects the calling task's working
directory as the starting point.

```mermaid
sequenceDiagram
    participant P as Program and libc
    participant V as VFS descriptor and name lookup
    participant F as File system
    P->>V: openat with directory fd, user path, flags
    V->>V: Copy path and resolve components
    V->>F: Consult cached or filesystem metadata
    F-->>V: Resolved object or error
    V->>V: Install file in descriptor table
    V-->>P: Return fd or error
```

**Verified source.** The `openat` syscall delegates to the open helper, which
builds an open request and routes it to `do_file_open`. That code tries a
lookup mode using RCU and retries under different conditions when necessary.
The successful open installs a `struct file` in the descriptor table. The
path walk uses mount and dentry objects to resolve path components.
[Open request](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/open.c#L1440-L1472) · [Descriptor publication](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/file.h#L203-L234) · [Name lookup and retry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/namei.c#L5017-L5063)

**Context.** A cached lookup can finish using CPU and RAM. On a miss, the
filesystem may fetch metadata from storage. The resulting small integer
names a per-process descriptor entry, and subsequent reads can use that
descriptor without walking the original path. Failure can report a missing
path, denied permissions, or a resource limit.

## 4. Read a file backed by an SSD

**Example.** A program calls `read(fd, buf, 4096)` on an ext4 file stored
on a PCIe NVMe SSD. Choose a normal buffered read at a mapped, uncached file
offset. Reads of holes, cached data, or data reached through an extra
storage layer follow different paths.

```mermaid
sequenceDiagram
    participant P as Program and libc
    participant F as VFS, ext4 and page cache
    participant B as Block layer and NVMe driver
    participant D as NVMe SSD
    P->>F: read into a user buffer
    F->>F: Look up offset in page cache
    F->>B: Submit bio for missing file data
    B->>D: Publish NVMe command
    D-->>B: Make data and completion available
    B-->>F: Complete block I/O
    F->>P: Copy data to user buffer
    F-->>P: Return bytes read, EOF or error
```

**Verified source.** `ksys_read` reaches `vfs_read`. For buffered ext4,
`ext4_file_read_iter` calls `generic_file_read_iter`, which reaches
`filemap_read`. The page-cache path gets the needed folios and copies
available bytes to the iterator. Ext4's read and readahead address-space
operations can construct and submit bios for mapped file data. The generic
block layer turns suitable bios into requests and the NVMe PCI driver queues
commands for the controller. [Read syscall and VFS](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L534-L706) · [Ext4 read dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/file.c#L134-L183) · [Generic read routing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/filemap.c#L3003-L3046) · [Filemap reads](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/filemap.c#L2816-L2946) · [Page-cache miss and readahead](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/filemap.c#L2726-L2759) · [Page-cache fill](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/filemap.c#L2678-L2695) · [Ext4 read operations](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/inode.c#L4644-L4657) · [Ext4 bio submission](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/readpage.c#L267-L357) · [Block submission](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/block/blk-mq.c#L3115-L3205) · [NVMe request queueing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/nvme/host/pci.c#L1663-L1694) · [NVMe interrupt completion](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/nvme/host/pci.c#L1825-L1877)

**Context.** A `bio` describes block I/O and its memory segments. The NVMe
driver prepares a request which can let the SSD transfer data into RAM with
DMA. A completion interrupt or polling, depending on setup, lets the driver
report completion. The kernel may wait for a folio or satisfy the read from a
completed readahead. A zero result means end of file when the request length
is nonzero on this regular-file path.

## 5. Write a file

**Example.** Call `write(fd, payload, length)` on a regular ext4 file
with buffered I/O, then call `fsync(fd)` when the application needs the
filesystem's synchronization guarantee. Check each result independently.

```mermaid
sequenceDiagram
    participant P as Program and libc
    participant F as VFS, ext4 and page cache
    participant B as Writeback and block layer
    participant D as Storage device
    P->>F: write payload
    F->>F: Copy bytes into cache and mark dirty
    F-->>P: Return bytes accepted or error
    P->>F: fsync file descriptor
    F->>B: Wait for relevant data and metadata work
    B->>D: Submit data or metadata and flush as required
    D-->>B: Complete storage work
    B-->>F: Report result
    F-->>P: Return fsync status
```

**Verified source.** For an ext4 regular file, VFS calls
`ext4_file_write_iter`. Its buffered
branch goes through `ext4_buffered_write_iter` and
`generic_perform_write`. That generic helper walks the user iterator and
uses filesystem write-begin and write-end operations. Ext4's fsync
implementation waits on relevant writeback and coordinates metadata
persistence according to its journal and device configuration.
[VFS write](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/read_write.c#L647-L678) · [Ext4 write dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/file.c#L795-L822) · [Ext4 buffered write](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/file.c#L350-L400) · [Generic buffered write](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/filemap.c#L4379-L4471) · [fsync syscall](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/sync.c#L178-L220) · [Ext4 fsync](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/fsync.c#L128-L176)

**Context.** RAM can hold dirty file folios until background writeback,
memory pressure, or a synchronization request triggers I/O. The SSD may
have a volatile cache. A write result reports accepted bytes. The later
`fsync` can report a storage failure. File-name durability can also depend
on synchronizing the containing directory after creation or rename.

## 6. Allocate memory with malloc

**Example.** An allocator may fulfill `malloc(4096)` from memory it
already owns. For a larger request it may obtain an anonymous mapping.
Touch the allocated buffer to observe the separate demand-paging stage.

```mermaid
sequenceDiagram
    participant P as Application and allocator
    participant M as Kernel virtual memory
    participant C as CPU MMU and RAM
    alt Allocator has suitable space
        P->>P: Allocate from existing arena
    else Allocator needs mapping
        P->>M: mmap anonymous memory
        M-->>P: Return virtual address or error
    end
    P->>C: Store into a page without a usable mapping
    C->>M: Raise page fault
    M->>C: Install translation backed by RAM
    M-->>P: Resume the faulting instruction, or signal on failure
```

**Verified source.** The x86 `mmap` syscall adapts arguments for
`ksys_mmap_pgoff`. The generic helper builds the mapping request.
If the allocator grows the program break instead, `brk` handles that
separate operation. On an eligible anonymous write fault, the x86 page
fault handler enters `handle_mm_fault`. The anonymous-page handler
forms a RAM-backed mapping. [x86 mmap entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/kernel/sys_x86_64.c#L89-L105) · [Generic mmap helper](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/mmap.c#L581-L623) · [Program break](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/mmap.c#L117-L239) · [x86 page fault entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/mm/fault.c#L1470-L1540) · [x86 userspace-address fault](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/mm/fault.c#L1327-L1404) · [MM fault dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/memory.c#L6976-L7028) · [Anonymous page routing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/memory.c#L4788-L4805) · [Anonymous page fault](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/memory.c#L5550-L5654)

**Context.** Allocator policy and metadata are in userspace. The kernel
tracks mapped regions as virtual memory areas (VMAs). The MMU uses page
tables to translate addresses. A store can fault after allocation succeeds.
Page size, huge pages, prepopulation, and overcommit affect behavior, and
an allocator can return a null pointer when it cannot satisfy a request.

## 7. Launch a new process

**Example.** A Linux program forks, and its child uses
`execve("/bin/echo", argv, envp)`. For the chosen x86-64 fork path the
libc wrapper may implement `fork()` using the kernel's clone syscall.
The command path here assumes a successful ELF load.

```mermaid
sequenceDiagram
    participant P as Parent program and libc
    participant K as Task management and scheduler
    participant C as Child in userspace
    participant E as VFS and ELF loader
    P->>K: Request fork-like task creation
    K->>K: Copy or share resources and enqueue child
    K-->>P: Return child PID
    K-->>C: Start child with fork result zero
    C->>E: execve executable, arguments and environment
    E->>E: Prepare and install new executable image
    E-->>C: Return to userspace at new entry point
```

**Verified source.** The clone/fork syscall wrappers reach
`kernel_clone`. It calls `copy_process`, and a successful child is
passed to `wake_up_new_task`. `execve` routes to the exec
implementation, which prepares `linux_binprm` state and chooses a binary
handler. The ELF handler maps the executable and prepares entry state.
[Task creation syscall](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/fork.c#L2884-L2946) · [kernel_clone](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/fork.c#L2749-L2855) · [Task enqueue](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/sched/core.c#L5034-L5074) · [execve entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/exec.c#L2030-L2038) · [Binary handler dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/exec.c#L1758-L1811) · [ELF entry setup](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/binfmt_elf.c#L1361-L1386)

**Context.** CPU scheduling determines when the parent and child execute.
Fork-like creation can initially share physical pages through
copy-on-write. A successful exec replaces the process image and preserves
the process identity. Failure before image replacement can return an
error to the old call site.

## 8. Visit a website

**Example.** Use an HTTPS client with a new TCP connection to a resolved
address. In the usual name-based case, the client first obtains an address
from a cache, resolver, or equivalent mechanism. This diagram selects
HTTPS over TCP, one resolvable host, and an Ethernet interface.

```mermaid
sequenceDiagram
    participant U as Browser or HTTP client
    participant K as Kernel socket and TCP/IP stack
    participant N as Network interface
    participant S as Remote server
    U->>U: Resolve host address
    U->>K: Create an IPv4 TCP socket
    K-->>U: Return socket descriptor
    U->>K: connect TCP socket
    K->>N: Transmit TCP handshake packets
    N->>S: Carry handshake across network
    S-->>N: TCP handshake response across network
    N-->>K: Deliver received handshake packet
    K-->>U: Connection ready
    U->>K: Send TLS handshake and later encrypted HTTP data
    K->>N: Queue outgoing packets
    S-->>N: Send encrypted response packets
    N-->>K: Deliver received packets
    K-->>U: Return bytes from socket receive queue
    U->>U: Decrypt and interpret HTTP response
```

**Verified source.** The socket layer creates the socket and publishes a
file descriptor. It handles `connect` by passing the request to the socket
protocol. The IPv4 TCP connect implementation
creates connection state and starts a connection. The socket layer routes
send and receive operations to the protocol, and TCP feeds IP output.
[Socket creation](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/socket.c#L1814-L1834) · [Socket connect](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/socket.c#L2157-L2207) · [TCP IPv4 connect](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/tcp_ipv4.c#L221-L371) · [Socket send and receive](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/socket.c#L2246-L2346) · [TCP packet output](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/tcp_output.c#L1758-L1792) · [IP output](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/ip_output.c#L545-L566)

**Context.** A user's HTTPS client ordinarily handles TLS and HTTP, with
kernel TLS or other offloads possible in some configurations. The kernel
holds `struct socket`/`struct sock` state and uses `struct sk_buff`
packet objects along the IP path. A NIC may DMA device buffers, and
incoming packets can wake a blocked or event-driven client. Nonblocking
connect can report in-progress status and the application checks completion
later. DNS, proxying, TLS certificate checking, and remote processing have
their own failure modes. HTTP/3 uses QUIC over UDP and follows a different
transport path.

## 9. Receive an Ethernet packet

**Example.** Consider a packet carrying in-order payload on an established
IPv4 TCP connection through an Intel I225-family interface using Linux's
`igc` driver. This is the network receive side of scenario 8.

```mermaid
sequenceDiagram
    participant N as Intel Ethernet controller
    participant D as igc driver and NAPI
    participant K as Network core, IPv4 and TCP
    participant U as Waiting application
    N->>D: DMA frame into RX buffer and signal work
    D->>D: Poll RX ring and build packet object
    D->>K: Submit skb using NAPI GRO
    K->>K: Deliver through IPv4 and TCP, queue payload
    K-->>U: Wake when the socket becomes readable
    U->>K: Receive into user buffer
    K-->>U: Return copied bytes or error
```

**Verified source.** `igc_poll` cleans RX rings through
`igc_clean_rx_irq`, which can call `napi_gro_receive`.
The networking core provides receive dispatch and invokes the IPv4
receive callback for the protocol type. IPv4 hands local traffic to a
registered transport handler, and TCP associates traffic with a socket
and processes it. [igc interrupt](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/net/ethernet/intel/igc/igc_main.c#L5683-L5707) · [igc NAPI polling](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/net/ethernet/intel/igc/igc_main.c#L4801-L4876) · [igc RX delivery](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/net/ethernet/intel/igc/igc_main.c#L2672-L2726) · [Network receive dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/core/dev.c#L6397-L6470) · [IPv4 local delivery](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/ip_input.c#L209-L279) · [TCP receive](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/tcp_ipv4.c#L2118-L2298) · [TCP payload receive queue](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/tcp_input.c#L5604-L5623) · [TCP socket read](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/tcp.c#L2951-L2976)

**Context.** The device and driver exchange ownership of DMA descriptors.
NAPI polls multiple packets per service cycle, and generic receive offload
(GRO) can aggregate compatible traffic. A packet can be dropped, forwarded,
redirected, or held for reassembly before it reaches a socket. Ethernet
packets also carry protocols other than TCP. The NIC can start the receive
path while every application is idle.

## 10. Press a keyboard key

**Example.** Press a key on a USB HID keyboard presented through
`usbhid` and Linux's evdev interface. The compositor or a permitted
input program consumes `/dev/input/event*`. A focused application may
see a translated key or text event from the compositor.

```mermaid
sequenceDiagram
    participant H as USB keyboard and host controller
    participant D as USB HID and HID core
    participant E as Input core and evdev
    participant U as Input consumer
    H->>D: Complete USB interrupt IN transfer
    D->>D: Decode report field and key state
    D->>E: Publish EV_KEY and report synchronization
    E-->>U: Wake reader with input_event records available
    U->>E: read event device
    E-->>U: Return bytes containing event records
```

**Verified source.** The USB HID input completion handler
`hid_irq_in` passes incoming reports to `hid_input_report`.
HID input translates usages, including mapped keys, into the input
subsystem's events. The input core presents those events to handlers such
as evdev, which queues and returns input records to readers.
[USB HID completion](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/usbhid/hid-core.c#L274-L316) · [HID report processing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/hid-core.c#L2200-L2249) · [HID input event translation](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/hid-input.c#L1777-L1796) · [HID report synchronization](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/hid-input.c#L1798-L1808) · [Input core](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/input.c#L391-L399) · [evdev queuing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/evdev.c#L247-L315) · [evdev read](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/evdev.c#L561-L618)

**Context.** An interrupt IN transfer is a USB transfer type. The host
controller schedules the endpoint and may signal completion with an
interrupt. Raw key events contain codes and values, so keyboard layouts
and input methods can produce different text from the same event.
A read may block until data is available or return a nonblocking error.

## 11. Move a mouse

**Example.** Move a conventional relative USB HID mouse. The path shares
the report and evdev machinery used in scenario 10, with different
report usage mappings.

```mermaid
sequenceDiagram
    participant H as USB mouse and host controller
    participant D as HID input translation
    participant E as Input core and evdev
    participant U as Compositor or other reader
    H->>D: Complete report with relative movement
    D->>E: Emit EV_REL axes and synchronize report
    E-->>U: Wake evdev reader
    U->>E: read an event batch
    E-->>U: Return relative motion and synchronization records
    U->>U: Apply policy and update pointer position
```

**Verified source.** HID mapping and event processing distinguish relative
fields and publish the mapped axis values to the input device. The input
core handles events and evdev implements queued delivery.
[Relative HID axis mapping](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/hid-input.c#L915-L944) · [Event translation](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/hid-input.c#L1777-L1796) · [Report synchronization](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/hid/hid-input.c#L1798-L1808) · [Input core](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/input.c#L391-L399) · [evdev read](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/input/evdev.c#L561-L618)

**Context.** Relative mouse data reports movement increments, and
pointer position and acceleration are generally userspace policy.
Absolute devices such as some tablets use a different event type.
The kernel-side read returns bytes representing event records. A visible
pointer change also depends on compositor and display processing.

## 12. Plug in a USB device

**Example.** Attach a USB device to a port on an already working host
controller. Follow a successful configuration and interface binding.

```mermaid
sequenceDiagram
    participant P as USB device and hub port
    participant H as USB hub work and enumeration
    participant D as Driver core and interface driver
    participant U as Userspace
    P->>H: Report port connect status change
    H->>P: Reset port and exchange control requests
    P-->>H: Return device and configuration descriptor data
    H->>D: Register device and eligible interfaces
    D->>D: Match and probe interface driver
    D-->>U: Report device events or expose driver interface
```

**Verified source.** The hub driver schedules work after a hub status
change. `hub_event` processes port changes, and the connect path
initializes the device and calls `usb_new_device`. Enumeration reads
device information and the USB core registers the device with the driver
model. Configuration activation registers interfaces, which can match a
driver and invoke `usb_probe_interface`. [Hub notification and work](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/hub.c#L778-L821) · [Hub port handling](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/hub.c#L5888-L5978) · [Port change connection](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/hub.c#L5692-L5726) · [Device creation on connect](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/hub.c#L5514-L5595) · [USB device registration](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/hub.c#L2657-L2734) · [Interface registration](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/message.c#L2255-L2284) · [Interface probe](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/driver.c#L320-L420)

**Context.** Hardware detects an electrical connection, and USB control
transfers carry device descriptor requests. Host-controller/root-hub
mechanisms can differ from a downstream hub. The initiating event is
hardware state change, so there is no initiating userspace syscall or
single userspace return value. User tools can observe device addition,
binding, or enumeration failure through the available interfaces. A driver
may bind an interface and create a userspace device node where applicable.

## 13. Start a Docker container

**Example.** A configured Linux Docker installation runs
`docker run --rm alpine:3.20 echo hello`. Consider an already available
image and a conventional OCI runtime. The command launches isolated
processes using the running host kernel.

```mermaid
sequenceDiagram
    participant C as Docker CLI and daemon
    participant R as OCI runtime
    participant K as Kernel resource and isolation APIs
    participant P as Container payload
    C->>R: Prepare root filesystem and process configuration
    R->>K: Create or join namespaces and configure cgroups
    R->>K: Prepare mounts and start process
    K->>P: Execute payload with configured resources
    P-->>K: Exit with status
    K-->>R: Return child status
    R-->>C: Forward result to CLI
```

**Verified source.** Linux's clone and unshare paths can create namespace
state through namespace helpers. The cgroup filesystem's `cgroup.procs`
write handler can move a task into a cgroup. VFS mount operations attach
mounts, and `execve` installs the payload. The wait path exposes child
status. These are Linux primitives. Their exact use and ordering come from
the selected runtime and configuration.
[Namespace creation and unshare](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/nsproxy.c#L169-L243) · [Cgroup process migration](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/cgroup/cgroup.c#L5528-L5577) · [Mount syscall](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/namespace.c#L4585-L4597) · [execve entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/exec.c#L2030-L2038) · [wait syscall](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/exit.c#L1910-L1924)

**Context.** An image's root filesystem may use OverlayFS, and network
setup may use a virtual Ethernet pair and network namespace. Runtime
security policy, capabilities, and cgroup controllers limit available
operations. Hardware still executes process instructions through ordinary
CPU scheduling and virtual memory. Daemon communication, runtime errors,
and payload exit status are separate from individual syscall results.

## 14. Train an AI model on a GPU

**Example.** A training program uses a ROCm-capable AMD GPU. Focus on a
compute queue setup through `/dev/kfd` and one subsequent execution
interval. This path requires compatible hardware, firmware, runtime, and
kernel configuration.

```mermaid
sequenceDiagram
    participant U as Training program and ROCm runtime
    participant K as KFD and AMDGPU driver
    participant G as AMD GPU
    U->>K: ioctl to set up a compute queue
    K->>K: Check queue properties and create queue
    K-->>U: Return queue information or error
    U->>G: Publish commands and signal doorbell where supported
    G->>G: Fetch commands and execute compute work
    G-->>K: Report interrupt-driven events where configured
    G-->>U: Publish completion state
    U->>U: Observe synchronization result and consume output
```

**Verified source.** The AMD driver includes a KFD ioctl table and
dispatch path. `kfd_ioctl_create_queue` fills queue properties and
invokes the process queue manager. Queue creation can allocate per-process
queue resources and arrange device-side scheduling. The AMDGPU interrupt
handler provides a driver path for GPU-generated notifications.
[KFD ioctl table](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c#L3506-L3519) · [KFD ioctl dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c#L3630-L3739) · [Queue create ioctl](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c#L381-L466) · [Process queue manager](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/amd/amdkfd/kfd_process_queue_manager.c#L326-L471) · [AMDGPU interrupt handler](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/amd/amdgpu/amdgpu_irq.c#L235-L271) · [KFD doorbell mapping](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/amd/amdkfd/kfd_doorbell.c#L106-L156)

**Context.** An ML framework, math libraries, and the runtime choose device
work and prepare buffers. With supported mapped queues, submitting an
individual command can involve a userspace store to a doorbell mapping.
The GPU fetches commands and touches device or mapped host memory using
its available engines. Synchronization can involve shared memory, polling,
or a kernel wait. The ioctl result says whether setup succeeded. The
training result and device execution errors appear through later runtime
operations.

## 15. Power off the system

**Example.** On a systemd-managed machine, an authorized user invokes
`systemctl poweroff`. Follow a normal final Linux power-off request after
service shutdown and userspace preparation. The kernel also supports other
commands and namespace-specific reboot behavior.

```mermaid
sequenceDiagram
    participant U as CLI and system manager
    participant K as Kernel reboot and power-off code
    participant D as Device and platform drivers
    participant P as Firmware and hardware
    U->>U: Stop services and prepare filesystems
    U->>K: reboot with POWER_OFF command
    K->>K: Validate request and prepare shutdown
    K->>D: Shut down devices and invoke platform power-off
    D->>P: Request platform power transition
    P->>P: Enter powered-off state on success
```

**Verified source.** The `reboot` syscall checks the caller, magic
values, and command. The power-off branch can call `kernel_power_off`,
which performs kernel poweroff preparation, system-core shutdown, and a
machine power-off call. Device shutdown invokes appropriate device or
bus callbacks. On x86, machine power-off passes through platform hooks.
[Reboot syscall and power-off core](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/reboot.c#L715-L837) · [Device shutdown](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/base/core.c#L4877-L4968) · [x86 machine hook](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/kernel/reboot.c#L771-L781)

**Context.** The command-line client may return after its shutdown request
is accepted. If privilege or request checks fail, the kernel can return an
error. After a successful final power transition, the initiating process
cannot continue. An x86 platform might request an ACPI power state, while
other machines use architecture- and board-specific firmware.

## Key terms

| Term | Meaning in these traces |
| --- | --- |
| File descriptor | Small integer indexing an open-file reference in a task's descriptor table |
| Folio | Memory-management unit covering one or more physically contiguous base pages |
| DMA | Device transfer to or from memory using mappings established for the device |
| NAPI | Linux networking mechanism that coordinates receive and completion polling |
| URB | USB request block describing a USB transfer |
| Namespace | Kernel isolation of a particular process-visible resource view |
| Doorbell | Device register or mapped interface used to notify hardware that work is ready |

## Common misconceptions

- One source-level function call is neither a fixed count of syscalls nor
  a fixed count of hardware operations. Buffering, existing mappings, and
  caches can change the path.
- A userspace syscall can return before device work completes. The return
  contract depends on the operation. Compare buffered write and fsync.
- Hardware notifications can begin a kernel path while every interested
  userspace process is asleep.
- A runtime stack documents behavior outside the kernel too. The Linux tree
  verifies the kernel segments of Python, HTTPS, Docker, and GPU examples.

## Takeaway

Start with a specific operation and set of assumptions. Find entry points,
follow the selected callbacks, identify who owns data at each stage, and
find where completion is observed. Then compare a second execution where a
cache hit, configuration change, or error takes a different branch.

## Exercises

1. Draw the ext4 read with a page-cache hit. Remove storage interactions
   that are unnecessary on that path and keep the userspace result.
2. Compare two calls to a userspace allocator, one using existing memory
   and one obtaining a new mapping. Explain how a later page fault can
   occur in either case if the selected page has not been faulted in yet.
3. On a Linux machine with `strace`, trace your own Hello World command.
   Compare stdout attached to a terminal and redirected to a file. Identify
   which observations are syscall results and which diagram arrows would
   need separate instrumentation.
4. Starting with a source link for the packet receive path, identify
   where the chosen driver passes ownership of a packet to another layer
   and where there may be queueing before the application reads it.

## Further reading

- [08. System calls](08-system-calls.md)
- [10. Device drivers](10-device-drivers.md)
- [11. Networking](11-networking.md)
- [15. Storage and I/O](15-storage-and-io.md)
- [17. Source-code analysis](17-source-code-analysis.md)
