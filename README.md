![Awesome Security Operations (SecOps / SIEM)](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img align="right" alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Security-Operations-Secops-SIEM

## 🚀 Top Security Operations (SecOps / SIEM) Ecosystem



**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on SIEM, XDR/EDR Telemetry, Security Data Lakes, Detection-as-Code (Sigma), Network IDS/NSM & Open-Source SOAR*  

**Last updated: December 2026**



This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security Operations (SecOps / SIEM)**. These systems collect, normalize, index, and correlate security logs and endpoint/network telemetry in real time—enabling threat detection, MITRE ATT&CK alerting, incident investigation, compliance auditing, and automated SOAR response.



**Examples** include Oracle Security Operations Center, Splunk Enterprise Security, Microsoft Sentinel, CrowdStrike Falcon LogScale, Palo Alto Cortex XSIAM, Google SecOps (Chronicle), Exabeam, Datadog Cloud SIEM, Sumo Logic Cloud SIEM, and Panther (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for unified open-source SIEM/XDR suites, high-speed columnar security data lakes, Detection-as-Code rule engines (Sigma/YARA), network intrusion & metadata sensors (Suricata/Zeek), and open-source SOAR/case management platforms — ideal for SOC analysts, detection engineers, blue teams, and security architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Security Operations (SecOps) and SIEM market is estimated at **$6B–$10B+ annually** (with broader SecOps/XDR/SOAR suites exceeding **$20B+**) and is growing rapidly due to cloud migration, AI-driven threat detection, and compliance mandates. The sector is **moderately fragmented**, featuring a mix of dominant hyperscale/enterprise platforms (Microsoft, Google, Cisco/Splunk, Palo Alto Networks, CrowdStrike) alongside specialized, fast-growing cloud-native and open-source challengers.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Sentinel](https://microsoft.com)** | Cloud-native SIEM and SOAR solution built on Azure offering AI-assisted threat analytics, Microsoft Defender XDR integration, and hundreds of data connectors. | Pay-As-You-Go starting at ~$4.30/GB ingested (varies by region; commitment tiers available). | **31-day free trial**: First 10 GB/day of Analytics logs free (up to 20 workspaces per Azure tenant). | ~$245B+ annual revenue (~$3T+ market cap) |
| **[Google SecOps (formerly Chronicle SIEM & SOAR)](https://google.com)** | Petabyte-scale cloud-native SecOps suite combining YARA-L detection rules, Mandiant threat intelligence, VirusTotal enrichment, and automated SOAR playbooks. | Enterprise-quoted prepaid data credit tiers (Standard, Enterprise, Enterprise Plus); typically $100K+/yr. | **No self-service SIEM free tier**; partner-led PoC trials & free Chronicle SOAR Community Edition. | ~$350B+ annual revenue (~$2T+ market cap) |
| **[Oracle Cloud Infrastructure (OCI) Security Operations & Cloud Guard](https://oracle.com)** | Cloud-native security posture, threat detection, and SOC monitoring suite uniting centralized log analytics, automated remediation responders, and compliance auditing. | Core Cloud Guard is **$0/mo (100% Free)**; Instance Security Standard is $0/node/hr (Enterprise paid per node/hr). | **Free forever**: Unlimited core Cloud Guard & 950,000 free ad-hoc Instance Security queries/month. | ~$53B+ annual revenue (~$400B+ market cap) |
| **[Splunk Enterprise Security (Cisco)](https://splunk.com)** | Industry-standard enterprise SIEM and SOC platform delivering risk-based alerting, threat intelligence correlation, SPL threat hunting, and SOAR integration. | Core Splunk Enterprise starts at **~$2,277/yr** (1 GB/day) + ES add-on (typically ~2x base license). | **60-day trial** (Splunk Enterprise, 500 MB/day) or **15-day trial** (Splunk Cloud, 5 GB/day); ES requires sales-issued 30/90-day license. | ~$54B+ annual revenue (~$230B+ Cisco market cap; Splunk acquired for $28B) |
| **[Palo Alto Networks Cortex XSIAM](https://paloaltonetworks.com)** | AI-driven autonomous Security Operations platform converging SIEM, SOAR, ASM, and XDR into a unified data lake and automated incident response engine. | Custom enterprise quote starting at **100 GB/day** analytics tier minimum (typically $100K+/yr). | **No self-service free trial**; requires sales-coordinated Proof of Concept (PoC) or guided Demo 'n' Dash. | ~$8B+ annual revenue (~$110B+ market cap) |
| **[CrowdStrike Falcon LogScale & Next-Gen SIEM](https://crowdstrike.com)** | High-speed, index-free log management and Next-Gen SIEM uniting Falcon EDR telemetry with third-party security logs for sub-second threat hunting. | Native Falcon EDR/XDR telemetry is **$0**; 3rd-party log ingestion starts via custom GB/day & retention commits. | **15-day free trial** (no credit card); **10 GB/day free tier** (7-day retention) for existing Falcon/XDR customers. | ~$3.9B+ annual revenue (~$80B+ market cap) |
| **[Datadog Cloud SIEM](https://datadoghq.com)** | Real-time cloud security monitoring solution analyzing operational and security logs on the fly with out-of-the-box MITRE ATT&CK detection rules. | **$5.00 per 1M analyzed events/mo** (annual) + $0.10/GB log ingestion + $15/host/mo (Infra Pro). | **14-day free trial** for Cloud SIEM; **Free forever tier** supports up to 5 hosts (1-day metric retention). | ~$2.6B+ annual revenue (~$45B+ market cap) |
| **[Exabeam](https://exabeam.com)** | AI-driven SecOps and User and Entity Behavior Analytics (UEBA) platform automating timeline reconstruction, insider threat detection, and TDIR workflows. | Enterprise packages (New-Scale Fusion/SIEM) start at **~$75,000/yr** based on GB/day ingestion. | **No self-service free trial**; offers **30-to-60 day Proof of Value (POV)** via sales/partners. | ~$2.4B valuation (private; merged with LogRhythm) |
| **[Sumo Logic Cloud SIEM](https://sumologic.com)** | Cloud-native SIEM offering automated alert triage, entity correlation, compliance reporting, and multi-cloud log analytics. | Consumption/Cloud Flex Credit model; lower-tier packages available up to ~$25,000/yr via credit card. | **30-day full-access free trial** (ingest own data) or **14-day sandbox trial** (preloaded sample data). | ~$1.7B acquisition valuation (private; Francisco Partners) |
| **[Panther](https://panther.com)** | Cloud-scale, Detection-as-Code SIEM built for security engineering teams using Python rules, Snowflake/data-lake storage, and CI/CD Git workflows. | Starts at **$50,000/yr** (AWS Marketplace baseline for 1 TB/mo ingestion & 1-year retention). | **No self-service free trial**; requires sales-led Proof of Concept (PoC) or custom demo. | ~$1.4B valuation (private; Series B) |



## Open-Source GitHub Projects



- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  

  Leading unified open-source XDR and SIEM platform providing endpoint agents, log data analysis, file integrity monitoring (FIM), vulnerability detection, and active response.



- **[Elastic Security (`elastic/kibana` & `elastic/detection-rules`)](https://github.com)**  

  Open-source SIEM, endpoint security, and threat hunting suite backed by Elasticsearch with thousands of community-maintained MITRE ATT&CK detection rules.



- **[OpenSearch Security Analytics (`opensearch-project/security-analytics`)](https://github.com)**  

  Apache 2.0 open-source SIEM solution built into OpenSearch featuring native Sigma rule ingestion, correlation engines, threat intelligence feeds, and alerting.



- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com)**  

  Scalable open-source log management and SIEM foundation offering high-speed ingestion pipelines, structured parsing, dashboards, and threshold alerting.



- **[SigNoz (`SigNoz/signoz`) & OpenObserve (`openobserve/openobserve`)](https://github.com)**  

  High-performance, Rust/ClickHouse-backed open-source observability and log analytics engines increasingly adopted as petabyte-scale security data lakes.



- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  

  Blazing-fast open-source columnar OLAP database widely deployed as the storage and SQL query backbone for modern high-volume open-source security data lakes.



- **[Matano (`matanolabs/matano`)](https://github.com)**  

  Open-source cloud-native Security Lake platform for AWS (Panther alternative) ingesting logs into Apache Iceberg tables with Python Detection-as-Code rules.



- **[Sigma (`SigmaHQ/sigma`)](https://github.com)**  

  Generic, vendor-agnostic open-source signature format and rule repository enabling detection engineers to write portable SIEM detections compiled to any backend.



- **[Suricata (`OISF/suricata`)](https://github.com)**  

  High-performance, multi-threaded open-source Network IDS, IPS, and Network Security Monitoring (NSM) engine inspecting live traffic with Emerging Threats rules.



- **[Zeek (`zeek/zeek`)](https://github.com)**  

  Industry-standard open-source network security monitor generating rich, structured protocol logs (DNS, HTTP, TLS/JA4, SMB, Kerberos) for deep SOC threat hunting.



- **[Malcolm (`idaholab/Malcolm`)](https://github.com)**  

  Powerful, easily deployable open-source network traffic analysis suite uniting Arkime full-packet capture, Zeek, Suricata, and OpenSearch dashboards.



- **[Arkime (`arkime/arkime`)](https://github.com)**  

  Large-scale, open-source indexed packet capture (PCAP) and session search tool enabling SOC analysts to inspect raw network payloads alongside SIEM alerts.



- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  

  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) tool using VQL queries to hunt across thousands of hosts in real time.



- **[osquery (`osquery/osquery`)](https://github.com)**  

  SQL-powered operating system instrumentation framework exposing Linux, Windows, and macOS endpoint telemetry as relational tables for continuous SOC monitoring.



- **[Fleet (`fleetdm/fleet`)](https://github.com)**  

  Open-source osquery fleet manager providing centralized policy enforcement, vulnerability tracking, and real-time log streaming to SIEM data lakes.



- **[TheHive (`TheHive-Project/TheHive`)](https://github.com)**  

  Scalable, open-source Security Incident Response Platform (SIRP) enabling SOC teams to triage SIEM alerts, track observables, and collaborate on investigations.



- **[Shuffle (`Shuffle/Shuffle`)](https://github.com)**  

  Open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEM alerts, EDR agents, threat intel APIs, and ticketing systems visually.



- **[Keep (`keephq/keep`)](https://github.com)**  

  Open-source alert management and AIOps platform acting as a unified console to deduplicate, correlate, and route alerts across security and observability tools.



- **[Vector (`vectordotdev/vector`) & Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  

  Ultra-fast, lightweight open-source telemetry pipelines written in Rust/C for collecting, scrubbing PII, normalizing (OCSF), and routing security logs to SIEMs.



- **[MISP (`MISP/MISP`) & OpenCTI (`OpenCTI-Platform/opencti`)](https://github.com)**  

  Leading open-source Threat Intelligence Platforms feeding curated STIX/TAXII Indicators of Compromise (IOCs) directly into SIEM correlation engines.



### Additional Strong Open-Source Options



- **[Falco (`falcosecurity/falco`)](https://github.com)** for CNCF cloud-native runtime security detecting anomalous Linux syscalls and Kubernetes container behavior in real time.

- **[Tetragon (`cilium/tetragon`)](https://github.com)** for eBPF-based security observability and real-time kernel-level policy enforcement in Kubernetes environments.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)** for collaborative open-source log-based intrusion detection and automated bouncer remediation across servers and proxies.

- **[MITRE Caldera (`mitre/caldera`)](https://github.com)** for automated adversary emulation to continuously test and validate SIEM detection coverage against MITRE ATT&CK TTPs.
