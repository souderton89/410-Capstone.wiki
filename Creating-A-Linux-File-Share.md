## I install the Following packages on a Rocky OS 
<img width="1442" height="25" alt="image" src="https://github.com/user-attachments/assets/f88abda6-cca8-44b4-a00d-381a74b6cf95" />

created a user that will host the share folder 

<img width="273" height="52" alt="image" src="https://github.com/user-attachments/assets/59bf1a11-064e-4fe8-8e28-f0e6a2393433" />


## Made sure the realm is discoverable 
<img width="641" height="441" alt="image" src="https://github.com/user-attachments/assets/e51a7179-f055-44e8-827e-602dc101926d" />
<img width="1042" height="88" alt="image" src="https://github.com/user-attachments/assets/9e99a291-8a90-445f-8c7f-b8fa38dc4f28" />

## Make sure the realm is there 
realm list

## Make sure sssd is disabled
sudo systemctl stop sssd
sudo systemctl disable sssd