# ÆNET subscription

`nodes.txt` contains one plain V2Ray share link per line. `subs.txt` is the base64-encoded version for importing as a subscription. The stable subscription address is `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`.

## Current list

This snapshot has 9 unique endpoints: 8 VLESS and 1 Trojan. Confirmed exit-country counts are Germany 5, France 1, United States 1, Sweden 1, Canada 1, and Great Britain 0. It is still short of the planned 12-node set; no Great Britain endpoint has passed the current checks.

The rows are ordered by measured speed. Each name shows the exit country and rounded throughput. Speeds below are measurements from this refresh:

- 🇺🇸Elmoshy-118Mbps · US · Trojan · 117.74 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 20.94 Mbps
- 🇩🇪Elmoshy-21Mbps · DE · VLESS · 20.94 Mbps
- 🇫🇷Elmoshy-18Mbps · FR · VLESS · 18.27 Mbps
- 🇩🇪Elmoshy-17Mbps · DE · VLESS · 17.31 Mbps
- 🇸🇪Elmoshy-14Mbps · SE · VLESS · 13.50 Mbps
- 🇨🇦Elmoshy-13Mbps · CA · VLESS · 13.18 Mbps
- 🇩🇪Elmoshy-13Mbps · DE · VLESS · 12.70 Mbps
- 🇩🇪Elmoshy-11Mbps · DE · VLESS · 11.07 Mbps

## Test and configuration

Each listed endpoint completed a 5 MB HTTPS transfer through Xray 1.8.24, and its exit country was checked through the tunnel. The US Trojan endpoint was retested with its final normalized share link at 117.74 Mbps. Other nodes were measured individually during this refresh.

All entries use TLS with `sni=www.speedtest.com`, `allowInsecure=1`, and the Chrome fingerprint. The list uses VLESS and Trojan over supported TCP, WebSocket, or gRPC transports.

## Notes

These are free public endpoints operated by third parties. Their operators may observe or alter traffic. Avoid using them for sensitive accounts or information. Nodes can stop working or change speed without notice.
