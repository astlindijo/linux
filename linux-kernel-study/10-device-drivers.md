# 10. Device drivers

A driver translates subsystem operations into a device's protocol. The Linux driver model registers devices and drivers with buses. The bus determines whether they match, and successful probing binds them. The probe typically reserves resources, establishes DMA constraints, configures interrupts or queues, and registers the interface that other kernel code or userspace will use. Removal reverses the lifetime relationships, including stopping submissions and quiescing outstanding work before freeing resources.

## Concrete interfaces in the tree

| Interface | Example and boundary |
| --- | --- |
| PCI | The NVMe PCI host driver binds a controller through the PCI driver model. It maps controller registers and brings up admin and I/O queues. PCI discovery and NVMe command handling belong to separate layers. |
| USB | USB drivers can bind interfaces of a composite device. A USB Request Block (URB) carries an endpoint transfer request. The USB core and host controller route the request to hardware. The xHCI host controller driver implements that host-side machinery. |
| Character device | The misc device framework allocates or registers minors and routes opens to a driver's file operations. A character interface may support operations such as read, write, poll, mmap, or ioctl according to its contract. |
| Block device | The NVMe host driver accepts block multiqueue requests and prepares protocol commands. Filesystems and direct block users submit block I/O above that boundary. |
| GPU | Virtio GPU implements the DRM graphics interface for a virtual device. It turns supported resource and command operations into virtqueue requests. Driver and firmware execution paths differ on physical GPUs. |
| Network device | Intel e1000e registers network device operations. Its `ndo_start_xmit` callback accepts an outbound packet from the network stack and manages transmit descriptors for the adapter. |

## MMIO, DMA, and completion

Memory-mapped I/O (MMIO) exposes device registers at an address range mapped by the kernel. Accessors such as `readl()` and `writel()` express device access and its architecture-specific ordering requirements. Some devices accept notification by a doorbell register. Architecture and bus rules matter, including when a posted write must be flushed.

Direct memory access (DMA) lets a device transfer data between itself and system memory. The DMA API returns a device-visible address, which may be translated by an IOMMU or use an implementation-specific buffer. Coherent allocations support structures such as descriptor rings. Streaming mappings commonly cover payload buffers and require correct direction and ownership transitions. A driver can need explicit ordering between writing descriptors and notifying the device even when memory is cache coherent.

```mermaid
flowchart LR
    A["Block, network, USB, or graphics subsystem"] --> B["Driver operation"]
    B --> C["Prepare device descriptors and DMA mappings"]
    C --> D["Publish descriptors and notify device"]
    D --> E["Device transfers data"]
    E --> F["Interrupt or polling completion"]
    F --> G["Finalize request and recycle resources"]
```

## Source in the pinned tree

Use the bus binding code to see where the core invokes a probe. Then compare the driver-facing interfaces for the examples.

[Driver core probe callback](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/base/dd.c#L622-L650) · [NVMe block submission](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/nvme/host/pci.c#L1663-L1735) · [USB transfer submission](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/core/urb.c#L375-L445) · [Misc device open dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/char/misc.c#L118-L175) · [Virtio GPU control queue submission](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/gpu/drm/virtio/virtgpu_vq.c#L609-L699) · [e1000e packet transmission](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/net/ethernet/intel/e1000e/netdev.c#L5827-L5872) · [DMA addressing and mapping API](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/core-api/dma-api-howto.rst#L201-L283)

The NVMe probe and xHCI enqueue function show different responsibilities. One takes a PCI device and initializes its controller. The other takes a USB transfer and examines the target endpoint and transfer type. [NVMe PCI probe](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/nvme/host/pci.c#L4016-L4081) · [xHCI transfer dispatch](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/drivers/usb/host/xhci.c#L1631-L1740)

## Practical example

Read PCI device driver links in sysfs on a Linux guest.

```sh
for device in /sys/bus/pci/devices/*; do
    if [ -L "$device/driver" ]; then
        printf '%s -> %s\n' "${device##*/}" "$(basename "$(readlink "$device/driver")")"
    fi
done
```

The output depends on what the guest exposes and what the kernel bound. A guest can expose virtio or other virtual devices and may have no PCI bus.

## Key terms

**Probe** initializes a matched device instance. **MMIO** maps registers into the CPU address space. **DMA** permits device access to suitably mapped memory. **IOMMU** translates and restricts device-visible addresses. **Doorbell** is a notification mechanism for new queue work.

## Common misconception

A CPU virtual pointer and a DMA address serve different address spaces. A driver gets a DMA address through the mapping API and follows its lifetime rules.

## Takeaway

Trace who owns each queue entry and memory buffer from submission to completion, including the order required before handing it to the device.

## Practice

Choose a driver reported by sysfs and find its registration structure and probe. Identify one resource acquired during probing and the path responsible for releasing it.

## Further reading

[Filesystems](09-file-systems.md) · [Networking](11-networking.md) · [Interrupts and concurrency](12-interrupts-concurrency.md)
