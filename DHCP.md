# DHCP + Forwarding DNS Setup (Rocky Linux 8/9)

---

## DHCP Setup

### 1. Install dhcpd

```bash
dnf install -y dhcp-server
```

### 2. Configure dhcpd

```bash
nano /etc/dhcp/dhcpd.conf
```

Paste the following, adjusting values to match your network:

```
authoritative;
default-lease-time 600;
max-lease-time 86400;

option domain-name "capstone.local";
option domain-name-servers 192.168.1.10;

subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.100 192.168.1.200;
  option routers 192.168.1.1;
  option broadcast-address 192.168.1.255;
}
```

### 3. Enable and start dhcpd

```bash
systemctl enable --now dhcpd
```

### 4. Open firewall

```bash
firewall-cmd --permanent --add-service=dhcp
firewall-cmd --reload
```

---

## Forwarding DNS Setup

### 1. Install BIND

```bash
dnf install -y bind bind-utils
```

### 2. Configure named

```bash
nano /etc/named.conf
```

Replace the `options` block with the following:

```
options {
    listen-on port 53 { 127.0.0.1; 192.168.1.10; };
    listen-on-v6 port 53 { none; };
    recursion yes;
    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;
    allow-query { localhost; 192.168.1.0/24; };
    dnssec-validation no;
};
```

### 3. Enable and start named

```bash
systemctl enable --now named
```

### 4. Open firewall

```bash
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload
```

---

## Verify

```bash
# Check DHCP is running
systemctl status dhcpd

# Test DNS forwarding
dig @192.168.1.10 google.com

# Watch DHCP leases
journalctl -u dhcpd -f
```