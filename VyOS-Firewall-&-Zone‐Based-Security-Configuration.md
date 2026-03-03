VyOS Firewall & Zone-Based Security Configuration

Project: CAPSTONE-FW01
Role: Perimeter / Segmentation Firewall
Platform: VyOS

🧠 Overview

This VyOS firewall is configured using Zone-Based Firewalling to securely segment and control traffic between:

🌐 WAN – Internet-facing interface

🛠 ADMINS – Administrative management network

🛡 SOC – Security Operations Center network

Each zone pair uses a dedicated firewall ruleset.

📌 Zone Policy Design

VyOS zone-policy works like this:

Traffic going FROM <SOURCE-ZONE>
INTO <DESTINATION-ZONE>
uses <RULESET>

Think of it as:

TO <- FROM

Example:

WAN <- ADMINS

Means:
Traffic coming from ADMINS going into WAN.

🔥 Configured Firewall Rulesets

Below are the implemented rulesets and their purpose.

1️⃣ WAN → ADMINS

Ruleset: WAN-to-ADMINS

Rule 1: accept ct state established
Default: drop
Purpose:

Allows return traffic for connections initiated by ADMINS.

Blocks all unsolicited inbound WAN traffic.

✅ Secure by default
🚫 No inbound admin exposure from the internet

2️⃣ WAN → SOC

Ruleset: WAN-to-SOC

Rule 1: accept ct state established
Default: drop
Purpose:

Allows return traffic from internet connections initiated by SOC.

Blocks direct internet access into SOC.

3️⃣ ADMINS → SOC

Ruleset: ADMINS-to-SOC

Rule 1: accept ct state established
Default: drop
Purpose:

Allows existing connection traffic.

Prevents uncontrolled lateral movement.

4️⃣ ADMINS → WAN

Ruleset: ADMINS-to-WAN

Rule 1: accept ct state established
Rule 10: accept ip saddr 0.0.0.0/0
Default: drop
Purpose:

Allows admin network internet access.

Allows return traffic.

⚠ This effectively allows ADMINS outbound internet access.

5️⃣ SOC → ADMINS

Ruleset: SOC-to-ADMINS

Rule 1: accept ct state established
Rule 10: accept tcp_udp to 192.168.6.10 port 53 from 10.0.66.0/28
Default: drop
Purpose:

Allows SOC network to query DNS server (192.168.6.10).

Only DNS (TCP/UDP 53) allowed.

Everything else blocked.

✅ Controlled service-based access
🔒 Principle of least privilege enforced

6️⃣ SOC → WAN

Ruleset: SOC-to-WAN

Rule 1: accept ct state established
Rule 10: accept ip saddr 0.0.0.0/0
Default: drop
Purpose:

Allows SOC internet access.

Allows return traffic.

🛡 Security Model

This firewall follows:

✔ Default Drop policy everywhere

✔ Explicit service-based access

✔ Stateful inspection (connection tracking)

✔ Controlled DNS access between zones

✔ No direct WAN-to-internal exposure

🔍 Packet Observations

From the firewall counters:

SOC → ADMINS DNS rule shows active packet matches.

Established rules show traffic flow working.

No unexpected WAN inbound traffic observed.

This confirms:

DNS communication is functioning.

Zone bindings are correct.

Stateful return traffic is operational.

🧱 Architecture Diagram (Logical)
          [ WAN ]
             |
        ----------------
        |              |
    [ ADMINS ]     [ SOC ]

Controlled access:

ADMINS → WAN ✅

SOC → WAN ✅

SOC → ADMINS (DNS only) ✅

WAN → Internal ❌ (blocked except established)

🎯 Design Principles Used

Zero Trust segmentation

Least Privilege

Stateful filtering

Explicit service allow rules

No implicit trust between zones

🚀 Next Possible Improvements

Add logging to default drop rules

Restrict outbound internet by service instead of any/any

Add IDS/IPS inspection for SOC traffic

Implement rate limiting for DNS





<img width="1001" height="1032" alt="image" src="https://github.com/user-attachments/assets/31171a9d-b2db-4670-8914-bc079de615d3" />
