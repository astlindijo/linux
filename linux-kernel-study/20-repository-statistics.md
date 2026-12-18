# 20 · Repository statistics

[Study guide](README.md) · [Repository map](02-repository-structure.md) · [References](REFERENCES.md)

A Git repository stores the contents and history of versions of a source tree. A **tracked path** is a file, symlink, or gitlink in one committed tree. A **blob** stores its versioned content. Logical blob bytes measure the committed snapshot, while a Git **pack** compresses content across versions. Storage used by a checkout and storage used by Git history therefore answer different questions.

## Snapshot and history

| Measurement | Value |
|---|---:|
| Commit | [93204efc930bd7e1d6c4ac323e77b7d1bd856023](https://github.com/torvalds/linux/commit/93204efc930bd7e1d6c4ac323e77b7d1bd856023) |
| Branch | `master` |
| Kernel version from root Makefile | `7.4.0-rc7` |
| Tracked paths | 97,399 |
| Matched source and build files | 81,353 |
| Physical lines in matched files | 41,878,127 |
| Logical tracked blob bytes | 1,678,055,481 |
| Tracked symlinks | 106 |
| Gitlinks | 0 |
| Suffix-matched binary files excluded from line counts | 0 |
| Commits reachable from HEAD | 1,510,832 |
| Commits reachable from all locally fetched refs | 1,510,835 |
| Distinct mailmap-aware author identities reachable from HEAD | 40,706 |
| Shallow marker | `false` |

The version comes from the release fields of the upstream root Makefile. [Makefile, lines 1–14](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Makefile#L1-L14)

The commit and version apply to the upstream snapshot. Linux's history in this Git repository begins at the imported mainline history and is not a census of development since 1991. All-refs history can include commits outside the checked-out branch. Author counts use the mailmap-normalized email, case-folded, with the normalized name as a fallback if an address is missing. One person can appear under multiple identities when the mailmap does not combine them. Counts include merge commits and measure authored commits, not lines contributed or review work.

```text
count: 0
size: 0 bytes
in-pack: 12054258
packs: 1
size-pack: 6.58 GiB
prune-packable: 0
garbage: 0
size-garbage: 0 bytes
```

## Language and build-file distribution

| Category | Files | Physical lines | Share of matched lines |
|---|---:|---:|---:|
| C | 37,801 | 27,098,066 | 64.71% |
| Headers | 27,275 | 11,179,406 | 26.70% |
| Device Tree | 7,127 | 2,258,538 | 5.39% |
| Assembly | 1,339 | 369,740 | 0.88% |
| Kconfig | 1,963 | 237,219 | 0.57% |
| Shell | 1,259 | 233,415 | 0.56% |
| Rust | 568 | 210,554 | 0.50% |
| Python | 456 | 135,707 | 0.32% |
| Make | 3,476 | 101,140 | 0.24% |
| Perl | 46 | 40,731 | 0.10% |
| Yacc | 9 | 5,351 | 0.01% |
| Awk | 16 | 3,028 | 0.01% |
| Lex | 9 | 2,746 | 0.01% |
| C++ | 8 | 2,457 | 0.01% |
| Ruby | 1 | 29 | 0.00% |

The classification uses tracked filenames. C headers are counted separately; preprocessed and plain assembly use the same category. BPF programs with a `.bpf.c` ending count as C. Device tree and build configuration are also reported. Physical lines include comments and blanks, and count a final unterminated line. Files such as documentation, images, and unrecognized suffixes are part of the tracked total and directory bytes, and are outside the source-line total. Test and generated-but-tracked source counts remain included. This measures source-tree contents, not the installed kernel binary or runtime cost.

## Top-level directory sizes

Rows are sorted by logical blob MiB. This counts all tracked blob contents by path, including symlink target text and documentation. It excludes Git history and generated build products. Repeated contents in separate tracked paths contribute to each path. Files at the root form their own row.

| Top level | Tracked paths | Blob MiB | Matched files | Physical lines |
|---|---:|---:|---:|---:|
| `drivers` | 38,191 | 1,111.50 | 37,876 | 26,963,732 |
| `arch` | 18,948 | 121.43 | 18,356 | 4,863,718 |
| `tools` | 10,054 | 80.14 | 7,250 | 1,901,387 |
| `Documentation` | 11,612 | 56.51 | 36 | 7,838 |
| `sound` | 3,029 | 50.17 | 3,027 | 1,729,428 |
| `fs` | 2,385 | 47.57 | 2,365 | 1,724,930 |
| `include` | 6,777 | 46.14 | 6,773 | 1,493,218 |
| `net` | 1,897 | 33.23 | 1,890 | 1,320,384 |
| `kernel` | 754 | 15.64 | 734 | 598,135 |
| `lib` | 921 | 9.55 | 900 | 339,641 |
| `mm` | 208 | 6.25 | 206 | 236,576 |
| `rust` | 710 | 6.12 | 492 | 174,170 |
| `security` | 318 | 3.41 | 308 | 133,368 |
| `scripts` | 800 | 3.37 | 430 | 104,155 |
| `crypto` | 184 | 3.30 | 174 | 106,932 |
| `block` | 103 | 2.00 | 103 | 74,790 |
| `(root)` | 18 | 1.20 | 3 | 2,571 |
| `samples` | 292 | 1.06 | 262 | 43,180 |
| `io_uring` | 91 | 0.72 | 91 | 29,140 |
| `virt` | 21 | 0.29 | 21 | 11,748 |
| `ipc` | 13 | 0.24 | 13 | 9,896 |
| `LICENSES` | 23 | 0.22 | 0 | 0 |
| `init` | 17 | 0.19 | 15 | 7,102 |
| `certs` | 12 | 0.04 | 10 | 1,391 |
| `usr` | 21 | 0.02 | 18 | 697 |

## Largest matched source and build files

### By line count

| Path | Physical lines | Bytes |
|---|---:|---:|
| `drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h` | 223,492 | 24,009,174 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h` | 154,426 | 16,730,577 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h` | 152,483 | 16,414,003 |
| `drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h` | 145,870 | 15,639,024 |
| `drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h` | 136,141 | 14,373,916 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h` | 133,888 | 14,151,728 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` | 120,339 | 12,839,488 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h` | 118,975 | 12,748,346 |
| `drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h` | 103,633 | 11,394,491 |
| `drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h` | 103,385 | 11,368,060 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h` | 82,050 | 8,724,471 |
| `drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h` | 71,629 | 7,633,124 |

### By blob bytes

| Path | Bytes | Physical lines |
|---|---:|---:|
| `drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h` | 24,009,174 | 223,492 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h` | 16,730,577 | 154,426 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h` | 16,414,003 | 152,483 |
| `drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h` | 15,639,024 | 145,870 |
| `drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h` | 14,373,916 | 136,141 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h` | 14,151,728 | 133,888 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` | 12,839,488 | 120,339 |
| `drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h` | 12,748,346 | 118,975 |

## Most commits by recorded author identity at HEAD

| Author | Commits |
|---|---:|
| Linus Torvalds | 44,049 |
| David S. Miller | 14,820 |
| Arnd Bergmann | 12,772 |
| Takashi Iwai | 10,359 |
| Christoph Hellwig | 9,687 |
| Jakub Kicinski | 8,424 |
| Krzysztof Kozlowski | 7,819 |
| Thomas Gleixner | 7,443 |
| Al Viro | 7,101 |
| Chris Wilson | 6,441 |
| Ville Syrjälä | 6,264 |
| Andy Shevchenko | 6,233 |

## Reproduce and interpret

```mermaid
flowchart LR
    A["HEAD tree"] --> B["Paths, blob sizes and contents"]
    B --> C["Group per directory and language"]
    D["HEAD and all refs"] --> E["Traverse reachable history"]
    E --> F["Commit counts and normalized authors"]
```

From the workspace, start with:

```sh
git -C linux ls-tree -r -z HEAD | tr -cd '\0' | wc -c
git -C linux rev-list --count HEAD
git -C linux rev-list --all --count
git -C linux log --format='%aN%x09%aE' HEAD
git -C linux count-objects -vH
git -C linux show HEAD:Makefile | head -n 8
```

The detailed inventory streamed each `git ls-tree -r -z HEAD` record to `git cat-file --batch` by blob ID, then summed bytes by the path's top-level component. For source counts, skip symlinks and gitlinks, reject content containing NUL, and classify lowercase suffixes `.c .h .s .rs .py .sh .pl .awk .cpp .cc .hpp .go .bpf .y .l .dts .dtsi .dtso .java .cxx .rb .mk`. Names beginning with `Makefile` and exact `Kbuild` are Make files, while names beginning with `Kconfig` have their own category. Read the entire blob, count newline bytes, and add one only for a nonempty blob whose last byte is not a newline. Track file count and line count separately and sort the matched rows by line count or bytes. The history pass counted `%aN/%aE` for each commit reachable from HEAD and cross-checked that total with `rev-list`.

**Practice.** Compare the source-line total for one architecture with the object files selected by a specific defconfig. Explain why the top directory by tree size may contribute quite differently to a particular kernel image.

**Common misconception.** The largest directory is necessarily the largest runtime component. A tree includes many mutually exclusive device and architecture choices. The final linked image reflects build selection. See [Build system](18-build-system.md).
