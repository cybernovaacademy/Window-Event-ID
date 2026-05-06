# Window-Event-ID
Window Event ID
# CyberNova Academy — TOP Windows Event IDs for SOC Analysts

## Industry Standard Detection Engineering Reference

This list is industry standard and used in real-world detection engineering, SOC operations, incident response, threat hunting, and blue team investigations.

---

## Authentication & Account Logon Events

| Event ID | Meaning | Why Important |
|---|---|---|
| 4624 | Successful logon | Baseline user behavior |
| 4625 | Failed logon | Brute-force attempts |
| 4672 | Admin privileges assigned | Detect privilege escalation |
| 4648 | Explicit credentials used | Pass-the-Hash detection |
| 4768 | Kerberos TGT request | Kerberoasting patterns |
| 4769 | Kerberos service ticket request | Lateral movement tracking |

### SOC Analyst Note

Repeated 4625 followed by a 4624 is often a strong indicator of compromise.

---

## Account Management Events

| Event ID | Meaning | Why Important |
|---|---|---|
| 4720 | User account created | Rogue admin creation |
| 4724 | Reset password by admin | Abuse detection |
| 4726 | User account deleted | Cleanup attempts |
| 4732 | Added to security group | Privilege escalation |
| 4756 | Added to global group | High-value modification |

---

## Process Creation & Execution Events

| Event ID | Meaning | Why Important |
|---|---|---|
| 4688 | Process creation | Malware detection |
| 7045 | Service installed | Persistence |
| 4698 | Scheduled task created | Persistence |

High-risk examples:
- winword.exe → powershell.exe
- outlook.exe → cmd.exe
- excel.exe → mshta.exe

---

## Log Clearing & Anti-Forensic Events

| Event ID | Meaning |
|---|---|
| 1102 | Security log cleared |
| 104 | Audit log cleared |
| 4719 | Audit policy changed |

Event ID 1102 should trigger immediate escalation.

---

## Defender / Sysmon

### Windows Defender

| Event ID | Meaning |
|---|---|
| 1116 | Malware detected |
| 1117 | Malware blocked |
| 5007 | Defender settings changed |

### Sysmon

| Sysmon ID | Meaning |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 22 | DNS query |

---

## MITRE ATT&CK Mapping

| Event ID | MITRE Technique |
|---|---|
| 4625 | T1110 — Brute Force |
| 4688 | T1059 — Command Execution |
| 4698 | T1053 — Scheduled Task |
| 1102 | T1070 — Indicator Removal |

---

Reference:
https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4733#fields
