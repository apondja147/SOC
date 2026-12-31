Here is a clean, redacted README.md you can use directly for your GitHub portfolio:

````
# SOC Homelab: Cowrie SSH Honeypot & Wazuh SIEM Integration

A self-hosted security monitoring lab that deploys a **Cowrie SSH honeypot** on a dedicated Ubuntu virtual machine and forwards its JSON telemetry in real time to a **Wazuh SIEM** manager for alerting and threat hunting.

> **Security Note:** All internal IP addresses, hostnames, and credentials in this documentation have been replaced with placeholders.

---

## Architecture

```text
[ Attacker / Test Client ]
           │
           │  SSH (Port 2222)
           ▼
┌──────────────────────────────┐
│   Cowrie Honeypot VM         │
│   (<HONEYPOT_IP>)            │
│                              │
│  • Cowrie (Python venv)      │
│  • Logs: cowrie.json         │
│  • Wazuh Agent (v4.9.x)      │
└──────────────┬───────────────┘
               │
               │  Encrypted Agent Comms
               ▼
┌──────────────────────────────┐
│   Wazuh SIEM Manager VM      │
│   (<SIEM_IP>)                │
│                              │
│  • Custom Rules (100200–203) │
│  • Wazuh Dashboard (HTTPS)   │
└──────────────────────────────┘
````

### **Components**

* **Honeypot (\<HONEYPOT\_HOSTNAME\> / \<HONEYPOT\_IP\>):** Dedicated Ubuntu VM running Cowrie in an isolated Python virtual environment, listening on port 2222.  
* **SIEM (\<SIEM\_HOSTNAME\> / \<SIEM\_IP\>):** Wazuh Manager, Indexer, and Dashboard receiving and indexing events from the honeypot agent.  
* **Log Pipeline:** Cowrie JSON logs (/home/cowrie/cowrie/var/log/cowrie/cowrie.json) monitored by the Wazuh agent and evaluated against custom XML rules on the manager.

---

## **Setup Overview**

### **1\. Cowrie Honeypot Deployment**

On the honeypot VM (as the dedicated cowrie user inside the virtual environment):

```sh
# Install dependencies and Cowrie in editable mode
pip install -r requirements.txt
pip install -e .

# Start and verify the honeypot
cowrie start
cowrie status
```

*Cowrie runs on port 2222 by default and writes structured JSON events to var/log/cowrie/cowrie.json.*

### **2\. Wazuh Agent Configuration**

On the honeypot VM (as sysadmin with sudo):

1. **Install the Wazuh agent** pointing to the SIEM manager:

```sh
curl -sO [https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.9.2-1_amd64.deb](https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.9.2-1_amd64.deb)
sudo WAZUH_MANAGER='<SIEM_IP>' WAZUH_AGENT_NAME='<HONEYPOT_HOSTNAME>' dpkg -i ./wazuh-agent_4.9.2-1_amd64.deb
```

2. **Grant read permissions** on the Cowrie log directory to the wazuh user:

```sh
sudo usermod -aG cowrie wazuh
sudo -u wazuh test -r /home/cowrie/cowrie/var/log/cowrie/cowrie.json && echo "OK"
```

3. **Monitor cowrie.json** by adding a \<localfile\> block to /var/ossec/etc/ossec.conf:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/home/cowrie/cowrie/var/log/cowrie/cowrie.json</location>
</localfile>
```

4. **Enable and start the agent:**

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
```

### **3\. Custom Wazuh Detection Rules**

On the **Wazuh SIEM manager** (\<SIEM\_IP\>), custom rules were added to /var/ossec/etc/rules/local\_rules.xml to classify incoming Cowrie JSON events:

```xml
<group name="cowrie,honeypot,">
  <rule id="100200" level="5">
    <decoded_as>json</decoded_as>
    <field name="eventid">^cowrie\.</field>
    <description>Cowrie honeypot event: $(eventid)</description>
  </rule>

  <rule id="100201" level="8">
    <if_sid>100200</if_sid>
    <field name="eventid">^cowrie\.login\.failed$</field>
    <description>Cowrie honeypot: failed SSH login attempt</description>
  </rule>

  <rule id="100202" level="12">
    <if_sid>100200</if_sid>
    <field name="eventid">^cowrie\.login\.success$</field>
    <description>Cowrie honeypot: successful SSH login on honeypot</description>
  </rule>

  <rule id="100203" level="10">
    <if_sid>100200</if_sid>
    <field name="eventid">^cowrie\.command\.input$</field>
    <description>Cowrie honeypot: command executed ($(input))</description>
  </rule>
</group>
```

Validate and apply the rules:

```sh
sudo /var/ossec/bin/wazuh-logtest -t
sudo systemctl restart wazuh-manager
```

---

## **Verification & Results**

1. Initiated a test SSH session to the honeypot (ssh \-p 2222 root@\<HONEYPOT\_IP\>).  
2. Executed sample commands inside the emulated environment (e.g., ls, mkdir, file creation/read) and exited.  
3. Confirmed live alert ingestion in **Wazuh Dashboard → Threat Hunting → Events**:  
   * **Rule 100200 (Level 5):** Session and client metadata events (cowrie.client.size, cowrie.session.params, cowrie.log.closed, etc.).  
   * **Rule 100202 (Level 12 \- High):** Successful SSH login on the honeypot.  
   * **Rule 100203 (Level 10 \- Medium):** Executed shell commands logged with full input context.

---

## **Key Troubleshooting Lessons**

* **Modern Cowrie Packaging:** Newer Cowrie versions installed via Git no longer expose bin/cowrie or etc/cowrie.cfg.dist directly in the repository root. Installing the package in editable mode (pip install \-e .) inside the virtual environment registers the cowrie CLI cleanly.  
* **File Permissions:** Because /home/cowrie defaults to drwxr-x---, the Wazuh agent cannot read cowrie.json until the wazuh user is added to the cowrie group (usermod \-aG cowrie wazuh) and the agent service is restarted.  
* **Alert Visibility:** Raw JSON ingestion alone may not surface alerts in the default Wazuh dashboard view. Defining custom rules matching eventid on the manager ensures events are properly indexed, scored, and searchable.  
* **Time Filters:** When validating new integrations in Threat Hunting / Discover, always verify the active time range matches the VM clock/timezone.

---

## **Future Improvements**

* Map custom Cowrie rules (100200–100203) to **MITRE ATT\&CK** tactics and techniques.  
* Add automated active response or Discord/email notifications for Level 12+ honeypot logins.  
* Deploy a dedicated reverse proxy or firewall rules if ever exposing the honeypot beyond an isolated lab network.