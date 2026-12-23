# ÆNET subscription

`nodes.txt` contains one plain V2Ray share link per line. `subs.txt` is the base64-encoded version for importing as a subscription. The stable subscription address is `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`.

## Current list

This list has 10 unique endpoints. All 10 exit in Germany, verified through the tunnel: 7 VLESS and 3 Trojan. These are the 10 fastest currently verified German exits, ordered by measured speed. Each name shows the country and approximate throughput.

- 🇩🇪Elmoshy-23Mbps · DE · TROJAN · 22.65 Mbps
- 🇩🇪Elmoshy-22Mbps · DE · VLESS · 22.00 Mbps
- 🇩🇪Elmoshy-22Mbps · DE · VLESS · 21.87 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 20.83 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 20.50 Mbps
- 🇩🇪Elmoshy-19Mbps · DE · VLESS · 18.73 Mbps
- 🇩🇪Elmoshy-18Mbps · DE · TROJAN · 18.24 Mbps
- 🇩🇪Elmoshy-14Mbps · DE · VLESS · 13.93 Mbps
- 🇩🇪Elmoshy-11Mbps · DE · VLESS · 10.55 Mbps
- 🇩🇪Elmoshy-7Mbps · DE · TROJAN · 7.34 Mbps

## Test and configuration

Every listed endpoint passed an HTTPS download test through Xray 1.8.24 with a Germany exit. The test requests 5 MB and accepts at least 4.5 MB at 1 Mbps or faster. All links use TLS with `sni=www.speedtest.com`, `allowInsecure=1`, and the Chrome fingerprint. The supported transports are TCP, WebSocket, and gRPC.

## Notes

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Avoid using them for sensitive accounts or information. Nodes can stop working or change speed without notice.
