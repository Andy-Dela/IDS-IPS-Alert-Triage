# IDS-IPS-Alert-Triage

<h2>Project Overview</h2>
<p>This project simulates  triaging an IDS/IPS alert. The investigation involves analyzing a PCAP file to confirm if an alert for a "Network Trojan" and "Potential Corporate Privacy Violation" is a True Positive. By utilizing Brim for flow analysis, Network Miner for artifact extraction, and Wireshark for deep packet inspection, I successfully identified a multi-stage malware infection involving several malicious domains and suspicious file transfers.</p> </br>

<h2>Technical Skills Demonstrated</h2>
<p>
<b>Alert Validation:</b> Determining True Positives (TP) from IDS alerts.

<b>Flow Analysis (Brim):</b> Using Zeek logs and Suricata alerts to identify initial spikes in malicious traffic.

<b>Artifact Extraction:</b> Recovering files and credentials from network traffic using Network Miner.

<b>Threat Intelligence:</b> Leveraging VirusTotal to verify malicious IP addresses and domains.
 </p> </br>

<h2>Investigation Walktrough</h2>
<p>
  <h3> Initial Alert Triage (Brim)</h3>
Trigger: A alert signature for "A Network Trojan Was Detected."
  
<img src="https://i.imgur.com/L3m3Wx3.png" height="80%" width="80%" alt="Investigation Walkthrough"/>

Observation: Multiple connections to suspicious IP addresses were identified.

Discovery: Found two specific IPs flagged as "Not Suspicious" by standard filters but confirmed as malicious through manual lookup.

Identified 185.118.164.8 as the trigger for both alerts.
  <img src="https://i.imgur.com/LyXzLYs.png" height="80%" width="80%" alt="Investigation Walkthrough"/>
  
  AND
  
   <img src="https://i.imgur.com/sqC9mh0.png" height="80%" width="80%" alt="Investigation Walkthrough"/>

   <h3> Identifying Malicious Domains (VirusTotal)</h3>

   I pivoted to VirusTotal to investigate the external IPs found in the Not Suspicious Traffic.

IP 1: Identified 3 malicious domains: safebanktest[.]top, tocsicambar[.]xyz, and ulcertification[.]xyz.

<img src="https://i.imgur.com/kMCNYgj.png" height="80%" width="80%" alt="Investigation Walkthrough"/>

IP 2: Identified the domain 2partscow[.]top.
     <img src="https://i.imgur.com/LOl50GT.png" height="80%" width="80%" alt="Investigation Walkthrough"/>
 </p>
