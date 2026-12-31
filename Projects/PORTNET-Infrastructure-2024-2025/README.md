# 🟠 Enterprise Network Security @ PORTNET — Internship (2024–2025)

> Internship | PORTNET S.A. — Morocco's National Single Window for Foreign Trade | VMware Workstation
> Bachelor final-year project — *Securing the infrastructure through proxy, firewalls, VPN, SIEM and IPS/IDS*

Design and deployment of a **secure, segmented enterprise network** in a fully virtualized environment, following a defense-in-depth approach: layered firewalls, isolated DMZs, centralized monitoring, identity management, and encrypted remote administration.

---

## 🧱 Architecture — 6 isolated zones

![Architecture](./screenshots/01-architecture.png)

```
Internet
   │
[FIREWALL1 — OPNsense]  (192.168.80.1)
   ├── Public DMZ        → Apache Web Server
   │
[FIREWALL2 — OPNsense]  (192.168.80.2)
   ├── DMZ-Production     → Keycloak (IAM) + PostgreSQL
   ├── DMZ-Proxy/Mail     → Squid Proxy + Postfix
   ├── DMZ-Security       → Wazuh SIEM + Syslog
   ├── Internal LAN       → Ubuntu / Windows clients
   └── Management DMZ     → Jump Host + WireGuard VPN
```

The two firewalls are linked over `192.168.80.0/24` (FW1 `.1` ↔ FW2 `.2`). Default policy is **deny-all**; only explicitly approved flows pass. DMZ-to-DMZ lateral movement is blocked at FIREWALL2 to enforce zero trust between zones.

---

## 🛠️ Stack

`OPNsense` · `Wazuh` · `Keycloak` · `PostgreSQL` · `Squid Proxy` · `Postfix` · `WireGuard` · `Apache2` · `Suricata/IDS` · `VMware Workstation`

---

## 🔑 Key implementations

- **Dual-firewall layering** — FW1 handles the WAN edge and the Public DMZ; FW2 segments all internal DMZs and enforces inter-zone policy. If one layer is bypassed, the second still contains traffic.
- **IDS/IPS** — OPNsense built-in IDS with the Emerging Threats ruleset for real-time traffic inspection.
- **Centralized monitoring** — Wazuh SIEM with agents across the VMs, including the firewall itself via the OPNsense Wazuh-agent plugin.
- **Identity & access** — Keycloak (SSO, LDAP federation, RBAC) on the Production DMZ, hardened with UFW (only 443 + 389), backed by PostgreSQL (5432, internal only).
- **Controlled egress** — Squid Proxy (3128) for filtered/logged web access; Postfix mail relay (25/80/443) with header rewriting.
- **Secure administration** — Management DMZ reachable only through a hardened Jump Host over a WireGuard VPN tunnel.

---

## 🧪 Validation — simulated attack

A probe was launched from Kali (netcat against port 12174) to trigger the detection chain. Both the OPNsense IDS and Wazuh logged the event, and the firewall applied a **block** action — confirming end-to-end visibility across the segmented network.

![Firewall block logs](./screenshots/06-firewall-block-logs.png)

---

## 📸 Screenshots

| | |
|---|---|
| ![OPNsense](./screenshots/02-opnsense-console.png) | ![Keycloak](./screenshots/03-keycloak-admin.png) |
| OPNsense firewall console | Keycloak admin console (Production DMZ) |
| ![WireGuard](./screenshots/04-wireguard-install.png) | ![VPN up](./screenshots/05-vpn-connected.png) |
| WireGuard install (Jump Host) | VPN tunnel `wg0` connected |

---

## 📄 Full report

The complete bachelor dissertation (52 pages) is in this folder:
[`PORTNET-Infrastructure-Report-2024-2025.pdf`](./PORTNET-Infrastructure-Report-2024-2025.pdf)

---

## 🧰 Tools & concepts demonstrated

Network segmentation · layered firewalling · DMZ design · IDS/IPS · SIEM/log centralization · IAM (SSO/RBAC/LDAP) · proxy & mail gateway hardening · VPN · defense-in-depth · zero trust between zones.

> Built in a lab (VMware Workstation) as a proof-of-concept for PORTNET's internal network-security model. No production data or confidential configuration is included.
