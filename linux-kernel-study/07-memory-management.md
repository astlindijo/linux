# 07. Memory management

A process uses virtual addresses. Its address space describes which ranges are legal and what those ranges mean. The CPU and kernel cooperate to translate those addresses, enforce permissions, and supply physical memory as needed. A successful allocation of address space can precede the first allocation of a physical page.

## Mappings, paging, and faults

An `mm_struct` represents a userspace address space. A virtual memory area (VMA) describes a contiguous range with common access flags and a backing policy, such as a file mapping or anonymous memory. Page tables describe translations for individual pages or larger mappings. The CPU's memory management unit (MMU) walks the tables when necessary, and the translation lookaside buffer (TLB) caches translations. Table depth, page size, and protection bits depend on architecture and configuration. Changes to an active mapping may require a local or remote TLB invalidation.

The generic hierarchy names five levels, PGD through P4D, PUD, PMD, and PTE. Architectures can fold unused levels. Upper levels help avoid allocating leaf tables for unused ranges, and supported huge mappings can terminate the walk above the PTE level. The translation combines the mapped frame base with the address's offset within the page. [Linux page-table hierarchy](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/mm/page_tables.rst#L44-L94)

A fault enters the architecture handler, which determines the access type, finds the VMA, and invokes the generic fault machinery when the access can be resolved.

- A first write to an anonymous mapping typically allocates and zeroes storage. Anonymous reads may initially share a zero page.
- A file mapping can resolve from an existing page-cache folio or require I/O from the backing filesystem.
- A private writable mapping can share backing pages until a write triggers copy-on-write (COW). The fault handler can reuse a page when exclusivity permits, or allocate and copy before granting the write.
- An address or permission violation can produce `SIGSEGV`. Access beyond the available portion of a mapped file can produce `SIGBUS`. A resolved demand fault returns to retry the instruction.

```mermaid
flowchart TD
    A["Instruction accesses virtual address"] --> B{"Usable translation?"}
    B -->|yes| C["Access physical memory"]
    B -->|no| D["Architecture fault handler"]
    D --> E{"VMA permits access?"}
    E -->|no| F["Deliver fault signal to user task"]
    E -->|yes| G["Resolve through anonymous, file, swap, or COW path"]
    G --> H["Install or update translation"]
    H --> A
```

## Allocators and pressure

The buddy allocator manages physical pages in blocks of power-of-two sizes. It splits larger free blocks to satisfy allocations and can coalesce free buddies. Slab caches subdivide pages for kernel objects, with cache and locality optimizations. `kmalloc` often comes from such caches, while `vmalloc` assembles virtually contiguous kernel ranges from pages. GFP flags state what an allocation may do, including whether the context can block or enter direct reclaim.

In userspace, `malloc` typically works inside arenas managed by the runtime. It can satisfy a request from existing heap space or obtain additional space through `brk` or `mmap`. Touching pages can cause faults after `malloc` has returned. `free` sometimes returns pages to the kernel and sometimes retains them for reuse.

Under pressure the kernel can reclaim clean file-cache pages, queue dirty file pages for writeback, reclaim eligible kernel caches through shrinkers, and move eligible anonymous pages to configured swap. A later swap fault restores data, potentially from a swap cache rather than storage. Background reclaim and direct reclaim can both contribute. Compaction can move eligible pages to form larger contiguous blocks. On NUMA systems allocation preferences select nodes according to memory policy and locality, with allocation constraints governing fallback. When reclaim cannot satisfy an eligible allocation, the kernel may invoke an OOM path and select a victim within the affected scope, which can be a memory cgroup or a wider allocation domain.

## Source in the pinned tree

Compare VMA setup, PTE faults, physical allocation and reclamation.

[Generic fault entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/memory.c#L6976-L7049) · [Write-protection and COW path](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/memory.c#L4480-L4585) · [Buddy block selection and splitting](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/page_alloc.c#L1903-L1945) · [Direct reclaim entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/vmscan.c#L6974-L7016) · [OOM decisions and scope](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/oom_kill.c#L1096-L1192) · [NUMA policy entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/mempolicy.c#L1880-L1900)

In the pinned x86 fault path, `do_user_addr_fault()` checks or locates the VMA and eventually invokes `handle_mm_fault()`. For swapped-out pages, the generic fault path can reach `do_swap_page()`. Separately, the pinned tree's SLUB allocator implements the small-object allocation path. [x86 fault to generic MM](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/mm/fault.c#L1216-L1407) · [Swap fault entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/memory.c#L5004-L5078) · [SLUB kmalloc](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/mm/slub.c#L5548-L5580)

## Practical example

In a Linux guest with Python 3, compare minor faults and RSS before and after touching a private anonymous mapping. Runtime allocations and kernel page-size choices affect the exact counts.

```sh
python3 - <<'PY'
import mmap
import resource

def show():
    usage = resource.getrusage(resource.RUSAGE_SELF)
    print("minor faults", usage.ru_minflt, "max RSS KiB", usage.ru_maxrss)

region = mmap.mmap(-1, 16 * 1024 * 1024,
                   flags=mmap.MAP_PRIVATE | mmap.MAP_ANONYMOUS)
show()
for offset in range(0, len(region), mmap.PAGESIZE):
    region[offset] = 1
show()
region.close()
PY
```

## Key terms

**VMA** defines an allowed virtual range and its backing policy. **PTE** is an individual page-table entry at the leaf level. **Folio** groups one or more pages in a memory-management object. **Reclaim** recovers reusable memory. **NUMA** describes systems where memory access cost depends on the CPU-to-node relationship.

## Common misconception

A page fault can be a routine part of allocating a page, loading file data, or handling COW. The kernel signals the process when the access cannot be resolved as permitted.

## Takeaway

Distinguish the range, the translation, and the underlying storage when you trace an access. Each has separate policy and lifetime.

## Practice

Trace the first read and first write to a file mapped with `MAP_PRIVATE`, then predict what changes under `MAP_SHARED`. Explain which writes could reach the backing file.

## Further reading

[Process management](05-process-management.md) · [System calls](08-system-calls.md) · [Filesystems](09-file-systems.md)
