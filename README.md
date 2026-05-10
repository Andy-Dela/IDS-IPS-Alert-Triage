# IDS/IPS Alert Triage

**Analyst:** Andy Dela Quarshie Wright  
**Role:** SOC Level 1 Analyst  
**Tool:** Brim (Zui)  
**PCAP File:** Zone2.pcap  
**Timeframe:** Jun 03, 2020 22:47:40 — Jun 03, 2020 23:33:53  

---

## Overview

Alert triage exercise analysing IDS/IPS alerts from Zone2.pcap using Brim. Identified and investigated three alert categories — Network Trojan detection, Corporate Privacy Violation, and suspicious SSL/TLS traffic. Cross-referenced attacker IPs on VirusTotal to confirm malicious infrastructure and classify alerts as true or false positives.

---

## Incident Summary

| Field | Detail |
|-------|--------|
| PCAP file | Zone2.pcap (64.4 KB, 46 min capture) |
| Victim host | 10.6.3.102 |
| Attacker IP 1 | 185.118.164.8 port 80 |
| Attacker IP 2 | 64.225.65.166 |
| Attacker IP 3 | 142.93.211.176 port 443 |
| Alert 1 | ET MALWARE Likely Evil EXE download — Severity 1 |
| Alert 2 | ET POLICY PE EXE or DLL — Corporate Privacy Violation |
| Alert 3 | ET POLICY OpenSSL Demo CA — Suspicious TLS |
| Verdict | True Positive — confirmed malicious infrastructure |

---

## Alert 1 — Network Trojan Detected

### Alert Overview

![Network Trojan Alert](screenshots/01_network_trojan_alert.png)

**Query used:**
```
"A Network Trojan was detected"
```

**Alert details:**
- Timestamp: 2020-06-03T22:47:42.450
- Source IP: 185.118.164.8 port 80
- Destination: 10.6.3.102 port 49517
- Protocol: TCP / HTTP
- Alert signature: ET MALWARE Likely Evil EXE download
- Alert category: A Network Trojan was detected
- Severity: 1 (Critical)
- Action: Allowed

---

### Alert Detail — Malware EXE Download

![Alert detail malware EXE](screenshots/02_alert_detail_malware_exe.png)

Full log detail confirming the alert fields — source 185.118.164.8 on port 80 delivering a suspected malicious executable to the internal host 10.6.3.102. Alert severity 1, signature ID 2,022,053, action allowed — meaning the IDS detected but did not block the download.

**Classification: True Positive**

---

## Alert 2 — Corporate Privacy Violation

![Corporate Privacy Violation](screenshots/03_corporate_privacy_violation.png)

**Query used:**
```
"Potential Corporate Privacy Violation"
```

**Alert details:**
- Timestamp: 2020-06-03T22:47:42.450
- Source IP: 185.118.164.8 port 80
- Destination: 10.6.3.102 port 49517
- Alert signature: ET POLICY PE EXE or DLL
- Severity: 1

Same source IP as Alert 1 — 185.118.164.8 delivered a PE executable (EXE or DLL) over HTTP to the internal host. This policy violation confirms the malicious download was a Windows executable file.

**Classification: True Positive**

---

## Threat Intelligence — VirusTotal

![VirusTotal 64.225.65.166](screenshots/04_virustotal_64_225_65_166.png)

Cross-referenced attacker IP 64.225.65.166 on VirusTotal.

**Key passive DNS findings:**

| Date | Detections | Domain |
|------|-----------|--------|
| 2020-06-04 | 11/93 | safebank.top |
| 2020-06-04 | 10/93 | tocsicambar.xyz |
| 2020-06-04 | 2/93 | ulcertification.xyz |

- ASN: DigitalOcean (AS14061)
- Location: Netherlands

Multiple malicious domains resolved from this IP on the same date as the pcap capture — confirms this is attacker-controlled infrastructure.

**Classification: Confirmed malicious — True Positive**

---

## Alert 3 — Suspicious SSL/TLS Traffic

![SSL TLS 142.93.211.176](screenshots/05_ssl_tls_142_93_211_176.png)

**Query used:**
```
142.93.211.176
```

**Key findings:**
- Alert: ET POLICY OpenSSL Demo CA — Internet Widgits Pty — Severity 3
- Domain resolved: 2partscow.top
- TLS version: TLSv1.2 — ECDHE_RSA_WITH_AES_256_GCM_SHA384
- Certificate issuer: OpenSSL Demo CA (not a legitimate CA — red flag)
- Notice: SSL::Invalid_Server_Certificate

The use of a self-signed OpenSSL Demo CA certificate is a strong indicator of malicious infrastructure. Legitimate HTTPS services use certificates from trusted CAs. The domain 2partscow.top combined with an invalid certificate confirms suspicious activity.

**Classification: True Positive — Suspicious C2 or malware traffic**

---

## Triage Summary

| Alert | Source IP | Signature | Severity | Verdict |
|-------|-----------|-----------|----------|---------|
| Network Trojan | 185.118.164.8 | ET MALWARE Likely Evil EXE download | 1 | True Positive |
| Privacy Violation | 185.118.164.8 | ET POLICY PE EXE or DLL | 1 | True Positive |
| Suspicious TLS | 142.93.211.176 | ET POLICY OpenSSL Demo CA | 3 | True Positive |

---

## Analyst Response

1. Block 185.118.164.8 at perimeter firewall — confirmed malware delivery server
2. Block 64.225.65.166 — confirmed malicious infrastructure (safebank.top, tocsicambar.xyz)
3. Block 142.93.211.176 — suspicious TLS with invalid certificate and malicious domain
4. Isolate 10.6.3.102 — victim host received malware download — assume compromised
5. Check if EXE was executed on 10.6.3.102 — review process creation logs
6. Submit all IPs and domains to threat intelligence platform
7. Escalate to Tier 2 — malware download with allowed action means payload may have executed

---

## IOCs

| Type | Value |
|------|-------|
| Victim host | 10.6.3.102 |
| Attacker IP 1 | 185.118.164.8 (malware delivery) |
| Attacker IP 2 | 64.225.65.166 (DigitalOcean — malicious domains) |
| Attacker IP 3 | 142.93.211.176 (suspicious TLS/C2) |
| Malicious domain 1 | safebank.top (11/93 detections) |
| Malicious domain 2 | tocsicambar.xyz (10/93 detections) |
| Malicious domain 3 | ulcertification.xyz (2/93 detections) |
| Malicious domain 4 | 2partscow.top (invalid cert) |
| Alert signature 1 | ET MALWARE Likely Evil EXE download (SID 2022053) |
| Alert signature 2 | ET POLICY PE EXE or DLL |
| Alert signature 3 | ET POLICY OpenSSL Demo CA |

---

## MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|-----|-------------|
| Drive-by Compromise | T1189 | EXE delivered via HTTP to internal host |
| Ingress Tool Transfer | T1105 | Malicious PE downloaded from 185.118.164.8 |
| Command and Control | T1071.001 | Suspicious HTTPS traffic to 142.93.211.176 |
| Encrypted Channel | T1573 | TLS with invalid self-signed certificate |

---

## Certifications

- CompTIA Security+
- TryHackMe SOC Level 1
- Google Cybersecurity Professional Certificate
