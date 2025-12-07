# EvoSec-Lab Architecture Overview

---

## 1. Introduction

Cybersecurity experimentation is becoming increasingly vital as enterprise networks grow more complex and are exposed to continually evolving threats. To address the requirements of contemporary research and operational testing, experimental environments must accurately emulate enterprise systems—capturing both the technical structure and intricate operational constraints, segmented trust zones, and layered security protocols characteristic of real-world deployments. Such fidelity is crucial for generating actionable insights that can guide defensive strategies and inform policy decisions.

Despite the growing number of conventional cybersecurity laboratories, several critical limitations persist:

1. **Static and Limited Configurations:** Traditional testbeds typically utilize fixed network configurations and static workloads, which fail to replicate the dynamic nature and unpredictability inherent in enterprise settings. This shortfall constrains the modelling of adaptive attack methods and evolving defense mechanisms, ultimately hindering the development and assessment of robust security technologies.

2. **Limited Observability:** Data acquisition within legacy labs often remains fragmented or insufficient. The absence of comprehensive telemetry reduces analytical rigor, impairs reproducibility, and undermines the reliability of conclusions regarding attack vectors or defensive effectiveness.

3. **Manual Operations:** Dependence on manual orchestration and interventions slows the pace of experimentation, limiting the ability to evaluate real-time adaptive responses or to automate defense strategies. As a result, the divide between academic experimentation and practical implementation broadens.

To overcome these challenges, EvoSec-Lab was developed as an advanced platform designed to transcend the shortcomings of traditional testbeds. By providing a multi-layered, dynamically orchestrated, and fully observable research environment, EvoSec-Lab enables researchers and practitioners to conduct experiments that emulate the realities of large-scale enterprise systems.

EvoSec-Lab supports diverse experimental objectives, including:

- **Threat Simulation and Behavioural Analysis:** The platform facilitates the deployment of multi-stage attacks within controlled environments, offering granular visibility into adversary techniques, lateral movements, and defensive responses. Comprehensive behavioural data collection supports advanced analytics and the design of novel detection methods.

- **Defence Evaluation:** Users can assess artificial intelligence and machine learning models, as well as policy engines, for their effectiveness in detecting, responding to, and adapting to emerging threats in real time. The lab measures detection latency, accuracy, and automated response efficiency to support the advancement of intelligent cybersecurity solutions.

- **Operational Impact Studies:** EvoSec-Lab provides capabilities such as real-time VLAN reassignment, virtual machine migration, and dynamic workload isolation, enabling evaluation of security measures' operational effectiveness and resilience under authentic conditions.

- **Reproducible Experiments:** Enhanced telemetry, event correlation, and policy enforcement ensure consistent experiment repetition, adhering to scientific standards and validating research outcomes.

Through this range of features, EvoSec-Lab narrows the divide between academic research labs and realistic enterprise environments. The platform equips researchers, practitioners, and industry stakeholders with robust tools for high-fidelity simulation, empirical experimentation, and operational benchmarking, thereby fostering innovation and expediting progress in cybersecurity solution development.

---

## 2. Architectural Principles

EvoSec-Lab’s design philosophy is rooted in **multi-layered architecture, high modularity, and operational realism**. Each principle is implemented to address the shortcomings of conventional laboratories and to support empirical research on security mechanisms under enterprise conditions.

### 2.1 Layered Security and Trust Zones

The architecture employs **segmented trust zones** to enforce separation between experimental workloads, sensitive management systems, and monitoring infrastructure. Trust zones replicate enterprise best practices, providing isolation, access control, and observability. Each zone is defined by **function, access privileges, and monitoring intensity**:

