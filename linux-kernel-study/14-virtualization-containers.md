# 14 · Virtual machines, containers, and eBPF

[Study guide](README.md) · [Security](13-security.md) · [Docker execution trace](16-execution-traces.md)

A **virtual machine** boots a guest kernel on a machine presented in software. Hardware virtualization allows much guest code to run directly on the CPU with restrictions managed by the host. A **container** runs ordinary processes on the host's Linux kernel, often giving them an isolated view of resources and limiting their consumption. This distinction also affects fault isolation and what system interfaces the guest can customize.

```mermaid
flowchart TD
    Runtime["Container runtime"] --> Proc["Guest-workload processes on host Linux"]
    Proc --> Views["Namespaces and mounts"]
    Proc --> Budgets["Cgroup accounting and limits"]
    Proc --> Access["Credentials, capabilities, seccomp and LSM"]
    Qemu["Userspace virtual machine monitor"] --> Kvm["Linux KVM API"]
    Kvm --> Vcpu["Hardware-backed virtual CPU"]
    Vcpu --> Guest["Separate guest kernel and userspace"]
```

## KVM

KVM is a Linux kernel facility used by virtualization software such as QEMU on a Linux host. Userspace opens `/dev/kvm`, creates a VM, describes guest memory backed by userspace mappings, creates vCPUs, and enters each vCPU through `KVM_RUN`. A vCPU thread can spend significant time running guest code. Hardware virtualization separates guest execution from the host and supports second-stage address translation of guest physical addresses to host memory. x86 Intel VT-x and AMD-V, and Arm virtualization facilities, provide architecture-specific implementations. On a VM exit, some events can be handled in KVM, while others return a reason to the virtual machine monitor. A userspace device model can then emulate a device operation before reentering the guest. The kernel contains KVM and selected in-kernel supporting facilities. QEMU machine models and management tools are separate projects. On Apple Silicon macOS, the QEMU workflow in this guide uses Hypervisor.framework, exposed via HVF, or TCG emulation.

## Linux container mechanisms

| Mechanism | Behavior and example |
|---|---|
| PID namespace | Virtualizes process identifiers and provides an init process within the namespace. Host and nested views can assign different IDs to the same task. |
| Mount namespace | Gives a process a distinct mount topology. A runtime can mount an image root and use a root switch to control normal pathname resolution. Mount propagation settings affect which changes spread. |
| Network namespace | Provides networking objects such as interfaces and route tables scoped to a network instance. A veth pair can connect a namespace to a bridge or host network configuration. |
| User namespace | Maps UID and GID ranges between namespace views and scopes many capability checks. A privileged identity inside a user namespace can have a different identity outside it. |
| Other namespaces | UTS scopes hostname-like information, IPC covers relevant shared IPC objects, time affects selected clocks, and cgroup namespace affects the visible cgroup path. |
| Cgroups | Group processes for accounting and resource control. Cgroup v2 provides a unified hierarchy and supported controllers such as memory, CPU, I/O, and PID count. These are scheduling and resource mechanisms, separate from namespace visibility. |
| Security controls | Credentials and capabilities, LSM policy, and seccomp narrow the operations available to the workload. Runtime policies can combine several layers. |

Docker and OCI runtimes assemble images and configure namespaces, mounts, cgroups, and process credentials. Kubernetes schedules workloads across nodes, requests operations from container runtimes through its runtime interface, and coordinates external networking and storage implementations. Which operations occur depends on the container runtime, storage mechanism, distribution, and workload. Linux represents all container workload processes as tasks in the kernel.

## eBPF

An eBPF program is an instruction sequence attached to a supported hook such as tracing, networking, or some policy facilities. At load time, a verifier tracks properties such as pointer types, memory access bounds, and permitted helper calls for that program type. The kernel can interpret or JIT-compile accepted programs according to configuration and policy. **Maps** let programs and authorized userspace share structured state. A map recording per-event counts illustrates the model: the hook runs a bounded program, the program updates counters, and userspace reads the map. eBPF supplies programmable observation and control points. It is separate from the namespaces, page tables, and resource controllers that do the underlying isolation.

**Exercise.** In a Linux guest, compare `readlink /proc/self/ns/pid`, `readlink /proc/self/ns/mnt`, and `cat /proc/self/cgroup` between two existing, authorized workload environments. Explain what a shared namespace identifier does and does not establish about resource limits. If you have a test VM monitor, identify which kernel handles its `openat()` and which kernel handles an application's `openat()` inside the booted guest.

**Common misconception.** A container image contains the Linux kernel it will run on. An ordinary Linux container image supplies a userspace filesystem and runtime metadata; the Linux node or enclosing VM supplies the running kernel. See [Process management](05-process-management.md) and [Memory management](07-memory-management.md).

## Source reading at the studied revision

- KVM system ioctl dispatch. [`virt/kvm/kvm_main.c:5661–5715`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/virt/kvm/kvm_main.c#L5661-L5715)
- VCPU run ioctl. [`virt/kvm/kvm_main.c:4567–4596`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/virt/kvm/kvm_main.c#L4567-L4596)
- Creation and teardown of namespace references. [`kernel/nsproxy.c:88–152`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/nsproxy.c#L88-L152)
- Cgroup v2 overview. [`Documentation/admin-guide/cgroup-v2.rst:113–150`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/admin-guide/cgroup-v2.rst#L113-L150)
- Main BPF verification setup. [`kernel/bpf/verifier.c:24008–24054`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/kernel/bpf/verifier.c#L24008-L24054)
- User-facing BPF commands and map API. [`include/uapi/linux/bpf.h:997–1031`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/include/uapi/linux/bpf.h#L997-L1031)
- Arm64 vCPU scheduling and guest run entry. [`arch/arm64/kvm/arm.c:1410–1467`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/arm64/kvm/arm.c#L1410-L1467)
- x86 vCPU run entry. [`arch/x86/kvm/x86.c:8967–9021`](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/arch/x86/kvm/x86.c#L8967-L9021)
