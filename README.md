# Cloud Intrusion Detection and Prevention with Suricata on Azure

Network intrusion detection deployed on Azure: Suricata 8.0.4 sits as a routed virtual appliance between an attacker subnet and a protected subnet, inspects all traffic with **about 50,000 active signatures** (ET Open plus four custom rules), and is validated with five live attack scenarios.

Team project (4 people), *Cryptography and Service Security*, ENSA Tétouan, 2025–2026. This repository holds my two parts: **deploying and configuring Suricata (P2)** and **simulating the attacks and validating detection (P3)**. The detailed reports are in French in [`docs/`](docs/).

## Architecture

```
Azure VNet 10.0.0.0/16
│
├─ Public subnet 10.0.1.0/24
│    VM-Attacker   10.0.1.10   nmap, hping3, Hydra, ffuf, SecLists
│        │
│        │  Azure route table: 10.0.2.30/32 → virtual appliance 10.0.2.20
│        ▼
└─ Private subnet 10.0.2.0/24
     VM-Suricata   10.0.2.20   Suricata 8.0.4, IP forwarding on (NIC + kernel)
         │  inspected, then forwarded
         ▼
     VM-Target     10.0.2.30   Apache 2.4.58 (80), OpenSSH 9.6 (22)
```

Key configuration:

- **Azure:** IP forwarding enabled on VM-Suricata's NIC; route table `rt-ids-demo` on the public subnet sends traffic for VM-Target through VM-Suricata; NSG rule allowing TCP/80 from the attacker subnet.
- **Suricata:** `HOME_NET: "[10.0.2.0/24]"`, AF_PACKET capture on `eth0`, ET Open ruleset plus [`rules/local.rules`](rules/local.rules), kernel forwarding (`net.ipv4.ip_forward=1`).
- Attacks must target the **private** address; going through a public IP bypasses the IDS.

## Custom detection rules

| SID | Detects | Logic |
|---|---|---|
| 9001001 | ICMP ping / flood | any ICMP |
| 9001002 | SYN port scan | ≥ 20 SYNs from one source in 5 s |
| 9001003 | Local file inclusion | `etc/passwd` in the HTTP URI |
| 9001004 | SSH brute force | ≥ 5 connections to port 22 from one source in 10 s |

## Attack scenarios and detection

Commands are in [`scripts/attacks.sh`](scripts/attacks.sh).

| # | Attack | Tool | Rule triggered |
|---|---|---|---|
| 1 | SYN stealth scan + version detection | `nmap -sS -sV` | ET SCAN, sid 9001002 |
| 2 | Aggressive scan (OS, NSE scripts) | `nmap -A -T4` | ET SCAN NSE, sid 9001002 |
| 3 | ICMP flood DoS | `hping3 --icmp --flood` | sid 9001001 |
| 4 | LFI fuzzing (LFI-Jhaddix wordlist) | `ffuf` + SecLists | sid 9001003 |
| 5 | SSH brute force | `hydra` + SecLists | sid 9001004 |

Observed during the run: the scans found SSH (22) and HTTP (80); the ICMP flood sent about 4.7 million packets with 100% loss at the target; the LFI fuzzing returned HTTP 200 for traversal payloads such as `/etc/passwd`; Suricata's configuration test reported 0 failed rules, and the reports record detection as validated for the attack run.

Checking alerts on VM-Suricata:

```bash
sudo grep 'PROJET10' /var/log/suricata/fast.log
jq -r 'select(.event_type=="alert") | .alert.signature' /var/log/suricata/eve.json \
  | sort | uniq -c | sort -rn | head -10
```

## Limitations

- Lab environment with one attacker and one target; no benign background traffic, so false-positive rates were not measured.
- The custom rules are deliberately simple teaching rules (e.g. rule 9001001 alerts on every ICMP packet).
- IPS mode (NFQueue inline with `drop` rules) was handled by another team member and is only sketched in `rules/local.rules`.

## Safety

`scripts/attacks.sh` is for isolated lab networks you own. In this version the ICMP flood is bounded to 10 seconds.
