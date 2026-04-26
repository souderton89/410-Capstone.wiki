# SSL Certificate Setup Guide (Rocky Linux 8/9 + Windows Server)

Sets up a self-signed Certificate Authority (CA), stores it in the system trust store, and distributes it to Windows clients via Group Policy.

> **Note:** Ensure system time is correct on all VMs before starting. Certificate validation is time-sensitive.

---

## 1. Create the CA directory

```bash
mkdir -p ~/champlainCA
cd ~/champlainCA
```

---

## 2. Generate the CA private key

```bash
openssl genrsa -out champlain.key 4096
chmod 600 champlain.key
```

---

## 3. Generate the self-signed CA certificate

```bash
openssl req -x509 -new -nodes -key champlain.key \
  -sha256 -days 3650 \
  -out /home/ca/ca/champlain.cert
```

---

## 4. Store the certificate in the system trust store

```bash
sudo cp ~/champlainCA/champlain.cert /etc/pki/ca-trust/source/anchors/champlain.crt
sudo update-ca-trust
```

---

## 5. Import the CA into Windows Server via Group Policy

1. Copy `champlain.crt` to the Windows Domain Controller and ensure it has the `.crt` extension.
2. Open **Group Policy Management** (`gpmc.msc`).
3. Create a new GPO named `Trusted Root CA - Champlain`.
4. Edit the GPO and navigate to:
   ```
   Computer Configuration > Policies > Windows Settings > Security Settings
   > Public Key Policies > Trusted Root Certification Authorities
   ```
5. Import `champlain.crt`.

---

## 6. Apply Group Policy

Run in PowerShell on the Domain Controller (or any client to force immediate refresh):

```powershell
gpupdate /force
```

---

## 7. Firewall configuration (Rocky Linux)

```bash
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload
```

> **Note:** Use `--add-port=443/tcp` for a specific port. The `--add-service=https` option is an alternative but use one or the other, not both.

---

## 8. Verification

**Windows:** Open `certmgr.msc` and confirm `Champlain` appears under **Trusted Root Certification Authorities**.

**Linux:**
```bash
trust list | grep -i champlain
```

---

## Next Step

See the **SSL-HTTPD** guide for Part 2 (configuring Apache/HTTPD with the signed certificate).