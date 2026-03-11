## I install the Following packages on a Rocky OS 
<img width="1442" height="25" alt="image" src="https://github.com/user-attachments/assets/f88abda6-cca8-44b4-a00d-381a74b6cf95" />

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