- **Management Zone:** Hosts hypervisors, administrative consoles, orchestration software, and out-of-band (OOB) management systems. It is designed to remain isolated and operational under simulated attack scenarios, providing uninterrupted control over VM lifecycles, network configurations, and experiment orchestration.  
- **Core Zone:** Contains storage arrays, core networking switches, and hypervisors. The design mirrors production-grade enterprise cores, including redundant paths, multipath I/O, and resilient storage. Researchers can evaluate the impact of attacks on backbone infrastructure without compromising overall platform integrity.  
- **Lab Zone:** The primary testing environment, hosting active experimental VMs simulating enterprise applications and multi-service architectures. This zone allows for **realistic workflow testing**, dependency modeling, and analysis of attack propagation.  
- **Honeypot Zone:** Contains decoy systems and tar pit services. Its purpose is to **observe and log attacker techniques**, capturing lateral movement patterns and behavioral signatures. Collected telemetry feeds directly into AI/ML models for evaluation and refinement.  
- **DMZ Zone:** Simulates an externally facing network perimeter with firewall and intrusion detection controls. Researchers can conduct penetration testing, evaluate defensive configurations, and observe policy enforcement under realistic external exposure conditions.  
- **Guest Zone:** Provides temporary or limited-access environments for collaborators, interns, or external researchers, ensuring experimental activities do not compromise core systems or violate security policies.

This **zone-centric architecture** ensures containment of compromise, granular visibility into experimental outcomes, and reproducibility of results across experiments.

### 2.2 Dynamic Orchestration and Automation

The **orchestration layer**, powered by the LLM Agent, enables real-time **management of VLANs, VMs, and network policies**. It automates adaptive responses to detected threats and supports high-fidelity simulation of enterprise defensive operations:

- **Automated VM Isolation:** Suspected compromised workloads can be dynamically moved, paused, or isolated to prevent lateral movement and preserve experiment integrity.  
- **Honeypot Activation and Control:** The orchestration layer can engage honeypots or tar pits based on observed behaviors, providing controlled adversary interaction without exposing critical infrastructure.  
- **Workload Migration and Resource Allocation:** Enables VM redistribution for testing resilience, failover, and response under dynamic load conditions.  

By **eliminating static configurations**, this system allows researchers to evaluate **policy effectiveness, AI/ML response latency, and automated containment mechanisms** under near-production conditions.

### 2.3 Observability, Telemetry, and Data Collection

EvoSec-Lab prioritizes **end-to-end visibility**, aggregating telemetry from compute, network, storage, and security components:

- **Compute Metrics:** Captures CPU load, memory usage, I/O patterns, and VM lifecycle events.  
- **Network Metrics:** Monitors VLAN flows, routing, L2/L3 segmentation, and anomalous traffic.  
- **Storage Metrics:** Records latency, throughput, snapshot consistency, and replication events.  
- **Security Metrics:** Collects IDS/IPS alerts, firewall logs, honeypot interactions, and AI/ML inference data.  

This integrated observability enables **quantitative research**, supports reproducibility, and allows empirical evaluation of both attack methods and defensive measures.

### 2.4 Modularity and Scalability

EvoSec-Lab is **modular by design**, allowing for incremental scaling of compute, storage, and network resources. The architecture supports:

- Expansion of VLANs and trust zones to simulate large-scale enterprise operations.  
- Integration of additional hypervisors and storage arrays without interrupting active experiments.  
- Scalable telemetry pipelines capable of capturing high-fidelity events across distributed nodes.  

This flexibility ensures the platform remains relevant for evolving research objectives and complex experimental scenarios.

---

## 3. Physical Infrastructure

EvoSec-Lab’s physical layer combines **enterprise-grade servers, storage arrays, and networking hardware**, creating a robust foundation for experimentation.

| Component | Role | Description |
|-----------|------|-------------|
| Dell R710 | Hypervisor | Hosts lab and honeypot VMs with full virtualization and live migration capabilities. |
| Dual EqualLogic FS7610 + Avid Chassis | Storage | High-speed iSCSI storage with redundancy, snapshots, and replication for VM persistence. |
| Dell X1052P Core Switch | Network | Layer 2/3 switching with VLAN trunking, redundant links, and QoS configuration. |
| Cisco ASA + SonicWall | Firewall | Provides perimeter defense, IDS/IPS logging, and policy enforcement for DMZ simulations. |
| OpenGear CM4148 + KVM | OOB Management | Ensures console access to hypervisors and storage independent of network state. |
| Panasonic Toughbook | SOC / IDS | Runs SELKS + Suricata, centralizes logs, and performs real-time correlation of telemetry data. |

