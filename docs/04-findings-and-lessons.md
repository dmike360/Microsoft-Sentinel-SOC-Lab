# 4. Findings and lessons learned

[Previous: Investigate and map attacks](03-investigate-and-map.md) | [Home](../README.md)

## Findings

### Source IP 80.94.95.75

| Item | Detail |
|---|---|
| Activity | Failed logon to `NURALNG-1` (Event ID 4625, NTLM) |
| Reason | Unknown user name or bad password |
| Reputation | 14 of 95 VirusTotal vendors: malicious |
| Assessment | Likely password guessing against an exposed machine |
| Response in a real environment | Block the IP, remove public RDP access, check for a successful logon (4624) from the same IP |

### Where failed logons came from

These are the counts shown on the workbook map on 17 December 2025:

| Location | Failed logons |
|---|---|
| Vilobi del Penedes, Spain | 2 |
| Lustenau, Austria | 2 |
| France (no city listed) | 2 |
| Maarn, Netherlands | 1 |
| Bruges, Belgium | 1 |
| Kharkiv, Ukraine | 1 |
| Stanwood, United States | 1 |
| Taipei, Taiwan | 1 |
| Tokyo, Japan | 1 |

That's 12 failed logons from 9 locations. Read the map with care:

- It covers only the time range selected in the workbook, not the whole lab.
- IP location is approximate, and the watchlist works with broad ranges.
- Attackers use VPNs, proxies and compromised machines, so a location shows where the traffic came from, not who sent it.

### MITRE ATT&CK mapping

| Technique | ID | Link to this lab |
|---|---|---|
| Brute Force | [T1110](https://attack.mitre.org/techniques/T1110/) | Failed logons from internet addresses |
| External Remote Services | [T1133](https://attack.mitre.org/techniques/T1133/) | RDP reachable from the internet |

## Problems I ran into

**Regions didn't match.** My first virtual network was in East US, but the VM was deployed in East US 2, so it needed another network. Choosing the region first avoids this.

**The subscription was disabled.** On 10 December 2025 my Azure subscription was disabled while I still had free credit, so I prepared a support request for an account review. By 17 December I was working in the portal again and finished the watchlist and map.

![Azure support request](../images/27-subscription-support-request.png)

## What this teaches about defence

| Weakness in the lab | What to do instead |
|---|---|
| NSG allows all inbound traffic | Allow only the ports and source addresses you need |
| RDP open to the internet | Use Azure Bastion, a VPN or just-in-time VM access |
| Windows Firewall off | Keep it on for every profile |
| Password-only sign-in | Require MFA, account lockout and strong, unique passwords |
| Failed logons found by hand | Create analytics rules that raise incidents automatically |

## Next steps

Not done yet:

- [ ] Add a Sentinel analytics rule that raises an incident after repeated 4625 events from one IP
- [ ] Look for a successful logon (4624) that follows failures from the same IP
- [ ] Automate IP reputation checks with a playbook
- [ ] Rebuild the lab with Bicep or Terraform
