VyOS Firewall Ruleset Documentation
Host

CAPSTONE-FW01

Overview

This document explains the active IPv4 firewall rules configured on CAPSTONE-FW01 using VyOS zone-based firewalling.

The firewall is segmented into three zones:

WAN

ADMINS

SOC

Each zone pair uses a dedicated ruleset. All rulesets follow a default drop model with stateful inspection enabled.

Firewall Model

All zone transitions use:

Default action: drop

Stateful inspection using connection tracking

Explicit rule-based allow model

This means all traffic is denied unless specifically allowed.

WAN to ADMINS
Rules

Rule 1: accept all with connection state established

Default action: drop

Explanation

This ruleset allows return traffic from WAN to ADMINS only if the session was initiated from ADMINS.

All new inbound traffic from WAN is dropped.

This prevents direct internet access into the administrative network.

WAN to SOC
Rules

Rule 1: accept all with connection state established

Default action: drop

Explanation

This ruleset allows return traffic from WAN to SOC for sessions initiated by SOC.

No unsolicited inbound traffic from WAN is allowed into SOC.

ADMINS to SOC
Rules

Rule 1: accept all with connection state established

Default action: drop

Observed Counters

2 packets matched

156 bytes processed

Explanation

This ruleset allows established return traffic between ADMINS and SOC.

The packet counters confirm traffic is flowing between these zones and that stateful inspection is working correctly.

No new connections are explicitly allowed unless defined elsewhere.

ADMINS to WAN
Rules

Rule 1: accept all with connection state established

Rule 10: accept ip saddr 0.0.0.0/0

Default action: drop

Explanation

This ruleset allows outbound internet access from the ADMINS network.

Rule 10 allows all source IP traffic outbound. Combined with Rule 1, this permits full outbound connectivity with stateful return traffic.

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

This ruleset allows the SOC subnet 10.0.66.0/28 to query DNS server 192.168.6.10 using TCP or UDP port 53.

Only DNS traffic is permitted from SOC to ADMINS.

All other traffic between these zones is blocked.

Packet counters confirm DNS traffic is actively passing.

This enforces least privilege communication between SOC and ADMINS.

SOC to WAN
Rules

Rule 1: accept all with connection state established

Rule 10: accept ip saddr 0.0.0.0/0

Default action: drop

Explanation

This allows the SOC network outbound internet access and permits return traffic through stateful inspection.

Security Model Summary

All zone transitions use a default drop policy

Only explicitly defined traffic is allowed

Stateful inspection is enabled in every ruleset

Inbound WAN traffic to internal networks is blocked unless part of an established session

SOC is restricted to DNS-only communication when accessing ADMINS

Lateral movement between internal zones is limited

Traffic Verification

Based on firewall counters:

ADMINS to SOC shows packet matches, confirming internal communication

SOC to ADMINS DNS rule shows active matches, confirming DNS functionality

WAN inbound rules show no unsolicited matches

This confirms:

Zone bindings are correct

Stateful return traffic is functioning

DNS between SOC and ADMINS is operational

Internet exposure is controlled

<img width="1001" height="1032" alt="image" src="https://github.com/user-attachments/assets/31171a9d-b2db-4670-8914-bc079de615d3" />
