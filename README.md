# Open SOC Vanguard 🛡️

A custom, Linux-centric Security Operations Center (SOC) home lab and detection engineering pipeline built for real-time log ingestion, threat detection, and active threat containment.

![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%2FXDR-0078D7?style=for-the-badge&logo=wazuh&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-Firewall-D94F00?style=for-the-badge&logo=opnsense&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-IDS-ED7D31?style=for-the-badge&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Auditd-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-API%20Reporting-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Active%20Response-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Sigma](https://img.shields.io/badge/Sigma-Detection%20Rules-1F2937?style=for-the-badge&logoColor=white)
---
## Documentation & Reports

* **Technical Architecture:** Detailed data flow and component integration can be found in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).
---

## System Architecture & Key Components

* **Log Aggregation & SIEM:** Wazuh Manager (`192.168.2.10`)
* **Network Gateway & Firewall:** OPNsense (`192.168.2.1`) streaming Syslog over UDP port `514`
* **Intrusion Detection (IDS):** Suricata engine integrated with OPNsense
* **Endpoint Telemetry:** Linux Auditd (`audit.rules`) tracking execution and file system events
* **Automated Containment:** Active Response scripts (`host-containment.sh`) invoking Wazuh REST APIs

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `config/` | Core configuration files for Auditd (`audit.rules`), OPNsense (`syslog-suricata-notes.md`), and Wazuh (`local_rules.xml`, `ossec.conf`). |
| `docker/` | Custom Dockerfiles for the Wazuh Dashboard, Indexer, and Manager containers. |
| `docs/` | Detailed architecture documentation (`ARCHITECTURE.md`) and visual diagrams (`diagrams/`). |
| `rules/` | Custom detection rules, including Wazuh decoders (`custom_decoders.xml`) and Sigma rules (`sensitive_file_tampering.yml`). |
| `scripts/` | Automation scripts for active response (`host-containment.sh`) and API reporting (`wazuh_report.py`). |
| `tests/` | Validation scripts for file tampering and privilege escalation scenarios. |
| `docker-compose.yml` | Orchestration file to deploy the full SOC stack. |
| `.env.example` | Environment variables template. |

---

## Deployment & Usage

### 1. Spin Up the SIEM Stack (Docker)
Start the containerized Wazuh Manager, Indexer, and Dashboard stack:

#### Clone the repository
```Bash
git clone https://github.com/mariem-ux/open-soc-vanguard.git
cd open-soc-vanguard
```
#### Build and start the containers in detached mode
```bash
docker compose up -d --build
```
#### Access the Wazuh Dashboard at https://localhost:5601 once the containers are running.

The dashboard displays real-time security alerts, alert level evolution, MITRE ATT&CK technique mappings, and active agent activity (`LubuntuVM`, `wazuh-server`):

![Wazuh Security Events Dashboard](docs/screenshots/wazuh-security-dashboard.png)

### 2. Deploy Endpoint Telemetry
Copy the custom Linux audit rules to your target Linux host:

```Bash
sudo cp config/auditd/audit.rules /etc/audit/rules.d/audit.rules
sudo augenrules --load
```
### 3. Configure Wazuh Active Response
Deploy the containment script on the Wazuh Manager:

```Bash
sudo cp scripts/active-response/host-containment.sh /var/ossec/active-response/bin/host-containment.sh
sudo chmod +x /var/ossec/active-response/bin/host-containment.sh
```
### 4. Run API Reporting Script
Install the required dependencies and generate reports through the Wazuh REST API:

```Bash
pip install -r scripts/api/requirements.txt
python3 scripts/api/wazuh_report.py
```
### 5. Execute Attack Simulations
Run the validation tests inside your target Linux environment:

```Bash
./tests/privilege_escalation_test.sh
./tests/file_tampering_test.sh
```
## Verification Commands
### Monitor Syslog Traffic
Monitor incoming Syslog packets on UDP port 514:

```Bash
sudo tcpdump -i any port 514 -n
```
### Monitor Wazuh Alerts
#### Watch real-time security alerts on the Wazuh Manager:

```Bash
sudo tail -f /var/ossec/logs/alerts/alerts.log
```
## Project Goals

- **Centralized Security Monitoring & Correlation** : Aggregate Linux endpoint and network telemetry into a unified platform for cross-source event correlation.
- **Endpoint & Network Visibility** : Monitor system activity on Linux hosts alongside network traffic inspection.
- **Custom Detection Engineering** : Author tailored rules to detect **file tampering** and **privilege escalation**.
- **Automated Incident Response** : Trigger automated containment actions on confirmed threats.
- **Attack Simulation & Validation** : Continuously test and validate detection coverage against simulated attacks.

## Technologies

| Category | Stack |
| :--- | :--- |
| **SIEM / XDR** | Wazuh, Wazuh REST API |
| **Firewall & IDS** | OPNsense, Suricata |
| **Endpoint Telemetry** | Linux Auditd |
| **Automation & Containers** | Bash, Python, Docker, Docker Compose |
| **Protocols & Standards** | Syslog, Sigma Rules |

## Security Workflow

```mermaid
flowchart LR
    subgraph Endpoint ["Endpoint Layer"]
        L["Linux Endpoint"] -->|"Auditd Logs"| A["Wazuh Agent"]
    end

    subgraph Network ["Network Layer"]
        O["OPNsense"] -->|"Suricata IDS"| E["Security Events"]
    end

    A --> M["Wazuh Manager"]
    O -->|"Syslog"| M

    M --> R["Detection Rules"]
    M --> AL["Security Alerts"]
    M --> AR["Active Response"]
    AR --> HC["Host Containment"]
```
## Testing
The project includes attack simulation scripts used to validate the detection pipeline.

### File Tampering Test
```Bash
./tests/file_tampering_test.sh
```
#### Expected Workflow:

**File Modification** → **Auditd Event** → **Wazuh Agent** → **Wazuh Manager** → **Custom Detection Rule** → **Security Alert** → **Active Response**

Once triggered, the active response script isolates the offending source IP by inserting `DROP` rules into the host's `iptables` `INPUT` chain:

![Active Response iptables Containment](docs/screenshots/active-response-iptables.png)


### Privilege Escalation Test
```Bash
./tests/privilege_escalation_test.sh
```
#### Expected Workflow:

**Privilege Escalation Activity** → **Auditd Event** → **Wazuh Agent** → **Wazuh Manager** → **Detection Rule** → **Security Alert**

## Project Status
Developed as a cybersecurity SOC home lab focused on detection engineering, security monitoring, and automated incident response.

## Author

**Mariem Rmili**
Cybersecurity Intern - No Breach Training Hub
