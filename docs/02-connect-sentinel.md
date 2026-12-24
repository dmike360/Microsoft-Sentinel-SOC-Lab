# 2. Connect Microsoft Sentinel

[Previous: Build the honeypot](01-build-the-honeypot.md) | [Home](../README.md) | [Next: Investigate and map attacks](03-investigate-and-map.md)

The logs start out on the VM only. This part sends them to a central store and puts a SIEM on top.

## Create a Log Analytics workspace

I created the workspace `Log-Soc-Lab` in East US 2, the same region as the VM.

![Creating the Log Analytics workspace](../images/16-log-analytics-workspace.png)

## Add Microsoft Sentinel

Sentinel runs on top of a Log Analytics workspace, so I added it to `Log-Soc-Lab`.

![Adding Sentinel to the workspace](../images/17-sentinel-add-to-workspace.png)

## Install the Windows Security Events solution

In Sentinel, **Content hub** holds the ready-made connectors, rules and workbooks. Nothing is installed at first.

![Sentinel Content hub](../images/18-sentinel-content-hub.png)

I searched for "security event", selected **Windows Security Events** from Microsoft and installed it.

![Windows Security Events solution](../images/19-windows-security-events-solution.png)

The solution has two connectors. I used **Windows Security Events via AMA**, the one Microsoft recommends, rather than the legacy agent. At this point it shows as disconnected, with no events received.

![Solution installed, connector not yet connected](../images/20-windows-security-events-installed.png)

## Create a data collection rule

A data collection rule (DCR) tells the agent which machines to collect from and what to send. From the connector page, I selected **Create data collection rule**.

![AMA connector page](../images/21-ama-connector-page.png)

1. **Basic:** name the rule `DC-Windows` and choose `RG-SOC-Lab`.
2. **Resources:** select the VM, `NURALNG-1`.
3. **Collect:** choose which security events to stream.
4. **Review + create.**

![Creating the data collection rule](../images/22-data-collection-rule.png)

## Confirm the agent is installed

The Azure Monitor Agent then appears on the VM under **Settings > Extensions + applications**.

![Azure Monitor Agent extension on the VM](../images/23-azure-monitor-agent-extension.png)

## Confirm logs are arriving

In the workspace, under **Logs**, I ran the simplest possible query ([01-all-security-events.kql](../kql/01-all-security-events.kql)):

```kql
SecurityEvent
```

Events from `NURALNG-1` came back, so the path from the VM to the workspace works.

![Security events arriving in the workspace](../images/24-security-events-arriving.png)

If nothing comes back, wait a few minutes, check that the VM is running, and check that it's listed under the DCR's resources.

[Next: Investigate and map attacks](03-investigate-and-map.md)
