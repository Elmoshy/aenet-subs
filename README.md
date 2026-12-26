# ÆNET V2Ray subscription

`nodes.txt` contains only 20 currently verified, unique VLESS exits. There is no pinned `Elmoshy-A` entry. `subs.txt` is Base64 of the exact UTF-8 bytes of `nodes.txt`. Stable subscription URL: https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt.

## Current list

20 external VLESS nodes passed the current verification, meeting the target of 20. The prior 19 entries were all rechecked: 18 passed after retries and one repeatedly failed HTTPS. The 18 passing entries were kept. Two additional distinct, fully verified exits were added. No gate was relaxed. Names contain only the measured exit city and speed; entries are ranked fastest first.

| Rank | Node | Exit country | Type | Server | Measured throughput |
| ---: | --- | --- | --- | --- | ---: |
| 1 | San-Francisco 211.05Mbps | US | VLESS/ws | `38.107.236.166:8443` | 211.05 Mbps |
| 2 | Toronto 90.80Mbps | CA | VLESS/ws | `lfk45ky1.zibayeman.com:8443` | 90.80 Mbps |
| 3 | Montreal 83.62Mbps | CA | VLESS/ws | `16.54.198.13:443` | 83.62 Mbps |
| 4 | Beauharnois 73.17Mbps | CA | VLESS/ws | `148.113.196.75:8443` | 73.17 Mbps |
| 5 | Tokyo 53.59Mbps | JP | VLESS/tcp | `85.234.83.253:443` | 53.59 Mbps |
| 6 | Hong-Kong 40.52Mbps | HK | VLESS/tcp | `91.199.84.134:443` | 40.52 Mbps |
| 7 | Montreal 39.90Mbps | CA | VLESS/ws | `15.175.80.35:443` | 39.90 Mbps |
| 8 | Sydney 35.43Mbps | AU | VLESS/tcp | `82.117.225.12:443` | 35.43 Mbps |
| 9 | Amsterdam 34.92Mbps | NL | VLESS/ws | `163.172.214.188:8443` | 34.92 Mbps |
| 10 | Nuremberg 29.15Mbps | DE | VLESS/ws | `sino.bestsellers1.site:2083` | 29.15 Mbps |
| 11 | Ashburn 28.76Mbps | US | VLESS/ws | `fr-free.fastestrelay.com:443` | 28.76 Mbps |
| 12 | Warsaw-Mokotow 24.54Mbps | PL | VLESS/grpc | `138.124.242.87:10444` | 24.54 Mbps |
| 13 | Frankfurt-am-Main 23.12Mbps | DE | VLESS/grpc | `179.254.166.8:443` | 23.12 Mbps |
| 14 | Montreal 22.91Mbps | CA | VLESS/tcp | `66.163.113.9:443` | 22.91 Mbps |
| 15 | Helsinki 22.70Mbps | FI | VLESS/tcp | `92.246.136.77:8450` | 22.70 Mbps |
| 16 | Helsinki 22.65Mbps | FI | VLESS/ws | `trx.tools:443` | 22.65 Mbps |
| 17 | Amsterdam 21.80Mbps | NL | VLESS/ws | `185.178.208.167:443` | 21.80 Mbps |
| 18 | Hong-Kong 21.79Mbps | HK | VLESS/tcp | `154.64.249.76:443` | 21.79 Mbps |
| 19 | Navi-Mumbai 20.77Mbps | IN | VLESS/tcp | `185.67.126.88:443` | 20.77 Mbps |
| 20 | Frankfurt-am-Main 8.56Mbps | DE | VLESS/tcp | `185.235.137.80:443` | 8.56 Mbps |

## Test method

All 20 listed endpoints passed a full tunnel check before publication using Xray 1.8.24 through a local SOCKS inbound, VLESS over TLS, `sni=www.speedtest.com`, `allowInsecure=1`, and the supported TCP, WebSocket, or gRPC transport. An HTTPS probe returned HTTP 200 through each tunnel; the usual probe was `https://example.com/`, with a Cloudflare trace probe as a fallback when that endpoint did not answer. GeoIP country, city, and exit IP were checked through the same tunnel. When the earlier GeoIP endpoints returned errors or rate limits, `https://free.freeipapi.com/api/json` was used as a fallback. A fixed 10 MB HTTPS object was downloaded through each tunnel: the 10,000,000-byte Cloudflare object was tried first, with the 10,485,760-byte OVH object as a fallback for a rate-limited response. Only full downloads of at least 9,500,000 bytes and measured rates of at least 1 Mbps were counted as passing. Duplicate exit IPs were removed.

The 19 entries in the previous live list were retested: 15 passed on the first fresh run, three more passed after alternate GeoIP/download retries, and one repeatedly failed its HTTPS probes. Eleven finalists that had failed an earlier check were also retried; all eleven passed with GeoIP and full 10 MB download checks. The 20 published entries retain all 18 passing nodes from the live list and add the two fastest distinct passing exits from the retry pool.

For candidate expansion, 292 relevant feed/config files across all 12 branches of the nine original repositories were refreshed and parsed. This yielded 3,792 unique eligible VLESS configurations, including 680 not present in the prior candidate snapshot. The published nodes are only configurations with full passing checks; the untested candidates were not added.

## Former pinned endpoint

`Elmoshy-A` was removed at the user's request. A separate connectivity check in the previous cycle used Xray 26.12.22 with the original endpoint's SNI and ECH parameters. A direct TCP connection to `3.76.45.156:1080` timed out after 8 seconds, and the HTTPS check through the Xray tunnel timed out during TLS. No GeoIP or 10 MB download result was obtained, so no speed is reported for the former pin. This showed it did not connect in that check, not that it will remain down permanently.

## Original source repositories

- https://github.com/barry-far/V2ray-Config
- https://github.com/mahdibland/V2RayAggregator
- https://github.com/MhdiTaheri/V2rayCollector
- https://github.com/ALIILAPRO/v2rayNG-Config
- https://github.com/roosterkid/openproxylist
- https://github.com/ermaozi/get_subscribe
- https://github.com/Surfboardv2ray/TGParse
- https://github.com/mheidari98/.proxy
- https://github.com/ts-sf/fly

Only these nine repositories were used for candidate collection. Test traffic came from the runner in Boardman, Oregon, USA; results can differ on the user's device and network. The six-hour refresh schedule remains active and excludes the pin.

## Security

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Do not use them for banking, work accounts, or other sensitive traffic. Nodes can stop working or change speed at any time.
