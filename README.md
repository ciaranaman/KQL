# MDI Pass-the-Ticket: Hostname-to-IP Investigation

Microsoft Defender XDR Advanced Hunting KQL queries for investigating Microsoft Defender for Identity (MDI) alerts where a ticket originating from a named laptop is reported as reused on an IP address.

The hypothesis is that both entities may represent the same endpoint due to network name resolution (NNR), adapter changes or IP reassignment.

## Queries

| Query | Purpose |
|---|---|
| [01-inspect-network-info](Queries/01-inspect-network-info.kql) | Inspect raw adapter IP data |
| [02-device-ip-history](Queries/02-device-ip-history.kql) | Find historical IPs and flag the alert IP |
| [03-alert-time-correlation](Queries/03-alert-time-correlation.kql) | Compare IP observations before and after suspicious activity |
| [04-ip-ownership-history](Queries/04-ip-ownership-history.kql) | Identify other devices observed with the same IP |
| [05-ptt-alert-evidence](Queries/05-ptt-alert-evidence.kql) | Review MDI alert entities |

## Usage and limitations

Run in Defender XDR Advanced Hunting. Replace fictional hostname, IP and activity timestamp with the relevant alert values. Inspect the raw JSON first. Prefer a verified DeviceId or FQDN if short hostnames are ambiguous. These examples have not been tested against a live tenant. Sentinel workbook integration requires validating ingestion and timestamp schemas.

FirstSeen and LastSeen are observation bounds, not DHCP lease boundaries. Missing telemetry does not establish that an IP was never assigned. A same-device match supports an attribution hypothesis but does not prove a false positive. Corroborate with Kerberos activity, DHCP/VPN logs and MDI name resolution evidence before closing alerts. Do not publish real customer telemetry.

## References

- [MDI Network Name Resolution](https://learn.microsoft.com/en-us/defender-for-identity/nnr-policy)
- [DeviceNetworkInfo schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicenetworkinfo-table)
- [AlertEvidence schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-alertevidence-table)

MIT license.
