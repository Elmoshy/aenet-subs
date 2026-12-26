# ÆNET V2Ray subscription

`nodes.txt` has the unchanged `Elmoshy-A` pin first, followed by 19 verified VLESS nodes from this refresh. `subs.txt` is Base64 of the exact UTF-8 bytes of `nodes.txt` and is ready to paste into V2RayNG. Stable subscription URL: https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt.

## Current list

20 entries total: 1 pinned node plus 19 verified external VLESS endpoints. The requested target is 20 external nodes; this refresh produced one fewer, so only endpoints that passed the full final test are included. The pin remains unchanged and is not part of the external ranking. External node names contain only the measured exit city and download speed.

| Rank | Node | Exit country | Type | Server | Measured throughput |
| ---: | --- | --- | --- | --- | ---: |
| 1 | Boardman 161.33Mbps | US | VLESS/ws | `44.227.253.200:443` | 161.33 Mbps |
| 2 | Columbus 68.25Mbps | US | VLESS/ws | `3.19.178.72:443` | 68.25 Mbps |
| 3 | Toronto 65.07Mbps | CA | VLESS/ws | `155.138.156.13:8443` | 65.07 Mbps |
| 4 | Beauharnois 60.02Mbps | CA | VLESS/ws | `148.113.196.75:8443` | 60.02 Mbps |
| 5 | San-Francisco 51.96Mbps | US | VLESS/ws | `38.107.236.166:8443` | 51.96 Mbps |
| 6 | Tokyo 45.21Mbps | JP | VLESS/tcp | `85.234.83.253:443` | 45.21 Mbps |
| 7 | Montreal 35.77Mbps | CA | VLESS/tcp | `66.163.113.9:443` | 35.77 Mbps |
| 8 | Montreal 33.40Mbps | CA | VLESS/ws | `aws30-0e86.ir-learn.com:443` | 33.40 Mbps |
| 9 | Sydney 31.20Mbps | AU | VLESS/tcp | `82.117.225.12:443` | 31.20 Mbps |
| 10 | Warsaw 30.69Mbps | PL | VLESS/ws | `2.27.171.13:443` | 30.69 Mbps |
| 11 | Nuremberg 30.38Mbps | DE | VLESS/ws | `sino.bestsellers1.site:2083` | 30.38 Mbps |
| 12 | Ashburn 28.89Mbps | US | VLESS/ws | `fr-free.fastestrelay.com:443` | 28.89 Mbps |
| 13 | Frankfurt-am-Main 27.16Mbps | DE | VLESS/grpc | `179.254.166.8:443` | 27.16 Mbps |
| 14 | Frankfurt-am-Main 26.17Mbps | DE | VLESS/tcp | `216.106.187.170:443` | 26.17 Mbps |
| 15 | Navi-Mumbai 23.94Mbps | IN | VLESS/tcp | `185.67.126.88:443` | 23.94 Mbps |
| 16 | Hong-Kong 19.76Mbps | HK | VLESS/tcp | `154.64.249.76:443` | 19.76 Mbps |
| 17 | Helsinki 19.58Mbps | FI | VLESS/ws | `trx.tools:443` | 19.58 Mbps |
| 18 | Hong-Kong 19.10Mbps | HK | VLESS/tcp | `91.199.84.134:443` | 19.10 Mbps |
| 19 | Helsinki 4.79Mbps | FI | VLESS/ws | `179.198.51.185:443` | 4.79 Mbps |

## Test method

The 19 listed endpoints passed the final re-test immediately before this refresh was prepared. Each used Xray 1.8.24 with a local SOCKS inbound, VLESS over TLS, `sni=www.speedtest.com`, `allowInsecure=1`, and its supported TCP, WebSocket, or gRPC transport. The source fingerprint was kept when it was Chrome or Firefox, otherwise Chrome was used. Each node returned HTTP 200 from `https://example.com/` through the tunnel; its exit country and city were confirmed by an HTTPS GeoIP lookup through that same tunnel; then a fixed 10,000,000-byte HTTPS object was downloaded through the tunnel. A node was counted as passing only when at least 9,500,000 bytes arrived and measured throughput was at least 1 Mbps. The Mbps label is calculated from the final completed download measurement. Nodes are ranked by that measured throughput, with duplicate tunnel exit IPs removed.

The nine original source repositories were refreshed for this cycle. 3,301 unique eligible VLESS configurations were tested. 48 passed the first complete check, producing 34 unique exits. The current published 20-node list was also re-tested; only 7 passed and 13 failed, so failed endpoints were not carried over. The 35 unique exits identified across those checks were re-tested for final ranking; 19 passed and 16 did not. A further retry of those 16 failed finalists produced no additional passing nodes. Only the 19 endpoints that passed the final full check are published; one short of the 20-node target.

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

Only those nine repositories were used for candidate collection. Test traffic came from the runner in Boardman, Oregon, USA; results can differ on the user's device and network. The six-hour refresh schedule is unchanged.

## Security

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Do not use them for banking, work accounts, or other sensitive traffic. Nodes can stop working or change speed at any time.
