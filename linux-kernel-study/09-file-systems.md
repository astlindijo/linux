# 09. Virtual filesystem and disk-backed filesystems

A file descriptor is a number in a process's descriptor table. It refers to an open file description, represented by a `struct file`. The virtual filesystem (VFS) provides common operations and calls the implementation selected by that object. A regular file on ext4, a temporary file on tmpfs, and a device node have different implementations behind a similar interface.

## From pathname to an open file

An inode represents a filesystem object and its metadata. A dentry relates a name in a directory to an inode, and can also cache a negative lookup. A mount attaches a filesystem tree at a namespace location. A superblock represents a mounted filesystem instance's shared state. During path resolution, the VFS walks name components, consults the dentry cache, calls filesystem lookup when needed, and handles symlinks and mount transitions. Current directory, root, mount namespace, and an optional directory fd determine the starting context.

The opened file description records access mode, position where applicable, and a table of operations. `dup` and inherited descriptors can share it, and therefore can share the file offset. Independently opening the same path generally creates a separate description. Removing a directory entry does not immediately free a file still referenced by an open descriptor.

```mermaid
flowchart TD
    A["Pathname or directory-relative name"] --> B["VFS path walk"]
    B --> C["Mount, dentry, and inode"]
    C --> D["Open file description and descriptor"]
    D --> E["Read or write via filesystem operations"]
    E --> F{"Buffered cache hit or accepted dirty data?"}
    F -->|yes| G["Service through the page cache"]
    F -->|miss or writeback| H["Filesystem maps data to storage I/O"]
    H --> I["Block layer and device driver"]
    G -->|dirty data later flushed| H
```

## Page cache, writeback, and durability

For a buffered ext4 read, the VFS selects ext4's read operation. Generic file read code can copy bytes from a cache folio that is already uptodate. A miss can require filesystem readahead or a read of the backing blocks. The filesystem maps file offsets to storage, the block layer organizes requests, and the driver submits them to the device. Completion allows blocked readers to progress. Buffered writes usually dirty cache pages first. Writeback later transfers data and updates metadata as required by the filesystem.

Direct I/O, where supported, can bypass the page cache for data and has filesystem and alignment constraints. Tmpfs instead stores data in memory-backed objects that can be swap eligible. Its ordinary path does not map a file's contents to filesystem blocks on a mounted disk.

Ext4 uses a journal for filesystem recovery. Data handling depends on its mode and operation, and journaling, cached writes, and hardware persistence have different boundaries. A successful write usually establishes that the kernel accepted bytes. `fsync` asks the filesystem to flush file data and needed metadata. For protocols that create or rename a file and need the directory entry to survive a crash, also synchronize the containing directory at the appropriate stage.

## Source in the pinned tree

Trace pathname lookup to the filesystem's operation table. Then compare the memory-side read loop with a request at the block layer.

[Open file description](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/fs.h#L1260-L1317) · [Path component walk](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/namei.c#L2589-L2704) · [Ext4 file operation table](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/file.c#L1060-L1090) · [Page-cache read loop](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/filemap.c#L2816-L2911) · [Block multiqueue request submission](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/block/blk-mq.c#L3115-L3211) · [Ext4 fsync](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/fsync.c#L128-L176)

`ext4_file_read_iter()` distinguishes DAX, direct I/O, and buffered paths before the read reaches the cache loop. [Read dispatch for ext4](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/ext4/file.c#L134-L170)

## Practical example

Open a file, remove its name, and read through the descriptor in a Linux shell.

```sh
(
    path=$(mktemp)
    printf '%s\n' 'open file contents' > "$path"
    exec 3< "$path"
    rm -- "$path"
    readlink "/proc/self/fd/3"
    cat <&3
    exec 3<&-
)
```

The link can show a deleted path while reading still succeeds. The final close ends this example's last live open descriptor.

## Key terms

**VFS** supplies common file and directory operations. **Inode** represents a filesystem object. **Dentry** represents a relationship between a name and a location in a directory tree. **Writeback** flushes dirty cached data. **Journal** records changes needed for filesystem recovery.

## Common misconception

Opening a pathname and reading an open descriptor involve distinct lookups. Descriptor-based I/O can continue after a pathname is renamed or unlinked.

## Takeaway

Follow the reference chain from pathname or descriptor to VFS object, filesystem operation, and backing store. Cache and durability behavior belong to specific stages of that chain.

## Practice

Draw the objects after two independent opens of one file, then after duplicating the first descriptor. Identify which descriptors advance together with sequential reads.

## Further reading

[System calls](08-system-calls.md) · [Device drivers](10-device-drivers.md) · [Storage and I/O](15-storage-and-io.md)
