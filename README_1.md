# Zabbix template for Sophos Firewall (SFOS) over SNMP

Zabbix template for **Sophos Firewall (SFOS)**: XGS and XG appliances, virtual (SFV) and Home edition (SFVH).
It monitors interfaces, WAN reachability, IPsec and SSL VPN, all 21 SFOS services, licenses, HA, hardware health
and SNMP security, and includes a four-page dashboard.

This template is based on **Sophos XGS Firewall SNMP 2.0.2** by Richard Roderick (10D Tech), released under the
MIT License, and extends it. See [What this version adds](#what-this-version-adds) and [License](#license).

| | |
|---|---|
| Template | `Sophos SFOS by SNMP` (plus the optional `Zabbix Internet Uplink`) |
| Zabbix | 7.0 or later (export format 7.0; imports into 7.2 and 7.4) |
| SNMP | v2c or v3 |
| Tested on | SFVH (Home edition, virtual), SFOS 22.0.3 MR-3 Build 576, SNMPv2c |
| Contents | 83 items, 9 discovery rules (75 item prototypes), 97 triggers, a 4-page dashboard |

## Repository layout

```
zabbix-sophos-sfos/
├── README.md                          This file
├── LICENSE                            MIT License of the original template (keep it with the template)
└── zbx_template_sophos_sfos_snmp.yaml Template with dashboard (import this)
```

## What it monitors

**Availability and WAN**
- ICMP reachability, loss and response time for the host address (WAN1) and up to three more WAN addresses
- One root-cause alert per failure: an unreachable firewall suppresses everything else on it; a port going down
  suppresses its VLANs and the IPsec tunnels using it
- Optional *Zabbix Internet Uplink* host: one alert when the Zabbix server itself loses internet, instead of every
  firewall alerting

**Interfaces**
- Ports, VLANs, bridges and LAGs keyed by interface name (SFOS renumbers ifIndex when tunnel interfaces change)
- Link state, traffic, errors, discards, speed; weekly and monthly WAN usage, peak, 95th percentile and availability
- Traffic for route-based IPsec (`xfrmN`) and SSL VPN (`tunN`) interfaces

**VPN**
- IPsec site-to-site and tunnel-interface connections by name: connection and activation status, with the local
  gateway port as parent. Remote-access connections are left out so idle clients don't show as down.
- Optional peer correlation between firewalls you monitor (see `{$SFOS.VPN.GROUP}`)

**System**
- CPU, memory, swap and disk (percent and capacity), uptime and restarts, firmware changes, live users
- Clock drift against the Zabbix server
- Web proxy, FTP, SMTP, POP3 and IMAP hits per second
- IPS and web filter signature versions, with an alert when IPS signatures stop updating

**Services, licenses, HA, hardware, wireless**
- All 21 SFOS services from the MIB; alerts on dead or frozen, and on not running where you mark a service as expected
- License status and days until expiry, for licenses the firewall holds
- HA mode, state and failover
- Hardware sensors on SFOS v22+ appliances: temperatures, fans, power supplies, PoE (none on virtual firewalls)
- Access points managed by the firewall: connected or disconnected, clients per AP

**Security**
- SNMP authentication failures (wrong community, unknown SNMPv3 user, wrong key)
- SNMP trap fallback item for SFOS notifications

## What this version adds

| Area | Added or changed |
|---|---|
| Dashboard | Four-page dashboard (none in the original) |
| Services | 9 more services, so all 21 in the MIB: POP3, IMAP4, SMTP and FTP proxies, web proxy, anti-spam, Tomcat, dynamic routing, gateway detection (DGD). DGD dead or frozen is High, because multi-WAN failover depends on it |
| SSL VPN | `tunN` interfaces get traffic graphs, next to IPsec `xfrmN` |
| Clock | Firewall time vs Zabbix (`hrSystemDate`, time zone aware) |
| Security | SNMP authentication failure counters and alert |
| Capacity | Disk, memory and swap size alongside the percentages |
| Proxy | Web, FTP, SMTP, POP3 and IMAP hits per second |
| Wireless | Managed access point discovery, status and clients |
| Traps | Fallback item for SFOS notifications |
| Defaults | ICMP response time warning 0.2 s (was 0.15 s) |
| Name | Template renamed to `Sophos SFOS by SNMP`; item keys and internal IDs are unchanged from the original |

## Firewall configuration

### SNMPv2c (used in testing)

1. **Administration → SNMP → Community → Add:** a non-default community name, the Zabbix server or proxy IP as
   the IP address, protocol **v2c**.
2. **Administration → Device access:** tick **SNMP** (and **Ping/Ping6**) for the **LAN** zone only.

SFOS ties a v2c community to one manager IP. SNMPv3 users cannot be limited to source IPs on SFOS, so if you use
v3, allow SNMP only in internal zones.

### SNMPv3

**Administration → SNMP → SNMPv3 users → Add:** authentication SHA or SHA-256, encryption AES. Allow SNMP only in
internal zones as above.

### Check from the Zabbix server or proxy

```bash
snmpget -v2c -c '<community>' <firewall> 1.3.6.1.2.1.1.5.0 1.3.6.1.4.1.2604.5.1.1.3.0
```

The second value is the SFOS firmware version.

## Zabbix setup

1. **Data collection → Templates → Import:** choose `zbx_template_sophos_sfos_snmp.yaml`, keep **Update existing**
   and **Create new** ticked.
2. **Create host:** SNMP interface with the firewall's address, SNMPv2 with `{$SNMP_COMMUNITY}` (store it as a
   secret host macro) or SNMPv3. Link **Sophos SFOS by SNMP**.
