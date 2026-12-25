# Custom PowerShell rule

[Back to setup](README.md) · [Editor screenshot](../Screenshots/local-rule.webp)

I wrote rule **100100** to look for encoded PowerShell invocations in Sysmon process creation events. It checks the executable name and the command line.

## 1. Open the local rules file

On Ubuntu, back up the file and open it in Nano.

```bash
sudo cp -i /var/ossec/etc/rules/local_rules.xml ~/local_rules-backup.xml
sudo nano /var/ossec/etc/rules/local_rules.xml
```

## 2. Add the rule

Check that ID `100100` is unused. If you already have the rule, skip this step.

Paste this group below the last `</group>`. It matches the custom group in my screenshot.

```xml
<group name="custom,sysmon,">
  <rule id="100100" level="12">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.image" type="pcre2">(?i)\\(?:powershell|pwsh)\.exe$</field>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)\s-(?:e|enc|encodedcommand)\s+</field>
    <description>PowerShell started with an encoded command</description>
    <mitre>
      <id>T1059.001</id>
    </mitre>
  </rule>
</group>
```

Save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**.

## 3. Check and apply

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

Resolve any errors or duplicate rule warnings before restarting the manager.

```bash
sudo systemctl restart wazuh-manager
```

## 4. Check the rule ID

In **Threat Hunting → Events**, filter the rule ID to `100100` and choose a time after the restart. A matching alert would confirm that the rule fired.

My [PowerShell alert](../Screenshots/mitre-events.webp) shows Wazuh’s built-in rule **92057**. The [editor screenshot](../Screenshots/local-rule.webp) shows the local rule I added.

[Wazuh custom rules documentation](https://documentation.wazuh.com/4.14/user-manual/ruleset/rules/custom.html)
