# Routing security and IPv6 — 5GN

Numbers only. Each figure lists its source, the exact URL queried and the UTC retrieval time.

## Registry holder(s) and allocations (APNIC RDAP)

- **5G NETWORK OPERATIONS PTY LTD** (ORG-NOPL2-AP) — 18 ASNs; 52 IPv4 blocks; 16 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-NOPL2-AP (retrieved 2026-11-26T09:08:57Z)

## Totals

| Measure | Value | Source |
|---|---|---|
| ASNs held | 18 | APNIC RDAP |
| IPv4 blocks registered | 52 | APNIC RDAP |
| IPv6 blocks registered | 16 | APNIC RDAP |
| IPv4 prefixes routed (originated by these ASNs) | 141 | RIPEstat announced-prefixes |
| IPv6 prefixes routed | 19 | RIPEstat announced-prefixes |
| ROAs (VRPs) inside registered IPv4 blocks | 87 | https://rpki.cloudflare.com/rpki.json (version 2026-11-26T08:23:45Z; retrieved 2026-11-26T08:52:48Z) |
| ROAs (VRPs) inside registered IPv6 blocks | 29 | same |
| RPKI status of announcements, valid / invalid / not-found (counted per origin-ASN + prefix pair) | 138 / 1 / 21 | route-origin validation (RFC 6811) of RIPEstat prefixes against the RPKI data set above |
| ASNs with an ASPA object | 0 of 18 | https://rpki.cloudflare.com/rpki.json (`aspas`) |
| MANRS participation | not collected | manrs.org returned a bot challenge (HTTP 403) to automated requests on 2026-10-01 |

## Per ASN

| ASN | Economy | Routed v4 | Routed v6 | RPKI valid/invalid/not-found | ASPA | APNIC Labs ROV (I-ROV) | APNIC Labs IPv6 |
|---|---|---|---|---|---|---|---|
| AS9412 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9667 | AU | 7 | 0 | 7/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-03-04 | seen=1.25, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-03-04 |
| AS9736 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17467 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS18099 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS24330 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS24446 | AU | 16 | 0 | 16/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2025-08-25 | seen=2.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2025-08-25 |
| AS24557 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2016-10-04 |
| AS38318 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38877 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS45214 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS56163 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2020-08-24 | seen=1.357143, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-06-22 |
| AS63956 | AU | 82 | 9 | 74/1/16 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-11-21 | seen=1.8, capable_pc=5.555556, preferred_pc=0.0 (30-day); series date 2026-11-20 |
| AS132393 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2018-05-05 |
| AS133332 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.2, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-02-08 |
| AS133480 | AU | 35 | 10 | 40/0/5 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-11-25 | seen=8.0, capable_pc=3.125, preferred_pc=3.125 (30-day); series date 2026-11-25 |
| AS134441 | AU | 1 | 0 | 1/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-10-29 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-10-29 |
| AS136811 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |

## Source queries

- AS9412: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9412 (2026-11-26T09:09:01Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9412 (2026-11-26T09:09:05Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9412 (2026-11-26T09:09:06Z)
- AS9667: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9667 (2026-11-26T09:09:08Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9667 (2026-11-26T09:09:13Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9667 (2026-11-26T09:09:15Z)
- AS9736: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9736 (2026-11-26T09:09:17Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9736 (2026-11-26T09:09:25Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9736 (2026-11-26T09:09:26Z)
- AS17467: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17467 (2026-11-26T09:09:28Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17467 (2026-11-26T09:09:33Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17467 (2026-11-26T09:09:35Z)
- AS18099: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18099 (2026-11-26T09:09:36Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18099 (2026-11-26T09:09:45Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18099 (2026-11-26T09:09:46Z)
- AS24330: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24330 (2026-11-26T09:09:48Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24330 (2026-11-26T09:09:53Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24330 (2026-11-26T09:09:54Z)
- AS24446: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24446 (2026-11-26T09:09:56Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24446 (2026-11-26T09:10:04Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24446 (2026-11-26T09:10:06Z)
- AS24557: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24557 (2026-11-26T09:10:08Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24557 (2026-11-26T09:10:13Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24557 (2026-11-26T09:10:15Z)
- AS38318: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38318 (2026-11-26T09:10:17Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38318 (2026-11-26T09:10:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38318 (2026-11-26T09:10:23Z)
- AS38877: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38877 (2026-11-26T09:10:25Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38877 (2026-11-26T09:10:30Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38877 (2026-11-26T09:10:31Z)
- AS45214: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45214 (2026-11-26T09:10:33Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45214 (2026-11-26T09:10:41Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45214 (2026-11-26T09:10:42Z)
- AS56163: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS56163 (2026-11-26T09:10:44Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU56163 (2026-11-26T09:10:49Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU56163 (2026-11-26T09:10:51Z)
- AS63956: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS63956 (2026-11-26T09:10:53Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU63956 (2026-11-26T09:10:57Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU63956 (2026-11-26T09:10:59Z)
- AS132393: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS132393 (2026-11-26T09:11:01Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU132393 (2026-11-26T09:11:05Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU132393 (2026-11-26T09:11:07Z)
- AS133332: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS133332 (2026-11-26T09:11:09Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU133332 (2026-11-26T09:11:13Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU133332 (2026-11-26T09:11:15Z)
- AS133480: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS133480 (2026-11-26T09:11:25Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU133480 (2026-11-26T09:11:30Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU133480 (2026-11-26T09:11:33Z)
- AS134441: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS134441 (2026-11-26T09:11:35Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU134441 (2026-11-26T09:11:43Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU134441 (2026-11-26T09:11:44Z)
- AS136811: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS136811 (2026-11-26T09:11:49Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU136811 (2026-11-26T09:11:54Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU136811 (2026-11-26T09:11:55Z)

APNIC Labs data: "(c) APNIC Pty/Ltd. re-use with attribution permitted". RIPEstat data used under the RIPEstat Service Terms and Conditions.
