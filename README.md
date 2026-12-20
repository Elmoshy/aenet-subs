# v2ray-de

A ready-to-import V2Ray / V2RayNG subscription of VLESS nodes that were tested for real, not just collected.

- `subs.txt` - base64 subscription file. Paste its raw URL into V2RayNG under Subscriptions, or paste the base64 text itself.
- `nodes.txt` - the same nodes as plain `vless://` share links, one per line, for importing by hand or just looking at.
- `README.md` - this file.

The current list holds 13 nodes: 6 in Germany, 3 in the Netherlands, and one each in France, Sweden, Spain and Bulgaria. All of them are VLESS over tcp, ws or grpc - transports every Xray 1.8.24 build supports - and 6 of them sit on port 443. Both files are ordered fastest first, so the first line is the fastest node in the round.

## Node names

Every entry is named after the country it actually exits in and the throughput it measured in that round: one flag emoji, then `Elmoshy`, then a dash, then the measured speed. For example `🇩🇪Elmoshy-41Mbps` is a node whose exit IP resolves to Germany and which moved 41 Mbps during the test. The flag comes from the exit IP read through the tunnel, not from the server's hostname or from the name the source list gave it.

## How the nodes are configured

Every node is VLESS over TLS with `sni=www.speedtest.com`, `allowInsecure=1` and the `chrome` fingerprint. The SNI is set to a common speed-test host because the free fronting servers behind these endpoints only answer to a well-known name, and `allowInsecure` is on because those servers present a certificate for that name rather than for the IP you connect to.

That also means this is not a hardened, privacy-audited setup. It is a working set of free public endpoints for everyday browsing. Treat it that way: don't send anything through it that you would not send over a network you don't control.

## How the nodes were tested

Candidates come from public subscription sources. They are filtered by country first, then every surviving candidate is tested end to end on Xray 1.8.24 with exactly the settings above:

1. The tunnel has to come up, and an HTTPS request through it has to return 200.
2. A real multi-megabyte download has to complete through the node, over a local SOCKS proxy. Anything that fails, stalls, or crawls is dropped.
3. The exit IP is read through the tunnel and checked against a geo-IP source, so a node only stays in the list if it really exits in Europe.

The survivors are then re-measured one at a time, so the numbers are not distorted by parallel testing. The speed in the node name is that final measured throughput.

Only tcp, ws and grpc transports are accepted. xhttp/splithttp, kcp, quic and other exotic transports are dropped, because the Xray 1.8.24 core that most V2RayNG builds ship does not support them. Port 443 is preferred, then 8443/2087/2083, and among nodes whose speeds are within a couple of Mbps of each other the 443 and ws/grpc ones come first, since they look like ordinary HTTPS traffic and survive DPI better than a random high port.

Trojan nodes did not pass this variant. With the same SNI override and `allowInsecure` settings, every Trojan candidate failed the transfer test, so the list is VLESS only.

## Refresh

The list is rebuilt from scratch every 6 hours: the whole filter-and-test cycle is re-run and both files are replaced with whatever passes that round. If the last commit is more than about six hours old, the list is stale and a share of these nodes will already be dead.

Free public nodes are volatile. If a node stops working, pull the latest `subs.txt` before assuming your client is broken.
