## Capstone SOC Infrastructure Overview
## Master VM 

### The Master VM acts as a central infrastructure server. It has two network interfaces to separate administrative traffic from client/DHCP traffic.

Network Interfaces
* ens18 – Administrative Network

Subnet: 192.168.1.0/24

Used by:

Domain Admins

Infrastructure management systems

Secure internal services

This network is restricted to trusted systems and administrative access.

* ens19 – Client / Segmented Networks

Handles DHCP-based client networks and segmented environments:

192.168.20.0/24

192.168.30.0/24

192.168.100.0/24

These networks represent separated internal environments (e.g., workstations, lab systems, SOC testing zones).

Additional Roles on Master VM

* FOG Imaging Server

Used for automated workstation image deployment

Enables consistent system builds across the environment

* Secondary DNS Server

Provides redundancy for domain name resolution

Supports Active Directory functionality

** Suricata (Installed, Not Yet Configured)

Intended for network intrusion detection

Will monitor traffic between internal segments

Logs will forward to Wazuh for SOC analysis

## Active Directory Domain Controller

The Active Directory server:

Manages 1,000 domain users

Handles:

Authentication

Authorization

Group policy

Identity management

## WireGuard Key Management

This server also securely stores:

WireGuard configuration files

VPN key pairs for domain users

Centralized VPN identity control

The domain controller acts as the identity backbone of the environment.

## Certificate Authority (CA Server)

This server functions as the internal Certificate Authority for the domain.

It issues trusted certificates for:

Domain servers

Web services

RMM tools

Wazuh dashboard

Internal HTTPS services

All major services are signed by this CA to enforce encrypted, trusted communication.

## RMM (Tactical RMM / MeshCentral)

Remote Monitoring and Management platform:

Signed by internal CA

Provides:

Remote access

Monitoring

System management

Automation

Automatic Enrollment

Every new VM:

Automatically joins the domain

Automatically enrolls into RMM

Registers using its hostname

Begins reporting system telemetry immediately

This simulates enterprise device lifecycle management.

## Wazuh (SIEM + File Server)

Wazuh is the central SOC monitoring system.

Features:

Signed by internal CA

LDAP login integrated with Active Directory

Collects:

Endpoint logs

Authentication events

File Integrity Monitoring

Suricata alerts (planned)

Acts as the central investigation and detection platform.

## WireGuard VPN Architecture

Each domain computer:

Is assigned a unique WireGuard account

Receives individual VPN keys

Can securely tunnel back to the SOC environment

This ensures:

Encrypted communication

Controlled remote access

Identity-based VPN authentication

Email is sent when a computer access the network


## Kali Attacker

## Kali Attacker

The Kali Linux attacker VM simulates a threat actor operating within the lab environment
to generate realistic attack telemetry for SOC detection and analysis.

- Connected to the segmented client network (192.168.100.0/24)
- Simulates an internal threat actor or compromised endpoint
- Traffic is visible to Suricata and logged to Wazuh

### Planned Attacks
- Port scanning and service enumeration (Nmap)
- Brute-force attacks against SSH, RDP, and SMB (Hydra)
- Kerberos password spraying (Kerbrute)
- AS-REP Roasting against domain accounts (Impacket)
- Lateral movement via Pass-the-Hash and SMBExec
- Simulated data exfiltration to trigger Suricata rules














<img width="1302" height="921" alt="image" src="https://github.com/user-attachments/assets/c407e018-8022-4de2-8ddb-19db952d5c0a" />


<img width="1360" height="532" alt="{6ED456CA-9FD4-4777-B728-6A8B95B29564}" src="https://github.com/user-attachments/assets/7dc71b00-a2da-4e45-bb49-98ba2fabc422" />

