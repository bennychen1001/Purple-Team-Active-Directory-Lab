# GOAD + Wazuh Purple-Team Lab on Proxmox

A zero-cost, intentionally vulnerable Active Directory range for practising attack and detection side by side. Ludus builds Game of Active Directory (GOAD) on Proxmox, and every GOAD host ships its logs to the Wazuh SIEM that already runs in my homelab.

## Overview

- **Purpose:** red/blue (purple) team practice: run a technique against a realistic multi-forest AD, then find and explain the evidence in a SIEM.
- **Cost:** $0. Ludus, GOAD, Kali, Sysmon and Wazuh are free and open source. Windows hosts use Microsoft evaluation media.
- **Workflow:** freeze the range (Ludus testing mode) → act from Kali → investigate in Wazuh → tune a rule → roll the range back. Alerts persist on the SIEM after the rollback.

## Architecture

```
                 Home LAN (192.168.1.0/24)
   ┌──────────────────────┐        ┌──────────────────────┐
   │  Wazuh manager       │◄───────│  My PC (WireGuard)   │
   │  existing homelab VM │        └──────────┬───────────┘
   └──────────▲───────────┘                   │ WireGuard
              │ TCP 1514/1515 only            │
   ┌──────────┴───────────────────────────────▼───────────┐
   │ Proxmox host running Ludus                           │
   │  host firewall: range → LAN DROP, except → Wazuh     │
   │  Ludus NAT network 192.0.2.0/24                      │
   │   └─ GOAD range router                               │
   │       └─ VLAN 10: 10.N.10.0/24                       │
   │           kingslanding  DC01  sevenkingdoms.local    │
   │           winterfell    DC02  north.sevenkingdoms    │
   │           castelblack   SRV02 IIS, MSSQL, SMB        │
   │           meereen       DC03  essos.local            │
   │           braavos       SRV03 MSSQL, SMB             │
   │           kali          .99   attack box             │
   └──────────────────────────────────────────────────────┘
```

Telemetry path: Sysmon + Windows event logs → Wazuh agent (group `goad`) → range router → Ludus host NAT → Wazuh manager.

## Design notes

- **Isolation first.** The range is its own Ludus /16. A host-level iptables rule drops range traffic to the home LAN, except Wazuh agent ports. During sessions, Ludus testing mode blocks all egress and only the Wazuh IP is allow-listed.
- **Reuse the existing SIEM.** Agents enroll across NAT, so the manager keeps `use_source_ip` set to `no` and identifies agents by name and key, not IP.
- **Central agent config.** Log sources (Sysmon, PowerShell Operational, Directory Service) are pushed from the manager through the `goad` agent group's `agent.conf`, so no per-host `ossec.conf` edits are needed.
- **Telemetry that matters for AD.** Sysmon with a community baseline config. Process-creation auditing with command lines and PowerShell script-block logging on every host. Kerberos and Directory Service auditing on the DCs.
- **Disposable by design.** Snapshots `clean-setup` and `siem-wired` are restore points. Testing mode handles per-session rollback, and eval expiry is handled by redeploying from the blueprint.
- **Version rule.** Wazuh agents are never newer than the manager.

## Specs

| Component | Detail |
| --- | --- |
| Hypervisor | Proxmox VE 8/9 (or dedicated Debian 12/13) with Ludus |
| Host minimum | x86_64 CPU (Passmark > 6,000), 32 GB+ RAM per range (64 GB if shared with the homelab), 200 GB + ~50 GB per range, wired Ethernet |
| Range | GOAD: 5 Windows VMs, 2 forests, 3 domains (Server 2019/2016). GOAD-Light available: 3 VMs |
| Attack box | Kali desktop, 4 vCPU / 4 GB, `10.N.10.99`, web desktop on port 8444 |
| SIEM | Existing Wazuh manager (homelab), agents in group `goad` |
| Endpoint telemetry | Sysmon, Security/System/Application, PowerShell Operational, Directory Service |
| Network | Range `10.N.0.0/16`, GOAD on VLAN 10; access via Ludus WireGuard |
| Egress policy | Range → LAN blocked except TCP 1514/1515 to Wazuh; testing mode blocks everything else |
| Cost | $0 |

## Repo layout (suggested)

```
.
├── README.md
├── ludus/goad.yml              # range config incl. Kali
├── host/egress-rules.sh        # iptables lockdown for the Ludus host
├── wazuh/shared/goad/agent.conf
├── wazuh/rules/local_rules.xml # custom detections
├── endpoints/setup-agent.ps1   # Sysmon + agent + audit policy
└── writeups/                   # one note per exercise
```

## References

- Ludus docs: https://docs.ludus.cloud/
- GOAD: https://orange-cyberdefense.github.io/GOAD/
- Wazuh docs: https://documentation.wazuh.com/
