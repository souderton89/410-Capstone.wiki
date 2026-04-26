<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wazuh Dashboard Setup (Rocky Linux 8/9)</h1>
<p>Installs and configures the Wazuh dashboard — the web interface for visualizing security events.</p>
<blockquote>
<p><strong>Prerequisite:</strong> <code>wazuh-install-files.tar</code> must be in your working directory — generated during the indexer setup step.</p>
</blockquote>
<hr>
<h2>1. Download the installation assistant</h2>
<blockquote>
<p>Skip if already downloaded on this server during the indexer setup.</p>
</blockquote>
<pre><code class="language-bash">curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
</code></pre>
<hr>
<h2>2. Install the Wazuh dashboard</h2>
<p>Replace <code>dashboard</code> with the node name you defined in <code>config.yml</code>.</p>
<pre><code class="language-bash">bash wazuh-install.sh --wazuh-dashboard dashboard
</code></pre>
<blockquote>
<p><strong>Custom port:</strong> The dashboard uses port <code>443</code> by default. To change it, append <code>-p &lt;PORT_NUMBER&gt;</code>. Recommended alternatives: <code>8443</code>, <code>8444</code>, <code>8080</code>, <code>8888</code>, <code>9000</code>.</p>
</blockquote>
<p>When complete, the installer prints your access credentials:</p>
<pre><code>INFO: --- Summary ---
INFO: You can access the web interface https://&lt;WAZUH_DASHBOARD_IP_ADDRESS&gt;
   User: admin
   Password: &lt;ADMIN_PASSWORD&gt;

INFO: Installation finished.
</code></pre>
<hr>
<h2>3. Retrieve all generated passwords</h2>
<pre><code class="language-bash">tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
</code></pre>
<hr>
<h2>4. Access the dashboard</h2>

Field | Value
-- | --
URL | https://<WAZUH_DASHBOARD_IP_ADDRESS>
Username | admin
Password | <ADMIN_PASSWORD>


<blockquote>
<p><strong>Browser certificate warning:</strong> The dashboard uses a self-signed cert on first launch. You can add a browser exception, import <code>root-ca.pem</code> into your browser's certificate manager, or <a href="https://documentation.wazuh.com/current/user-manual/wazuh-dashboard/configuring-third-party-certs/index.html">configure a trusted certificate</a>.</p>
</blockquote>
<hr>
<h2>5. Disable Wazuh repositories</h2>
<p>Prevents accidental upgrades. Run this after all components are installed.</p>
<pre><code class="language-bash">sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo
</code></pre></body></html><!--EndFragment-->
</body>
</html># Wazuh Dashboard Setup (Rocky Linux 8/9)

Installs and configures the Wazuh dashboard — the web interface for visualizing security events.

> **Prerequisite:** `wazuh-install-files.tar` must be in your working directory — generated during the indexer setup step.

---

## 1. Download the installation assistant

> Skip if already downloaded on this server during the indexer setup.

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

---

## 2. Install the Wazuh dashboard

Replace `dashboard` with the node name you defined in `config.yml`.

```bash
bash wazuh-install.sh --wazuh-dashboard dashboard
```

> **Custom port:** The dashboard uses port `443` by default. To change it, append `-p <PORT_NUMBER>`. Recommended alternatives: `8443`, `8444`, `8080`, `8888`, `9000`.

When complete, the installer prints your access credentials:

```
INFO: --- Summary ---
INFO: You can access the web interface https://<WAZUH_DASHBOARD_IP_ADDRESS>
   User: admin
   Password: <ADMIN_PASSWORD>

INFO: Installation finished.
```

---

## 3. Retrieve all generated passwords

```bash
tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

---

## 4. Access the dashboard

| Field    | Value                              |
|----------|------------------------------------|
| URL      | `https://<WAZUH_DASHBOARD_IP_ADDRESS>` |
| Username | `admin`                            |
| Password | `<ADMIN_PASSWORD>`                 |

> **Browser certificate warning:** The dashboard uses a self-signed cert on first launch. You can add a browser exception, import `root-ca.pem` into your browser's certificate manager, or [[configure a trusted certificate](https://documentation.wazuh.com/current/user-manual/wazuh-dashboard/configuring-third-party-certs/index.html)](https://documentation.wazuh.com/current/user-manual/wazuh-dashboard/configuring-third-party-certs/index.html).

---

## 5. Disable Wazuh repositories

Prevents accidental upgrades. Run this after all components are installed.

```bash
sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo
```