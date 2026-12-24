# Microsoft Sentinel SOC Lab: Azure Honeypot

A small Security Operations Center built in Azure on a free subscription. I put a Windows virtual machine on the public internet with its protections turned off, sent its security logs to Microsoft Sentinel, and used KQL to find out who was trying to log in and where they were coming from.

![Sentinel workbook map of failed logon sources](images/30-attack-map-light.png)

## What the lab shows

- Real failed logon attempts from the internet, captured as Windows Event ID 4625
- One source IP investigated and checked against VirusTotal, where 14 of 95 vendors flagged it as malicious
- Attacker IPs matched to locations through a Sentinel watchlist and plotted on a world map

## Architecture

```mermaid
flowchart LR
    A["Attackers on the<br/>public internet"] -->|"any port, any protocol"| N

    subgraph SUB["Azure subscription"]
        subgraph RG["Resource group: RG-SOC-Lab"]
            subgraph NET["NURALNG-1-vnet"]
                N["NSG<br/>allow all inbound"] --> V["NURALNG-1<br/>Windows Server 2025<br/>firewall off"]
            end
            V -->|"Azure Monitor Agent<br/>+ data collection rule"| L["Log Analytics workspace<br/>Log-Soc-Lab"]
            L --> S["Microsoft Sentinel"]
            W["GeoIP watchlist"] --> S
            S --> M["Workbook:<br/>attack map"]
        end
    end
```

## Documentation

| Document | What it covers |
|---|---|
| [1. Build the honeypot](docs/01-build-the-honeypot.md) | Virtual network, VM, open NSG rule, RDP, Windows Firewall |
| [2. Connect Microsoft Sentinel](docs/02-connect-sentinel.md) | Log Analytics, Sentinel, connector, data collection rule, agent |
| [3. Investigate and map attacks](docs/03-investigate-and-map.md) | KQL, VirusTotal, watchlist, workbook map |
| [4. Findings and lessons learned](docs/04-findings-and-lessons.md) | Results, problems hit, how to defend against this, next steps |
| [KQL queries](kql/) | The queries used in the lab, ready to copy |

## Tools used

| Tool | Role in the lab |
|---|---|
| Azure free subscription | Hosts everything |
| Virtual machine (Windows Server 2025 Datacenter) | The honeypot |
| Virtual network and subnet | Network for the VM |
| Network Security Group (NSG) | Cloud firewall, deliberately set to allow all inbound traffic |
| Windows Defender Firewall | Turned off inside the VM |
| Log Analytics workspace | Central log storage |
| Microsoft Sentinel | SIEM: querying, watchlists and workbooks |
| Azure Monitor Agent (AMA) | Forwards Windows security events from the VM |
| Kusto Query Language (KQL) | Filters and enriches the logs |
| VirusTotal | IP reputation check |

## Lab environment

| Resource | Name | Region |
|---|---|---|
| Resource group | `RG-SOC-Lab` | n/a |
| Virtual machine | `NURALNG-1` | East US 2, zone 3 |
| Network security group | `NURALNG-1-nsg` | East US 2 |
| Virtual network used by the VM | `NURALNG-1-vnet` | East US 2 |
| First virtual network (not used by the VM) | `Vnet-1` | East US |
| Log Analytics workspace | `Log-Soc-Lab` | East US 2 |
| Data collection rule | `DC-Windows` | n/a |
| Sentinel watchlist | `Geoip` | n/a |

The lab was built between 26 November and 17 December 2025.

## Safety

> [!WARNING]
> This lab exposes a machine to the internet on purpose. Never do this on a work network or on a machine that holds real data.

- Use a separate resource group and a strong, unique password that you use nowhere else.
- Don't connect the VM to any other network or store anything on it.
- Set a budget alert, because the VM, public IP and log ingestion all cost money once free credit runs out.
- Delete the resource group when you finish: `az group delete --name RG-SOC-Lab`

Account details, the subscription ID and the VM's public IP are masked in the screenshots.