3. On the SNMP interface set **Max repetition count** to **50**. The template walks whole tables, and this keeps
   each walk to one or two round trips.
4. Optional: create a host for **Zabbix Internet Uplink** (see below).
5. After discovery runs (or **Execute now** on each discovery rule), check **Latest data**, then open the dashboard
   from **Monitoring → Hosts → Dashboards**.

### Optional: Zabbix Internet Uplink host

If you monitor firewalls over the internet, create a host such as `Zabbix uplink`, give it any interface (for
example an agent interface on 127.0.0.1), and link **Zabbix Internet Uplink**. It pings three public targets. When all
fail, every firewall's reachability alerts are suppressed and you get one Disaster alert instead.

## Per-host settings

| Setting | Macro |
|---|---|
| Extra WAN addresses | `{$SFOS.WAN2.ADDRESS}` = public IP or DNS name, and `{$SFOS.WAN2.CHECK}` = `1` (same for WAN3, WAN4) |
| WAN interfaces for usage reports | `{$NET.IF.WAN.MATCHES}`, e.g. `^Port2$` |
| ISP bandwidth for utilization | `{$NET.IF.WAN.DOWN.MBPS}` and `{$NET.IF.WAN.UP.MBPS}` (context per interface) |
| Services that must run | `{$SFOS.SERVICE.EXPECTED:"<service>"}` = `1`, e.g. `"dgd"` on multi-WAN, `"ipsec"` on VPN hubs |
| Silence one license | `{$SFOS.LIC.CONTROL:"<license name>"}` = `0` |
| Silence one VPN connection | add it to `{$SFOS.VPN.NAME.NOT_MATCHES}` |
| Silence an interface | `{$NET.IF.CONTROL:"<ifname>"}` = `0` |
| VPN peer correlation | `{$SFOS.VPN.GROUP}` = a shared code on firewalls that build tunnels to each other |
| Higher-latency WAN | `{$ICMP.RESPONSE.TIME.WARN:"WAN2"}` = e.g. `0.6` |

Service contexts: dns, ha, ips, sslvpn, ipsec, database, network, av, webserver, ntp, logging, ssh, pop3, imap4,
smtp, ftp, http, antispam, tomcat, drouting, dgd.

## Notes for Home edition and virtual firewalls

- **Licenses:** Home edition reports its subscriptions as *evaluating* with an expiry of Dec 31 2999. The template
  treats that as valid and does not alert. Subscriptions shown as *not subscribed* are not discovered.
- **Web filter signatures:** Home edition reports *Not Available*, so the web filter signature-age check is off by
  default (`{$SFOS.SIG.WEBCAT.CHECK}` = 0).
- **HA and hardware sensors:** none on a standalone virtual firewall; those items stay empty and never alert.
- **Anti-spam and HA services** report *untouched* (unused) and show grey on the dashboard.
- **REST API features** (interface names and zones) need SFOS v23 or later. On v22 leave `{$SFOS.API.URL}` and
  `{$SFOS.API.KEY}` empty.

## Dashboard

The template includes **Sophos SFOS overview**:

