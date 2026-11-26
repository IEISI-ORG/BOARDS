# Routing security and IPv6 — SWP

Numbers only. Each figure lists its source, the exact URL queried and the UTC retrieval time.

## Registry holder(s) and allocations (APNIC RDAP)

- **Swoop Telecommunications Pty Ltd** (ORG-CC4-AP) — 3 ASNs; 6 IPv4 blocks; 1 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-CC4-AP (retrieved 2026-11-26T09:05:42Z)
- **Anycast Holdings Pty Ltd** (ORG-CIPL2-AP) — 9 ASNs; 32 IPv4 blocks; 10 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-CIPL2-AP (retrieved 2026-11-26T09:05:43Z)

## Totals

| Measure | Value | Source |
|---|---|---|
| ASNs held | 12 | APNIC RDAP |
| IPv4 blocks registered | 38 | APNIC RDAP |
| IPv6 blocks registered | 11 | APNIC RDAP |
| IPv4 prefixes routed (originated by these ASNs) | 134 | RIPEstat announced-prefixes |
| IPv6 prefixes routed | 8 | RIPEstat announced-prefixes |
| ROAs (VRPs) inside registered IPv4 blocks | 90 | https://rpki.cloudflare.com/rpki.json (version 2026-11-26T08:23:45Z; retrieved 2026-11-26T08:52:48Z) |
| ROAs (VRPs) inside registered IPv6 blocks | 7 | same |
| RPKI status of announcements, valid / invalid / not-found (counted per origin-ASN + prefix pair) | 110 / 1 / 31 | route-origin validation (RFC 6811) of RIPEstat prefixes against the RPKI data set above |
| ASNs with an ASPA object | 0 of 12 | https://rpki.cloudflare.com/rpki.json (`aspas`) |
| MANRS participation | not collected | manrs.org returned a bot challenge (HTTP 403) to automated requests on 2026-10-01 |

## Per ASN

| ASN | Economy | Routed v4 | Routed v6 | RPKI valid/invalid/not-found | ASPA | APNIC Labs ROV (I-ROV) | APNIC Labs IPv6 |
|---|---|---|---|---|---|---|---|
| AS9224 | AU | 4 | 0 | 4/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-08-19 | seen=2.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-08-19 |
| AS17551 | AU | 39 | 3 | 39/0/3 | none | seen=4, filter_rate=0.060661 (28-day); series date 2026-11-25 | seen=823.966667, capable_pc=28.787572, preferred_pc=15.955338 (30-day); series date 2026-11-25 |
| AS23874 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS24100 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38330 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2024-02-14 | seen=22.4, capable_pc=0.446429, preferred_pc=0.14881 (30-day); series date 2024-02-12 |
| AS55811 | AU | 4 | 0 | 3/0/1 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-11-24 | seen=4.25, capable_pc=7.352941, preferred_pc=0.0 (30-day); series date 2026-11-24 |
| AS58511 | AU | 10 | 2 | 10/0/2 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-11-25 | seen=12.551724, capable_pc=4.395604, preferred_pc=0.824176 (30-day); series date 2026-11-25 |
| AS132858 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS133556 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2024-03-13 | seen=6.137931, capable_pc=3.370787, preferred_pc=3.370787 (30-day); series date 2024-03-11 |
| AS134743 | AU | 47 | 1 | 23/0/25 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-11-25 | seen=19.1, capable_pc=8.726003, preferred_pc=0.52356 (30-day); series date 2026-11-25 |
| AS136037 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2022-08-19 | seen=4.962963, capable_pc=10.447761, preferred_pc=10.447761 (30-day); series date 2022-08-17 |
| AS137549 | AU | 30 | 2 | 31/1/0 | none | seen=1, filter_rate=0.840336 (28-day); series date 2026-11-25 | seen=26.3, capable_pc=1.901141, preferred_pc=0.633714 (30-day); series date 2026-11-25 |

## Source queries

- AS9224: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9224 (2026-11-26T09:05:49Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9224 (2026-11-26T09:05:54Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9224 (2026-11-26T09:05:58Z)
- AS17551: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17551 (2026-11-26T09:05:59Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17551 (2026-11-26T09:06:07Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17551 (2026-11-26T09:06:09Z)
- AS23874: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23874 (2026-11-26T09:06:12Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23874 (2026-11-26T09:06:16Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23874 (2026-11-26T09:06:17Z)
- AS24100: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24100 (2026-11-26T09:06:19Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24100 (2026-11-26T09:06:24Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24100 (2026-11-26T09:06:25Z)
- AS38330: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38330 (2026-11-26T09:06:27Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38330 (2026-11-26T09:06:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38330 (2026-11-26T09:06:39Z)
- AS55811: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS55811 (2026-11-26T09:06:41Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU55811 (2026-11-26T09:06:50Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU55811 (2026-11-26T09:06:53Z)
- AS58511: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS58511 (2026-11-26T09:06:55Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU58511 (2026-11-26T09:07:03Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU58511 (2026-11-26T09:07:06Z)
- AS132858: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS132858 (2026-11-26T09:07:08Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU132858 (2026-11-26T09:07:17Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU132858 (2026-11-26T09:07:18Z)
- AS133556: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS133556 (2026-11-26T09:07:20Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU133556 (2026-11-26T09:07:25Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU133556 (2026-11-26T09:07:27Z)
- AS134743: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS134743 (2026-11-26T09:07:29Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU134743 (2026-11-26T09:07:34Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU134743 (2026-11-26T09:07:37Z)
- AS136037: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS136037 (2026-11-26T09:07:39Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU136037 (2026-11-26T09:07:44Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU136037 (2026-11-26T09:07:45Z)
- AS137549: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS137549 (2026-11-26T09:07:47Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU137549 (2026-11-26T09:07:52Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU137549 (2026-11-26T09:07:54Z)

APNIC Labs data: "(c) APNIC Pty/Ltd. re-use with attribution permitted". RIPEstat data used under the RIPEstat Service Terms and Conditions.
