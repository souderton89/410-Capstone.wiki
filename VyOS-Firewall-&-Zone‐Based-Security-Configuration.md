## VyOS Firewall Ruleset Documentation
Host: CAPSTONE-FW01
Overview

## This document explains the active IPv4 firewall rules configured on CAPSTONE-FW01 using VyOS zone-based firewalling.

Zones
WAN
ADMINS
SOC
CLIENTS
Firewall Architecture

Each zone pair uses a dedicated ruleset.
All rulesets follow a default drop model with stateful inspection enabled.

WAN to ADMINS
Rules

## Rule 1: accept all with connection state established
Default action: drop

## Explanation

Allows return traffic from WAN to ADMINS only if initiated from ADMINS.
All new inbound WAN traffic is dropped.
Prevents direct internet access into the administrative network.

WAN to SOC
Rules

Rule 1: accept all with connection state established
Default action: drop

Explanation

Allows return traffic from WAN to SOC for sessions initiated by SOC.
Blocks all unsolicited inbound WAN traffic.

ADMINS to SOC
Rules

Rule 1: accept all with connection state established
Default action: drop

Observed Counters

2 packets matched
156 bytes processed

Explanation

Allows established return traffic between ADMINS and SOC.
Counters confirm stateful inspection is functioning.
No new connections are allowed unless defined elsewhere.

ADMINS to WAN
Rules

Rule 1: accept all with connection state established
Rule 10: accept ip saddr 0.0.0.0/0
Default action: drop

Explanation

Allows outbound internet access from ADMINS.
Rule 10 permits outbound traffic.
Rule 1 allows return traffic via stateful inspection.

SOC to ADMINS
Rules

Rule 1: accept all with connection state established
Rule 10: accept tcp_udp traffic
Destination IP: 192.168.6.10
Destination Port: 53
Source IP: 10.0.66.0/28
Default action: drop

Observed Counters

2 packets matched
112 bytes processed

Explanation

Allows SOC subnet 10.0.66.0/28 to query DNS server 192.168.6.10 on port 53 using TCP or UDP.
All other traffic from SOC to ADMINS is blocked.
Counters confirm DNS traffic is actively passing.
Enforces least privilege between SOC and ADMINS.

SOC to WAN
Rules

Rule 1: accept all with connection state established
Rule 10: accept ip saddr 0.0.0.0/0
Default action: drop

Explanation

Allows SOC outbound internet access.
Return traffic permitted through stateful inspection.

Security Model Summary

Default drop on all zone transitions.
Only explicitly defined traffic is allowed.
Stateful inspection enabled in every ruleset.
Inbound WAN traffic blocked unless part of an established session.
SOC restricted to DNS-only communication when accessing ADMINS.
Lateral movement limited between internal zones.

Traffic Verification

ADMINS to SOC shows packet matches confirming internal communication.
SOC to ADMINS DNS rule shows active matches confirming DNS functionality.
WAN inbound rules show no unsolicited matches.

Validation Results

Zone bindings are correct.
Stateful return traffic is functioning.
DNS between SOC and ADMINS is operational.
Internet exposure is controlled.


<img width="1001" height="1032" alt="image" src="https://github.com/user-attachments/assets/31171a9d-b2db-4670-8914-bc079de615d3" />
