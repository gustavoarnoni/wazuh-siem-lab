# Wazuh SIEM Lab

Hands-on SIEM lab built from scratch to simulate real-world attack scenarios and analyze security alerts mapped to the MITRE ATT&CK framework.

## Lab Architecture

| Component | OS | IP |
|---|---|---|
| Wazuh Server | Ubuntu Server 24.04 | 192.168.56.102 |
| Wazuh Agent | Ubuntu Server 24.04 | 192.168.56.101 |

## Tools Used

- Wazuh 4.14 (SIEM)
- VirtualBox (Virtualization)
- Ubuntu Server 24.04

## Attack Scenarios Simulated

| Scenario | Technique | MITRE ATT&CK |
|---|---|---|
| Authentication Brute Force | Failed su attempts | T1078 - Valid Accounts |
| SSH Brute Force | Repeated SSH login attempts | T1110 - Brute Force |
| Privilege Escalation | sudo/su usage | T1548 - Abuse Elevation Control |
| Internal Reconnaissance | /etc/passwd, process listing | T1087 - Account Discovery |

## Results

- 213 alerts generated and detected
- 72 authentication failures captured
- Automatic MITRE ATT&CK mapping by Wazuh

## Documentation

- [Setup Guide](docs/setup.md)
- [Attack Scenarios](docs/attack-scenarios.md)
