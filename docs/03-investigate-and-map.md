# 3. Investigate and map attacks

[Previous: Connect Microsoft Sentinel](02-connect-sentinel.md) | [Home](../README.md) | [Next: Findings and lessons learned](04-findings-and-lessons.md)

## Find failed logons

After leaving the VM exposed, I queried for failed logons over the last 7 days ([02-failed-logons.kql](../kql/02-failed-logons.kql)):

```kql
SecurityEvent
| where AccountType == "User"
| where EventID == 4625
| project TimeGenerated, IpAddress, Account, AccountType, Activity
```

I expanded one event to look at it closely:

![Failed logon event details](../images/25-kql-failed-logons.png)

| Field | Value | Meaning |
|---|---|---|
| EventID | 4625 | An account failed to log on |
| AuthenticationPackageName | NTLM | The logon attempt used NTLM |
| FailureReason | `%%2313` | Unknown user name or bad password |
| IpAddress | `80.94.95.75` | Source of the attempt |

## Check the IP's reputation

I looked up `80.94.95.75` on VirusTotal:

- 14 of 95 security vendors flagged it as malicious
- Network `80.94.95.0/24`, AS 204428 (SS-Net)
- Country: Romania

![VirusTotal result for the source IP](../images/26-virustotal-ip-reputation.png)

A failed logon from an unknown address could be a mistake. The same address being flagged by several vendors makes hostile activity much more likely. These results date from December 2025, and IP reputation changes over time.

## Add location data with a watchlist

`SecurityEvent` records the IP address but not its location. To add that, I uploaded a CSV that maps network ranges to places, as a Sentinel watchlist:

| Setting | Value |
|---|---|
| Alias | `Geoip` |
| Source type | Local file |
| File type | CSV file with a header |
| Lines before the heading row | 0 |
| File | `geoip-summarized.csv` |
| SearchKey | `network` |

![Uploading the GeoIP watchlist](../images/28-watchlist-geoip-upload.png)

I checked the upload with [03-geoip-watchlist.kql](../kql/03-geoip-watchlist.kql):

```kql
_GetWatchlist("Geoip")
```

![Watchlist rows in Log Analytics](../images/29-watchlist-query.png)

## Build the attack map

In a new Sentinel workbook, I added a query that matches each failed logon to a location and counts the failures ([04-attack-map.kql](../kql/04-attack-map.kql)):

```kql
let GeoIPDB_FULL = _GetWatchlist("Geoip");
let WindowsEvents = SecurityEvent;
WindowsEvents
| where EventID == 4625
| order by TimeGenerated desc
| evaluate ipv4_lookup(GeoIPDB_FULL, IpAddress, network)
| summarize FailureCount = count() by IpAddress, latitude, longitude, cityname, countryname
| project FailureCount, AttackerIp = IpAddress, latitude, longitude, city = cityname, country = countryname,
    friendly_location = strcat(cityname, " (", countryname, ")")
```

`ipv4_lookup` does the main work: it finds the network range each IP belongs to and adds that row's columns to the event.

To show the result as a map, set **Visualization** to **Map**, use `latitude` and `longitude` for location, `FailureCount` for size and colour, and `friendly_location` for the label.

![Attack map, light theme](../images/30-attack-map-light.png)

![Attack map, dark theme](../images/31-attack-map-dark.png)

[Next: Findings and lessons learned](04-findings-and-lessons.md)
