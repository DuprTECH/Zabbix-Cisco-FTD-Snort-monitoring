# Zabbix template – Cisco Secure Firewall (FTD) Snort monitoring

Zabbix **8.0** template for monitoring the **Snort** inspection engine on Cisco Secure Firewall Threat Defense (FTD 7.x, managed by FMC) over SNMP. No FMC API access is needed: everything is read directly from the FTD.

## ✨ Highlights

- 🧠 **Snort CPU and system CPU**: the same values FMC shows in *System → Health → Monitor*
- 📦 **Snort statistics** (packets/s and flows/s): passed, blocked, injected, bypassed due to Snort busy / down, start / end / denied flows. These match the *Snort* graphs in the FMC Health Monitor.
- 🚦 **Traffic stopped detection**: alerts when Snort stops passing traffic. During a real Snort outage, the FMC graphs went flat at zero.
- 💥 **Snort down / busy detection**: built on the ASP drop counters (`snort-down*`, `snort-busy*`, `ips-fail-close`). When Snort crashes or restarts, Lina starts dropping packets with these reasons.
- 🆘 **One alert for a stuck Snort**: a single trigger that fires only when Snort stays busy or down for 15 minutes, bypasses traffic or stops passing it. Short busy spikes, which Snort handles on its own, do not fire it. This is the one to send by SMS.
- 📈 **Early warning before an outage**: before a Snort outage, the *Snort Busy / Down* drops grow for several hours and then fall to zero. The template compares the last hour with the 24-hour average and shows a problem while the ramp is still going.
- 🛡️ **Intrusion events rate** (5-minute average)
- 📊 Calculated items and graphs that match the FMC dashboards *ASP Drops – Snort Busy, Snort Down, Snort Drop* and *ASP Drops – Packets Blocklisted by Snort, Packets Blocked by Snort*

## Contents

| File | Description |
|------|-------------|
| `template_cisco_ftd_snort.yaml` | Zabbix **8.0** export with the template `APP Cisco FW Snort monitoring` |

### `APP Cisco FW Snort monitoring` (link to every FTD host)

**Items**

| Item | Source | Interval |
|------|--------|----------|
| Snort: CPU utilization (%) | `cpmCPUTotal1minRev` `1.3.6.1.4.1.9.9.109.1.1.1.1.7`, second-to-last row | 1m |
| FTD: System CPU utilization (%) | same table, last row | 1m |
| Snort: Intrusion events rate (5m avg) | `1.3.6.1.4.1.9.9.491.1.5.3.2.1.0` | 5m |
| Snort: Passed / Blocked / Injected packets (pps) | `1.3.6.1.4.1.9.9.491.1.5.3.1.{1,2,3}.0`, change per second | 1m |
| Snort: Packets bypassed due to Snort busy / down (pps) | `1.3.6.1.4.1.9.9.491.1.5.3.1.{4,5}.0`, change per second | 1m |
| Snort: Start of flows / End of flows / Denied flows (fps) | `1.3.6.1.4.1.9.9.491.1.5.3.1.{8,9,10}.0`, change per second | 1m |
| Snort: ASP drops `<reason>` | ASP drop table `1.3.6.1.4.1.9.9.491.1.5.3.3.1` (name `.2`, counter `.4`) | 2m |
| Snort: ASP drops Busy+Down+Drop | calculated, sum of all `snort-busy*`, `snort-down*` and `snort-drop` | 2m |
| Snort ASP drops: busy + down | dependent on the ASP drop walk, sum of every `snort-busy*` and `snort-down*` row (no `snort-drop`, those are normal policy drops) | 2m |
| Snort: ASP drops Blocklisted+Blocked | calculated, `snort-blacklist` + `snort-block` | 2m |

The ASP drop items show **packets dropped per collection interval** (change of the counter), not the raw counter. Drop reasons are matched by name, not by index, so the template keeps working when the table index changes between FTD versions.

