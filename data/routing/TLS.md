# Routing security and IPv6 — TLS

Numbers only. Each figure lists its source, the exact URL queried and the UTC retrieval time.

## Registry holder(s) and allocations (APNIC RDAP)

- **Telstra Limited** (ORG-TC6-AP) — 14 ASNs; 95 IPv4 blocks; 3 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-TC6-AP (retrieved 2026-11-26T08:52:50Z)

## Totals

| Measure | Value | Source |
|---|---|---|
| ASNs held | 14 | APNIC RDAP |
| IPv4 blocks registered | 95 | APNIC RDAP |
| IPv6 blocks registered | 3 | APNIC RDAP |
| IPv4 prefixes routed (originated by these ASNs) | 772 | RIPEstat announced-prefixes |
| IPv6 prefixes routed | 9 | RIPEstat announced-prefixes |
| ROAs (VRPs) inside registered IPv4 blocks | 152 | https://rpki.cloudflare.com/rpki.json (version 2026-11-26T08:23:45Z; retrieved 2026-11-26T08:52:48Z) |
| ROAs (VRPs) inside registered IPv6 blocks | 186 | same |
| RPKI status of announcements, valid / invalid / not-found (counted per origin-ASN + prefix pair) | 614 / 0 / 167 | route-origin validation (RFC 6811) of RIPEstat prefixes against the RPKI data set above |
| ASNs with an ASPA object | 3 of 14 | https://rpki.cloudflare.com/rpki.json (`aspas`) |
| MANRS participation | not collected | manrs.org returned a bot challenge (HTTP 403) to automated requests on 2026-10-01 |

## Per ASN

| ASN | Economy | Routed v4 | Routed v6 | RPKI valid/invalid/not-found | ASPA | APNIC Labs ROV (I-ROV) | APNIC Labs IPv6 |
|---|---|---|---|---|---|---|---|
| AS1221 | AU | 278 | 2 | 127/0/153 | providers: 4637 | seen=446575, filter_rate=96.230095 (28-day); series date 2026-11-25 | seen=82478.7, capable_pc=84.638781, preferred_pc=80.921054 (30-day); series date 2026-11-25 |
| AS4632 | AU | 0 | 0 | 0/0/0 | providers: 1221 | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9514 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS37978 | AU | 14 | 0 | 14/0/0 | none | seen=19, filter_rate=100.0 (28-day); series date 2026-11-23 | seen=2.055556, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-23 |
| AS132029 | AU | 14 | 1 | 1/0/14 | none | seen=1, filter_rate=100.0 (28-day); series date 2026-11-18 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-18 |
| AS132292 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS133859 | AU | 1 | 0 | 1/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-08-31 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-08-31 |
| AS133931 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS135083 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS135599 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS135887 | AU | 465 | 6 | 471/0/0 | providers: 1221 | seen=21638, filter_rate=95.170654 (28-day); series date 2026-11-25 | seen=3657.666667, capable_pc=8.767885, preferred_pc=0.299827 (30-day); series date 2026-11-25 |
| AS141886 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS149288 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS150689 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |

## Source queries

- AS1221: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS1221 (2026-11-26T08:53:04Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU1221 (2026-11-26T08:53:27Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU1221 (2026-11-26T08:53:30Z)
- AS4632: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4632 (2026-11-26T08:53:32Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4632 (2026-11-26T08:53:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4632 (2026-11-26T08:53:37Z)
- AS9514: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9514 (2026-11-26T08:53:39Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9514 (2026-11-26T08:53:43Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9514 (2026-11-26T08:53:44Z)
- AS37978: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS37978 (2026-11-26T08:53:46Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU37978 (2026-11-26T08:53:50Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU37978 (2026-11-26T08:53:52Z)
- AS132029: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS132029 (2026-11-26T08:53:54Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU132029 (2026-11-26T08:53:58Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU132029 (2026-11-26T08:54:00Z)
- AS132292: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS132292 (2026-11-26T08:54:01Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU132292 (2026-11-26T08:54:05Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU132292 (2026-11-26T08:54:06Z)
- AS133859: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS133859 (2026-11-26T08:54:08Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU133859 (2026-11-26T08:54:12Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU133859 (2026-11-26T08:54:14Z)
- AS133931: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS133931 (2026-11-26T08:54:15Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU133931 (2026-11-26T08:54:21Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU133931 (2026-11-26T08:54:22Z)
- AS135083: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS135083 (2026-11-26T08:54:24Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU135083 (2026-11-26T08:54:31Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU135083 (2026-11-26T08:54:32Z)
- AS135599: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS135599 (2026-11-26T08:54:34Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU135599 (2026-11-26T08:54:39Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU135599 (2026-11-26T08:54:40Z)
- AS135887: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS135887 (2026-11-26T08:54:42Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU135887 (2026-11-26T08:54:46Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU135887 (2026-11-26T08:54:48Z)
- AS141886: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS141886 (2026-11-26T08:54:50Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU141886 (2026-11-26T08:54:54Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU141886 (2026-11-26T08:54:55Z)
- AS149288: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS149288 (2026-11-26T08:55:10Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU149288 (2026-11-26T08:55:14Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU149288 (2026-11-26T08:55:15Z)
- AS150689: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS150689 (2026-11-26T08:55:18Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU150689 (2026-11-26T08:55:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU150689 (2026-11-26T08:55:23Z)

APNIC Labs data: "(c) APNIC Pty/Ltd. re-use with attribution permitted". RIPEstat data used under the RIPEstat Service Terms and Conditions.