| Page | Content |
|---|---|
| Overview | Reachability, uptime, live users, model, firmware, IPS version; gauges for CPU, memory, swap, disk, WAN1 loss and response time; interface and VPN status honeycombs; traffic, resource and WAN latency graphs |
| Interfaces and WAN | Link state and traffic per interface, traffic, errors and discards graphs, WAN loss and latency |
| VPN and users | IPsec connection status, IPsec and SSL VPN tunnel traffic, live users, proxy hit rates |
| Services, licenses and security | All 21 services (green running, grey unused, red stopped or dead), days until license expiry, firewall clock, web filter version, SNMP authentication failures, temperatures |

## Macro reference

| Macro | Default | Description |
|---|---|---|
| `{$CPU.UTIL.CRIT}` | `90` |  |
| `{$ICMP.LOSS.WARN}` | `20` | Packet loss (%) sustained for 5 minutes before a Warning. Per WAN with context, e.g. {$ICMP.LOSS.WARN:"WAN2"}. |
| `{$ICMP.RESPONSE.TIME.WARN}` | `0.2` | Average response time in seconds over 5 minutes before a Warning. Per WAN with context, e.g. {$ICMP.RESPONSE.TIME.WARN:"WAN2"} = 0.6 for an LTE backup. |
| `{$NET.IF.CHILD.DOWN.TIME}` | `3m` | How long a VLAN must be down (with parent up) before alerting. Keep longer than {$NET.IF.DOWN.TIME}. |
| `{$NET.IF.CONTROL}` | `1` | Set to 0 with context, e.g. {$NET.IF.CONTROL:"Port7"}=0, to silence link alerts for one interface. |
| `{$NET.IF.DISCARDS.WARN}` | `10` | Outbound discarded packets per second, sustained for 5 minutes, before a Warning. Outbound discards mean a full send queue (congestion). |
| `{$NET.IF.DOWN.TIME}` | `2m` | How long a port that had link must be down before alerting. |
| `{$NET.IF.ERRORS.WARN}` | `2` | Errors per second threshold. |
| `{$NET.IF.IFADMINSTATUS.MATCHES}` | `^1$` | Discover admin-up interfaces only. |
| `{$NET.IF.IFNAME.MATCHES}` | `^.+$` |  |
| `{$NET.IF.IFNAME.NOT_MATCHES}` | `^(lo\|xfrm[0-9]+\|ipsec[0-9]+\|tun[0-9]+\|gre[0-9]+\|gretap[0-9]+\|erspan[0-9]+\|sit[0-9]+\|ip6tnl[0-9]+\|ip6gre[0-9]+\|ip_vti[0-9]+\|ip6_vti[0-9]+\|dummy[0-9]+\|ifb[0-9]+\|teql[0-9]+\|imq[0-9]+\|oct[0-9]+\|mv-[a-z0-9]+\|mvmgmt[0-9]+\|pport_[a-z0-9_]+\|spq)$` | Loopback, xfrm tunnel, kernel virtual and XGS internal interfaces (oct0 to the Xstream Flow Processor; switch-chip mv-pcimux0, mvmgmt0, pport_*, spq). |
| `{$NET.IF.IFOPERSTATUS.NOT_MATCHES}` | `^6$` | Ignore notPresent(6). |
| `{$NET.IF.IN.DISCARDS.WARN}` | `0` | Inbound discarded packets per second before a Warning; 0 = never alert on inbound discards (the default, since Sophos counts unhandled traffic such as LLDP or unused IPv6 as inbound discards). Set per port with context. |
| `{$NET.IF.LINK.SEEN.WINDOW}` | `30d` | "Link down" alerts only for interfaces that had link within this window, so ports that were never connected (for example empty bridge members) stay quiet. |
| `{$NET.IF.VPN.MATCHES}` | `^reds[0-9]+$` | Interfaces that are VPN tunnels but report as Ethernet (RED tunnels). They get link state and traffic only, with no error, discard or speed items. |
| `{$NET.IF.WAN.BUSY.PCT}` | `80` | Utilization (% of the plan speed) above which WAN time counts as busy in the reports. |
| `{$NET.IF.WAN.DOWN.MBPS}` | `0` | Plan download speed in Mbps, set per WAN port with context, e.g. {$NET.IF.WAN.DOWN.MBPS:"Port2"} = 500. 0 = not set; utilization items read 0. |
| `{$NET.IF.WAN.MATCHES}` | `^$` | Set on each host to the WAN port names, e.g. ^(Port2\|Port3)$. Default matches nothing, so no WAN usage items are created until you set it. |
| `{$NET.IF.WAN.UP.MBPS}` | `0` | Plan upload speed in Mbps, set per WAN port with context, e.g. {$NET.IF.WAN.UP.MBPS:"Port2"} = 50. 0 = not set; utilization items read 0. |
| `{$NET.IF.WAN.ZONE.MATCHES}` | `^WAN$` | With the REST API on, interfaces in a zone matching this regex are treated as WAN. Set to ^$ to use names only. |
| `{$NET.IF.XFRM.MATCHES}` | `^(xfrm[0-9]+\|tun[0-9]+)$` | Tunnel interfaces that get traffic graphs only: xfrm (route-based IPsec) and tun (SSL VPN). |
| `{$SFOS.API.INTERVAL}` | `5m` | How often the REST API is polled for interface zones and API health. |
| `{$SFOS.API.KEY}` | (empty) | SFOS v23 REST API key (read-only admin). Set on each host as Secret text. Empty = REST API features off. |
| `{$SFOS.API.PORT}` | `4444` | Firewall web admin port for the REST API poll. The address comes from the host interface. |
| `{$SFOS.API.URL}` | (empty) | Optional. Only needed for interface names on SNMP items (including xfrm tunnels) and WAN-by-zone, because discovery rules cannot see the host address. e.g. https://172.16.1.4:4444. Also overrides the address the API poll uses. |
| `{$SFOS.DISK.PUSED.MAX}` | `85` |  |
| `{$SFOS.FAN.CONTROL}` | `1` | Set to 0 with context, e.g. {$SFOS.FAN.CONTROL:"Fan 2"}=0, for a fan position that is not fitted. |
| `{$SFOS.LIC.ACTIVE.LOOKBACK}` | `365d` | How far back the expired alert looks for the license having been subscribed or in trial. Licenses not seen active in this window do not alert. Keep it under the status history (400d). |
| `{$SFOS.LIC.CONTROL}` | `1` | Set to 0 with the license name as context, e.g. {$SFOS.LIC.CONTROL:"Web Protection"}, to stop alerts for one license. |
| `{$SFOS.LIC.EXPIRY.CRIT}` | `7` | Days before expiry for the High alert. |
| `{$SFOS.LIC.EXPIRY.WARN}` | `30` | Days before expiry for the Warning alert. |
| `{$SFOS.LIC.STATUS.MATCHES}` | `^(1\|3\|4\|5)$` | License statuses to discover: 1 evaluating, 3 subscribed, 4 expired, 5 deactivated. 0 none and 2 not subscribed are left out. |
| `{$SFOS.MEMORY.PUSED.MAX}` | `90` |  |
| `{$SFOS.OUTAGE.DISASTER.TIME}` | `10m` | Time every enabled WAN address must be unreachable before "Unavailable by ICMP ping for ..." (Disaster). |
| `{$SFOS.POE.UTIL.WARN}` | `90` | Warn when a PoE port uses more than this percent of its configured limit. |
| `{$SFOS.SERVICE.DOWN.TIME}` | `15m` | How long an expected service may report anything other than running before it alerts. |
| `{$SFOS.SERVICE.EXPECTED}` | `0` | Set to 1 with the service as context on hosts where it must run, e.g. {$SFOS.SERVICE.EXPECTED:"ips"}. Contexts: dns, ha, ips, sslvpn, ipsec, database, network, av, webserver, ntp, logging, ssh, pop3, imap4, smtp, ftp, http, antispam, tomcat, drouting, dgd. |
| `{$SFOS.SIG.IPS.CHECK}` | `1` | 0 turns off the stale IPS signature alert. |
| `{$SFOS.SIG.IPS.MAXAGE}` | `7d` | Alert if the IPS signature version has not changed for this long while the IPS service runs. |
| `{$SFOS.SIG.WEBCAT.CHECK}` | `0` | 1 turns on the stale web filter signature alert. Set it on firewalls with Web Protection. |
| `{$SFOS.SIG.WEBCAT.MAXAGE}` | `14d` | Alert if the web filter category version has not changed for this long. |
| `{$SFOS.SNMP.AUTHFAIL.MAX}` | `0` | SNMP authentication failures allowed per 5-minute poll. |
| `{$SFOS.SWAP.PUSED.MAX}` | `80` |  |
| `{$SFOS.TEMP.CRIT}` | `95` | Generic default. Baseline per model and override with context, e.g. {$SFOS.TEMP.CRIT:"NPU"}. |
| `{$SFOS.TEMP.TIME}` | `10m` | How long a temperature must stay above the threshold. |
| `{$SFOS.TEMP.WARN}` | `85` | Generic default. Baseline per model and override with context, e.g. {$SFOS.TEMP.WARN:"CPU"}. |
| `{$SFOS.TIME.DIFF.MAX}` | `120` | Maximum allowed clock difference between the firewall and Zabbix, in seconds. |
| `{$SFOS.UPLINK.WINDOW}` | `2m` | The Zabbix uplink counts as up if it answered within this window. Keep it shorter than the 3 failed pings (about 3 minutes) that raise a firewall alert. |
| `{$SFOS.VPN.CONTROL}` | `1` | Set to 0 with context, e.g. {$SFOS.VPN.CONTROL:"Branch_A"}=0, to silence one tunnel. |
| `{$SFOS.VPN.DOWN.TIME}` | `3m` |  |
| `{$SFOS.VPN.GROUP}` | (empty) | VPN correlation group, e.g. a Client code (letters, digits, . _ -; compared in upper case). Tunnel alerts are only tied to peer firewalls with the same group. Empty = no peer correlation for this firewall. |
| `{$SFOS.VPN.NAME.NOT_MATCHES}` | `^$` | Regex of connection names to skip. |
| `{$SFOS.VPN.NAME.REGEX}` | `^([A-Za-z]+)([0-9]+)_([A-Za-z]+)([0-9]+)$` | Tunnel naming convention, with four groups in order: local site, local WAN, peer site, peer WAN. Default matches AA1_BB2 (AA WAN1 to BB WAN2). Avoid quotes and backslashes. |
| `{$SFOS.VPN.PARENT.CHECK}` | `1` | 1 = tie tunnel alerts to the local gateway interface. 0 (host or per tunnel with context) = plain tunnel-down alert. |
| `{$SFOS.VPN.PARTIAL.TIME}` | `15m` |  |
| `{$SFOS.VPN.PEER.WINDOW}` | `3m` | A peer WAN counts as reachable if it answered ping within this window. |
| `{$SFOS.VPN.TYPE.MATCHES}` | `^(2\|3)$` | 1=host-to-host, 2=site-to-site, 3=tunnel-interface (route-based). |
| `{$SFOS.WAN.DOWN.HIGH.TIME}` | `1h` | Time a single WAN address must be unreachable, while the firewall answers on another WAN, before its High alert. |
| `{$SFOS.WAN2.ADDRESS}` | (empty) | Second WAN address (public IP or DNS name), pinged by Zabbix. Set with {$SFOS.WAN2.CHECK} = 1. WAN1 is always the host interface address. |
| `{$SFOS.WAN2.CHECK}` | `0` | 1 = ping {$SFOS.WAN2.ADDRESS} too. The firewall counts as unavailable only when every WAN that is turned on fails, with a Warning when one fails. |
| `{$SFOS.WAN3.ADDRESS}` | (empty) | WAN3 address (public IP or DNS name). Set with {$SFOS.WAN3.CHECK} = 1. |
| `{$SFOS.WAN3.CHECK}` | `0` | 1 = ping {$SFOS.WAN3.ADDRESS} too, like {$SFOS.WAN2.CHECK}. |
| `{$SFOS.WAN4.ADDRESS}` | (empty) | WAN4 address (public IP or DNS name). Set with {$SFOS.WAN4.CHECK} = 1. |
| `{$SFOS.WAN4.CHECK}` | `0` | 1 = ping {$SFOS.WAN4.ADDRESS} too, like {$SFOS.WAN2.CHECK}. |
| `{$SFOS.ZONE.IFTYPE.NOT_MATCHES}` | `^xfrm$` | Interface types (from the REST API) to leave out of zone tracking. xfrm tunnels come and go. |
| `{$SNMP.TIMEOUT}` | `5m` |  |

