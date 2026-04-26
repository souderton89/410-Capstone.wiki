# Wazuh Server Setup (Rocky Linux 8/9)

Installs the Wazuh server (manager + Filebeat) as a single-node or multi-node cluster.

> **Prerequisite:** `wazuh-install-files.tar` must be in your working directory — generated during the indexer setup step.

---

## 1. Download the installation assistant

> Skip if already downloaded on this server during the indexer setup.

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

---

## 2. Install the Wazuh server

Replace `wazuh-1` with the node name you defined in `config.yml`.

```bash
bash wazuh-install.sh --wazuh-server wazuh-1
```

> **Multi-node:** Repeat this step on each server node, using the matching node name from `config.yml` (`wazuh-2`, `wazuh-3`, etc.).

---

## 3. Disable Wazuh repositories

Prevents accidental upgrades. Run this after all components are installed.

```bash
sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo
```

---

## Next Step

Proceed to install the **Wazuh dashboard**.