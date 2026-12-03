# High-Performance Proxmox VE & ZFS NAS Hardware Blueprint

This blueprint details the architectural bill-of-materials, thermal layout, and storage design for an enterprise-grade 4U virtualization and software-defined storage node.

## 1. Bill of Materials (BOM)

| Component Category | Model / Specification | Purpose |
|-------------------|----------------------|---------|
| **Chassis** | Silverstone RM44 4U Rackmount | High-density airflow, toolless drive bays |
| **Motherboard** | Supermicro X13SAE-F (Workstation Grade) | IPMI remote management, ECC memory support |
| **CPU** | Intel Xeon E-2388G (8C/16T, 3.2GHz Base) | Hardware virtualization, quick sync transcoding |
| **Memory** | 128GB DDR4-3200 ECC UDIMM (4x32GB) | ZFS ARC cache stability and memory headroom |
| **Boot Drive** | 2x Micron 7450 PRO 960GB NVMe (M.2) | Proxmox OS Root in ZFS Mirror (RAID 1) |
| **VM Storage** | 4x Samsung PM9A3 1.92TB U.2 NVMe | High-IOPS VM & Container storage pool (RAID 10) |
| **HBA / RAID** | LSI Broadcom SAS 9300-8i (IT Mode) | Direct-attached storage pass-through |
| **Networking** | Mellanox ConnectX-3 Pro dual-port 10GbE SFP+ | High-speed cluster heartbeat and NAS switching |
| **Power Supply** | Corsair HX1000i (80+ Platinum, Fully Modular) | Clean titanium-grade power delivery with telemetry |

---

## 2. Rack Layout Diagram (ASCII Topology)

```text
+-------------------------------------------------------+
|                   UPS (CyberPower 1500VA)             |
+-------------------------------------------------------+
|               10GbE Managed Core Switch               |
+-------------------------------------------------------+
|            4U Proxmox / ZFS NAS Enclosure             |
|  +-------------------------------------------------+  |
|  | [IPMI] [10GbE SFP+] [LSI HBA] [Xeon E-2388G]    |  |
|  | [U.2 NVMe Pool: 4x 1.92TB Enterprise Drives]    |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
|                Structured Patch Panel                 |
+-------------------------------------------------------+
```

---

## 3. ZFS Storage Pool Configuration Script

Run the following commands on the Proxmox host via SSH to provision the high-performance NVMe pool with optimal ashift and compression settings for virtual machine disk images (ZVOLs).

```bash
# 1. Identify disk IDs for the U.2 NVMe pool
ls -l /dev/disk/by-id/

# 2. Create a striped mirror (RAID 10 equivalent) pool named 'tank'
# Replace id1 through id4 with your actual hardware serial identifiers
zpool create -f -o ashift=12 tank mirror \
  /dev/disk/by-id/nvme-eui.samsung_id1 \
  /dev/disk/by-id/nvme-eui.samsung_id2 \
  mirror \
  /dev/disk/by-id/nvme-eui.samsung_id3 \
  /dev/disk/by-id/nvme-eui.samsung_id4

# 3. Configure dataset properties for optimal VM performance
zfs set compression=zstd-3 tank
zfs set atime=off tank
zfs set xattr=sa tank

# 4. Verify pool health and configuration
zpool status tank
zfs list
```

---

## 4. Thermal & Fan Curve Management

To ensure enterprise longevity without acoustic pollution in a residential or office environment, configure `ipmitool` or motherboard PWM curves:

```bash
# Install lm-sensors and ipmitool for hardware telemetry
apt-get update && apt-get install -y lm-sensors ipmitool

# Detect hardware sensors
sensors-detect --auto

# Set Supermicro IPMI fan mode to optimal (0x01) or full speed (0x03) if under heavy load
ipmitool -I lanplus -H <IPMI_IP> -U ADMIN -P <PASSWORD> raw 0x30 0x45 0x01 0x01
```

---

## 5. VLAN & Network Architecture Blueprint

- **vmbr0**: Management Interface (VLAN 10 - Admin Access, IPMI, Proxmox Web GUI)
- **vmbr1**: High-Speed Storage & Migration (VLAN 20 - Jumbo Frames MTU 9000 enabled)
- **vmbr2**: General Virtual Machine Traffic (VLAN 30, 40, 50 - Tagged guest networks)

```bash
# Example /etc/network/interfaces configuration snippet
auto lo
iface lo inet loopback

iface enp3s0f0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.10.50/24
        gateway 192.168.10.1
        bridge-ports enp3s0f0
        bridge-stp off
        bridge-fd 0
        comment Proxmox Management Bridge
```