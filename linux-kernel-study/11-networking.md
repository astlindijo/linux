# 11. Networking and sockets

An application uses a socket to exchange data under a protocol. A socket descriptor leads to kernel socket state, which records addresses, queues, and protocol operations. TCP presents a reliable ordered byte stream. UDP preserves datagram boundaries and offers no protocol guarantee of delivery, ordering, or retransmission. IP supplies addressing and routing between interfaces.

## From socket creation to transport

`socket(AF_INET, SOCK_STREAM, 0)` selects the IPv4 stream interface with its default transport, TCP. A client connects to an address and port. A TCP server binds, listens, and accepts a new connected socket. TCP establishes connection state, tracks sequence numbers and acknowledgments, and retransmits lost data. A receiver advertises flow-control limits, while the sender's congestion control responds to network conditions. A successful send indicates acceptance by the local kernel, with delivery and peer consumption occurring later.

An IPv4 datagram socket normally selects UDP. `sendto` can address each datagram individually, or the application can connect it to establish a default peer. UDP adds ports and checksum handling. The application chooses any additional reliability it needs. At receive time TCP makes stream bytes available as ordering allows. UDP queues individual datagrams and can truncate a datagram if the receive buffer is too small.

## A common physical-interface IPv4 path

On transmit, TCP builds segments and hands data to IP, which uses routing information to select a path. Locally generated traffic normally passes the `LOCAL_OUT` and `POST_ROUTING` netfilter hooks. The output path can resolve link-layer neighbors, pass packets to a queueing discipline, and call the device driver's transmit operation. The driver queues descriptors and maps data for DMA as needed. A completion path reclaims those resources.

On receive, the device can notify the CPU of completed receive descriptors. A NAPI-aware driver schedules a poll, which drains received packets within a budget and often batches receive processing. GRO can merge compatible packets before the stack continues processing. For local IPv4 delivery the stack can pass `PRE_ROUTING` and `LOCAL_IN` hooks, demultiplex by protocol and socket, enqueue payload, and wake readers. Forwarded traffic follows a separate route and can pass the `FORWARD` hook. XDP, hardware offloads, forwarding, tunnels, and virtual devices can change the actual path or packet boundaries.

```mermaid
flowchart LR
    A["Client socket"] --> B["TCP and IPv4 routing"]
    B --> C["Local output hooks and transmit queuing"]
    C --> D["TX driver and network"]
    D --> E["RX driver and NAPI poll"]
    E --> F["IPv4 receive hooks and routing"]
    F --> G["TCP demultiplexing and receive queue"]
    G --> H["Receiving process"]
```

A network namespace has its own view of devices, routes, sockets, and relevant packet-filter configuration. Loopback is local to that namespace. A virtual Ethernet pair can connect two namespaces when each end is placed in a different one. The `sk_buff` is a common packet metadata and buffer representation across much of the networking stack, while some early processing and offload paths use other representations.

## Source in the pinned tree

Follow socket dispatch into TCP or UDP, then inspect IPv4 hooks and the batched device processing entry.

[Socket syscall](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/socket.c#L1831-L1839) · [IPv4 socket selection](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/af_inet.c#L260-L353) · [TCP send entry](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/tcp.c#L1470-L1485) · [UDP send path](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/udp.c#L1284-L1389) · [IPv4 ingress and pre-routing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/ip_input.c#L614-L633) · [Local IPv4 output](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/ip_output.c#L125-L141) · [NAPI and packet polling](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/Documentation/networking/napi.rst#L9-L48) · [Network namespace creation](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/core/net_namespace.c#L557-L612)

`__dev_queue_xmit()` leads into egress queue selection and transmission. On a common receive path, `net_rx_action()` polls scheduled NAPI instances before passing incoming work onward. [Device queue selection](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/core/dev.c#L4993-L5116) · [Network receive softirq polling](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/core/dev.c#L8203-L8284)

The egress path reaches a post-routing hook at `ip_output()`. Incoming local IPv4 traffic can invoke the local-input hook before `ip_local_deliver_finish()` dispatches by transport. The TCP IPv4 receive routine locates the endpoint and handles the packet according to the socket state. [Post-routing hook](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/ip_output.c#L427-L443) · [Local delivery](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/ip_input.c#L235-L274) · [TCP receive and demultiplexing](https://github.com/torvalds/linux/blob/93204efc930bd7e1d6c4ac323e77b7d1bd856023/net/ipv4/tcp_ipv4.c#L2118-L2238)

## Practical example

Use Python 3 in a Linux guest to exchange a short message over loopback. The kernel chooses an unused local listening port.

```sh
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener:
    listener.bind(("127.0.0.1", 0))
    listener.listen(1)
    with socket.create_connection(listener.getsockname(), timeout=2) as client:
        stream, peer = listener.accept()
        with stream:
            stream.settimeout(2)
            client.sendall(b"hello\n")
            client.shutdown(socket.SHUT_WR)
            with stream.makefile("rb") as received:
                print(peer, received.readline())
PY
```

The application exercises local TCP and routing paths. A physical network adapter plays no part in the loopback transfer.

## Key terms

**Socket** is a communication endpoint. **NAPI** coordinates batched device processing. **GRO** combines compatible receive traffic. **Qdisc** controls egress queueing. **Netfilter hook** is a packet-processing point where configured callbacks can act.

## Common misconception

TCP does not preserve application write boundaries. A reader needs an application framing rule such as delimiters or a known length. UDP supplies datagram boundaries at its socket interface.

## Takeaway

Separate the socket and transport contract from the host's packet path. The namespace, route, hooks, queue, and driver determine which forwarding and device work occurs.

## Practice

Change the example to send two newline-delimited messages over a single connection. Predict what one arbitrary `recv` could return, then describe the receive semantics of two UDP datagrams.

## Further reading

[Device drivers](10-device-drivers.md) · [Interrupts and concurrency](12-interrupts-concurrency.md) · [Virtualization and containers](14-virtualization-containers.md)
