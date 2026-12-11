# Linux Networking & Socket States Reference Manual

A comprehensive architectural cheat sheet for systems administrators navigating network namespaces, socket states, packet flow, and troubleshooting protocols.

---

## 01. TCP Socket States Lifecycle

When diagnosing application connectivity issues with `ss` or `netstat`, understanding the TCP state machine is critical:

* **LISTEN**: Acknowledges readiness to accept incoming connection requests on a specific port.
* **SYN_SENT**: Dispatched client-side; waiting for a matching synchronization packet back.
* **SYN_RECV**: Server-side receipt of synchronization; awaiting final ACK to establish handshake (potential SYN-flood vulnerability vector if excessive).
* **ESTABLISHED**: Bi-directional data transfer active between local and remote endpoints.
* **FIN_WAIT_1 / 2**: Connection termination initiated; waiting for peer acknowledgment.
* **TIME_WAIT**: Port held in reserve (typically 60s) to ensure delayed packets arrive safely before port reuse.
* **CLOSE_WAIT**: Remote peer has shut down transmission; local application is finishing up its write queue.

---

## 02. Essential Network Diagnostic CLI Commands

### Socket Inspection (`ss`) — Modern Replacement for `netstat`
```bash
# List all listening TCP and UDP ports with numerical process details
sudo ss -tulpn

# Filter specifically for established HTTP/HTTPS connections
ss -t state established '( sport = :http or sport = :https )'
```

### Packet Tracing & Path Analysis (`iproute2` & `tracepath`)
```bash
# Display all local network interfaces and assigned IP blocks
ip -br a

# Inspect kernel routing table and default gateway
ip route show

# Trace MTU path limitations to remote destinations without raw packet permissions
tracepath 1.1.1.1
```

### Network Namespace Inspection (Docker & Containment)
```bash
# List all active network namespaces on the host
sudo ip netns list

# Execute a diagnostic command inside a specific container/namespace
sudo ip netns exec <namespace_id> ss -tulpn
```

---

## 03. Troubleshooting Workflow: Port Exhaustion & Silent Drops

When a self-hosted Docker container throws `Connection Refused` or experiences intermittent latency spikes, execute this sequential diagnostic run:

1. **Verify Listener State on Host & Container:**
   ```bash
   sudo docker exec -it <container_name> ss -tulpn
   ```
   *Confirm the application is bound to `0.0.0.0` or `::` rather than `127.0.0.1` if cross-container communication is required.*

2. **Inspect Docker Bridge NAT Rules (iptables / nftables):**
   ```bash
   sudo iptables -t nat -L -n -v
   ```
   *Check for dropped packets or conflicting port-forwarding rules on the DOCKER-USER chain.*

3. **Test Socket Latency and Packet Loss:**
   ```bash
   nc -zv <target_ip> <port>
   ```
   *Utilize Netcat to verify layer 4 TCP handshake viability independently of application layer payloads.*
