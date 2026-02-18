## Master VM 
Has 2 interfaces 

### Interfaces ens18 Dev/domain admins 
* 192.168.1.0/24

### Interface ens19 DHCP clients 
* 192.168.20.0/24
* 192.168.30.0/24
* 192.168.100.0/24

### FOG Images
### Secondary DNS 
### Suricata Installed but not configured 


## Active directory server with 1000 Users 
### Holds the Keys for the wireguard configs 

## Certificate Server
Is the CA for domain

## RMM Tactical / mesh  Signed by the CA
### serves as Remote Monitoring and Management tool. Each VM that's gets created is automatically enrolled with its own hostname.

## Wazuh / files server signed By CA Login configured with Ldap

## VPN each computer on the domain is assigned a wireguard account 

 






<img width="1302" height="921" alt="image" src="https://github.com/user-attachments/assets/c407e018-8022-4de2-8ddb-19db952d5c0a" />
