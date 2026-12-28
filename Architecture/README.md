# SOC Lab Architecture

## Project Overview

This project demonstrates network threat detection and centralized security monitoring.

## Lab Components

| Machine | Role | Tools |
|---|---|---|
| Kali Linux | Attacker | Nmap |
| Ubuntu | Network Monitoring | Suricata |
| Amazon Linux 2023 | SIEM Server | Wazuh |

## Detection Workflow

1. Kali generates controlled network traffic.
2. Ubuntu monitors traffic using Suricata.
3. Suricata generates security alerts.
4. Wazuh collects and analyzes security events.
5. SOC analyst investigates suspicious activity.

## Objective

Build a practical SOC environment for network threat detection and investigation.
