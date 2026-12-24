# ÆNET subscription

`nodes.txt` contains one plain V2Ray share link per line. `subs.txt` is the base64-encoded version for importing as a subscription. The stable subscription address is `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`.

## Current list

This list has 10 unique endpoints. All 10 exit in Germany, verified through the tunnel: 9 VLESS and 1 Trojan. These are the 10 fastest currently verified German exits, ordered by measured throughput. Response latency is the tie-breaker when speeds are close. Each subscription name shows the country and approximate throughput.

| Rank | Node (protocol) | Server | Throughput | Response latency |
| ---: | --- | --- | ---: | ---: |
| 1 | 🇩🇪Elmoshy-23Mbps (VLESS) | `yutrtgb.localip.ir:2087` | 22.61 Mbps | 607.18 ms |
| 2 | 🇩🇪Elmoshy-23Mbps (VLESS) | `94.103.168.210:2087` | 22.58 Mbps | 604.88 ms |
| 3 | 🇩🇪Elmoshy-22Mbps (TROJAN) | `217.217.222.230:20003` | 22.49 Mbps | 624.93 ms |
| 4 | 🇩🇪Elmoshy-22Mbps (VLESS) | `aws28-0cb6.ir-learn.com:443` | 22.08 Mbps | 743.33 ms |
| 5 | 🇩🇪Elmoshy-21Mbps (VLESS) | `aws1.ir-learn.com:443` | 21.41 Mbps | 735.26 ms |
| 6 | 🇩🇪Elmoshy-21Mbps (VLESS) | `leviko-de0720.shopingggg.ir:2087` | 20.69 Mbps | 1177.45 ms |
| 7 | 🇩🇪Elmoshy-20Mbps (VLESS) | `s4.ir-learn.com:443` | 20.49 Mbps | 798.72 ms |
| 8 | 🇩🇪Elmoshy-19Mbps (VLESS) | `108.61.210.19:443` | 19.44 Mbps | 800.54 ms |
| 9 | 🇩🇪Elmoshy-13Mbps (VLESS) | `179.254.166.8:443` | 12.73 Mbps | 538.24 ms |
| 10 | 🇩🇪Elmoshy-13Mbps (VLESS) | `216.106.187.170:443` | 12.62 Mbps | 783.12 ms |

## Test and configuration

Every listed endpoint passed an HTTPS download test through Xray 1.8.24 with a Germany exit. The test requests 5 MB and accepts at least 4.5 MB at 1 Mbps or faster. All links use TLS with `sni=www.speedtest.com`, `allowInsecure=1`, and the Chrome fingerprint. The supported transports are TCP, WebSocket, and gRPC.

Response latency is the median of three HTTPS time-to-first-byte (TTFB) samples from a 1-byte request through the same Xray tunnel. It is reported as response latency, not an ICMP ping. A latency-based replacement is made only when a verified German alternative is within 15% of the incumbent's throughput and has at least 50% lower median response latency. There is no fixed latency cutoff. Protocol does not decide selection.

## Notes

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Avoid using them for sensitive accounts or information. Nodes can stop working or change speed without notice.
