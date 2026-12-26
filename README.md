# ÆNET V2Ray subscription

`nodes.txt` contains only the 19 verified VLESS nodes from this refresh. The previous pinned `Elmoshy-A` entry has been removed at the user's request and is not present. `subs.txt` is Base64 of the exact UTF-8 bytes of `nodes.txt`. Stable subscription URL: https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt.

## Current list

19 verified external VLESS nodes are published, one fewer than the target of 20. No unverified node was added to fill the gap. Each node name contains only its measured exit city and download speed. There is no pinned entry.

| Rank | Node | Exit country | Type | Server | Measured throughput |
| ---: | --- | --- | --- | --- | ---: |
| 1 | Montreal 70.56Mbps | CA | VLESS/tcp | `66.163.113.9:443` | 70.56 Mbps |
| 2 | Tokyo 47.79Mbps | JP | VLESS/tcp | `85.234.83.253:443` | 47.79 Mbps |
| 3 | Beauharnois 47.55Mbps | CA | VLESS/ws | `148.113.196.75:8443` | 47.55 Mbps |
| 4 | Sydney 37.91Mbps | AU | VLESS/tcp | `82.117.225.12:443` | 37.91 Mbps |
| 5 | Hong-Kong 33.30Mbps | HK | VLESS/tcp | `91.199.84.134:443` | 33.30 Mbps |
| 6 | Ashburn 29.65Mbps | US | VLESS/ws | `fr-free.fastestrelay.com:443` | 29.65 Mbps |
| 7 | Nuremberg 25.99Mbps | DE | VLESS/ws | `sino.bestsellers1.site:2083` | 25.99 Mbps |
| 8 | Helsinki 20.92Mbps | FI | VLESS/ws | `185.178.208.167:443` | 20.92 Mbps |
| 9 | London 20.59Mbps | GB | VLESS/ws | `trx.tools:443` | 20.59 Mbps |
| 10 | Navi-Mumbai 19.35Mbps | IN | VLESS/tcp | `185.67.126.88:443` | 19.35 Mbps |
| 11 | Hong-Kong 17.30Mbps | HK | VLESS/tcp | `154.64.249.76:443` | 17.30 Mbps |
| 12 | Warsaw 14.54Mbps | PL | VLESS/grpc | `138.124.242.87:10444` | 14.54 Mbps |
| 13 | San-Francisco 13.70Mbps | US | VLESS/ws | `38.107.236.166:8443` | 13.70 Mbps |
| 14 | Frankfurt-am-Main 10.48Mbps | DE | VLESS/grpc | `179.254.166.8:443` | 10.48 Mbps |
| 15 | Toronto 7.45Mbps | CA | VLESS/ws | `lfk45ky1.zibayeman.com:8443` | 7.45 Mbps |
| 16 | Helsinki 4.93Mbps | FI | VLESS/ws | `179.198.51.185:443` | 4.93 Mbps |
| 17 | London 3.68Mbps | GB | VLESS/tcp | `92.246.136.77:8450` | 3.68 Mbps |
| 18 | Amsterdam 2.95Mbps | NL | VLESS/ws | `163.172.214.188:8443` | 2.95 Mbps |
| 19 | Frankfurt-am-Main 2.75Mbps | DE | VLESS/tcp | `185.235.137.80:443` | 2.75 Mbps |

## Test method

All 19 listed endpoints passed a final full re-test immediately before publishing. They used Xray 1.8.24 through a local SOCKS inbound, VLESS over TLS, `sni=www.speedtest.com`, `allowInsecure=1`, and their supported TCP, WebSocket, or gRPC transport. Every endpoint returned HTTP 200 from `https://example.com/` through the tunnel; its GeoIP exit country and city were checked through that same tunnel; then a fixed 10,000,000-byte HTTPS object was downloaded through it. A listed rate is the measured download throughput. Only endpoints with at least 9,500,000 bytes downloaded and at least 1 Mbps were counted as passing. Duplicate tunnel exit IPs were removed before ranking by throughput.

The nine original source repositories were refreshed and 3,204 unique eligible VLESS configurations were tested. 40 configurations passed the first full check, yielding 29 unique exit IPs. The current live list was re-tested: 11 of 18 entries found in the current source feeds passed, and 7 failed. One previously listed node was absent from the live feeds; it was re-tested separately and passed. The 30 unique candidate exits were then re-tested for final ranking; 17 passed and 13 failed. One further retry of those 13 yielded two additional passing endpoints. The final list contains 19 unique exits, one below target.

## Former pinned endpoint

`Elmoshy-A` was removed at the user's request. A separate connectivity check used Xray 26.12.22 with the original endpoint's SNI and ECH parameters. A direct TCP connection to `3.76.45.156:1080` timed out after 8 seconds, and the HTTPS check through the Xray tunnel timed out during TLS. No GeoIP or 10 MB download result was obtained, so no speed is reported for the former pin. This shows it did not connect in this check, not that it will remain down permanently.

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

Only these nine repositories were used for new candidate collection. The previous live-list node that was absent from the current feeds was re-tested as a carry-forward candidate, not collected from a new repository. Test traffic came from the runner in Boardman, Oregon, USA; results can differ on the user's device and network. The six-hour refresh schedule remains active and excludes the pin.

## Security

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Do not use them for banking, work accounts, or other sensitive traffic. Nodes can stop working or change speed at any time.
