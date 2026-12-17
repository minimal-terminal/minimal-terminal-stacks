# High-Density Homelab Rack Blueprint

A comprehensive architectural blueprint for building, cooling, powering, and cabling a production-ready 12U to 24U homelab rack.

## Bill of Materials (BOM)

| Category | Component | Spec / Model | Purpose |
| :--- | :--- | :--- | :--- |
| **Enclosure** | StarTech 12U Open Frame / Enclosed | 4-Post Adjustable Depth | Central structural chassis |
| **Compute** | 2x Minisforum MS-01 / Custom 1U | i9-13900H / 64GB DDR5 / 10GbE | Primary virtualization nodes |
| **Storage** | Synology / DIY TrueNAS Scale 2U | 4x 22TB NAS HDDs + 2x 2TB NVMe | Primary bulk storage & backups |
| **Switching** | MikroTik / Ubiquiti Layer 2+ | 8-Port 10G SFP+ / 24-Port PoE+ | Core switching and VLAN trunking |
| **Power** | CyberPower / APC Smart-UPS | 1500VA LCD Sinewave UPS | Clean power & graceful shutdown |
| **Management**| Raspberry Pi 4 / 5 (8GB) | Docker Host for Monitoring | Out-of-band management & Prometheus |

---

## Rack Layout Diagram (Mermaid)

```mermaid
graph TD
    subgraph 12U_Rack [12U Homelab Rack Layout]
        U12[U11-U12: 2U Patch Panel & Brush Plates]
        U10[U10: MikroTik 10GbE Core Switch]
        U08[U07-U08: Hypervisor Node 1 & 2 - Minisforum MS-01]
        U06[U05-U06: DIY NAS / Storage Chassis 2U]
        U04[U04: Management Pi & Network Monitoring Hub]
        U02[U01-U02: CyberPower 1500VA UPS Line-Interactive]
    end

    U10 ==> U08
    U10 ==> U06
    U08 ==> U06
    U02 === U12
```

---

## Cabling & Thermal Management Strategy

### 1. Power Distribution
- Mount the PDU vertically on the left rear pillar to keep AC lines away from sensitive low-voltage signaling.
- Connect all critical hypervisors and switches to battery-backed outlets; non-essential peripheral gear plugs into surge-only banks.
- Run USB/Serial telemetry from the UPS directly to the management host to trigger automated virtual machine suspension during extended power failures.

### 2. Network Cabling
- Utilize custom-cut Shielded Cat6A (S/FTP) patch cables for all copper drops to eliminate electromagnetic interference (EMI).
- Deploy pre-terminated OS2 single-mode or OM4 multi-mode fiber jumpers for all 10GbE SFP+ interconnects between the core switch and hypervisors.
- Route all horizontal runs through side cable management fingers; use Velcro loops exclusively—never use zip ties on network or power bundles.

### 3. Thermal Dynamics
- Configure intake air from the front cold aisle, exhausting heated air directly out the rear plenum.
- Maintain a positive-to-neutral static pressure inside enclosed chassis to prevent dust accumulation.
- Set dynamic fan curves via IPMI/BMC on hypervisor nodes to ramp up linearly when CPU package temperatures exceed 65°C.

---

## Network & VLAN Topology

| VLAN ID | Subnet | Name | Security Profile |
| :--- | :--- | :--- | :--- |
| **10** | `192.168.10.0/24` | MANAGEMENT | Strict access via jump host only |
| **20** | `192.168.20.0/24` | SERVERS_LAN | Internal Docker hosts & VMs |
| **30** | `192.168.30.0/24` | TRUSTED_IOT | Local-only smart home automation |
| **40** | `192.168.40.0/24` | GUEST_NET | Isolated internet-only egress |
| **99** | `10.99.99.0/24` | STORAGE_SAN | Dedicated NFS/iSCSI backend traffic |

### Firewall & Routing Rules
1. **Inter-VLAN Interlock:** Drop all incoming traffic from `GUEST_NET` (`VLAN 40`) and `TRUSTED_IOT` (`VLAN 30`) to `MANAGEMENT` (`VLAN 10`).
2. **Storage Isolation:** Restrict `STORAGE_SAN` (`VLAN 99`) strictly to hypervisor IP addresses; no gateway route to WAN.
3. **DNS Enforcement:** Force all VLAN DNS queries through local AdGuard Home / Pi-hole instances via destination NAT rules.