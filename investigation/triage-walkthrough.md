# IDS/IPS Alert Triage — Investigation Walkthrough

**Analyst:** Andy Dela Quarshie Wright  
**Tool:** Brim (Zui)  
**PCAP:** Zone2.pcap  

---

## Tool Setup

**Brim (Zui)** was used to load and query Zone2.pcap. Brim converts pcap files into structured log data using Zeek, allowing analysts to run queries against network events, alerts, DNS, SSL, and connection data.

**File loaded:** Zone2.pcap — 64.4 KB — 46 minute capture window  
**Timeframe:** Jun 03, 2020 22:47:40 — Jun 03, 2020 23:33:53

---

## Step 1 — Identify All Alerts

**Query:**
```
event_type=="alert"
```

This surfaces all IDS alerts in the pcap. From here alerts are reviewed by severity, signature, and category to prioritise triage.

---

## Step 2 — Investigate Network Trojan Alert

**Query:**
```
"A Network Trojan was detected"
```

**Finding:** One alert returned — severity 1 (critical):
- Source: 185.118.164.8:80 → Destination: 10.6.3.102:49517
- Signature: ET MALWARE Likely Evil EXE download
- Protocol: HTTP
- Action: Allowed — IDS detected but did not block

Clicked into the alert detail to inspect all fields. Confirmed the alert is a true positive — source IP on port 80 delivering a suspected Windows executable over unencrypted HTTP.

---

## Step 3 — Investigate Corporate Privacy Violation

**Query:**
```
"Potential Corporate Privacy Violation"
```

**Finding:** Same source IP 185.118.164.8:80 — same timestamp:
- Signature: ET POLICY PE EXE or DLL
- This policy alert fires when a PE (Portable Executable) file is downloaded over HTTP
- Confirms the malware download from Step 2 was a Windows EXE or DLL file

Both alerts from the same connection — the attacker delivered a Windows executable to the victim over plain HTTP.

---

## Step 4 — Threat Intelligence on Attacker IP

Cross-referenced 64.225.65.166 on VirusTotal → Relations tab → Passive DNS:

- safebank.top — 11/93 detections on 2020-06-04
- tocsicambar.xyz — 10/93 detections on 2020-06-04
- ulcertification.xyz — 2/93 detections on 2020-06-04

All three domains resolved from this IP on the same day as the pcap capture — confirms attacker-controlled infrastructure. ASN: DigitalOcean Netherlands.

---

## Step 5 — Investigate Suspicious SSL/TLS Traffic

**Query:**
```
142.93.211.176
```

**Finding:** Multiple event types returned for this IP:
- **alert:** ET POLICY OpenSSL Demo CA — Severity 3
- **notice:** SSL::Invalid_Server_Certificate
- **ssl:** TLSv1.2 — ECDHE_RSA_WITH_AES_256_GCM_SHA384
- **dns:** 2partscow.top resolved (1 detection on VirusTotal)

The use of an OpenSSL Demo CA self-signed certificate is a red flag — legitimate services use certificates from trusted CAs. Combined with the suspicious domain 2partscow.top, this traffic is classified as suspicious C2 or malware communication.

---

## Triage Decisions

| Alert | Classification | Reason |
|-------|---------------|--------|
| ET MALWARE Likely Evil EXE | True Positive | Confirmed malware delivery over HTTP |
| ET POLICY PE EXE or DLL | True Positive | Confirms PE file downloaded |
| ET POLICY OpenSSL Demo CA | True Positive | Invalid cert + suspicious domain |

All three alerts classified as True Positives. No false positives identified in this exercise.

---

## Key Takeaways

- IDS action was "allowed" on the malware download — the IPS was not configured to block
- Brim's structured query interface allows rapid pivoting between alert types, DNS, SSL, and connection data
- VirusTotal passive DNS is a fast way to confirm malicious infrastructure from IP addresses
- Self-signed certificates from OpenSSL Demo CA are a reliable indicator of attacker infrastructure
