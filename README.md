# ÆNET subscription

`nodes.txt` contains the pinned `Elmoshy-A` link followed by measured public VLESS/Trojan links. `subs.txt` is the Base64 encoding of the exact UTF-8 bytes of `nodes.txt`. Stable subscription URL: https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt.

## Current list

This refresh has 9 entries: the existing `Elmoshy-A` pin plus 8 measured external nodes. The pin remains first and unchanged. It was not measured in this cycle and is not part of the ranked external list. The target was 20 external nodes, but only 8 passed all gates within the 200-attempt cap; the list is intentionally shorter rather than padded with unverified nodes.

| Rank | Node | Server | Exit | Measured throughput | Median TTFB |
| ---: | --- | --- | --- | ---: | ---: |
| 1 | 🇨🇦Elmoshy-48.06Mbps (VLESS/ws) | `15.175.80.35:443` | CA | 48.06 Mbps | 471 ms |
| 2 | 🇨🇦Elmoshy-44.65Mbps (VLESS/ws) | `3.96.230.43:443` | CA | 44.65 Mbps | 489 ms |
| 3 | 🇺🇸Elmoshy-42.64Mbps (VLESS/ws) | `aws17-c3e7.ir-learn.com:443` | US | 42.64 Mbps | 515 ms |
| 4 | 🇺🇸Elmoshy-37.73Mbps (VLESS/ws) | `3.19.178.72:443` | US | 37.73 Mbps | 471 ms |
| 5 | 🇨🇦Elmoshy-29.84Mbps (VLESS/ws) | `lfk45ky1.zibayeman.com:8443` | CA | 29.84 Mbps | 520 ms |
| 6 | 🇩🇪Elmoshy-19.91Mbps (TROJAN/tcp) | `157.254.38.210:20003` | DE | 19.91 Mbps | 785 ms |
| 7 | 🇸🇪Elmoshy-13.33Mbps (VLESS/grpc) | `138.124.86.230:48115` | SE | 13.33 Mbps | 978 ms |
| 8 | 🇸🇬Elmoshy-3.35Mbps (TROJAN/tcp) | `43.156.36.253:443` | SG | 3.35 Mbps | 1006 ms |

## Test method and limits

The 8 external endpoints established their source-configured TLS tunnels through Xray 1.8.24 over TCP, WebSocket, or gRPC. The URI parameters, including SNI and any source-provided TLS flags, were retained; only the display-name fragment was changed to the verified exit-country flag and measured Mbps. Each exit country was checked through the tunnel using an HTTPS GeoIP request. Each node then completed three HTTPS TTFB samples through the same tunnel, and a fixed 5,000,000-byte HTTPS download from `https://speed.cloudflare.com/__down?bytes=5000000` was measured through the tunnel. A pass required at least 4,500,000 bytes and at least 1 Mbps.

The three TTFB URLs were the same for the first seven nodes: `api.country.is`, `example.com`, and `www.speedtest.com`. The Singapore node used `example.com`, `www.speedtest.com`, and `www.gstatic.com/generate_204`. Ranking is strictly by measured download Mbps, not TTFB. The external source set was limited to SoliSpirit/v2ray-configs, Idolvpn/Automate-V2ray-Config-Collector, and morpheusadam/v2ray-config. The Idolvpn bundle contained only VMess entries, so none were eligible under the VLESS/Trojan client scope.

This one-off cycle used 200 endpoint attempts total: 18 attempts made before the source change, whose results were not reused, and 182 attempts against the newly approved source set. Eight of those 182 passed; the rest failed a live tunnel, HTTPS, GeoIP, or throughput gate. Tests ran from the test runner, so speed and latency may differ on the user's device and network in Egypt.

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Avoid using them for sensitive accounts or information. Nodes can stop working or change speed without notice.
