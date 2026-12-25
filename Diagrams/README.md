# Lab diagrams

[Back to the project](../README.md) · [Configuration](../Configuration/README.md)

## VirtualBox network

![Windows 11 Pro hosts the Ubuntu Wazuh server and the Kali Linux simulation VM. Each guest has two adapters.](lab-architecture.svg)

The Windows agent sends events to the Wazuh manager over the host-only network. Both Linux guests can reach the internet through the NAT Network adapter.

## From a Windows process to a Wazuh alert

![Sysmon writes to the Windows event log. The agent forwards events to the manager. Alerts pass through Filebeat to the indexer and appear on the dashboard.](event-flow.svg)

1. **Sysmon** records a new process as Event ID 1 in its Operational log.
2. The **Wazuh agent** reads that channel and forwards the event to Ubuntu.
3. The **manager** checks the event against its rules. Filebeat forwards generated alerts to the **indexer**.
4. The **dashboard** searches the indexed alerts. I used the agent name, timestamp and rule ID to find the event I wanted.

[Wazuh 4.14 architecture](https://documentation.wazuh.com/4.14/getting-started/architecture.html) · [Sysmon event reference](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
