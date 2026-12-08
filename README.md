# Network & Host Security Assessment Lab

A focused security assessment of an isolated virtual lab network (192.168.64.0/24), performed with Kali Linux, Nmap, and Wireshark.

## Overview
- **Scope:** One target host (192.168.64.15) in an isolated UTM virtual network
- **Tools:** Nmap 7.95, Wireshark 4.4.7, cURL
- **Date:** November 30, 2026

## Methodology
1. **Network Discovery:** host enumeration with `nmap -sn`
2. **Port Scanning & Service Detection:** `nmap -A` (service/version detection, default NSE scripts, OS fingerprinting)
3. **Traffic Analysis:** packet capture and HTTP stream reconstruction in Wireshark

## Key Findings
| Risk | Finding | Recommendation |
|------|---------|----------------|
| Medium | Unencrypted HTTP traffic (port 80) | Deploy HTTPS/TLS, redirect HTTP to HTTPS |
| Low | Apache version banner and default page exposed | `ServerTokens Prod`, `ServerSignature Off`, replace default page |
| Low | SSH (port 22) exposed | Restrict by firewall, disable root login, use key-based auth |

## Report
Full report with evidence and screenshots: [Security_Assessment_Report.pdf](Security_Assessment_Report.pdf)

## Disclaimer
All testing was performed on my own isolated lab environment. No third-party systems were scanned.
