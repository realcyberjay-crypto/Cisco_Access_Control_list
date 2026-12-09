# Cisco Access Control Lists — Study, Configure, Troubleshoot

**Live guide:** https://realcyberjay-crypto.github.io/Cisco_Access_Control_list/

A single-page, offline field reference for **Cisco IOS / IOS XE IPv4 access control lists (ACLs)**. It covers how a packet is checked, through to writing, applying, verifying and safely editing ACLs on a live router. Every concept has an animated diagram and an "In human terms" box. Every recipe has a worked example on one consistent lab.

Part of the **CyberJay Field Notes** series of networking reference guides.

---

## What's inside

| Area | Topics |
|---|---|
| **Study first** | ACLs in 60 seconds, a study path, the lab, and a 32-question self-check quiz |
| **Fundamentals** | What an ACE is, where ACLs are used (filtering, VTY, NAT, QoS), top-down / first match / implicit deny, inbound vs outbound |
| **Wildcard masks** | Subnet mask vs wildcard, why ACLs use wildcards, calculating them, `host` and `any`, common traps |
| **ACL types** | Standard, extended and named ACLs, numbered ranges (1–99, 100–199, 1300–1999, 2000–2699) |
| **Extended syntax** | Anatomy of an ACE, protocols, port operators, source vs destination port, TCP flags, `established`, ICMP types, `log` / `log-input` |
| **Operations** | `ip access-group` in/out, where to apply, placement (extended near source, standard near destination), sequence numbers and resequencing, explicit deny / permit all, router-originated traffic, safe live changes |
| **Demos & practice** | Four demos (numbered and named, standard and extended) on one topology, plus practice tasks |
| **Field reference** | Command cheat sheet, common ports and keywords, glossary, quick refresher, verification log |

## Built-in tools

- **ACL Decoder & Packet Tester:** paste an ACL or `show access-lists` output and get each line explained in plain English. It flags mistakes (masks used as wildcards, shadowed lines, missing permits) and tests a packet top-down, like the router does.
- **Wildcard Calculator:** turns subnets and address ranges into ACE lines.
- **Placement Advisor:** describe your router's interfaces and the traffic, and it suggests the interface and direction.
- **Guided triage:** step-by-step help for common ACL symptoms, plus a symptom map that points to the right topic.
- **Search, notes and collapsible topics:** press `/` to search all topics.

## The lab

Every example uses one small network:

| Device | Address | Role |
|---|---|---|
| R1 Gi0/0 | 10.1.10.1/24 | Gateway for USERS |
| R1 Gi0/1 | 10.1.20.1/24 | Gateway for SERVERS |
| R1 Gi0/2 | 10.1.50.1/24 | Gateway for MGMT |
| PC1, PC2 | 10.1.10.11, 10.1.10.12 | Normal users |
| GUEST | 10.1.10.99 | Web access only |
| WEB1 | 10.1.20.10 | Web server (TCP 80, 443) |
| APP1 | 10.1.20.20 | Legacy app server (Telnet 23, SSH 22) |
| ADMIN | 10.1.50.5 | Administrator workstation |

## Using it

- **Online:** open the live link above.
- **Offline:** download `index.html` and open it in any modern browser. It is one self-contained file with no external dependencies, and nothing you paste into the tools leaves your browser.
- Works on desktop and mobile, supports reduced-motion settings, and prints cleanly.

## Design

Apple-style dark interface: system San Francisco type, frosted-glass header and sidebar, rounded cards, and scroll-in animations. The animated diagrams show packets moving through the ACL logic.

## Accuracy

Topics are marked as checked against Cisco documentation. Behaviour can differ between IOS / IOS XE releases and platforms, so verify on your own device before making changes in production. Items to confirm on your platform are listed in the guide's **Verification Log**.

## Deployment

Hosted on GitHub Pages. The workflow in `.github/workflows/static.yml` deploys the repository on every push to `main`.

---

**Author:** CyberJay · [@Real_CyberJay](https://x.com/Real_CyberJay)
