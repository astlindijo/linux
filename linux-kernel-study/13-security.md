# 13 · Kernel security and isolation

[Study guide](README.md) · [System calls](08-system-calls.md) · [Virtualization and containers](14-virtualization-containers.md)

A program operates with a **credential**: identities, groups, and privileges associated with its current execution context. An object has access rules. Linux checks the request where the object and operation are known, using a combination of built-in checks and configurable policy. Resource access, syscall filtering, memory protection, and trust in code loaded during boot address different boundaries.

```mermaid
flowchart LR
    A["Process and credentials"] --> B["System call entry"]
    B --> C["Seccomp when configured"]
    C --> D["Operation with a concrete object"]
    D --> E["Ownership, mode, ACL and capabilities"]
    D --> F["Applicable LSM hooks"]
    E --> G["VFS, networking or device operation"]
    F --> G
    G --> H["Result or error"]
```

This is a map of checks that can matter. Each operation places the relevant checks at individual points and can exit early.

## Identities, permissions, and policies

Traditional discretionary access control uses owners, groups, Unix permission bits and, where supported, extended ACLs. Directory execute permission is search permission, so every path component can matter. The filesystem and namespace can affect which identity is seen, including through mount ID mappings. The relevant credentials for an operation may include effective or filesystem UID and GID, supplementary groups, and capability sets. A capability such as `CAP_NET_ADMIN` is one administrative privilege in a chosen scope. A capability check can be relative to a particular user namespace. `CAP_DAC_OVERRIDE` has different semantics and scope from general administration. The capability number alone does not establish which resources it controls.

**LSM** stands for Linux Security Modules. LSM hooks let policies participate at operations such as opening an inode, changing credentials, or using a socket. Which modules are built and active depends on configuration and boot policy. SELinux commonly applies policy to security labels and domains. AppArmor commonly applies profiles with path- and operation-based rules. Labels and profile semantics are policy-specific. A policy can deny an operation that satisfies ordinary mode-bit checks.

**Seccomp** can constrain the syscalls a task attempts. Filter evaluation sees syscall metadata such as syscall number, architecture, and scalar arguments at the ABI boundary. A pathname pointer in that metadata does not give the filter normal file-path resolution or a general way to read process memory. An object-level policy can decide based on the resolved object. Typical policy outcomes include allowing the call or returning a defined error. Seccomp is a complement to object checks and namespaces.

## Memory and integrity

The MMU enforces page access and permission attributes. Userspace accesses to privileged mappings are restricted. Execution permission is independent of write permission. Architecture features and kernel policies can constrain kernel access to userspace mappings, and kernel copy helpers implement the supported interface for crossing that boundary. **KASLR**, kernel address space layout randomization, changes some placement choices across boots under supported conditions. Page permissions enforce which accesses are allowed; randomization changes where some objects are located. The two mechanisms address distinct aspects of memory protection.

**Secure Boot** begins at a platform trust boundary. In a UEFI deployment, the firmware verifies a boot component according to its configured trust database. That component or distribution boot chain can verify the kernel and related boot components. Inside Linux, configuration and policy can cause signature checks for modules, and can apply lockdown restrictions on interfaces that affect kernel integrity. The exact Secure Boot to lockdown policy is distribution- and configuration-dependent. Module signatures are checked against trusted keyrings when the relevant facility is configured. A valid signature represents provenance under that key policy. It does not establish that the module is free of implementation bugs.

## Work through a file-open denial

Opening `/srv/report.csv` can fail because path traversal or inode permissions deny access, the mount or namespace makes a different object visible, an LSM policy denies access, or a syscall filter blocks the operation before path resolution. Fixing the wrong policy layer leaves the observed error unchanged. In a Linux guest, create a disposable file, examine it with `stat`, and use `strace -e openat` to see the error code after changing the mode bits. If the guest uses an LSM, compare the active LSMs and guest audit records with the observed call. A successful syscall only establishes that the applied checks allowed that particular operation.

**Practice.** Explain which check can reason about a resolved inode and which check sees the numeric syscall ABI. Explain why the privilege associated with a capability must be interpreted in context.

**Takeaway.** Start a security investigation by locating the boundary and matching the check to the object. See [VFS](09-file-systems.md) for path traversal and [credentials and namespaces in containers](14-virtualization-containers.md) for scoped ownership.

## Source reading at the studied revision

- Credential layout. [`include/linux/cred.h:115–150`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/linux/cred.h#L115-L150)
- Inode permission and LSM check. [`fs/namei.c:628–673`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/fs/namei.c#L628-L673)
- LSM file-open hook. [`security/security.c:2767–2782`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/security/security.c#L2767-L2782)
- Seccomp filter evaluation. [`kernel/seccomp.c:406–457`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/seccomp.c#L406-L457)
- Module signature checks. [`kernel/module/signing.c:70–121`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/module/signing.c#L70-L121)
- System trusted keyring setup. [`certs/system_keyring.c:137–181`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/certs/system_keyring.c#L137-L181)
- Linux credentials documentation. [`Documentation/security/credentials.rst:9–38`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/security/credentials.rst#L9-L38)
- SELinux file-open policy hook. [`security/selinux/hooks.c:4446–4480`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/security/selinux/hooks.c#L4446-L4480)
- AppArmor file-open policy hook. [`security/apparmor/lsm.c:465–495`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/security/apparmor/lsm.c#L465-L495)
- x86 compressed image placement decisions. [`arch/x86/boot/compressed/kaslr.c:864–911`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/boot/compressed/kaslr.c#L864-L911)
- EFI stub records firmware Secure Boot state. [`drivers/firmware/efi/libstub/x86-stub.c:1012–1027`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/firmware/efi/libstub/x86-stub.c#L1012-L1027)
- Lockdown policy and LSM hook. [`security/lockdown/lockdown.c:59–80`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/security/lockdown/lockdown.c#L59-L80)
