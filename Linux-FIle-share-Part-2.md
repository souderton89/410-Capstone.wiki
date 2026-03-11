## chgrp "CAPSTONE\Domain Users"

Sets the group ownership of the share folder to Domain Users
Any user that is a member of Domain Users in Active Directory can access the share

## chmod 2770

2 = Any new file or folder created inside will automatically inherit the Domain Users group ownership
First 7 = The local owner (share account) has read, write, execute
Second 7 = Domain Users have read, write, execute
0 = Everyone else has zero access

policycoreutils-python-utils

Installs the SELinux management tools needed for the next two commands

## semanage fcontext

Labels the folder as a legitimate Samba share in SELinux
Without this SELinux will block Samba from accessing the folder silently

restorecon

Applies the SELinux label immediately

What domain users can actually do:

They can access the top level share folder
They cannot access subfolders until Domain Admin creates them and sets permissions
access based share enum = yes means they only see folders they have permission to access

Domain Admin is responsible for:

Creating subfolders inside the share
Setting who can access each subfolder via Windows ACLs

``sudo chgrp "CAPSTONE\Domain Users" /home/share/srv/samba/share
sudo chmod 2770 /home/share/srv/samba/share
sudo dnf -y install policycoreutils-python-utils
sudo semanage fcontext -a -t samba_share_t "/home/share/srv/samba/share(/.*)?"
sudo restorecon -Rv /home/share/srv/samba/share``

``sudo chmod 755 /home/share/``
<img width="553" height="381" alt="image" src="https://github.com/user-attachments/assets/ee3bdc90-ab6d-4d43-93b1-ad78d0e9eb01" />



## semanage fcontext -a -t samba_share_t "/home/share/srv/samba/share(/.*)?"
This is you telling SELinux personally — "I know what I'm doing, this folder is a legitimate Samba share, stop blocking it." Without this SELinux will quietly deny access and you'll spend hours wondering why permissions look correct but nothing works. Been there, done that.
restorecon -Rv /home/share/srv/samba/share
This is you saying "ok SELinux, now actually apply what I just told you" — semanage writes the rule, restorecon enforces it. Think of semanage as writing the policy and restorecon as signing it. You need both.
The -Rv flag is your friend here — it shows you exactly what it's changing so you can see it working with your own eyes instead of wondering if it did anything.
Once you run these two commands you are done on the Linux side. Everything after this is the Domain Admin's job — connecting from Windows, creating folders, setting ACLs.
You've built the building. Now hand the keys to the Domain Admin and let them set up the rooms.

``sudo semanage fcontext -a -t samba_share_t "/home/share/srv/samba/share(/.*)?"
sudo restorecon -Rv /home/share/srv/samba/share``

## Open firewall
``sudo firewall-cmd --add-service=samba --permanent``
``sudo firewall-cmd --reload``
