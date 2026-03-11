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