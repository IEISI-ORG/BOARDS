# Routing security and IPv6 — SLC

Numbers only. Each figure lists its source, the exact URL queried and the UTC retrieval time.

## Registry holder(s) and allocations (APNIC RDAP)

- **SUPERLOOP (AUSTRALIA) PTY LTD** (ORG-SPL2-AP) — 24 ASNs; 77 IPv4 blocks; 6 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-SPL2-AP (retrieved 2026-11-26T08:58:41Z)

## Totals

| Measure | Value | Source |
|---|---|---|
| ASNs held | 24 | APNIC RDAP |
| IPv4 blocks registered | 77 | APNIC RDAP |
| IPv6 blocks registered | 6 | APNIC RDAP |
| IPv4 prefixes routed (originated by these ASNs) | 232 | RIPEstat announced-prefixes |
| IPv6 prefixes routed | 21 | RIPEstat announced-prefixes |
| ROAs (VRPs) inside registered IPv4 blocks | 267 | https://rpki.cloudflare.com/rpki.json (version 2026-11-26T08:23:45Z; retrieved 2026-11-26T08:52:48Z) |
| ROAs (VRPs) inside registered IPv6 blocks | 4 | same |
| RPKI status of announcements, valid / invalid / not-found (counted per origin-ASN + prefix pair) | 223 / 4 / 26 | route-origin validation (RFC 6811) of RIPEstat prefixes against the RPKI data set above |
| ASNs with an ASPA object | 0 of 24 | https://rpki.cloudflare.com/rpki.json (`aspas`) |
| MANRS participation | not collected | manrs.org returned a bot challenge (HTTP 403) to automated requests on 2026-10-01 |

## Per ASN

| ASN | Economy | Routed v4 | Routed v6 | RPKI valid/invalid/not-found | ASPA | APNIC Labs ROV (I-ROV) | APNIC Labs IPv6 |
|---|---|---|---|---|---|---|---|
| AS7631 | AU | 0 | 0 | 0/0/0 | none | seen=4, filter_rate=100.0 (28-day); series date 2023-09-08 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2023-09-08 |
| AS9499 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2018-12-27 |
| AS9549 | AU | 0 | 0 | 0/0/0 | none | seen=77, filter_rate=43.502825 (28-day); series date 2020-09-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2019-07-15 |
| AS10143 | AU | 76 | 12 | 81/0/7 | none | seen=2805, filter_rate=96.127485 (28-day); series date 2026-11-25 | seen=513.733333, capable_pc=30.729302, preferred_pc=26.200363 (30-day); series date 2026-11-25 |
| AS10223 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2024-06-02 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2024-06-11 |
| AS17438 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17498 | AU | 0 | 0 | 0/0/0 | none | seen=10, filter_rate=100.0 (28-day); series date 2020-08-25 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-03-17 |
| AS17829 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-02-29 |
| AS17907 | AU | 0 | 0 | 0/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2023-06-02 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2023-06-02 |
| AS18201 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2020-09-16 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-09-16 |
| AS23677 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2020-06-10 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2019-04-28 |
| AS23935 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2020-06-17 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-06-17 |
| AS24001 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS24093 | AU | 0 | 0 | 0/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2024-03-11 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2024-03-11 |
| AS24233 | AU | 6 | 0 | 6/0/0 | none | seen=115, filter_rate=98.290598 (28-day); series date 2026-11-25 | seen=18.166667, capable_pc=21.651376, preferred_pc=4.40367 (30-day); series date 2026-11-25 |
| AS24240 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38167 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=4.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2015-07-07 |
| AS38195 | AU | 150 | 9 | 136/4/19 | none | seen=38887, filter_rate=93.426711 (28-day); series date 2026-11-25 | seen=6142.7, capable_pc=40.494679, preferred_pc=34.021956 (30-day); series date 2026-11-25 |
| AS38570 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.25, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2019-01-14 |
| AS55411 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-04-02 |
| AS131185 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS132109 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS133123 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS133389 | AU | 0 | 0 | 0/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2026-02-09 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-02-09 |

