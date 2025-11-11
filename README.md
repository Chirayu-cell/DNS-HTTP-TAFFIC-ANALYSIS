# 🌐 DNS & HTTP Traffic Analysis Using Splunk SIEM 🚀

## 📖 Overview
This project demonstrates in-depth **DNS and HTTP traffic analysis** using **Splunk SIEM**, simulating enterprise-grade visibility into network events for anomaly and threat detection. The goal: detect suspicious DNS lookups, HTTP anomalies, and indicators of potential **Command-and-Control (C2)** communication.

The full report is in [`./reports/DNS & HTTP Traffic Analysis Using Splunk SIEM.pdf`](./reports/DNS%20&%20HTTP%20Traffic%20Analysis%20Using%20Splunk%20SIEM.pdf).

**Author:** Chirayu Paliwal  
**Date:** 2025-11-11

---

## 🎯 Objectives
- Monitor and analyze **DNS** and **HTTP** traffic for suspicious activity.  
- Correlate events through Splunk for enhanced visibility.  
- Enrich data with **Threat Intelligence feeds**.  
- Build **real-time dashboards and alerts** for proactive detection.

---

## 🧩 Lab Setup
| Component | Description |
|------------|-------------|
| 🧠 **Splunk Enterprise (SIEM)** | Installed on Ubuntu VM, indexing DNS & HTTP logs |
| 🧾 **Wireshark** | Used for packet capture and verification |
| 💻 **Windows 10 Client** | Generates user traffic for testing |
| 🌐 **Kali Linux** | Used to simulate suspicious and normal HTTP/DNS traffic |
| 🔗 **Threat Feeds** | Integrated via CSV lookup and REST API for domain reputation |

Network topology (simplified):

```
[Windows10 Client] <---> [Ubuntu (Splunk)] <---> [Kali Linux Attacker]
        |                       |
      DNS/HTTP Logs         Threat Feeds
```

---

## ⚙️ Methodology

1. **Data Collection & Ingestion**
   - Captured DNS and HTTP logs using Wireshark and simulated test traffic.  
   - Ingested logs into Splunk via **Universal Forwarder** and indexed as `dns` and `http`.  

2. **DNS Analysis**
   - Queried domains and flagged failed resolutions or suspicious lookups.  
   - Correlated domains with threat intelligence feeds for reputation checks.  

3. **HTTP Analysis**
   - Analyzed HTTP methods, response codes, and user agents.  
   - Detected brute-force attempts, data exfiltration, and unusual headers.  

4. **Splunk SIEM Configuration**
   - Built correlation searches linking DNS and HTTP anomalies.  
   - Created dashboards for visual insight into active domains, top clients, and anomalies.  
   - Configured alerts for potential **C2 beaconing** and **suspicious traffic patterns**.

---

## 🧠 Sample Splunk Search Queries

**DNS Suspicious Lookup Detection**
```spl
index=dns sourcetype=dns_logs
| stats count by query, src_ip
| lookup threatintel_domains domain AS query OUTPUT severity, threat_type
| where severity="high" OR threat_type="malware"
```

**HTTP Anomalous Activity Detection**
```spl
index=http sourcetype=http_logs
| stats count by uri_path, user_agent, src_ip
| where like(user_agent, "%curl%") OR like(user_agent, "%python%")
| sort -count
```

**Failed DNS Resolution Trend**
```spl
index=dns sourcetype=dns_logs
| timechart count(eval(response_code="NXDOMAIN")) span=1h by src_ip
```

---

## 📊 Key Findings
| Category | Finding |
|-----------|----------|
| ⚠️ Suspicious DNS Queries | Multiple requests to domains with poor reputation. |
| 🚫 Failed Resolutions | NXDOMAIN spikes from single source hosts. |
| 🌐 Unusual HTTP Activity | Repeated login failures, rare user-agents, data exfil attempts. |
| 🧩 Threat Correlation | Domains confirmed malicious via external feed enrichment. |

---

## 📈 Dashboards Created
- **DNS Activity Overview** – Top domains, NXDOMAIN trends, client analysis.  
- **HTTP Request Insight** – Status codes, suspicious methods, anomalies.  
- **C2 Detection Board** – Persistent beaconing, rare domains, correlation view.  

*(See `./dashboards/dns-http-overview.json` for export.)*

---

## ✅ Results & Impact
- Strengthened detection of **DNS tunneling**, **C2**, and **HTTP exfiltration** behavior.  
- Built operational knowledge of **Splunk SPL**, **lookups**, and **real-time correlation**.  
- Developed a blueprint for future integrations (Suricata, Wazuh, or ELK).  

---

## 🧾 Repository Structure
```
dns-http-splunk-lab/
├── README.md
├── configs/
│   ├── inputs.conf
│   └── props.conf
├── queries/
│   ├── dns-anomaly.spl
│   ├── http-anomaly.spl
│   └── c2-detection.spl
├── dashboards/
│   └── dns-http-overview.json
├── docs/
│   └── enrichment-methods.md
└── reports/
    └── DNS & HTTP Traffic Analysis Using Splunk SIEM.pdf
```

---

## ⚖️ Ethics & Note
All analysis was performed on a **closed, isolated lab environment**. No live data or external systems were affected.

---

## 📜 License
MIT License  
© 2025 Chirayu Paliwal

