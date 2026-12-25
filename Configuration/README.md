# ⚙️ Wazuh setup

[Back to the project](../README.md) · [Custom rule](Custom-Rule.md) · [Quick checks](Quick-Checks.md)

Use these steps for a fresh **Wazuh 4.14** lab. You need VirtualBox, Ubuntu 22.04 and Windows 11.

## 1. Prepare the network

In VirtualBox, open **Settings → Network** for each Linux VM. Connect both guests to the same **NAT Network** and **Host-only** network using two adapters.

On Ubuntu, find the address on the host-only network.

```bash
ip -br -4 addr
```

> My Ubuntu address was `192.168.56.104`. Replace it with yours in the dashboard URL and the agent installer.

## 2. Install Wazuh on Ubuntu

On a fresh Ubuntu VM, open a terminal and install curl.

```bash
sudo apt update
sudo apt install curl
```

Download the [official Wazuh installer](https://documentation.wazuh.com/4.14/quickstart.html) in your home directory.

```bash
cd ~
curl -fsSLO https://packages.wazuh.com/4.14/wazuh-install.sh
```

After reviewing the installer, run it once. This installs the manager, indexer and dashboard together.

```bash
sudo bash wazuh-install.sh -a
```

> **Keep the generated admin password and installer archive private.**

## 3. Open the dashboard

Check the services on Ubuntu.

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

You should see **active** four times. Open `https://192.168.56.104` in your browser, verify the lab server’s certificate and sign in as `admin` with the generated password.

## 4. Connect Windows 11

1. In the dashboard, open **Agents management → Summary → Deploy new agent**.
2. Choose **Windows** and enter the Ubuntu host-only address as the server address.
3. Choose a unique agent name, such as `workstation-01`. Keep the default group.
4. Copy the installation command Wazuh generates. Run it in **PowerShell as Administrator** on Windows and wait for installation to finish.

Start the agent.

```powershell
Start-Service WazuhSvc
```

Return to the agent list. Your workstation should show **Active**.

## 5. Install Sysmon on Windows

Already running Sysmon? Skip to step 6. Use either [built-in Sysmon](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/how-to-enable-sysmon) or the standalone edition below.

Download [Sysmon from Microsoft](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon), extract it and open **Administrator PowerShell** in the extracted folder.

```powershell
.\Sysmon64.exe -i
```

Review the license prompt. Open Notepad, then check **Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational** for a recent **Event ID 1**.

## 6. Send Sysmon events to Wazuh

In Administrator PowerShell, open the agent configuration. Save a backup before editing.

```powershell
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

Add this block once, just above the closing `</ossec_config>` tag. Leave the existing Windows log entries in place.

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Save the file and restart the agent.

```powershell
Restart-Service WazuhSvc
```

Open **Threat Hunting → Events** and select your agent. On the next Sysmon alert, expand the event and check its channel. A normal process start can appear in Event Viewer without raising an alert.

**Next** · [Add the custom PowerShell rule](Custom-Rule.md) · [Check a connection or log](Quick-Checks.md)

---

**References** · [Windows agent](https://documentation.wazuh.com/4.14/installation-guide/wazuh-agent/wazuh-agent-package-windows.html) · [Windows event channels](https://documentation.wazuh.com/4.14/user-manual/capabilities/log-data-collection/configuration.html)
