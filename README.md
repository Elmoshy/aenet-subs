# ÆNET subscription

`nodes.txt` contains one plain V2Ray share link per line. `subs.txt` is the base64-encoded version for importing as a subscription. The stable subscription address is `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`.

## Current list

This list has 11 entries: the user-owned `Elmoshy-A` Trojan node is pinned first, followed by 10 unique endpoints ranked by the lowest measured response latency (9 Germany and 1 France). The pinned node is not part of the latency ranking. It stays first in every refresh until the user asks to stop; if a check fails, it stays listed and the user is notified.

| Rank | Node (protocol) | Server | Exit | Response latency |
| ---: | --- | --- | --- | ---: |
| 1 | 🇩🇪Elmoshy-396ms (VLESS) | `179.254.166.8:443` | DE | 395.75 ms |
| 2 | 🇩🇪Elmoshy-642ms (VLESS) | `yutrtgb.localip.ir:2087` | DE | 642.31 ms |
| 3 | 🇩🇪Elmoshy-643ms (VLESS) | `94.103.168.210:2087` | DE | 643.17 ms |
| 4 | 🇩🇪Elmoshy-656ms (VLESS) | `216.106.187.170:443` | DE | 655.51 ms |
| 5 | 🇩🇪Elmoshy-668ms (TROJAN) | `217.217.222.230:20003` | DE | 668.41 ms |
| 6 | 🇩🇪Elmoshy-751ms (TROJAN) | `lm10.ehsanazizi-speed-server.com:2127` | DE | 751.48 ms |
| 7 | 🇩🇪Elmoshy-754ms (VLESS) | `s4.ir-learn.com:443` | DE | 753.62 ms |
| 8 | 🇫🇷Elmoshy-756ms (VLESS) | `15.188.41.157:443` | FR | 755.92 ms |
| 9 | 🇩🇪Elmoshy-777ms (VLESS) | `aws28-0cb6.ir-learn.com:443` | DE | 776.86 ms |
| 10 | 🇩🇪Elmoshy-782ms (VLESS) | `108.61.210.19:443` | DE | 781.59 ms |

## Test and configuration

The 10 latency-ranked endpoints established a TLS tunnel through Xray 1.8.24, and their exit countries were checked through those tunnels. Response latency is the median of three HTTPS time-to-first-byte (TTFB) samples from a 1-byte request through the same tunnel. This latency-only refresh did not run a throughput or 5 MB download test. The pinned `Elmoshy-A` node is tested each refresh but is not ranked by latency; its current exit and latency were not confirmed by the latest spot check. Measurements are from the test environment, not the user's device in Egypt, so actual device latency can differ. The ranked links use TLS with `sni=www.speedtest.com`, `allowInsecure=1`, and the Chrome fingerprint. The supported transports are TCP, WebSocket, and gRPC.

## Notes

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Avoid using them for sensitive accounts or information. Nodes can stop working or change latency without notice.
