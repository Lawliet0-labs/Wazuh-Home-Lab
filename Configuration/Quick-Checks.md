# Quick checks

[Back to setup](README.md)

## Ubuntu

**Is the manager running?**

```bash
systemctl status wazuh-manager --no-pager
```

**Which agents are connected?**

```bash
sudo /var/ossec/bin/agent_control -lc
```

**Which manager version is installed?**

```bash
sudo /var/ossec/bin/wazuh-control info -v
```

## Windows

Run these in **PowerShell as Administrator**.

**Are Wazuh and Sysmon running?**

```powershell
Get-Service WazuhSvc, Sysmon*
```

**Is Sysmon recording process creation?**

```powershell
Get-WinEvent -FilterHashtable @{
  LogName = 'Microsoft-Windows-Sysmon/Operational'
  Id = 1
} -MaxEvents 3
```

**Is the agent reading the channel?**

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 50
```

Check for a Sysmon channel entry or a collection error. If the agent is disconnected, verify the Ubuntu host-only address in the agent settings first.

## Dashboard

If a screenshot and report show different counts, check the agent, time range and active filters. The MITRE ATT&CK view can be limited to mapped alerts.
