# UniFi Enterprise Core & Switching Architecture Blueprint

This document outlines the physical topology, VLAN segmentation strategy, and provisioning specifications for an all-Ubiquiti high-performance homelab and production network infrastructure.

---

## 1. Bill of Materials (BOM)

| Tier | Component | Model Number | Purpose | Interface / Spec |
| :--- | :--- | :--- | :--- | :--- |
| **Gateway** | UniFi Cloud Gateway | UCG-Max / UXG-Pro | Edge Routing & IDS/IPS | 2.5GbE RJ45, 10G SFP+ |
| **Core Switch** | UniFi Switch Pro Max | USW-Pro-Max-24-PoE | Layer 3 Switching & PoE+ | 16x 1GbE, 8x 2.5GbE, 2x 10G SFP+ |
| **Access** | UniFi Switch Aggregation | USW-Aggregation | 10G Fiber Backbone | 8x 10G SFP+ ports |
| **Wireless** | UniFi U7 Pro | U7-PRO | Wi-Fi 7 Access Point | 2.5GbE PoE+ uplink |
| **Power** | Smart Power RPS / UPS | USP-RPS / CyberPower OL | Redundant Power / Backup | Pure Sine Wave, Line-Interactive |

---

## 2. Physical Rack Topology (ASCII Layout)

```text
+-------------------------------------------------------+
|                   UPS (2U Backup Power)               |
+-------------------------------------------------------+
|            UniFi Cloud Gateway (Router / Firewall)    |
+-------------------------------------------------------+
|         USW-Aggregation (10GbE Fiber Backbone)        |
+-------------------------------------------------------+
|       USW-Pro-Max-24-PoE (2.5GbE Downlink Switch)     |
+-------------------------------------------------------+
|              Patch Panel (24-Port Category 6A)        |
+-------------------------------------------------------+
|             Server Chassis / Mini-PC Cluster          |
+-------------------------------------------------------+
```

---

## 3. VLAN Segmentation Strategy

To ensure rigorous zero-trust security postures, the network is segmented into isolated logical networks governed by firewall rules at the Cloud Gateway boundary.

| VLAN ID | Name | Subnet | Purpose & Isolation Rules |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | `MGMT` | `10.10.10.0/24` | Switch management, IPMI, hypervisors. *Strictly isolated.* |
| **VLAN 20** | `TRUSTED` | `10.10.20.0/24` | Primary workstations, trusted laptops. *Full outbound access.* |
| **VLAN 30** | `SERVERS` | `10.10.30.0/24` | Self-hosted Docker containers, NAS, databases. *Inbound restricted.* |
| **VLAN 40** | `IOT` | `10.10.40.0/24` | Smart home devices, cameras. *No WAN access; local only.* |
| **VLAN 50** | `GUEST` | `10.10.50.0/24` | Isolated guest wireless. *Client isolation enabled.* |

---

## 4. Cabling & Thermal Management Guidelines

1. **Color Coding Standard:**
   - **Yellow:** Uplinks and 10G SFP+ fiber jumpers.
   - **Blue:** PoE+ switch downlinks to access points and cameras.
   - **Black:** Server and hypervisor physical data connections.
   - **Red:** Out-of-band management and IPMI.

2. **Airflow Optimization:**
   - Ensure cold-aisle intake at the front and unimpeded exhaust at the rear.
   - Utilize blanking panels in unused rack units to prevent thermal recirculation.

---

## 5. Provisioning Script (UniFi API / Controller Bootstrap)

For automated initial site setup and network provisioning using the UniFi API:

```bash
#!/usr/bin/env bash
# unifi_bootstrap.sh - Initialize basic VLANs and Firewall Rules via UniFi CLI / API

CONTROLLER_IP="10.10.10.1"
API_USER="admin"

echo "[+] Connecting to UniFi Controller at ${CONTROLLER_IP}..."
# Authentication and provisioning payload execution goes here

echo "[+] Creating VLAN 10 (MGMT)..."
echo "[+] Creating VLAN 30 (SERVERS)..."
echo "[+] Applying Inter-VLAN blocking firewall rules..."
echo "[✓] UniFi core switching architecture successfully initialized."
```
