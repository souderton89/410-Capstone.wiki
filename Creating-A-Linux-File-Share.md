
created a user that will host the share folder 

<img width="273" height="52" alt="image" src="https://github.com/user-attachments/assets/59bf1a11-064e-4fe8-8e28-f0e6a2393433" />


## Made sure the realm is discoverable. And do not joined with realm join!!!
<img width="546" height="25" alt="image" src="https://github.com/user-attachments/assets/cecc213c-4217-4e3d-a59f-da23fb45b930" />
<img width="935" height="591" alt="image" src="https://github.com/user-attachments/assets/8eb7e375-8580-467d-8147-1b36072657e5" />


## Make sure the realm is there 
realm list

## Make sure sssd is disabled
sudo systemctl stop sssd
sudo systemctl disable sssd



## Creating a Linux File Share on Rocky Linux (Samba + Active Directory)

This guide explains how to configure a Linux Samba file server on Rocky Linux that integrates with an Active Directory domain using Winbind instead of SSSD.

The file server will:

Provide a Samba SMB file share

Authenticate users using Active Directory

Use Winbind for domain authentication

Disable SSSD to avoid conflicts


## Install Required Packages

<img width="1442" height="25" alt="image" src="https://github.com/user-attachments/assets/f88abda6-cca8-44b4-a00d-381a74b6cf95" />
First install the required packages needed for:

Samba file sharing

Active Directory integration

Kerberos authentication

Winbind domain authentication

Run the following command:

sudo dnf install -y \
realmd \
adcli \
samba-common \
samba-common-tools \
samba-winbind-clients \
samba-winbind \
samba-winbind-krb5-locator \
krb5-workstation \
samba \
oddjob \
oddjob-mkhomedir


## Package Purpose

realmd  
Allows Linux systems to discover and interact with Active Directory domains.

adcli  
Used to join the system to Active Directory.

samba  
Provides SMB file sharing services.

samba-common / samba-common-tools  
Core Samba utilities and configuration tools.

samba-winbind  
Allows Linux to authenticate Active Directory users.

samba-winbind-clients  
Client utilities for Winbind authentication.

samba-winbind-krb5-locator  
Allows Kerberos authentication to locate domain controllers.

krb5-workstation  
Provides Kerberos tools required for domain authentication.

oddjob  
Service used to create user home directories.

oddjob-mkhomedir  
Automatically creates home directories for domain users.


## Create the Directory for the File Share

Create the directory that will be shared by Samba.

Example directory used in this setup:

/home/share/srv/samba/share

You can verify your current directory with:

pwd

Example output:

/home/share/srv/samba/share

This directory will later be referenced in the Samba configuration file (smb.conf).


## Discover the Active Directory Realm

Before joining the system to the domain, verify that the domain is discoverable.

Run:

realm discover CAPSTONE01.LOCAL

This confirms:

DNS is working

The domain controller is reachable

The system can see the AD realm

If discovery fails, check:

DNS configuration

Network connectivity

Firewall rules


## Join the System to the Active Directory Domain Using Winbind

Join the domain using the Winbind client software.

Important:
This setup intentionally uses Winbind instead of SSSD.

Run the following command:

sudo realm join --client-software=winbind -U Administrator CAPSTONE01.LOCAL

Explanation:

realm join joins the machine to Active Directory

--client-software=winbind forces the system to use Winbind

-U Administrator uses a domain administrator account

CAPSTONE01.LOCAL is the AD domain

After running the command, you will be prompted for the Administrator password.


## Verify the Winbind Service

After joining the domain, verify that the Winbind service is running.

Run:

sudo systemctl status winbind

Expected result:

Service should be active (running)

Winbind should report it is ready to serve connections.

Example indicator:

winbindd: ready to serve connections

Winbind handles:

Domain user authentication

Mapping Windows users to Linux users

Allowing domain users to access Samba shares


## Verify the Samba Service

Next confirm that the Samba SMB service is running.

Run:

sudo systemctl status smb

Expected output:

Active: active (running)

The SMB service allows Windows and Linux clients to access the file share over the network.


## Verify the Domain Realm Configuration

After joining the domain, verify that the system is correctly registered with the realm.

Run:

realm list

This command should display:

Domain name

Domain controller information

Login policies

Client software (Winbind)

Example expected output section:

realm-name: CAPSTONE01.LOCAL
configured: kerberos-member
client-software: winbind

This confirms the machine is successfully joined to Active Directory.


## Disable SSSD

Because this configuration uses Winbind, the SSSD service must be disabled.

SSSD and Winbind cannot manage authentication at the same time.

Disable SSSD with:

sudo systemctl stop sssd
sudo systemctl disable sssd

This ensures that:

Winbind is the only authentication provider

No conflicts occur with domain user lookups