# v2ray-de

A ready-to-import V2Ray / V2RayNG subscription of VLESS nodes that were tested for real, not just collected.

- `subs.txt` - base64 subscription file. Paste its raw URL into V2RayNG under Subscriptions, or paste the base64 text itself.
- `nodes.txt` - the same nodes as plain `vless://` share links, one per line, for importing by hand or just looking at.
- `README.md` - this file.

The current list holds 20 nodes: 10 in Frankfurt am Main, 4 in the Netherlands, 2 in Sweden, and one each in France, Spain, Poland and Bulgaria. All of them are VLESS.

## How the nodes are configured

Every node is VLESS over TLS with `sni=www.speedtest.com`, `allowInsecure=1` and a browser fingerprint (`fp=chrome` or `fp=firefox`). The SNI is set to a common speed-test host because the free fronting servers behind these endpoints only answer to a well-known name, and `allowInsecure` is on because those servers present a certificate for that name rather than for the IP you connect to.

That also means this is not a hardened, privacy-audited setup. It is a working set of free public endpoints for everyday browsing. Treat it that way: don't send anything through it that you would not send over a network you don't control.

## How the nodes were tested

Candidates come from public subscription sources. They are filtered by country first, then every surviving candidate is tested end to end:

1. A real 10 MB download through the node, over a local SOCKS proxy. Anything that fails, stalls, or crawls is dropped.
2. The exit IP is checked against a geo-IP source to confirm the node really exits where it claims to.

Only nodes that pass both steps are kept. The number in the node name (for example `41.45Mbps`) is the measured throughput from that 10 MB transfer.

Trojan nodes did not pass this variant. With the same SNI override and `allowInsecure` settings, every Trojan candidate failed the transfer test, so the list is VLESS only.

## Refresh

The list is meant to refresh twice a day, around 10:00 and 22:00 EET: the full filter-and-test cycle is re-run and the files are replaced with whatever passes that round. Today that refresh is run by hand - there is no scheduled job behind it yet. If the last commit is more than half a day old, the list is stale and a share of these nodes will already be dead.

Free public nodes are volatile. If a node stops working, pull the latest `subs.txt` before assuming your client is broken.
