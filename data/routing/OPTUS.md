# Routing security and IPv6 — OPTUS

Numbers only. Each figure lists its source, the exact URL queried and the UTC retrieval time.

## Registry holder(s) and allocations (APNIC RDAP)

- **SingTel Optus Pty Ltd** (ORG-SOPL2-AP) — 49 ASNs; 48 IPv4 blocks; 1 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-SOPL2-AP (retrieved 2026-11-26T09:21:06Z)
- **Optus Internet Pty Ltd** (ORG-OIPL5-AP) — 1 ASNs; 26 IPv4 blocks; 1 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-OIPL5-AP (retrieved 2026-11-26T09:21:07Z)
- **Optus Customer Network** (ORG-OCN1-AP) — 11 ASNs; 0 IPv4 blocks; 0 IPv6 blocks. Source: https://rdap.apnic.net/entity/ORG-OCN1-AP (retrieved 2026-11-26T09:21:08Z)

## Totals

| Measure | Value | Source |
|---|---|---|
| ASNs held | 61 | APNIC RDAP |
| IPv4 blocks registered | 74 | APNIC RDAP |
| IPv6 blocks registered | 2 | APNIC RDAP |
| IPv4 prefixes routed (originated by these ASNs) | 585 | RIPEstat announced-prefixes |
| IPv6 prefixes routed | 120 | RIPEstat announced-prefixes |
| ROAs (VRPs) inside registered IPv4 blocks | 706 | https://rpki.cloudflare.com/rpki.json (version 2026-11-26T08:23:45Z; retrieved 2026-11-26T08:52:48Z) |
| ROAs (VRPs) inside registered IPv6 blocks | 121 | same |
| RPKI status of announcements, valid / invalid / not-found (counted per origin-ASN + prefix pair) | 547 / 51 / 107 | route-origin validation (RFC 6811) of RIPEstat prefixes against the RPKI data set above |
| ASNs with an ASPA object | 0 of 61 | https://rpki.cloudflare.com/rpki.json (`aspas`) |
| MANRS participation | not collected | manrs.org returned a bot challenge (HTTP 403) to automated requests on 2026-10-01 |

## Per ASN

