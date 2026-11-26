# Routing security and IPv6 — TPG

Numbers only. Each figure lists its source, the exact URL queried and the UTC retrieval time.

## Registry holder(s) and allocations (APNIC RDAP)

- **TPG Internet Pty Ltd** (ORG-TIPL2-AP) — 16 ASNs; 998 IPv4 blocks; 10 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-TIPL2-AP (retrieved 2026-11-26T08:55:26Z)

## Totals

| Measure | Value | Source |
|---|---|---|
| ASNs held | 16 | APNIC RDAP |
| IPv4 blocks registered | 998 | APNIC RDAP |
| IPv6 blocks registered | 10 | APNIC RDAP |
| IPv4 prefixes routed (originated by these ASNs) | 4650 | RIPEstat announced-prefixes |
| IPv6 prefixes routed | 417 | RIPEstat announced-prefixes |
| ROAs (VRPs) inside registered IPv4 blocks | 385 | https://rpki.cloudflare.com/rpki.json (version 2026-11-26T08:23:45Z; retrieved 2026-11-26T08:52:48Z) |
| ROAs (VRPs) inside registered IPv6 blocks | 0 | same |
| RPKI status of announcements, valid / invalid / not-found (counted per origin-ASN + prefix pair) | 1862 / 0 / 3205 | route-origin validation (RFC 6811) of RIPEstat prefixes against the RPKI data set above |
| ASNs with an ASPA object | 0 of 16 | https://rpki.cloudflare.com/rpki.json (`aspas`) |
| MANRS participation | not collected | manrs.org returned a bot challenge (HTTP 403) to automated requests on 2026-10-01 |

## Per ASN

| ASN | Economy | Routed v4 | Routed v6 | RPKI valid/invalid/not-found | ASPA | APNIC Labs ROV (I-ROV) | APNIC Labs IPv6 |
|---|---|---|---|---|---|---|---|
| AS7545 | AU | 4639 | 417 | 1851/0/3205 | none | seen=605, filter_rate=0.412699 (28-day); series date 2026-11-25 | seen=26012.233333, capable_pc=15.484894, preferred_pc=12.375587 (30-day); series date 2026-11-25 |
| AS9476 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2020-08-28 | seen=6.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2018-05-16 |
| AS9722 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9894 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17999 | AU | 1 | 0 | 1/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS18374 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS18398 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23718 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23741 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23745 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23970 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23997 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS24343 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS37987 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38046 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38066 | AU | 10 | 0 | 10/0/0 | none | seen=1, filter_rate=50.0 (28-day); series date 2026-11-24 | seen=1.5, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-24 |

## Source queries

- AS7545: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS7545 (2026-11-26T08:56:01Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU7545 (2026-11-26T08:56:06Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU7545 (2026-11-26T08:56:09Z)
- AS9476: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9476 (2026-11-26T08:56:11Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9476 (2026-11-26T08:56:15Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9476 (2026-11-26T08:56:16Z)
- AS9722: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9722 (2026-11-26T08:56:18Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9722 (2026-11-26T08:56:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9722 (2026-11-26T08:56:23Z)
- AS9894: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9894 (2026-11-26T08:56:25Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9894 (2026-11-26T08:56:29Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9894 (2026-11-26T08:56:30Z)
- AS17999: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17999 (2026-11-26T08:56:32Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17999 (2026-11-26T08:56:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17999 (2026-11-26T08:56:37Z)
- AS18374: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18374 (2026-11-26T08:56:39Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18374 (2026-11-26T08:56:42Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18374 (2026-11-26T08:56:44Z)
- AS18398: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18398 (2026-11-26T08:56:46Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18398 (2026-11-26T08:56:49Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18398 (2026-11-26T08:56:50Z)
- AS23718: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23718 (2026-11-26T08:56:52Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23718 (2026-11-26T08:56:56Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23718 (2026-11-26T08:56:57Z)
- AS23741: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23741 (2026-11-26T08:56:59Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23741 (2026-11-26T08:57:04Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23741 (2026-11-26T08:57:05Z)
- AS23745: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23745 (2026-11-26T08:57:07Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23745 (2026-11-26T08:57:11Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23745 (2026-11-26T08:57:12Z)
- AS23970: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23970 (2026-11-26T08:57:14Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23970 (2026-11-26T08:57:17Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23970 (2026-11-26T08:57:19Z)
- AS23997: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23997 (2026-11-26T08:57:21Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23997 (2026-11-26T08:57:25Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23997 (2026-11-26T08:57:26Z)
- AS24343: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24343 (2026-11-26T08:57:28Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24343 (2026-11-26T08:57:32Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24343 (2026-11-26T08:57:33Z)
- AS37987: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS37987 (2026-11-26T08:57:35Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU37987 (2026-11-26T08:57:40Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU37987 (2026-11-26T08:57:41Z)
- AS38046: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38046 (2026-11-26T08:57:43Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38046 (2026-11-26T08:57:47Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38046 (2026-11-26T08:57:48Z)
- AS38066: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38066 (2026-11-26T08:57:50Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38066 (2026-11-26T08:57:55Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38066 (2026-11-26T08:57:57Z)

APNIC Labs data: "(c) APNIC Pty/Ltd. re-use with attribution permitted". RIPEstat data used under the RIPEstat Service Terms and Conditions.
