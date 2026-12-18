# 15 · Storage, block requests, and asynchronous I/O

[Study guide](README.md) · [Filesystems](09-file-systems.md) · [Execution traces](16-execution-traces.md)

A filesystem turns named file offsets into cached data or operations on lower-level storage. A **block device** exposes a sector-addressed device interface. A **bio** describes a block I/O operation and data segments. The block layer can construct or merge **requests** from bios according to queue, operation, and device constraints. A **completion** records how the device operation finished and lets dependent work progress.

```mermaid
flowchart LR
    A["read, write or io_uring submission"] --> B["VFS and filesystem"]
    B --> C{"Buffered path"}
    C -->|Yes| D["Page cache and writeback"]
    C -->|Direct path| E["Filesystem block mapping"]
    D --> E
    E --> F["bio"]
    F --> G["blk-mq request and hardware queue"]
    G --> H["Storage driver and controller"]
    H --> I["Completion or error"]
    I --> J["Wake waiter or post CQE"]
```

## Buffered, direct, and durable

Buffered I/O uses the page cache. Reads may hit memory or fetch missing data, and readahead can fetch adjacent ranges. A successful buffered write can mean bytes are now in dirty cached pages. Writeback and filesystem commit rules determine when they reach the device. A synchronization operation such as `fsync()` can wait for required data and metadata under the filesystem's contract. A device cache with power-loss protection or correct flush semantics is part of the end-to-end persistence story. Direct I/O usually avoids the page cache for the file data and can impose alignment constraints. It still needs filesystem mapping, coherent coordination with concurrent access, device commands, and any required metadata handling.

## Block multiqueue and device interaction

**blk-mq** scales software submission and dispatch to multiple CPU contexts and hardware queues. The software context can gather work per CPU. Tags identify in-flight requests. A hardware context represents a dispatch target; CPU-to-queue mapping depends on the driver and device. Optional I/O schedulers decide how to select and sometimes merge eligible requests. `none` avoids an extra elevator policy, and available policies such as mq-deadline, BFQ, or Kyber depend on build and device. Queue depth trades more concurrency against more outstanding work and potentially longer tail latency. An NVMe PCI driver typically prepares a command, maps buffers for DMA, updates a submission queue, and notifies the controller. The controller posts a completion. An interrupt or polling can trigger completion handling.

## io_uring

**io_uring** is a kernel asynchronous interface based on shared rings. Userspace sets it up via `io_uring_setup()` and generally maps ring-related state. The submission queue describes operations with SQEs. The completion queue reports results in CQEs and returns the caller's correlation value. `io_uring_enter()` can submit requests or wait for progress for the selected mode. A ring can also be configured for submission polling, subject to the supported flags and policy. Submission may complete inline, queue asynchronous work, or fall back to worker context when the operation and configuration permit it. Completions can arrive in a different order from submissions. Ordering features and completion correlation matter. A successful CQE for a buffered write still has the backing operation's buffered write semantics.

### Example and exercise

Read a small file twice in a Linux VM with `strace -e read,openat`. Observe that the same syscall can appear on both attempts even when the second attempt is served from the page cache. Syscall logs alone cannot prove whether a device request was issued; available block tracepoints can supply that evidence. For a producer using an asynchronous interface, attach a distinct user-data ID to each request and associate returned results by that value. Use a file in the disposable guest if testing synchronization or direct I/O.

**Practice.** Why might two adjacent file writes generate fewer than two hardware commands? Why can a successful direct write still leave questions about the durability of associated metadata? Compare request completion and system call return.

**Common misconception.** Asynchronous I/O guarantees newly submitted work is already on hardware. An operation can finish immediately in cache or pass through several queues first. Use [Memory management](07-memory-management.md) to follow cache state and [Filesystem internals](09-file-systems.md) to follow metadata.

## Source reading at the studied revision

- Block multiqueue bio submission. [`block/blk-mq.c:3115–3189`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/block/blk-mq.c#L3115-L3189)
- Hardware dispatch queue representation. [`include/linux/blk-mq.h:322–371`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/blk-mq.h#L322-L371)
- NVMe request preparation and insertion. [`drivers/nvme/host/pci.c:1663–1698`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/nvme/host/pci.c#L1663-L1698)
- Submission and waiting entry point. [`io_uring/io_uring.c:2849–2906`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/io_uring/io_uring.c#L2849-L2906)
- Submission entry layout. [`include/uapi/linux/io_uring.h:32–89`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/uapi/linux/io_uring.h#L32-L89)
- Completion entry layout. [`include/uapi/linux/io_uring.h:501–514`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/uapi/linux/io_uring.h#L501-L514)
