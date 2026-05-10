# IOCs — IDS/IPS Alert Triage

**Extracted by:** Andy Dela Quarshie Wright  
**Source:** Zone2.pcap — Brim analysis  

---

## Network IOCs

| Type | Value | Detail |
|------|-------|--------|
| Victim host | 10.6.3.102 | Internal host — received malware download |
| Attacker IP 1 | 185.118.164.8 | Malware delivery server — port 80 |
| Attacker IP 2 | 64.225.65.166 | DigitalOcean NL — malicious domains |
| Attacker IP 3 | 142.93.211.176 | Suspicious TLS/C2 — port 443 |

---

## Domain IOCs

| Domain | Detections | Resolved IP | Date |
|--------|-----------|-------------|------|
| safebank.top | 11/93 | 64.225.65.166 | 2020-06-04 |
| tocsicambar.xyz | 10/93 | 64.225.65.166 | 2020-06-04 |
| ulcertification.xyz | 2/93 | 64.225.65.166 | 2020-06-04 |
| 2partscow.top | 1/93 | 142.93.211.176 | 2020-06-03 |

---

## Alert IOCs

| Signature | SID | Category | Severity |
|-----------|-----|----------|----------|
| ET MALWARE Likely Evil EXE download | 2022053 | A Network Trojan was detected | 1 |
| ET POLICY PE EXE or DLL | — | Potential Corporate Privacy Violation | 1 |
| ET POLICY OpenSSL Demo CA | — | Potentially Bad Traffic | 3 |

---

## SSL IOCs

| Field | Value |
|-------|-------|
| Suspicious IP | 142.93.211.176 |
| Domain | 2partscow.top |
| Certificate issuer | OpenSSL Demo CA — Internet Widgits Pty |
| TLS version | TLSv1.2 |
| Notice | SSL::Invalid_Server_Certificate |

---

## MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|-----|-------------|
| Drive-by Compromise | T1189 | EXE delivered via HTTP to internal host |
| Ingress Tool Transfer | T1105 | Malicious PE downloaded from 185.118.164.8 |
| Command and Control | T1071.001 | Suspicious HTTPS traffic to 142.93.211.176 |
| Encrypted Channel | T1573 | TLS with invalid self-signed certificate |
