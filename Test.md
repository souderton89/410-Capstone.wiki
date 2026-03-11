Creating a Linux File Share on Rocky Linux Using Samba and Active Directory

This guide explains how to configure a Samba file share on Rocky Linux that authenticates users through Active Directory using Winbind instead of SSSD.

The server will:

Host a Linux SMB file share

Authenticate users with Active Directory

Use Winbind for domain authentication

Disable SSSD to prevent conflicts

Install Required Packages

Install all packages required for Samba, Kerberos authentication, and Active Directory integration.

Run the following command:

sudo dnf install -y realmd adcli samba-common samba-common-tools samba-winbind-clients samba-winbind samba-winbind-krb5-locator krb5-workstation samba oddjob oddjob-mkhomedir

These packages provide:

realmd → Discovers and joins Active Directory domains

adcli → Performs domain join operations

samba → Provides SMB file sharing services

samba-winbind → Allows Linux to authenticate AD users

krb5-workstation → Kerberos authentication tools

oddjob / oddjob-mkhomedir → Automatically creates home directories for users

Create the Directory for the File Share

Create the directory that will host the Samba share.

Example directory used in this setup:

/home/share/srv/samba/share

Verify the directory location:

pwd

Example output:

/home/share/srv/samba/share

This directory will later be referenced in the Samba configuration file (/etc/samba/smb.conf).

Make Sure the Active Directory Realm Is Discoverable

Before joining the domain, verify that the system can discover the Active Directory realm.

Run:

realm discover CAPSTONE01.LOCAL

If discovery works correctly, the command will return information about:

Domain name

Domain controller

Supported client software

If discovery fails, check:

DNS configuration

Firewall rules

Network connectivity to the domain controller

Join the System to Active Directory Using Winbind

Join the Linux server to the Active Directory domain.

Use the Winbind client software instead of SSSD.

Run:

sudo realm join --client-software=winbind -U Administrator CAPSTONE01.LOCAL

Explanation:

realm join joins the system to the domain

--client-software=winbind forces the system to use Winbind

-U Administrator specifies the domain administrator account

CAPSTONE01.LOCAL is the Active Directory domain

You will be prompted to enter the Administrator password.

Verify the Winbind Service

After joining the domain, verify that the Winbind service is running.

Run:

sudo systemctl status winbind

Expected output should show:

active (running)

Winbind handles:

Domain authentication

Mapping Windows users to Linux users

Allowing domain users to access Samba shares

Verify the Samba SMB Service

Confirm that the Samba SMB service is running.

Run:

sudo systemctl status smb

Expected result:

Active: active (running)

The SMB service allows Windows and Linux systems to access the shared directory.

Verify the Domain Realm Configuration

Check that the system is successfully joined to the domain.

Run:

realm list

This command should display the Active Directory configuration including:

Realm name

Domain information

Client software being used

Example expected output section:

realm-name: CAPSTONE01.LOCAL
configured: kerberos-member
client-software: winbind
Disable SSSD

Because this setup uses Winbind, the SSSD service must be disabled.

Running both services can cause authentication conflicts.

Stop and disable SSSD:

sudo systemctl stop sssd
sudo systemctl disable sssd

This ensures that Winbind is the only authentication provider for the system.

Result

After completing these steps, the Rocky Linux system will:

Be joined to the CAPSTONE01.LOCAL Active Directory domain

Authenticate users through Winbind

Run the Samba SMB service

Host a network file share

Allow Active Directory users to access the share

This configuration allows the Linux server to function as a domain-integrated file server in an enterprise environment.

If you want, I can also give you a second GitHub section that most professors expect, which would include:

## Configure smb.conf
## Set Share Permissions
## Test Domain Authentication
## Test SMB Access from Windows
## Troubleshooting Winbind

Those are usually required for a complete Linux file server lab write-up.