## Source queries

- AS7631: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS7631 (2026-11-26T08:58:47Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU7631 (2026-11-26T08:58:51Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU7631 (2026-11-26T08:58:53Z)
- AS9499: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9499 (2026-11-26T08:58:54Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9499 (2026-11-26T08:58:58Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9499 (2026-11-26T08:59:00Z)
- AS9549: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9549 (2026-11-26T08:59:02Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9549 (2026-11-26T08:59:07Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9549 (2026-11-26T08:59:09Z)
- AS10143: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10143 (2026-11-26T08:59:11Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10143 (2026-11-26T08:59:15Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10143 (2026-11-26T08:59:17Z)
- AS10223: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10223 (2026-11-26T08:59:19Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10223 (2026-11-26T08:59:23Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10223 (2026-11-26T08:59:25Z)
- AS17438: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17438 (2026-11-26T08:59:27Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17438 (2026-11-26T08:59:30Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17438 (2026-11-26T08:59:31Z)
- AS17498: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17498 (2026-11-26T08:59:33Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17498 (2026-11-26T08:59:37Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17498 (2026-11-26T08:59:38Z)
- AS17829: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17829 (2026-11-26T08:59:41Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17829 (2026-11-26T08:59:44Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17829 (2026-11-26T08:59:46Z)
- AS17907: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17907 (2026-11-26T08:59:48Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17907 (2026-11-26T08:59:53Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17907 (2026-11-26T08:59:55Z)
- AS18201: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18201 (2026-11-26T08:59:57Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18201 (2026-11-26T09:00:01Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18201 (2026-11-26T09:00:03Z)
- AS23677: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23677 (2026-11-26T09:00:09Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23677 (2026-11-26T09:00:13Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23677 (2026-11-26T09:00:14Z)
- AS23935: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23935 (2026-11-26T09:00:37Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23935 (2026-11-26T09:00:41Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23935 (2026-11-26T09:00:43Z)
- AS24001: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24001 (2026-11-26T09:00:45Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24001 (2026-11-26T09:00:49Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24001 (2026-11-26T09:00:50Z)
- AS24093: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24093 (2026-11-26T09:00:52Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24093 (2026-11-26T09:00:56Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24093 (2026-11-26T09:00:58Z)
- AS24233: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24233 (2026-11-26T09:01:00Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24233 (2026-11-26T09:01:04Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24233 (2026-11-26T09:01:06Z)
- AS24240: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24240 (2026-11-26T09:01:11Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24240 (2026-11-26T09:01:16Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24240 (2026-11-26T09:01:17Z)
- AS38167: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38167 (2026-11-26T09:01:19Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38167 (2026-11-26T09:01:23Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38167 (2026-11-26T09:01:24Z)
- AS38195: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38195 (2026-11-26T09:01:26Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38195 (2026-11-26T09:01:31Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38195 (2026-11-26T09:01:34Z)
- AS38570: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38570 (2026-11-26T09:01:36Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38570 (2026-11-26T09:01:41Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38570 (2026-11-26T09:01:42Z)
- AS55411: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS55411 (2026-11-26T09:01:44Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU55411 (2026-11-26T09:01:49Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU55411 (2026-11-26T09:01:50Z)
- AS131185: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS131185 (2026-11-26T09:02:06Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU131185 (2026-11-26T09:02:11Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU131185 (2026-11-26T09:02:12Z)
- AS132109: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS132109 (2026-11-26T09:02:13Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU132109 (2026-11-26T09:02:20Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU132109 (2026-11-26T09:02:21Z)
- AS133123: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS133123 (2026-11-26T09:02:23Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU133123 (2026-11-26T09:02:27Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU133123 (2026-11-26T09:02:28Z)
- AS133389: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS133389 (2026-11-26T09:02:30Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU133389 (2026-11-26T09:02:35Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU133389 (2026-11-26T09:02:37Z)

APNIC Labs data: "(c) APNIC Pty/Ltd. re-use with attribution permitted". RIPEstat data used under the RIPEstat Service Terms and Conditions.
