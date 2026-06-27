# Intrusion Detection System (IDS) using Cisco Packet Tracer

A network security simulation project implementing a **Network-Based Intrusion Detection System (NIDS)** across three interconnected LANs using Cisco Packet Tracer. The system detects suspicious ICMP traffic and logs alerts to a centralized SYSLOG server in real time.

---

## 📌 Project Overview

This project simulates a real-world enterprise network secured by an IDS. Traffic entering the internal network is monitored using IPS Signature 2004 (ICMP Echo Request). All alerts are forwarded to a dedicated SYSLOG server for centralized logging and admin notification.

**Key Concepts Demonstrated:**
- Network-Based Intrusion Detection (NIDS)
- Dynamic Routing (RIP) across multiple LANs
- Centralized logging via SYSLOG
- IPS Signature-based traffic inspection
- Multi-server network configuration (HTTP, FTP, SYSLOG)

---

## 🗺️ Network Architecture

| Network | IP Range | Default Gateway | Devices |
|---|---|---|---|
| LAN 1 (Internal) | 192.168.1.2 – 192.168.1.7 | 192.168.1.1 | 4 PCs, SYSLOG Server, Printer |
| LAN 2 (Branch) | 192.168.10.2 – 192.168.10.8 | 192.168.10.1 | 4 PCs, FTP Server, Printer, Laptop |
| LAN 3 (External/DMZ) | 192.168.30.2 – 192.168.30.4 | 192.168.30.1 | PC, Laptop, Smartphone (4G) |

**WAN Links (Router-to-Router):**
- Router0 ↔ Router1 : `10.0.0.0`
- Router1 ↔ Router2 : `20.0.0.0`
- Router0 ↔ HTTP Server : `100.50.0.0`

---

## 🔧 Tools & Technologies

| Tool | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation environment |
| Cisco IOS CLI | Router/Switch configuration |
| IPS Signature 2004 | ICMP Echo Request detection |
| SYSLOG Server | Centralized intrusion logging |
| Dynamic Routing (RIP) | Inter-network packet routing |
| HTTP Server (100.50.0.2) | Web traffic simulation |
| FTP Server | File transfer simulation |

---

## ⚙️ Setup & Requirements

### Software
- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (v7.0 or above recommended)
- Free download available via Cisco NetAcad

### Hardware (Minimum)
- Intel Pentium 4 / 2.53GHz or equivalent
- 2GB RAM
- 1GB free disk space
- Display: 1024×768 resolution

### How to Run
1. Download and install Cisco Packet Tracer
2. Open the `.pkt` project file in Packet Tracer
3. Switch to **Simulation Mode** to observe packet flow
4. Ping from any PC in LAN 3 to LAN 1 to trigger the IDS
5. Check the SYSLOG Server (192.168.1.6) logs for alerts

---

## 🛡️ IDS Implementation

### IPS Signature Used
```
Signature 2004 — ICMP Echo Request (Info, Atomic)
Triggers on: IP protocol field = 1 (ICMP), ICMP type = 8 (Echo Request)
Applied on: Router0, interface GigabitEthernet 0/0 (inbound)
```

### Key CLI Commands
```bash
# Activate Security Package
license boot module c1900 technology-package securityk9
do reload

# Create IPS Rule & Assign Storage
mkdir ipsdir
ip ips config location ipsdir
ip ips name IDS_RULE

# Configure Signature Category
ip ips signature-category
  category all
    retired true
  category ios_ips basic
    retired false

# Apply IDS on Interface
interface gigabitEthernet 0/0
  ip ips IDS_RULE in

# Enable Logging to SYSLOG Server
logging on
logging host 192.168.1.6
service timestamps log datetime msec

# Enable Signature 2004
ip ips signature-definition
  signature 2004 0
    status
      enabled true
    engine
      event-action produce-alert
```

---

## 📊 Testing Results

| Test | Source | Destination | Result |
|---|---|---|---|
| Intra-network ping | PC3 | PC1 | ✅ Success |
| Inter-network ping (pre-routing) | PC3 | PC7 | ❌ Failed (expected) |
| Inter-network ping (post-routing) | PC1 | PC7 | ✅ Success |
| IDS Alert trigger (ICMP) | PC (LAN3) | LAN1 | ✅ Alert logged to SYSLOG |

---

## 📁 Project Structure

```
IDS-Cisco-PacketTracer/
│
├── IDS_Project.pkt          # Main Packet Tracer simulation file
├── README.md                # Project documentation
└── Report/
    └── Project_Report_IDS.pdf   # Full project report
```

---

## 🔮 Future Scope

- Implement **IPS (Intrusion Prevention System)** to actively block threats, not just detect
- Add **Honeypot** system to trap and analyze attacker behavior
- Extend signatures to cover TCP, UDP, and application-layer attacks
- Integrate with real SIEM tools (e.g., Splunk) for production-grade logging

---

## 📚 References

1. [Checkpoint — What is IDS?](https://www.checkpoint.com/cyber-hub/network-security/what-is-an-intrusion-detection-system-ids/)
2. Cisco NetAcad — Packet Tracer Documentation
3. NIST SP 800-94 — Guide to Intrusion Detection and Prevention Systems

---

## 🏫 Academic Info

- **Institution:** Chandigarh University, Gharuan
- **Department:** Computer Science & Engineering
- **Year:** June 2021
- **Tool:** Cisco Packet Tracer