Monitored drop reasons: `snort-down`, `snort-down-no-app-info`, `snort-down-inline-flow`, `snort-down-in-fp`, `snort-down-not-fp`, `snort-busy`, `snort-busy-no-app-info`, `snort-busy-inline-flow`, `snort-busy-in-fp`, `snort-busy-not-fp`, `snort-drop`, `snort-blacklist`, `snort-block`, `ips-fail-close`, `blks-export-lim`.

**Triggers**

| Trigger | Severity |
|---------|----------|
| **Snort: Stuck or down for 15m – manual restart likely needed** (see [Alerting](#alerting)) | Disaster |
| Snort: Instance is down (any `snort-down*` drops in 5m) | High |
| Snort: Packets bypassed – Snort down | High |
| Snort: No traffic passed through Snort for 10m (and it passed over `{$SNORT.PASSED.MIN}` pps during the last day) | High |
| Snort: Packets bypassed – Snort busy (over `{$SNORT.BYPASS.BUSY.MAX}` pps) | Warning |
| Snort: IPS fail-close drops | High |
| Snort: Busy/Down drops growing (`{$SNORT.DROP.GROWTH}`× over 24h average) | Average |
| Snort: High CPU utilization (over `{$SNORT.CPU.MAX.WARN}` % for 5m) | Warning |
| Snort: Instance is busy (over `{$SNORT.BUSY.MAX}` drops in 5m) | Warning |
| Snort: No CPU data for 10m | Warning |
| Snort: High intrusion events rate (over `{$SNORT.IPS.RATE.WARN}`) | Info |

The growth trigger recovers once the hourly average drops below 2× the 24-hour average. It needs a day of data before it gives meaningful results.

The *No traffic passed* trigger also fires on the unit that becomes standby after an HA failover. That is expected, because a failover is worth knowing about as well.

**Graphs**: Snort CPU (Snort + system), Passed / Blocked packets, Packets bypassed, Flows, ASP drops Busy/Down/Drop, ASP drops Blocklisted/Blocked.

## Macros

| Macro | Default | Meaning |
|-------|---------|---------|
| `{$SNORT.CPU.ROW.FROM.END}` | `1` | Row of the CPU table counted from the end (0 = last) that holds Snort CPU |
| `{$SYSTEM.CPU.ROW.FROM.END}` | `0` | Row that holds system CPU |
| `{$SNORT.CPU.MAX.WARN}` | `85` | Snort CPU threshold in % |
| `{$SNORT.BUSY.MAX}` | `100` | Allowed `snort-busy*` drops in 5 minutes |
| `{$SNORT.DROP.GROWTH}` | `4` | How many times the 24h average the last hour must reach |
| `{$SNORT.DROP.MIN}` | `500` | Minimum hourly average (drops per 2 min) for the growth trigger to fire |
| `{$SNORT.IPS.RATE.WARN}` | `50` | Intrusion events rate threshold |
| `{$SNORT.BYPASS.BUSY.MAX}` | `50` | Packets/s bypassed because Snort is busy (5m average) |
| `{$SNORT.PASSED.MIN}` | `100` | Passed packets/s during the last day that arm the *No traffic passed* trigger |
| `{$SNORT.OUTAGE.POLLS}` | `6` | Polls (every 2 min) out of the last 15 minutes that must have busy/down drops for the *Stuck or down* trigger |
| `{$SNORT.OUTAGE.DROPS}` | `1000` | Busy/down drops in 15 minutes needed for the *Stuck or down* trigger |

## How the CPU rows work

FTD returns one row per CPU core in `cpmCPUTotalTable` (`n` rows) and then four summary rows. Snort is row `n+3` and system processes are row `n+4`. Because `n` depends on the model, the template does not use a fixed index. It walks the whole table and takes the second-to-last row (Snort) and the last row (system).

Example from a CSF-1220CX (FTD 7.6.10), 12 rows:

```
.1.3.6.1.4.1.9.9.109.1.1.1.1.7.11 = Gauge32: 20   <- Snort
.1.3.6.1.4.1.9.9.109.1.1.1.1.7.12 = Gauge32: 37   <- System
```

After linking the template, compare *Snort: CPU utilization* with the Snort CPU in FMC (*System → Health → Monitor*). If it does not match on your model, change `{$SNORT.CPU.ROW.FROM.END}` on the host.

## Requirements

- Zabbix server / proxy **8.0** (the export uses `walk[]` SNMP items and *SNMP walk to JSON* preprocessing, available since 6.4/7.0)
- SNMPv2c or SNMPv3 enabled on the FTD (FMC: *Devices → Platform Settings → SNMP*), with the Zabbix server / proxy allowed as an SNMP host
- Tested on Cisco Secure Firewall 1220CX, FTD 7.6.6 and 7.6.10

## Installation

1. **Enable SNMP on the FTD** in the FMC platform settings and deploy.
2. **Import the template**: *Data collection → Templates → Import* → `template_cisco_ftd_snort.yaml`
3. **Link** `APP Cisco FW Snort monitoring` to the FTD hosts. The host needs an SNMP interface.
4. Verify Snort CPU against FMC (see above).

## Quick test from the Zabbix server

```bash
A="-v3 -l authPriv -u <user> -a SHA-256 -A <auth> -x AES-256 -X <priv> -On"
snmpwalk $A <ftd-ip> 1.3.6.1.4.1.9.9.109.1.1.1.1.7          # CPU, Snort = second-to-last row
snmpget  $A <ftd-ip> 1.3.6.1.4.1.9.9.491.1.5.3.2.1.0        # intrusion events rate
snmpwalk $A <ftd-ip> 1.3.6.1.4.1.9.9.491.1.5.3.3.1 | grep -A2 -E '"snort-(down|busy|drop)"'
```

## Snort statistics OIDs

The counters under `1.3.6.1.4.1.9.9.491.1.5.3.1` are Counter64 values. Their meaning was matched against the FMC Health Monitor graphs on a live FTD 7.6:

| Index | FMC graph |
|-------|-----------|
| `.1.0` | Passed packets |
| `.2.0` | Blocked packets |
| `.3.0` | Injected packets |
| `.4.0` | Packets bypassed due to Snort busy |
| `.5.0` | Packets bypassed due to Snort down |
| `.8.0` | Start of flows |
| `.9.0` | End of flow |
| `.10.0` | Denied flows |

Indexes `.6`, `.7`, `.11` and `.12` have no clear match in FMC and are not monitored.

## What SNMP does not provide

- Snort memory, the number of Snort instances and the state of the individual Snort processes. Use the FMC REST API health metrics for those.
- Details of intrusion events (signature, source and destination IP). Those are in syslog message 430001.

## Alerting

Only one trigger carries the tag `notify: it-networking`: **Snort: Stuck or down for 15m – manual restart likely needed**. It fires when any of these is true:

- Snort drops packets as busy or down (`snort-busy*`, `snort-down*`) in at least `{$SNORT.OUTAGE.POLLS}` of the polls in the last 15 minutes, more than `{$SNORT.OUTAGE.DROPS}` in total
- traffic bypasses Snort because it is down for 15 minutes
- Snort passes no traffic for 15 minutes, although it did during the last day

It recovers after 10 minutes without busy/down drops and bypass, with traffic passing again.

Use the tag in an action condition (*Tag name `notify` equals `it-networking`*) to send this problem, for example by SMS, to the network team.

Why not the other triggers: in practice `snort-busy-not-fp` drops come in short bursts of a few minutes that Snort handles on its own, with no impact on traffic. Alerting on *Instance is busy* or *High CPU* by SMS meant dozens of messages a week. A stuck Snort looks different: Snort CPU sits at a constant higher level and busy drops keep coming for tens of minutes until the instance is restarted. The other triggers stay in the template, so you still see them in the problem view and on dashboards.

## License

MIT