| ASN | Economy | Routed v4 | Routed v6 | RPKI valid/invalid/not-found | ASPA | APNIC Labs ROV (I-ROV) | APNIC Labs IPv6 |
|---|---|---|---|---|---|---|---|
| AS4643 | AU | 7 | 0 | 0/0/7 | none | seen=1, filter_rate=100.0 (28-day); series date 2023-05-09 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2023-05-09 |
| AS4778 | AU | 4 | 0 | 4/0/0 | none | seen=5, filter_rate=100.0 (28-day); series date 2026-08-13 | seen=1.333333, capable_pc=25.0, preferred_pc=0.0 (30-day); series date 2026-11-06 |
| AS4794 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS4804 | AU | 326 | 112 | 393/45/0 | none | seen=157, filter_rate=0.079995 (28-day); series date 2026-11-25 | seen=33982.766667, capable_pc=3.874807, preferred_pc=1.448872 (30-day); series date 2026-11-25 |
| AS7474 | AU | 158 | 6 | 86/6/72 | none | seen=9, filter_rate=1.241379 (28-day); series date 2026-11-25 | seen=105.966667, capable_pc=5.536332, preferred_pc=0.629129 (30-day); series date 2026-11-25 |
| AS9243 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=12.764706, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2015-11-03 |
| AS9250 | AU | 0 | 0 | 0/0/0 | none | no data | no data |
| AS9252 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9257 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9261 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9279 | AU | 0 | 0 | 0/0/0 | none | no data | no data |
| AS9426 | AU | 48 | 0 | 46/0/2 | none | seen=0, filter_rate=0.0 (28-day); series date 2020-10-29 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2022-02-15 |
| AS9438 | AU | 1 | 0 | 1/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9447 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9473 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9477 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9480 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9550 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9553 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9564 | AU | 8 | 0 | 3/0/5 | none | seen=1, filter_rate=100.0 (28-day); series date 2022-10-14 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2022-10-14 |
| AS9623 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9624 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9626 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9668 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9672 | AU | 1 | 0 | 0/0/1 | none | seen=4, filter_rate=100.0 (28-day); series date 2026-11-17 | seen=1.333333, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-17 |
| AS9682 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9746 | AU | 0 | 0 | 0/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2024-05-15 | seen=2.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2024-05-15 |
| AS9932 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9933 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS9985 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS10115 | AU | 0 | 0 | 0/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2022-04-28 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2019-05-21 |
| AS10119 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS10128 | AU | 9 | 0 | 0/0/9 | none | seen=0, filter_rate=0.0 (28-day); series date 2026-09-08 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-09-08 |
| AS10134 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS10142 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS10150 | AU | 3 | 0 | 0/0/3 | none | seen=7, filter_rate=100.0 (28-day); series date 2026-11-24 | seen=1.5, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-24 |
| AS10218 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=0.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2015-02-17 |
| AS10221 | AU | 2 | 0 | 2/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS10237 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17461 | AU | 10 | 0 | 5/0/5 | none | seen=2, filter_rate=100.0 (28-day); series date 2026-07-25 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-24 |
| AS17662 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2018-09-26 |
| AS17719 | AU | 0 | 2 | 2/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17722 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17738 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS17757 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS18102 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=0.041667, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2012-10-28 |
| AS18191 | AU | 5 | 0 | 5/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2022-12-21 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2022-12-21 |
| AS18208 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=0.125, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2012-10-14 |
| AS18213 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS18430 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23895 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS23968 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=0.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2012-05-27 |
| AS24340 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS24510 | AU | 3 | 0 | 0/0/3 | none | seen=13, filter_rate=100.0 (28-day); series date 2026-11-25 | seen=2.125, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2026-11-25 |
| AS37931 | AU | 0 | 0 | 0/0/0 | none | seen=1, filter_rate=100.0 (28-day); series date 2021-06-16 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2021-06-16 |
| AS38214 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS45206 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS45228 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | seen=1.0, capable_pc=0.0, preferred_pc=0.0 (30-day); series date 2016-02-09 |
| AS45623 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS56084 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |
| AS56104 | AU | 0 | 0 | 0/0/0 | none | seen=0, filter_rate=0.0 (28-day); series date 1970-01-01 | no data |

## Source queries

