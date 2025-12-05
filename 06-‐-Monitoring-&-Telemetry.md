# EvoSec-Lab Monitoring & Telemetry

---

## 👁️ Overview

Monitoring and telemetry are **core to EvoSec-Lab's security and operational integrity**, providing real-time visibility across:

- Virtual machines  
- Network flows  
- Storage systems  
- Security events  

This allows **proactive detection**, **dynamic orchestration**, and **historical analysis**.

---

## 🛠️ Key Monitoring Components

| Component | Role | Notes |
|-----------|------|------|
| **SELKS + Suricata IDS/IPS** | Intrusion detection & prevention | Deployed on SOC console; captures and analyzes network threats |
| **Prometheus** | Metrics collection | Collects performance and resource utilization metrics from VMs, switches, and storage |
| **Grafana** | Visualization & dashboards | Real-time dashboards for compute, network, and security status |
| **ELK Stack (Elastic, Logstash, Kibana)** | Log aggregation & analysis | Centralizes logs from VMs, firewalls, honeypots, and LLM agent |
| **Nagios / Zabbix** | Host & service monitoring | Tracks uptime, latency, and service health |
| **LLM Agent** | Event correlation & orchestration | Acts on anomaly detection, automating VLAN shifts and honeypot activation |

---

## 📊 Metrics Tracked

- **Compute Metrics**: CPU, memory, storage I/O, VM uptime  
- **Network Metrics**: Bandwidth, packet loss, VLAN traffic, firewall logs  
- **Security Metrics**: IDS alerts, honeypot interactions, tar pit activity  
- **Automation Metrics**: LLM trigger events, VLAN changes, remediation actions  

---

## 🔄 Data Flow & Telemetry Pipeline

1. **Data Collection**  
   - Logs and metrics collected from hypervisors, VMs, storage arrays, switches, and firewalls  
2. **Aggregation & Analysis**  
   - ELK stack centralizes logs  
   - Prometheus collects structured metrics  
3. **Visualization**  
   - Grafana dashboards display real-time system health  
4. **Automated Response**  
   - LLM agent receives telemetry and triggers VLAN shifts, honeypot activation, or alerts  
5. **Historical Storage**  
   - Logs and metrics are retained for trend analysis, forensics, and research purposes

---

## 🔒 Security & SOC Integration

- **IDS / IPS Feeds**: All suspicious activity is captured by Suricata and forwarded to SOC  
- **Honeypot / Tar Pit Traffic**: Provides insight into attacker behavior without risking production workloads  
- **LLM Alerts**: Real-time anomaly detection drives automated remediation  
- **Zero-Trust Compliance**: Telemetry ensures adherence to network segmentation policies

---

## ✅ Benefits

- **Proactive Threat Detection**: Early identification of attacks or anomalies  
- **Visibility & Accountability**: Full traceability across all trust zones  
- **Automation Feedback**: LLM orchestration informed by real-time metrics  
- **Research Insights**: Collected data supports experiments, analysis, and portfolio demonstrations

---

## 📌 Notes

- Dashboards, alerts, and logs are version-controlled and can be exported for presentations or documentation.  
- Telemetry architecture is modular and scalable, supporting additional VMs, VLANs, or storage expansions.
