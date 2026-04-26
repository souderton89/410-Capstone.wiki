## Infrastructure Setup

## Core Domain Services
1. A Windows Active Directory server was configured to provide centralized 
   authentication and DNS for the domain.
2. A Linux server was deployed to handle DNS forwarding and DHCP, ensuring 
   clients resolve domain names without querying the AD controller directly.
https://github.com/souderton89/410-Capstone/wiki/DHCP

3. A file share server was built to store databases and shared lab resources.
https://github.com/souderton89/410-Capstone/wiki/Creating-A-Linux-File-Share

4. A DFS (Distributed File System) server was configured to manage user 
   accounts and home directories.
5. A Certificate Authority (CA) server was set up to issue and sign trusted 
   certificates for internal services.
https://github.com/souderton89/410-Capstone/wiki/CA

6. An Ansible server was deployed to automate configuration and provisioning 
   across the environment.

## SOC Infrastructure
1. A Wazuh Indexer server was provisioned to store and index security event data.
https://github.com/souderton89/410-Capstone/wiki/WAZUH-INDEXER
2. A Wazuh Manager server was configured to collect and process logs from 
   all enrolled endpoints.
https://github.com/souderton89/410-Capstone/wiki/WAZUH-SERVER
3. A Wazuh Dashboard was set up to provide SOC analysts with a visual 
   interface for investigating alerts and monitoring the environment.
https://github.com/souderton89/410-Capstone/wiki/Wazuh-Dashboard 
4. An RMM (Remote Monitoring and Management) server was deployed to allow 
   SOC users to remotely access and manage domain computers.
5. An SNMP server was configured to poll all servers and infrastructure 
   devices, forwarding health and performance metrics into the SOC pipeline.