- AS4643: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4643 (2026-11-26T09:21:13Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4643 (2026-11-26T09:22:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4643 (2026-11-26T09:22:24Z)
- AS4778: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4778 (2026-11-26T09:22:26Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4778 (2026-11-26T09:23:46Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4778 (2026-11-26T09:23:48Z)
- AS4794: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4794 (2026-11-26T09:23:50Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4794 (2026-11-26T09:29:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4794 (2026-11-26T09:29:23Z)
- AS4804: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS4804 (2026-11-26T09:29:25Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU4804 (2026-11-26T09:30:07Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU4804 (2026-11-26T09:30:12Z)
- AS7474: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS7474 (2026-11-26T09:30:14Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU7474 (2026-11-26T09:31:01Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU7474 (2026-11-26T09:31:06Z)
- AS9243: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9243 (2026-11-26T09:31:08Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9243 (2026-11-26T09:31:56Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9243 (2026-11-26T09:32:04Z)
- AS9250: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9250 (2026-11-26T09:32:06Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9250 (2026-11-26T09:41:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9250 (2026-11-26T09:41:37Z)
- AS9252: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9252 (2026-11-26T09:41:39Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9252 (2026-11-26T09:47:27Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9252 (2026-11-26T09:47:28Z)
- AS9257: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9257 (2026-11-26T09:47:30Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9257 (2026-11-26T09:50:28Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9257 (2026-11-26T09:50:30Z)
- AS9261: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9261 (2026-11-26T09:50:31Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9261 (2026-11-26T09:51:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9261 (2026-11-26T09:51:37Z)
- AS9279: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9279 (2026-11-26T09:51:39Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9279 (2026-11-26T10:01:09Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9279 (2026-11-26T10:01:10Z)
- AS9426: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9426 (2026-11-26T10:01:12Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9426 (2026-11-26T10:09:16Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9426 (2026-11-26T10:09:19Z)
- AS9438: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9438 (2026-11-26T10:09:21Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9438 (2026-11-26T10:09:27Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9438 (2026-11-26T10:09:29Z)
- AS9447: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9447 (2026-11-26T10:09:30Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9447 (2026-11-26T10:09:37Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9447 (2026-11-26T10:09:38Z)
- AS9473: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9473 (2026-11-26T10:09:40Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9473 (2026-11-26T10:09:51Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9473 (2026-11-26T10:09:52Z)
- AS9477: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9477 (2026-11-26T10:09:55Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9477 (2026-11-26T10:10:04Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9477 (2026-11-26T10:10:05Z)
- AS9480: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9480 (2026-11-26T10:10:07Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9480 (2026-11-26T10:10:15Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9480 (2026-11-26T10:10:16Z)
- AS9550: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9550 (2026-11-26T10:10:18Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9550 (2026-11-26T10:10:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9550 (2026-11-26T10:10:23Z)
- AS9553: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9553 (2026-11-26T10:10:25Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9553 (2026-11-26T10:10:29Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9553 (2026-11-26T10:10:30Z)
- AS9564: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9564 (2026-11-26T10:10:32Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9564 (2026-11-26T10:10:39Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9564 (2026-11-26T10:10:41Z)
- AS9623: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9623 (2026-11-26T10:10:58Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9623 (2026-11-26T10:11:03Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9623 (2026-11-26T10:11:04Z)
- AS9624: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9624 (2026-11-26T10:11:06Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9624 (2026-11-26T10:11:09Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9624 (2026-11-26T10:11:10Z)
- AS9626: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9626 (2026-11-26T10:11:12Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9626 (2026-11-26T10:11:16Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9626 (2026-11-26T10:11:17Z)
- AS9668: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9668 (2026-11-26T10:11:19Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9668 (2026-11-26T10:11:23Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9668 (2026-11-26T10:11:24Z)
- AS9672: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9672 (2026-11-26T10:11:26Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9672 (2026-11-26T10:11:31Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9672 (2026-11-26T10:11:32Z)
- AS9682: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9682 (2026-11-26T10:11:34Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9682 (2026-11-26T10:11:37Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9682 (2026-11-26T10:11:38Z)
- AS9746: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9746 (2026-11-26T10:11:40Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9746 (2026-11-26T10:11:43Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9746 (2026-11-26T10:11:45Z)
- AS9932: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9932 (2026-11-26T10:11:47Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9932 (2026-11-26T10:11:49Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9932 (2026-11-26T10:11:51Z)
- AS9933: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9933 (2026-11-26T10:11:53Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9933 (2026-11-26T10:11:56Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9933 (2026-11-26T10:11:57Z)
- AS9985: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS9985 (2026-11-26T10:11:59Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU9985 (2026-11-26T10:12:02Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU9985 (2026-11-26T10:12:04Z)
- AS10115: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10115 (2026-11-26T10:12:06Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10115 (2026-11-26T10:12:10Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10115 (2026-11-26T10:12:11Z)
- AS10119: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10119 (2026-11-26T10:12:14Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10119 (2026-11-26T10:12:17Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10119 (2026-11-26T10:12:18Z)
- AS10128: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10128 (2026-11-26T10:12:20Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10128 (2026-11-26T10:12:24Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10128 (2026-11-26T10:12:25Z)
- AS10134: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10134 (2026-11-26T10:12:29Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10134 (2026-11-26T10:12:32Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10134 (2026-11-26T10:12:33Z)
- AS10142: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10142 (2026-11-26T10:12:36Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10142 (2026-11-26T10:12:39Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10142 (2026-11-26T10:12:40Z)
- AS10150: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10150 (2026-11-26T10:12:42Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10150 (2026-11-26T10:12:45Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10150 (2026-11-26T10:12:46Z)
- AS10218: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10218 (2026-11-26T10:13:10Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10218 (2026-11-26T10:13:13Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10218 (2026-11-26T10:13:14Z)
- AS10221: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10221 (2026-11-26T10:13:16Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10221 (2026-11-26T10:13:19Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10221 (2026-11-26T10:13:21Z)
- AS10237: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS10237 (2026-11-26T10:13:22Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU10237 (2026-11-26T10:13:27Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU10237 (2026-11-26T10:13:28Z)
- AS17461: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17461 (2026-11-26T10:13:30Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17461 (2026-11-26T10:13:33Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17461 (2026-11-26T10:13:35Z)
- AS17662: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17662 (2026-11-26T10:13:37Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17662 (2026-11-26T10:13:41Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17662 (2026-11-26T10:13:43Z)
- AS17719: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17719 (2026-11-26T10:13:45Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17719 (2026-11-26T10:13:48Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17719 (2026-11-26T10:13:49Z)
- AS17722: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17722 (2026-11-26T10:13:51Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17722 (2026-11-26T10:13:54Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17722 (2026-11-26T10:13:55Z)
- AS17738: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17738 (2026-11-26T10:13:57Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17738 (2026-11-26T10:14:02Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17738 (2026-11-26T10:14:03Z)
- AS17757: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS17757 (2026-11-26T10:14:05Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU17757 (2026-11-26T10:14:08Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU17757 (2026-11-26T10:14:09Z)
- AS18102: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18102 (2026-11-26T10:14:11Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18102 (2026-11-26T10:14:15Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18102 (2026-11-26T10:14:16Z)
- AS18191: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18191 (2026-11-26T10:14:18Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18191 (2026-11-26T10:14:21Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18191 (2026-11-26T10:14:22Z)
- AS18208: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18208 (2026-11-26T10:14:24Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18208 (2026-11-26T10:14:28Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18208 (2026-11-26T10:14:29Z)
- AS18213: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18213 (2026-11-26T10:14:31Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18213 (2026-11-26T10:14:34Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18213 (2026-11-26T10:14:35Z)
- AS18430: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS18430 (2026-11-26T10:14:38Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU18430 (2026-11-26T10:14:42Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU18430 (2026-11-26T10:14:43Z)
- AS23895: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23895 (2026-11-26T10:14:45Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23895 (2026-11-26T10:14:48Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23895 (2026-11-26T10:14:49Z)
- AS23968: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS23968 (2026-11-26T10:14:51Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU23968 (2026-11-26T10:14:56Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU23968 (2026-11-26T10:14:57Z)
- AS24340: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24340 (2026-11-26T10:14:59Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24340 (2026-11-26T10:15:02Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24340 (2026-11-26T10:15:03Z)
- AS24510: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS24510 (2026-11-26T10:15:05Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU24510 (2026-11-26T10:15:09Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU24510 (2026-11-26T10:15:11Z)
- AS37931: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS37931 (2026-11-26T10:15:13Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU37931 (2026-11-26T10:15:16Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU37931 (2026-11-26T10:15:17Z)
- AS38214: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS38214 (2026-11-26T10:15:19Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU38214 (2026-11-26T10:15:22Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU38214 (2026-11-26T10:15:23Z)
- AS45206: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45206 (2026-11-26T10:15:26Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45206 (2026-11-26T10:15:29Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45206 (2026-11-26T10:15:30Z)
- AS45228: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45228 (2026-11-26T10:15:32Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45228 (2026-11-26T10:15:36Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45228 (2026-11-26T10:15:37Z)
- AS45623: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS45623 (2026-11-26T10:15:48Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU45623 (2026-11-26T10:15:51Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU45623 (2026-11-26T10:15:52Z)
- AS56084: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS56084 (2026-11-26T10:15:55Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU56084 (2026-11-26T10:15:58Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU56084 (2026-11-26T10:16:00Z)
- AS56104: prefixes https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS56104 (2026-11-26T10:16:01Z); ROV https://stats.labs.apnic.net/cgi-bin/rpki-json-table.pl?x=AU56104 (2026-11-26T10:16:05Z); IPv6 https://stats.labs.apnic.net/cgi-bin/json-table-v6.pl?x=AU56104 (2026-11-26T10:16:06Z)

APNIC Labs data: "(c) APNIC Pty/Ltd. re-use with attribution permitted". RIPEstat data used under the RIPEstat Service Terms and Conditions.
