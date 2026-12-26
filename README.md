# ÆNET V2Ray subscription

`nodes.txt` has the unchanged `Elmoshy-A` pin first, then 20 measured VLESS nodes. `subs.txt` is Base64 of the exact UTF-8 bytes of `nodes.txt` and is ready to paste into V2RayNG. Stable subscription URL: https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt.

## Current list

21 entries total: 1 pinned node plus 20 ranked VLESS endpoints. The pin remains exactly as it was and is not included in the external ranking. The external node names contain only the measured exit city and measured download rate.

| Rank | Node | Exit country | Type | Server | Measured throughput | HTTPS probe TTFB |
| ---: | --- | --- | --- | --- | ---: | ---: |
| 1 | Boardman 554.85Mbps | US | VLESS/ws | `aws27-a0b2.ir-learn.com:443` | 554.85 Mbps | 99 ms |
| 2 | Boardman 395.19Mbps | US | VLESS/ws | `44.227.253.200:443` | 395.19 Mbps | 450 ms |
| 3 | San-Francisco 212.16Mbps | US | VLESS/ws | `38.107.236.166:8443` | 212.16 Mbps | 154 ms |
| 4 | Columbus 82.55Mbps | US | VLESS/ws | `77.112.179.209:443` | 82.55 Mbps | 462 ms |
| 5 | Montreal 71.61Mbps | CA | VLESS/ws | `15.175.80.35:443` | 71.61 Mbps | 540 ms |
| 6 | Montreal 66.58Mbps | CA | VLESS/ws | `3.96.230.43:443` | 66.58 Mbps | 557 ms |
| 7 | Tokyo 52.14Mbps | JP | VLESS/tcp | `85.234.83.253:443` | 52.14 Mbps | 684 ms |
| 8 | Montreal 51.58Mbps | CA | VLESS/ws | `aws21-d83b.ir-learn.com:443` | 51.58 Mbps | 378 ms |
| 9 | Dublin 44.03Mbps | IE | VLESS/ws | `54.77.118.105:443` | 44.03 Mbps | 627 ms |
| 10 | Frankfurt-am-Main 36.07Mbps | DE | VLESS/ws | `aws37-7f78.ir-learn.com:443` | 36.07 Mbps | 777 ms |
| 11 | Stockholm 35.76Mbps | SE | VLESS/ws | `aws29-7363.ir-learn.com:443` | 35.76 Mbps | 816 ms |
| 12 | Stockholm 35.32Mbps | SE | VLESS/ws | `aws11-9f19.ir-learn.com:443` | 35.32 Mbps | 880 ms |
| 13 | Singapore 32.57Mbps | SG | VLESS/tcp | `onhit.shalanax.com:443` | 32.57 Mbps | 736 ms |
| 14 | Hong-Kong 31.98Mbps | HK | VLESS/tcp | `91.199.84.134:443` | 31.98 Mbps | 804 ms |
| 15 | Ashburn 29.84Mbps | US | VLESS/ws | `fr-free.fastestrelay.com:443` | 29.84 Mbps | 1395 ms |
| 16 | Sydney 29.08Mbps | AU | VLESS/tcp | `82.117.225.12:443` | 29.08 Mbps | 866 ms |
| 17 | Milan 28.65Mbps | IT | VLESS/ws | `201.24.113.15:7443` | 28.65 Mbps | 1013 ms |
| 18 | Frankfurt-am-Main 28.24Mbps | DE | VLESS/tcp | `216.106.187.170:443` | 28.24 Mbps | 4564 ms |
| 19 | Stockholm 22.41Mbps | SE | VLESS/grpc | `138.124.86.230:48115` | 22.41 Mbps | 1028 ms |
| 20 | Montreal 20.91Mbps | CA | VLESS/tcp | `66.163.113.9:443` | 20.91 Mbps | 587 ms |

## Test method

The 20 listed endpoints were re-tested immediately before publishing. Each used Xray 1.8.24 with a local SOCKS inbound, VLESS over TLS, `sni=www.speedtest.com`, `allowInsecure=1`, and its supported TCP/WebSocket/gRPC transport. The source fingerprint was kept when it was Chrome or Firefox, otherwise Chrome was used. Every node loaded `https://example.com/` through the tunnel with HTTP 200; its exit country and city were retrieved by an HTTPS GeoIP request through that same tunnel; then a fixed 10,000,000-byte HTTPS object was downloaded through the tunnel. A listed Mbps value is calculated only from the completed download bytes and elapsed time. Nodes are ranked by the final measured throughput. Duplicate tunnel exit IPs were removed before selection.

The selection search parsed 4,205 unique VLESS candidate configurations across the original source set; 4,204 completed a measured test and one candidate did not complete before the test window ended, so it was excluded. 62 configs passed the first stage and yielded 33 distinct GeoIP-confirmed exits. The 20 initial finalists and 17 replacements/backups were re-tested; 28 passed, yielding 27 unique exit IPs. The 20 fastest unique-exit nodes by final measured throughput were selected. The 9 re-test failures were not published.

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

Only those nine repositories were used for candidate collection. Current test traffic used the test runner in Boardman, Oregon, USA; results can differ on the user's device and network. This refresh does not change the refresh schedule.

## Security

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Do not use them for banking, work accounts, or other sensitive traffic. Nodes can stop working or change speed at any time.
