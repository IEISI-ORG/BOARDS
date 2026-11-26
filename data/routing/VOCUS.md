# Routing security and IPv6 — VOCUS

Numbers only. Each figure lists its source, the exact URL queried and the UTC retrieval time.

## Registry holder(s) and allocations (APNIC RDAP)

- **VOCUS PTY LTD** (ORG-VPL1-AP) — 52 ASNs; 100 IPv4 blocks; 17 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-VPL1-AP (retrieved 2026-11-26T10:16:08Z)

## Totals

| Measure | Value | Source |
|---|---|---|
| ASNs held | 52 | APNIC RDAP |
| IPv4 blocks registered | 100 | APNIC RDAP |
| IPv6 blocks registered | 17 | APNIC RDAP |
| IPv4 prefixes routed (originated by these ASNs) | 303 | RIPEstat announced-prefixes |
| IPv6 prefixes routed | 28 | RIPEstat announced-prefixes |
| ROAs (VRPs) inside registered IPv4 blocks | 216 | https://rpki.cloudflare.com/rpki.json (version 2026-11-26T08:23:45Z; retrieved 2026-11-26T08:52:48Z) |
| ROAs (VRPs) inside registered IPv6 blocks | 35 | same |
| RPKI status of announcements, valid / invalid / not-found (counted per origin-ASN + prefix pair) | 240 / 5 / 86 | route-origin validation (RFC 6811) of RIPEstat prefixes against the RPKI data set above |
| ASNs with an ASPA object | 3 of 52 | https://rpki.cloudflare.com/rpki.json (`aspas`) |
| MANRS participation | not collected | manrs.org returned a bot challenge (HTTP 403) to automated requests on 2026-10-01 |

## Per ASN

| ASN | Economy | Routed v4 | Routed v6 | RPKI valid/invalid/not-found | ASPA | APNIC Labs ROV (I-ROV) | APNIC Labs IPv6 |
|---|---|---|---|---|---|---|---|
| AS4824 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS4826 | AU | 166 | 7 | 111/5/57 | none | seen=1261, filter_rate=94.740796 (28-day); series date 2026-11-25 | seen=187.533333, capable_pc=7.678635, preferred_pc=1.137576 (30-day); series date 2026-11-25 |
| AS4853 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.833333, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2015-06-18 |
| AS7644 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS7652 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS7694 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9239 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9240 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9324 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9398 | AU | 0 | 0 | 0/0/0 | none | seen=2, filter_rate=100.0 (28-day); series date 2021-05-19 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2021-05-19 |
| AS9443 | AU | 47 | 3 | 50/0/0 | providers: 4826 | seen=49126, filter_rate=94.614999 (28-day); series date 2026-11-25 | seen=8321.133333, capable_pc=61.35943, preferred_pc=57.094386 (30-day); series date 2026-11-25 |
| AS9482 | AU | 0 | 0 | 0/0/0 | none | seen=9, filter_rate=100.0 (28-day); series date 2020-08-27 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2020-02-26 |
| AS9565 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9659 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2012-10-19 |
| AS9669 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9714 | AU | 10 | 7 | 13/0/4 | none | seen=7, filter_rate=100.0 (28-day); series date 2026-11-19 | seen=0.857143, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-23 |
| AS9787 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9820 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2015-01-26 |
| AS9822 | AU | 0 | 0 | 0/0/0 | none | seen=2, filter_rate=100.0 (28-day); series date 2022-01-13 | seen=3.655172, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2021-09-23 |
| AS9912 | AU | 1 | 1 | 2/0/0 | providers: 1221 | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS10113 | AU | 0 | 0 | 0/0/0 | none | seen=9, filter_rate=100.0 (28-day); series date 2023-03-27 | seen=2.153846, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2023-03-27 |
| AS10144 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17409 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=0.142857, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2013-11-29 |
| AS17459 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17486 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=4.52, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2015-06-18 |
| AS17628 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17640 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17731 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17805 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS18037 | AU | 0 | 0 | 0/0/0 | none | seen=3, filter_rate=100.0 (28-day); series date 2022-03-22 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2022-02-28 |
| AS18104 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.333333, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2012-05-20 |
| AS18107 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.166667, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2018-09-07 |
| AS18192 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=9.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2018-05-06 |
| AS18232 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS18376 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23877 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2013-04-30 |
| AS24223 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38075 | NZ | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38257 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS38263 | AU | 8 | 0 | 8/0/0 | none | seen=2, filter_rate=100.0 (28-day); series date 2025-10-21 | seen=10.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-04 |
| AS38285 | AU | 0 | 0 | 0/0/0 | none | seen=63, filter_rate=57.798165 (28-day); series date 2023-05-18 | seen=13.6, capable_pc=0.245098, preferred_pc=0.0 (30-day); series date 2023-05-15 |
| AS38809 | AU | 70 | 8 | 53/0/25 | providers: 4826 | seen=23, filter_rate=100.0 (28-day); series date 2026-11-23 | seen=2.227273, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-24 |
| AS45186 | AU | 1 | 2 | 3/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2022-04-02 | seen=3.0, capable_pc=100.0, preferred_pc=66.666667 (30-day); series date 2026-05-03 |
| AS45453 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS45483 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS45584 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS45653 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=12.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2017-01-18 |
| AS45741 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=0.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2015-02-22 |
| AS55539 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=0.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2013-05-22 |
| AS55934 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS131105 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS131109 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |

## Source queries

- AS4824: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4824 (2026-11-26T10:16:14Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4824 (2026-11-26T10:16:17Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4824 (2026-11-26T10:16:18Z)
- AS4826: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4826 (2026-11-26T10:16:20Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4826 (2026-11-26T10:16:23Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4826 (2026-11-26T10:16:25Z)
- AS4853: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4853 (2026-11-26T10:16:28Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4853 (2026-11-26T10:16:32Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4853 (2026-11-26T10:16:34Z)
- AS7644: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS7644 (2026-11-26T10:16:36Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU7644 (2026-11-26T10:16:39Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU7644 (2026-11-26T10:16:40Z)
- AS7652: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS7652 (2026-11-26T10:16:42Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU7652 (2026-11-26T10:16:45Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU7652 (2026-11-26T10:16:46Z)
- AS7694: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS7694 (2026-11-26T10:16:48Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU7694 (2026-11-26T10:16:52Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU7694 (2026-11-26T10:16:53Z)
- AS9239: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9239 (2026-11-26T10:16:55Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9239 (2026-11-26T10:17:00Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9239 (2026-11-26T10:17:01Z)
- AS9240: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9240 (2026-11-26T10:17:03Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9240 (2026-11-26T10:17:06Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9240 (2026-11-26T10:17:07Z)
- AS9324: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9324 (2026-11-26T10:17:09Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9324 (2026-11-26T10:17:12Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9324 (2026-11-26T10:17:13Z)
- AS9398: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9398 (2026-11-26T10:17:15Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9398 (2026-11-26T10:17:20Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9398 (2026-11-26T10:17:21Z)
- AS9443: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9443 (2026-11-26T10:17:23Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9443 (2026-11-26T10:17:29Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9443 (2026-11-26T10:17:31Z)
- AS9482: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9482 (2026-11-26T10:17:33Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9482 (2026-11-26T10:17:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9482 (2026-11-26T10:17:37Z)
- AS9565: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9565 (2026-11-26T10:17:39Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9565 (2026-11-26T10:17:42Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9565 (2026-11-26T10:17:43Z)
- AS9659: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9659 (2026-11-26T10:17:45Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9659 (2026-11-26T10:17:50Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9659 (2026-11-26T10:17:51Z)
- AS9669: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9669 (2026-11-26T10:17:53Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9669 (2026-11-26T10:17:56Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9669 (2026-11-26T10:17:57Z)
- AS9714: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9714 (2026-11-26T10:17:59Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9714 (2026-11-26T10:18:03Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9714 (2026-11-26T10:18:04Z)
- AS9787: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9787 (2026-11-26T10:18:09Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9787 (2026-11-26T10:18:14Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9787 (2026-11-26T10:18:15Z)
- AS9820: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9820 (2026-11-26T10:18:17Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9820 (2026-11-26T10:18:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9820 (2026-11-26T10:18:24Z)
- AS9822: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9822 (2026-11-26T10:18:26Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9822 (2026-11-26T10:18:29Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9822 (2026-11-26T10:18:31Z)
- AS9912: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9912 (2026-11-26T10:18:33Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9912 (2026-11-26T10:18:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9912 (2026-11-26T10:18:37Z)
- AS10113: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10113 (2026-11-26T10:18:39Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10113 (2026-11-26T10:18:42Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10113 (2026-11-26T10:18:44Z)
- AS10144: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10144 (2026-11-26T10:18:46Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10144 (2026-11-26T10:18:49Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10144 (2026-11-26T10:18:50Z)
- AS17409: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17409 (2026-11-26T10:18:52Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17409 (2026-11-26T10:18:57Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17409 (2026-11-26T10:18:59Z)
- AS17459: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17459 (2026-11-26T10:19:01Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17459 (2026-11-26T10:19:05Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17459 (2026-11-26T10:19:06Z)
- AS17486: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17486 (2026-11-26T10:19:08Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17486 (2026-11-26T10:19:11Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17486 (2026-11-26T10:19:12Z)
- AS17628: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17628 (2026-11-26T10:19:14Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17628 (2026-11-26T10:19:17Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17628 (2026-11-26T10:19:18Z)
- AS17640: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17640 (2026-11-26T10:19:20Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17640 (2026-11-26T10:19:23Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17640 (2026-11-26T10:19:24Z)
- AS17731: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17731 (2026-11-26T10:19:26Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17731 (2026-11-26T10:19:31Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17731 (2026-11-26T10:19:33Z)
- AS17805: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17805 (2026-11-26T10:19:34Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17805 (2026-11-26T10:19:38Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17805 (2026-11-26T10:19:39Z)
- AS18037: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18037 (2026-11-26T10:19:41Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18037 (2026-11-26T10:19:44Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18037 (2026-11-26T10:19:46Z)
- AS18104: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18104 (2026-11-26T10:19:48Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18104 (2026-11-26T10:19:51Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18104 (2026-11-26T10:19:52Z)
- AS18107: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18107 (2026-11-26T10:19:54Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18107 (2026-11-26T10:19:57Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18107 (2026-11-26T10:19:59Z)
- AS18192: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18192 (2026-11-26T10:20:00Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18192 (2026-11-26T10:20:03Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18192 (2026-11-26T10:20:05Z)
- AS18232: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18232 (2026-11-26T10:20:07Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18232 (2026-11-26T10:20:09Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18232 (2026-11-26T10:20:11Z)
- AS18376: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18376 (2026-11-26T10:20:12Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18376 (2026-11-26T10:20:16Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18376 (2026-11-26T10:20:17Z)
- AS23877: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23877 (2026-11-26T10:20:19Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23877 (2026-11-26T10:20:23Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23877 (2026-11-26T10:20:24Z)
- AS24223: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24223 (2026-11-26T10:20:26Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24223 (2026-11-26T10:20:30Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24223 (2026-11-26T10:20:31Z)
- AS38075: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38075 (2026-11-26T10:20:33Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=NZ38075 (2026-11-26T10:20:39Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=NZ38075 (2026-11-26T10:20:40Z)
- AS38257: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38257 (2026-11-26T10:20:42Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38257 (2026-11-26T10:20:49Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38257 (2026-11-26T10:20:50Z)
- AS38263: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38263 (2026-11-26T10:20:52Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38263 (2026-11-26T10:20:56Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38263 (2026-11-26T10:20:58Z)
- AS38285: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38285 (2026-11-26T10:21:00Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38285 (2026-11-26T10:21:06Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38285 (2026-11-26T10:21:08Z)
- AS38809: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38809 (2026-11-26T10:21:10Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38809 (2026-11-26T10:21:14Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38809 (2026-11-26T10:21:16Z)
- AS45186: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45186 (2026-11-26T10:21:19Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45186 (2026-11-26T10:21:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45186 (2026-11-26T10:21:23Z)
- AS45453: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45453 (2026-11-26T10:21:25Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45453 (2026-11-26T10:21:29Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45453 (2026-11-26T10:21:30Z)
- AS45483: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45483 (2026-11-26T10:21:32Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45483 (2026-11-26T10:21:37Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45483 (2026-11-26T10:21:38Z)
- AS45584: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45584 (2026-11-26T10:21:40Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45584 (2026-11-26T10:21:46Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45584 (2026-11-26T10:21:47Z)
- AS45653: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45653 (2026-11-26T10:21:49Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45653 (2026-11-26T10:21:55Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45653 (2026-11-26T10:21:57Z)
- AS45741: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45741 (2026-11-26T10:21:58Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45741 (2026-11-26T10:22:02Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45741 (2026-11-26T10:22:03Z)
- AS55539: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS55539 (2026-11-26T10:22:05Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU55539 (2026-11-26T10:22:11Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU55539 (2026-11-26T10:22:12Z)
- AS55934: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS55934 (2026-11-26T10:22:17Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU55934 (2026-11-26T10:22:20Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU55934 (2026-11-26T10:22:21Z)
- AS131105: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS131105 (2026-11-26T10:22:24Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU131105 (2026-11-26T10:22:29Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU131105 (2026-11-26T10:22:30Z)
- AS131109: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS131109 (2026-11-26T10:22:32Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU131109 (2026-11-26T10:22:35Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU131109 (2026-11-26T10:22:36Z)

APNIC Labs data: "(c) APNIC Pty/Ltd. re-use with attribution permitted". RIPEstat data used under the RIPEstat Service Terms and Conditions.