## Trigger reference

Discovered triggers are created per interface, VPN connection, license, sensor or access point.

| Severity | Trigger |
|---|---|
| Disaster | Unavailable by ICMP ping for {$SFOS.OUTAGE.DISASTER.TIME} |
| Disaster | Zabbix server has lost internet access |
| High | HA: peer node is in faulty state |
| High | HA: this node is in faulty state |
| High | License {#LIC.NAME} has expired |
| High | Power supply: {#HW.NAME} failed |
| High | Service Gateway detection (DGD) is dead or frozen |
| High | Temperature: {#HW.NAME} above {$SFOS.TEMP.CRIT:"{#HW.NAME}"}°C |
| High | VPN to site {#PEER.SITE}: all tunnels down |
| High | WAN1 (host address) unreachable for {$SFOS.WAN.DOWN.HIGH.TIME} |
| High | WAN2 address unreachable for {$SFOS.WAN.DOWN.HIGH.TIME} |
| High | WAN3 address unreachable for {$SFOS.WAN.DOWN.HIGH.TIME} |
| High | WAN4 address unreachable for {$SFOS.WAN.DOWN.HIGH.TIME} |
| Average | AP {#AP.NAME} ({#AP.MODEL}) disconnected |
| Average | Fan speed: {#HW.NAME} stopped |
| Average | High memory utilization (over {$SFOS.MEMORY.PUSED.MAX}% for 15m) |
| Average | Host address (WAN1) unreachable, reachable on another WAN |
| Average | Interface {#IFLABEL}: Link down |
| Average | License {#LIC.NAME} expires within {$SFOS.LIC.EXPIRY.CRIT:"{#LIC.NAME}"} days |
| Average | Service Anti-spam is dead or frozen |
| Average | Service Anti-spam is not running |
| Average | Service Antivirus is dead or frozen |
| Average | Service Antivirus is not running |
| Average | Service DNS is dead or frozen |
| Average | Service DNS is not running |
| Average | Service Database is dead or frozen |
| Average | Service Database is not running |
| Average | Service Dynamic routing is dead or frozen |
| Average | Service Dynamic routing is not running |
| Average | Service FTP proxy is dead or frozen |
| Average | Service FTP proxy is not running |
| Average | Service Gateway detection (DGD) is not running |
| Average | Service HA is dead or frozen |
| Average | Service HA is not running |
| Average | Service IMAP4 proxy is dead or frozen |
| Average | Service IMAP4 proxy is not running |
| Average | Service IPS is dead or frozen |
| Average | Service IPS is not running |
| Average | Service IPsec VPN is dead or frozen |
| Average | Service IPsec VPN is not running |
| Average | Service Logging is dead or frozen |
| Average | Service Logging is not running |
| Average | Service NTP is dead or frozen |
| Average | Service NTP is not running |
| Average | Service Network is dead or frozen |
| Average | Service Network is not running |
| Average | Service POP3 proxy is dead or frozen |
| Average | Service POP3 proxy is not running |
| Average | Service SMTP proxy is dead or frozen |
| Average | Service SMTP proxy is not running |
| Average | Service SSH is dead or frozen |
| Average | Service SSH is not running |
| Average | Service SSL VPN is dead or frozen |
| Average | Service SSL VPN is not running |
| Average | Service Tomcat is dead or frozen |
| Average | Service Tomcat is not running |
| Average | Service Web proxy is dead or frozen |
| Average | Service Web proxy is not running |
| Average | Service Web server is dead or frozen |
| Average | Service Web server is not running |
| Average | Unavailable by ICMP ping |
| Average | VLAN {#IFLABEL}: Link down (parent {#IFPARENT.LABEL} is up) |
| Average | VPN {#VPN.NAME}: Tunnel down (gateway {#VPN.PARENT} and peer {#VPN.PEER.SITE} WAN{#VPN.PEER.WAN} are up) |
| Average | VPN {#VPN.NAME}: Tunnel down (gateway {#VPN.PARENT} is up) |
| Average | VPN {#VPN.NAME}: Tunnel down (no gateway check) |
| Average | VPN {#VPN.NAME}: Tunnel down (peer {#VPN.PEER.SITE} WAN{#VPN.PEER.WAN} is up, no gateway check) |
| Average | WAN2 address unreachable |
| Average | WAN3 address unreachable |
| Average | WAN4 address unreachable |
| Warning | Firewall clock is out of sync |
| Warning | Firewall has been restarted (uptime < 10m) |
| Warning | HA state changed (now {ITEM.VALUE2}) |
| Warning | High CPU utilization (over {$CPU.UTIL.CRIT}% for 5m) |
| Warning | High ICMP packet loss on WAN1 (host address) (over {$ICMP.LOSS.WARN:"WAN1"}% for 5m) |
| Warning | High ICMP packet loss on WAN2 (over {$ICMP.LOSS.WARN:"WAN2"}% for 5m) |
| Warning | High ICMP packet loss on WAN3 (over {$ICMP.LOSS.WARN:"WAN3"}% for 5m) |
| Warning | High ICMP packet loss on WAN4 (over {$ICMP.LOSS.WARN:"WAN4"}% for 5m) |
| Warning | High ICMP response time on WAN1 (host address) (over {$ICMP.RESPONSE.TIME.WARN:"WAN1"}s for 5m) |
| Warning | High ICMP response time on WAN2 (over {$ICMP.RESPONSE.TIME.WARN:"WAN2"}s for 5m) |
| Warning | High ICMP response time on WAN3 (over {$ICMP.RESPONSE.TIME.WARN:"WAN3"}s for 5m) |
| Warning | High ICMP response time on WAN4 (over {$ICMP.RESPONSE.TIME.WARN:"WAN4"}s for 5m) |
| Warning | High disk utilization (over {$SFOS.DISK.PUSED.MAX}%) |
| Warning | High swap utilization (over {$SFOS.SWAP.PUSED.MAX}% for 30m) |
| Warning | IPS signatures not updated for {$SFOS.SIG.IPS.MAXAGE} |
| Warning | Interface {#IFLABEL}: High error rate (over {$NET.IF.ERRORS.WARN:"{#IFNAME}"}/s for 5m) |
| Warning | Interface {#IFLABEL}: High outbound discard rate (over {$NET.IF.DISCARDS.WARN:"{#IFNAME}"}/s for 5m) |
| Warning | Interface {#IFLABEL}: Zone changed (now {ITEM.VALUE}) |
| Warning | License {#LIC.NAME} expires within {$SFOS.LIC.EXPIRY.WARN:"{#LIC.NAME}"} days |
| Warning | No SNMP data collection |
| Warning | PoE {#HW.NAME}: power near limit (over {$SFOS.POE.UTIL.WARN}%) |
| Warning | SNMP authentication failures |
| Warning | Sophos REST API: requests failing |
| Warning | Temperature: {#HW.NAME} above {$SFOS.TEMP.WARN:"{#HW.NAME}"}°C |
| Warning | VPN {#VPN.NAME}: Tunnel partially active for {$SFOS.VPN.PARTIAL.TIME} |
| Warning | Web filter signatures not updated for {$SFOS.SIG.WEBCAT.MAXAGE} |
| Info | Firmware version changed (now {ITEM.VALUE}) |
| Info | Interface {#IFLABEL}: Ethernet has changed to lower speed |

## Troubleshooting

- **Items Not supported:** hover over the icon for the reason. Single values come from `get[]`; table values are
  split from *Raw* walk items, so if a *Raw* item fails, everything split from it stops too.
- **Timeouts:** set **Max repetition count** to 50 on the SNMP interface. For firewalls polled over the internet,
  raise **Administration → General → Timeouts → SNMP agent** to about 10 s.
- **SNMP authentication failures alert:** something is querying the firewall with a wrong community or SNMPv3
  user, often an old monitoring configuration. The counters cover all sources since the firewall started.
- **Tunnel interfaces renumber:** items are keyed by name, so history stays with the right port or tunnel.

## License

The template is based on *Sophos XGS Firewall SNMP* 2.0.2, Copyright (c) 2026 Richard Roderick (10D Tech),
released under the MIT License. The original license is in [LICENSE](LICENSE) and must stay with the template.
The changes listed under [What this version adds](#what-this-version-adds) are released under the same license.

Sophos and Sophos Firewall are trademarks of Sophos Ltd. Zabbix is a trademark of Zabbix LLC. This project is not
affiliated with or endorsed by either.

## Changelog

**1.0.0**
- Based on Sophos XGS Firewall SNMP 2.0.2 (MIT).
- Added: dashboard, the 9 remaining SFOS services, SSL VPN tunnel traffic, clock drift, SNMP authentication
  failures, disk, memory and swap capacity, proxy hit rates, managed access point discovery, trap fallback.
- Changed: template name, ICMP response time warning default 0.2 s.
- Tested on SFVH, SFOS 22.0.3 MR-3 Build 576.
