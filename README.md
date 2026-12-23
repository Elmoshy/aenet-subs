# ÆNET subscription

`nodes.txt` contains one plain V2Ray share link per line. `subs.txt` is the base64-encoded version for importing as a subscription. The stable subscription address is `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`.

## Current list

This snapshot has 11 unique endpoints: 10 VLESS and 1 Trojan. Confirmed exit-country counts are Germany 5, France 1, Great Britain 2, United States 1, Sweden 1, and Canada 1. One GB exit is confirmed in London, England; the other GB exit's region is not verified. The list is one endpoint short of the planned 12.

The rows are ordered by measured speed, fastest first. Names show the exit country and approximate throughput:

- 🇺🇸Elmoshy-118Mbps · US · TROJAN · 117.74 Mbps
- 🇬🇧Elmoshy-23Mbps · GB (London, England) · VLESS · 22.35 Mbps and 23.80 Mbps in two tests (23.08 Mbps average)
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 20.94 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 20.94 Mbps
- 🇫🇷Elmoshy-18Mbps · FR · VLESS · 18.27 Mbps
- 🇩🇪Elmoshy-17Mbps · DE · VLESS · 17.31 Mbps
- 🇸🇪Elmoshy-14Mbps · SE · VLESS · 13.50 Mbps
- 🇨🇦Elmoshy-13Mbps · CA · VLESS · 13.18 Mbps
- 🇩🇪Elmoshy-13Mbps · DE · VLESS · 12.70 Mbps
- 🇩🇪Elmoshy-11Mbps · DE · VLESS · 11.07 Mbps
- 🇬🇧Elmoshy-1Mbps · GB · VLESS · 1.40 Mbps

## Test and configuration

Each listed endpoint completed a 5 MB HTTPS download test through Xray 1.8.24, and its exit country was checked through the tunnel. The test accepts at least 4.5 MB. The new England VLESS endpoint passed the exact normalized connection settings twice. The exit address was identified as London, England by an in-tunnel IP lookup. The older GB endpoint is country-verified, but its specific region has not been verified.

All entries use TLS with `sni=www.speedtest.com`, `allowInsecure=1`, and the Chrome fingerprint. The list uses VLESS and Trojan over supported TCP, WebSocket, or gRPC transports.

## Notes

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Avoid using them for sensitive accounts or information. Nodes can stop working or change speed without notice.
