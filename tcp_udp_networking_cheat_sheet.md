# TCP vs UDP Core Protocols & Network State Cheat Sheet

## 01. Protocol Architecture & Header Comparison

| Feature | Transmission Control Protocol (TCP) | User Datagram Protocol (UDP) |
| :--- | :--- | :--- |
| **Connection Type** | Connection-Oriented (Stateful) | Connectionless (Stateless) |
| **Reliability** | Guaranteed delivery, sequencing, & checksums | Best-effort delivery, no ordering guarantees |
| **Speed / Overhead** | Slower (20-60 byte variable header overhead) | Faster (8-byte fixed header overhead) |
| **Flow & Congestion Control** | Built-in (Windowing, sliding buffers) | None (Handled by application layer if needed) |
| **Primary Use Cases** | HTTP/HTTPS, SSH, FTP, Database replication | DNS resolution, VoIP, Video streaming, Syslog |

---

## 02. TCP Three-Way Handshake (SYN -> SYN-ACK -> ACK)

Establishing a reliable TCP socket connection requires a precise three-stage handshake:

```text
[Client]                                           [Server]
   |--- (1) SYN [Seq=x] ------------------------------->|
   |<-- (2) SYN-ACK [Seq=y, Ack=x+1] -------------------|
   |--- (3) ACK [Ack=y+1] ----------------------------->|
   [Connection Established & Fully Bidirectional]
```

### Connection Teardown (Four-Way FIN)

```text
[Client]                                           [Server]
   |--- (1) FIN ------------------------------------->|
   |<-- (2) ACK --------------------------------------|
   |<-- (3) FIN --------------------------------------|
   |--- (4) ACK ------------------------------------->|
   [TIME_WAIT / Socket Closed]
```

---

## 03. TCP State Machine Reference

Essential socket states observed via `ss -tlnp` or `netstat -an`:

*   `LISTEN`: Server waiting for incoming connection requests on a bound port.
*   `SYN_SENT`: Client has sent initial SYN packet; awaiting matching server response.
*   `SYN_RECEIVED`: Server received SYN, sent SYN-ACK; awaiting final ACK.
*   `ESTABLISHED`: Bi-directional data transfer active.
*   `FIN_WAIT_1 / 2`: Socket closing; waiting for remote FIN acknowledgment.
*   `TIME_WAIT`: Socket closed locally; waiting long enough to ensure remote peer acknowledged final ACK (prevents delayed packet confusion).
*   `CLOSE_WAIT`: Remote peer has shut down; local application is finishing pending reads.

---

## 04. Essential Diagnostic Commands for SysAdmins

Quickly inspect socket listeners, analyze packet streams, and test interface reachability.

### Inspecting Active Sockets
```bash
# Modern replacement for netstat; display all listening TCP/UDP sockets with process names
sudo ss -tulpn

# Filter specifically for established SSH connections
ss -tn state established '( dport = :22 or sport = :22 )'
```

### Packet Capture & Interface Analysis
```bash
# Capture raw TCP traffic on interface eth0 passing through port 443
sudo tcpdump -i eth0 -nnvv 'tcp port 443'

# Trace UDP DNS queries in real-time
sudo tcpdump -i any -nnvv 'udp port 53'
```

### Latency & Port Reachability Testing
```bash
# Test TCP port handshake response time
nc -zv 192.168.1.100 443

# Test UDP port availability using netcat
nc -zuv 192.168.1.53 53
```
