# 🔐 Wazuh SOC Home Lab

A hands-on Security Operations Center (SOC) home lab built using Wazuh to explore security monitoring, endpoint visibility, log analysis, threat detection, and incident investigation.

This project demonstrates my practical learning of SIEM operations and defensive security through a controlled lab environment.

## 🎯 Project Objectives

The primary objectives of this project are:

- Understand how a SIEM platform works.
- Deploy and configure Wazuh.
- Connect and monitor endpoints.
- Collect and analyze security events.
- Investigate suspicious activities.
- Understand security alert generation.
- Develop practical SOC investigation skills.

## 🏗️ Lab Architecture

The lab consists of the following components:

| Component | Purpose |
|---|---|
| Wazuh Server | Central security monitoring and log analysis |
| Monitored Endpoint | Generates system and security events |
| Wazuh Agent | Collects and forwards endpoint telemetry |
| Wazuh Dashboard | Visualizes security events and alerts |

### Architecture Diagram

![Lab Architecture](screenshots/01-lab-architecture.png)

*Replace this image with your actual lab architecture diagram.*

## 🛠️ Tools & Technologies

- **SIEM:** Wazuh
- **Operating Systems:** [Your actual operating systems]
- **Virtualization:** [VirtualBox / VMware / Other]
- **Endpoint Monitoring:** Wazuh Agent
- **Log Analysis:** Wazuh Dashboard
- **Additional Tools:** [Sysmon / PowerShell / Other, if used]

## ⚙️ Lab Setup & Configuration

The lab was deployed by following a guided MyDFIR tutorial, with the environment and configurations documented as part of my hands-on learning.

The setup involved:

1. Preparing the virtual lab environment.
2. Installing and configuring Wazuh.
3. Connecting monitored endpoints.
4. Verifying agent connectivity.
5. Monitoring and examining collected security events.

Detailed configuration notes:

- [Installation Guide](docs/installation.md)
- [Configuration Guide](docs/configuration.md)

## 📊 Implementation & Evidence

### 1. Wazuh Dashboard

Screenshot demonstrating the Wazuh dashboard and monitoring interface.

![Wazuh Dashboard](screenshots/02-wazuh-dashboard.png)

### 2. Agent Registration

Screenshot demonstrating the connection between the monitored endpoint and Wazuh.

![Agent Registration](screenshots/03-agent-registration.png)

### 3. Security Alerts

Screenshot demonstrating security events or alerts generated in the lab.

![Security Alerts](screenshots/04-security-alerts.png)

### 4. Investigation

Screenshots and documentation explaining the investigation of selected security events.

![Investigation](screenshots/05-investigation.png)

## 🔍 Security Investigation Scenarios

The following section documents security activities investigated within the controlled lab.

| Scenario | Objective | Status |
|---|---|---|
| [Scenario 1] | [What you investigated] | [Completed / In Progress] |
| [Scenario 2] | [What you investigated] | [Completed / In Progress] |
| [Scenario 3] | [What you investigated] | [Completed / In Progress] |

Detailed investigation reports will be maintained in the `incident-reports/` directory.

## 🧠 Key Learnings

Through this project, I am developing practical knowledge of:

- SIEM architecture and functionality.
- Endpoint monitoring.
- Security event collection.
- Log analysis and investigation.
- Security alert interpretation.
- Defensive security workflows.

## ⚠️ Limitations

This is an educational home lab and does not represent a fully deployed enterprise SOC environment.

Its monitoring and detection capabilities are limited to the systems, telemetry sources, configurations, and scenarios implemented in the lab.

## 🚀 Future Improvements

Planned improvements include:

- Integrating additional monitored endpoints.
- Developing custom Wazuh detection rules.
- Improving security event investigation.
- Exploring threat intelligence integrations.
- Automating selected security analysis tasks.
- Documenting additional incident response scenarios.

## 📚 Learning Resources & References

- [Official Wazuh Documentation](https://documentation.wazuh.com/)
- [MyDFIR YouTube Channel](https://www.youtube.com/@MyDFIR)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

This project was developed as part of my practical cybersecurity learning, using MyDFIR's educational material as a learning reference.

## ⚖️ Disclaimer

This project is intended strictly for educational purposes.

All security testing and investigations are conducted within an isolated, authorized lab environment.

---

**Author:** [Your Name]

**GitHub:** [Your GitHub Profile]

**Focus:** Cybersecurity | SOC Operations | Blue Team | SIEM
