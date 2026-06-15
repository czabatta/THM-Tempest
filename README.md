# TryHackMe — Tempest
**SOC Level 1 Pathway | Incident Response Investigation**

## Overview
Full incident response investigation of a compromised Windows machine. 
The attacker gained initial access via a malicious Word document exploiting 
CVE-2022-30190 (Follina), established persistence, tunneled through the network 
using Chisel, escalated privileges via PrintSpoofer, and created backdoor accounts 
with a persistent malicious service.

**Timeframe:** June 20–21, 2022  
**Tools:** EvtxEcmd, Timeline Explorer, Wireshark, Brim, Sysmon  
**Victim Host:** TEMPEST | **User:** benimaru

---

## Attack Chain Summary

| # | Stage | TTP |
|---|-------|-----|
| 1 | Initial Access | Malicious .doc via Chrome — CVE-2022-30190 (Follina) |
| 2 | Payload Delivery | PowerShell stager dropped to Startup folder |
| 3 | Execution & Persistence | certutil downloaded first.exe — executes on every login |
| 4 | C2 Communications | Nim-based binary beaconing to resolvecyber.xyz:80 via HTTP/Base64 |
| 5 | Discovery | Internal recon via decoded C2 traffic — found credentials and open ports |
| 6 | Tunneling & Lateral Movement | Chisel reverse socks proxy + WinRM via harvested credentials |
| 7 | Privilege Escalation | PrintSpoofer exploiting SeImpersonatePrivilege → SYSTEM |
| 8 | Persistence (SYSTEM) | Backdoor accounts shion/shuna + TempestUpdate2 malicious service |

---

## Key IOCs

| Type | Value |
|------|-------|
| File | free_magicules.doc |
| IP | 167.71.199.191 |
| URL | hxxp://phishteam[.]xyz/02dcf07/index.html |
| URL | hxxp://phishteam[.]xyz/02dcf07/first.exe |
| Domain:Port | resolvecyber[.]xyz:80 |
| SHA256 | CE278CA242AA2023A4FE04067B0A32FBD3CA1599746C160949868FFC7FC3D7D8 (first.exe) |
| SHA256 | 8A99353662CCAE1
