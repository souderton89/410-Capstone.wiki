#!/usr/bin/env bash
# wazuh-indexer-setup.sh
# Wazuh indexer single-node install on Rocky Linux 8/9
# Usage: sudo bash wazuh-indexer-setup.sh
set -euo pipefail

# ─── EDIT THESE ───────────────────────────────────────────────
INDEXER_NODE_NAME="node-1"
INDEXER_IP="192.168.1.10"
WAZUH_MANAGER_IP="192.168.1.11"
DASHBOARD_IP="192.168.1.12"
# ──────────────────────────────────────────────────────────────

echo "==> [1/5] Downloading Wazuh installation assistant and config..."
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.14/config.yml

echo "==> [2/5] Writing config.yml..."
cat > config.yml <<CONFIG
nodes:
  indexer:
    - name: ${INDEXER_NODE_NAME}
      ip: "${INDEXER_IP}"

  server:
    - name: wazuh-1
      ip: "${WAZUH_MANAGER_IP}"

  dashboard:
    - name: dashboard
      ip: "${DASHBOARD_IP}"
CONFIG

echo "==> [3/5] Generating certificates and passwords..."
bash wazuh-install.sh --generate-config-files

echo "==> [4/5] Installing Wazuh indexer node (${INDEXER_NODE_NAME})..."
bash wazuh-install.sh --wazuh-indexer "${INDEXER_NODE_NAME}"

echo "==> [5/5] Initializing cluster..."
bash wazuh-install.sh --start-cluster

echo ""
echo "==> Disabling Wazuh repos to prevent accidental upgrades..."
sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo

echo ""
echo "✓ Done. Verify with:"
echo ""
echo "  # Get admin password:"
echo "  tar -axf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt -O | grep -P \"'admin'\" -A 1"
echo ""
echo "  # Test indexer is up:"
echo "  curl -k -u admin https://${INDEXER_IP}:9200"
echo ""
echo "  # Test cluster nodes:"
echo "  curl -k -u admin https://${INDEXER_IP}:9200/_cat/nodes?v"