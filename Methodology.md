# Methodology

## Infrastructure Setup

### Core Domain Services

1. A Windows Active Directory server was configured to provide centralized authentication and DNS for the domain.

2. A Linux server was deployed to handle DNS forwarding and DHCP, ensuring clients resolve domain names without querying the AD controller directly. [DHCP Setup](https://github.com/souderton89/410-Capstone/wiki/DHCP)

3. A file share server was built to store databases and shared lab resources. [Creating A Linux File Share](https://github.com/souderton89/410-Capstone/wiki/Creating-A-Linux-File-Share)

4. A DFS (Distributed File System) server was configured to manage user accounts and home directories.

5. A Certificate Authority (CA) server was set up to issue and sign trusted certificates for internal services. [CA Setup](https://github.com/souderton89/410-Capstone/wiki/CA)

6. An Ansible server was deployed to automate configuration and provisioning across the environment.

### SOC Infrastructure

1. A Wazuh Indexer server was provisioned to store and index security event data. [Wazuh Indexer](https://github.com/souderton89/410-Capstone/wiki/WAZUH-INDEXER)

2. A Wazuh Manager server was configured to collect and process logs from all enrolled endpoints. [Wazuh Server](https://github.com/souderton89/410-Capstone/wiki/WAZUH-SERVER)

3. A Wazuh Dashboard was set up to provide SOC analysts with a visual interface for investigating alerts and monitoring the environment. [Wazuh Dashboard](https://github.com/souderton89/410-Capstone/wiki/Wazuh-Dashboard)

4. An RMM (Remote Monitoring and Management) server was deployed to allow SOC users to remotely access and manage domain computers.

5. An SNMP server was configured to poll all servers and infrastructure devices, forwarding health and performance metrics into the SOC pipeline.

## Tool Selection and Justification

One of the biggest goals of this project was to keep everything free and open-source, so every tool was chosen with that in mind. Wazuh made the most sense as the main SIEM platform because it handles log collection, has built-in detection rules, and gives you a clean dashboard to work from, all without needing a paid license. Ansible was brought in to handle server configurations automatically, which saved a lot of time and made it easy to rebuild or adjust the environment without starting from scratch every time. For DHCP and DNS, a Linux server was used instead of a Windows solution mostly to avoid licensing costs, but it also gave more flexibility and control over the setup.

## Attack Simulation

To actually test the environment, an attacker machine was set up inside the network and used to launch a few different attacks. The first was a DDoS attack aimed at the DHCP server, flooding it with requests until it slowed down and became overwhelmed. The second was a Hydra brute-force attack, which was used to try and break into the system, and it was able to get through. Both attacks were intentionally chosen because they are common in real-world scenarios and would generate enough log activity to properly test whether the SOC infrastructure was picking everything up.

## Log Analysis

After the attacks were run, all of the logs were pulled into the Wazuh Manager and stored in the Wazuh Indexer. From there, the Wazuh Dashboard was used to go through the alerts and see exactly what was captured. Wazuh's built-in detection rules flagged the malicious activity pretty quickly, and everything was visible and traceable. This confirmed that the SOC setup was working as intended and that an open-source environment like this can realistically detect and track attacks without needing expensive commercial tools.