The physical infrastructure reflects **enterprise-class design principles**, including redundancy, fault tolerance, and high-availability connectivity, enabling **realistic operational testing and stress evaluation**.

---

## 4. Virtualization and Workload Layer

The virtualization layer supports **dynamic deployment of experimental VMs** in isolated trust zones:

- **Lab VMs (VLAN 10):** Host simulated enterprise applications and services. This environment supports multi-stage attack emulation, dependency testing, and performance benchmarking.  
- **Honeypot VMs (VLAN 20):** Low-interaction decoy systems that capture attacker behavior for analytical modeling.  
- **Tar Pit VMs (VLAN 30):** Actively slow attacker connections to simulate degraded service conditions, providing insight into adversary adaptation.  
- **LLM Agent VM:** Orchestrates VMs, enforces policies, and coordinates telemetry aggregation in real-time, ensuring dynamic response capabilities and experiment reproducibility.  

Dynamic VLAN assignment and VM orchestration enable researchers to evaluate **automated containment, workload isolation, and adaptive defensive strategies**.

---

## 5. Orchestration and Control Planes

EvoSec-Lab separates functionality into **data, control, and monitoring planes** to maintain operational fidelity and reproducibility:

1. **Data Plane:** Manages real VM and network traffic representing the live experimental environment.  
2. **Control Plane:** Executes orchestration commands, including VLAN reassignment, VM isolation, and policy enforcement derived from AI/ML inference and LLM Agent decisions.  
3. **Monitoring Plane:** Aggregates telemetry, correlates events, and provides dashboards for visualization and evaluation of experiment outcomes.  

This separation ensures **precision in experimentation**, enabling researchers to manipulate, observe, and measure independent variables without cross-layer interference.

---

## 6. Research Metrics and Observability

EvoSec-Lab supports **quantitative evaluation of both attacks and defenses**, collecting high-resolution metrics:

- **Performance Metrics:** CPU/memory utilization, I/O latency, VM migration times.  
- **Security Metrics:** Detection latency, containment efficacy, policy compliance, and incident response accuracy.  
- **Network Metrics:** VLAN throughput, L2/L3 segmentation integrity, and anomaly detection efficacy.  
- **Behavioral Analytics:** Honeypot and tar pit interaction logs for adversary pattern analysis.  

The combination of metrics supports **scientific rigor, reproducibility, and empirical validation of cybersecurity models**.

---

## 7. Research Applications

EvoSec-Lab is designed to facilitate advanced research in multiple domains:

- **Offensive Security Studies:** Multi-stage attack simulation, adversary movement modeling, and malware behavior analysis.  
- **Defensive Mechanism Evaluation:** Assessment of AI/ML detection models, automated containment strategies, and policy engine validation.  
- **Operational Resilience Testing:** VLAN reassignment, workload isolation, and VM migration studies.  
- **Automation and Orchestration Research:** LLM-driven control, event-triggered responses, and autonomous defense evaluation.  

---

## 8. Conclusion

EvoSec-Lab represents a **cutting-edge experimental cybersecurity platform** that integrates layered trust zones, dynamic orchestration, automated control, and comprehensive observability. By bridging the gap between traditional testbeds and operational enterprise environments, it provides researchers with the tools necessary to **conduct reproducible, high-fidelity experiments**, evaluate next-generation security technologies, and derive actionable insights for enterprise deployment.

---

## 9. Diagrams

- **Static SVG:** `/assets/diagram.svg`  
- **Interactive:** [Mermaid Live Editor](https://mermaid.live/) or [MermaidCharts.com](https://mermaidcharts.com/)  
- Diagrams illustrate **trust zones, orchestration flows, telemetry pipelines, and automated response mechanisms**.
