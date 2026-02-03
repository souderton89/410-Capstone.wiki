## Idea 1 
With the rise of cyberattacks and system vulnerabilities, it is increasingly important for enterprises to have a Security Operations Center (SOC) team. Despite this need, nearly 50% of organizations do not have a SOC due to cost constraints (Staff). Many enterprises are concerned about the overwhelming cost of operating a SOC, which can reach millions of dollars. The high price of tools such as Security Information and Event Management (SIEM) systems further increases the financial burden for organizations considering building a SOC.


My proposal is to create a full SOC focused environment that consists of multiple integrated tools. This environment will include automated workstation image deployment, VPN tunneling for secure communication, and log forwarding into a centralized network for analysis by security analysts. Network activity will be continuously monitored to ensure secure communications and to track network traffic. File and folder activity will also be monitored to record who creates, edits, moves, or copies files. All of these components will be fully integrated into a centralized SOC environment. All tools used in this environment will be non-proprietary software.

## Scope:
A fog server will be built to deploy Windows images to client computers.

Each Windows image will include tools that IT analysts can use to remotely access systems via RDP for troubleshooting purposes.

A certificate authority (CA) will be created to ensure all communications are encrypted and to support secure LDAP (LDAPS).

Network monitoring tools will be installed to provide intrusion detection and intrusion prevention (IDS/IPS) capabilities.

Alerts will be generated when a user accesses a website without SSL encryption or attempts to visit a prohibited website.

A test attacker system will be created to simulate attacks against domain-joined computers using different methods, with network traffic captured and analyzed using Wireshark.
A centralized log analysis system will be implemented to analyze security events and generate alerts for vulnerabilities, unauthorized access attempts, and other suspicious activity.



## Reference 

Writer, Staff. “Less than Half of Firms Have a Security Team within Their Wider It Dep’t.” Frontier Enterprise, 30 Mar. 2021, www.frontier-enterprise.com/less-than-half-of-firms-have-a-security-team-within-their-wider-it-dept/. 