# v2ray-de

A ready-to-import V2Ray / V2RayNG subscription of VLESS nodes that were tested for real, not just collected.

- `subs.txt` - base64 subscription file. Paste its raw URL into V2RayNG under Subscriptions, or paste the base64 text itself.
- `nodes.txt` - the same nodes as plain `vless://` share links, one per line, for importing by hand or just looking at.
- `README.md` - this file.

The subscription files contain 10 unique endpoint rows: seven exits in Germany, one in Sweden, one in France and one in Canada. All 10 passed the current end-to-end Xray checks on 2026-12-23, using supported VLESS tcp/ws/grpc transports. Both files list measured speeds fastest first.

All 10 completed a 5 MB HTTPS transfer through Xray 1.8.24 and returned a verifiable exit country in the 2026-12-23 refresh. Six passed every AI-service check below and carry the AI label. Four live nodes are unlabelled because one or more AI checks failed.

## Node names

Every entry is named after the country its exit IP returned and its measured throughput in this round: one flag emoji, then `Elmoshy`, then the speed. For example `🇩🇪Elmoshy-21Mbps` is a node whose exit IP resolved to Germany and moved 21 Mbps during the test. The flag comes from the exit IP read through the tunnel, not the server hostname or source label. Both files are ordered by measured speed, fastest first.

A node whose name carries `-AI-` passed every AI-service check described below in that round. Nodes without it failed at least one check, were not tested, or could not be verified.

## The AI label

`-AI-` is not a country guess and it is not copied from the source list. Six verified nodes reached the required AI endpoints on 2026-12-23 and passed all checks below, with no block page, country rejection or captcha wall:

- **OpenAI** - `api.openai.com/v1/models` answered with an ordinary authentication error instead of a country block, and `chatgpt.com` served the real app page rather than a block page.
- **Anthropic** - `api.anthropic.com/v1/messages` answered with an ordinary authentication error instead of a country block.
- **Google** - `generativelanguage.googleapis.com` answered with its ordinary "permission denied" response for a keyless request instead of the "user location is not supported" error, and `gemini.google.com` served the real app page.

**Claude's web app could not be verified from any node.** `claude.ai` puts a Cloudflare "just a moment" challenge in front of every automated client, including from this project's own test host with no proxy at all, so the result says nothing about the node. The Anthropic API check above is the part of Claude that could be tested.

Only nodes that passed every check carry the AI label. Four verified live nodes are unlabelled because they failed one or more checks: `yutrtgb.localip.ir:2087` and `91.107.188.129:2083` returned a Gemini web redirect; `94.103.168.62:2087` failed the ChatGPT web check and returned a Gemini web redirect; `138.124.86.230:48115` failed the Google API and Gemini web checks.

## How the nodes are configured

Every node is VLESS over TLS with `sni=www.speedtest.com`, `allowInsecure=1` and the `chrome` fingerprint. The SNI is set to a common speed-test host because the free fronting servers behind these endpoints only answer to a well-known name, and `allowInsecure` is on because those servers present a certificate for that name rather than for the IP you connect to.

That also means this is not a hardened, privacy-audited setup. It is a working set of free public endpoints for everyday browsing. Treat it that way: don't send anything through it that you would not send over a network you don't control.

## How the nodes were tested

Candidates come from public subscription sources. They are filtered by country first, then every surviving candidate is tested end to end on Xray 1.8.24 with exactly the settings above:

1. The tunnel has to come up, and an HTTPS request through it has to return 200.
2. A real multi-megabyte download has to complete through the node, over a local SOCKS proxy. Anything that fails, stalls, or crawls is dropped.
3. The exit IP is read through the tunnel and checked against a geo-IP source, so a node only stays in the list if it really exits in the country its name claims.
4. The AI-service checks above are run through the same tunnel.

The survivors are re-measured one at a time, so the numbers are not distorted by parallel testing. The speed in each node name is its measured throughput from this refresh.

Only tcp, ws and grpc transports are accepted. xhttp/splithttp, kcp, quic and other exotic transports are dropped, because the Xray 1.8.24 core that most V2RayNG builds ship does not support them. Port 443 is preferred, then 8443/2087/2083, and among nodes whose speeds are within a couple of Mbps of each other the 443 and ws/grpc ones come first, since they look like ordinary HTTPS traffic and survive DPI better than a random high port.

Trojan nodes did not pass this variant. With the same SNI override and `allowInsecure` settings, every Trojan candidate failed the transfer test, so the list is VLESS only.

## Refresh

The refresh runs every 6 hours. All 10 endpoints passed the Xray, exit-country and transfer checks in the 2026-12-23 15:33 EET cycle, so no replacements were needed. `wdefrer.iddns.ir:2087` failed its first transfer but passed a repeat test at 19.63 Mbps. This refresh updated measured speeds and AI labels. If the last commit is more than about six hours old, the list may be stale.

Free public nodes are volatile. If a node stops working, pull the latest `subs.txt` before assuming your client is broken.
