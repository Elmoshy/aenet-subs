# ÆNET subscription

`nodes.txt` contains one plain V2Ray share link per line. `subs.txt` is the base64-encoded version for importing as a subscription. The stable subscription address is `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`.

## Current list

This list has 17 unique endpoints. All 17 exit in Germany, verified through the tunnel: 14 VLESS and 3 Trojan. The target is 20 German nodes; the search for more continues. The list is ordered by measured speed, fastest first. Each name shows the country and approximate throughput.

- 🇩🇪Elmoshy-23Mbps · DE · VLESS · 23.31 Mbps
- 🇩🇪Elmoshy-22Mbps · DE · TROJAN · 22.44 Mbps
- 🇩🇪Elmoshy-22Mbps · DE · VLESS · 22.28 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 21.39 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 21.39 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 21.01 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 20.83 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · TROJAN · 20.66 Mbps
- 🇩🇪Elmoshy-20Mbps · DE · TROJAN · 20.37 Mbps
- 🇩🇪Elmoshy-20Mbps · DE · VLESS · 19.96 Mbps
- 🇩🇪Elmoshy-12Mbps · DE · VLESS · 12.34 Mbps
- 🇩🇪Elmoshy-12Mbps · DE · VLESS · 12.20 Mbps
- 🇩🇪Elmoshy-9Mbps · DE · VLESS · 8.87 Mbps
- 🇩🇪Elmoshy-6Mbps · DE · VLESS · 5.82 Mbps
- 🇩🇪Elmoshy-2Mbps · DE · VLESS · 2.47 Mbps
- 🇩🇪Elmoshy-2Mbps · DE · VLESS · 2.46 Mbps
- 🇩🇪Elmoshy-2Mbps · DE · VLESS · 2.29 Mbps

## Test and configuration

Every listed endpoint passed an HTTPS download test through Xray 1.8.24 with a Germany exit. The test requests 5 MB and accepts at least 4.5 MB at 1 Mbps or faster. All links use TLS with `sni=www.speedtest.com`, `allowInsecure=1`, and the Chrome fingerprint. The supported transports are TCP, WebSocket, and gRPC.

## Notes

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Avoid using them for sensitive accounts or information. Nodes can stop working or change speed without notice.
