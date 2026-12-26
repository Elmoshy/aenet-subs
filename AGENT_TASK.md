# Agent Handoff — ÆNET Subscriptions

## Scope — STRICT
Work only in this repository: `Elmoshy/aenet-subs`.
Do not open, modify, build, release, or change settings in the ÆNET application repository (`Elmoshy/aenet`) or any Android/Windows application code. This task is exclusively the subscription collector, tester, and subscription output.

Work autonomously. Do not ask the user routine questions. Inspect the repository, implement the complete pipeline, run it, fix failures, and report only verified results.

## Existing repository state
- Default branch: `main`
- Existing files: `README.md`, `nodes.txt`, `subs.txt`, `test.txt`
- `nodes.txt`: plain share links
- `subs.txt`: base64-encoded subscription
- Stable subscription URL: `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`
- `test.txt` currently contains a pinned entry plus 10 latency-ranked entries. The README says those 10 nodes had TLS tunnels and country checks, but they were **not throughput-tested**. Their labels are milliseconds, not Mbps. Do not misrepresent these as download-speed results.
- The current node list contains `Elmoshy-A` first. Preserve its exact URI from the existing repository; never invent or replace its credentials.

## Required upstream sources — ONLY THESE THREE
Collect candidate nodes from these repositories and nowhere else:
1. `https://github.com/SoliSpirit/v2ray-configs`
2. `https://github.com/Idolvpn/Automate-V2ray-Config-Collector`
3. `https://github.com/morpheusadam/v2ray-config`

Do not add other repositories, public subscription aggregators, or arbitrary web lists as candidate sources. You may use reputable GeoIP and test endpoints solely for validation and measurement, not as node sources.

## Final output contract
Generate and keep these files synchronized:
- `nodes.txt` — plain-text share links, one per line
- `subs.txt` — base64 encoding of the exact UTF-8 bytes of `nodes.txt`
- `test.txt` — same final ordered list plus concise machine-readable/human-readable test metadata; if consumers require links only, keep comments out of the subscription files and put metadata in this file
- `README.md` — explain the pipeline, test method, last successful refresh, and limitations

The final subscription must contain exactly 21 entries:
1. `Elmoshy-A` pinned as line 1, always, until the user explicitly says to stop pinning it
2. Up to 20 best eligible external nodes, sorted by measured download throughput (Mbps), highest first

Do not pad the list with failed nodes or placeholders. If fewer than 20 nodes pass every gate, publish only the passing nodes and clearly report the shortfall. Never claim the target of 20 was met unless 20 unique nodes passed all gates.

Name every ranked node with its verified country flag and measured throughput, e.g. `🇩🇪Elmoshy-23Mbps`. Use a consistent integer or sensible decimal Mbps format. The number in the name must come from the actual completed download measurement, never from ping, source labels, theoretical bandwidth, or an unverified claim.

## Mandatory acceptance gates for every ranked external node
A node is eligible only if all of these succeed:
1. Parse and normalize the share URI correctly.
2. Establish the correct protocol tunnel using a pinned/reproducible Xray core version.
3. Validate TLS certificate chain and hostname normally. Do not set `allowInsecure=1` to make a broken certificate pass.
4. Verify the tunnel can carry an HTTPS request to a controlled/reputable measurement endpoint.
5. Determine exit country by making a GeoIP request through the node's tunnel. Do not infer country from IP ownership, domain suffix, source labels, or the runner's location.
6. Measure actual download throughput through the tunnel by downloading a fixed-size test object (target at least 5–10 MiB where practical), recording bytes and elapsed time. Use a fixed timeout, bounded retries, and reject incomplete/failed downloads. The test request must be routed through the proxy, not directly from the runner.
7. Run repeat measurements (at least 2, preferably 3) and use the median Mbps for ranking. Keep raw samples in a diagnostic report.
8. Reject duplicate endpoints/configurations and malformed links.

Use a conservative concurrency limit and per-node timeout so the workflow cannot run indefinitely. Do not let one bad candidate fail the entire refresh.

## Protocol and transport coverage
Handle the protocols actually found in the allowed source repositories, including VLESS, VMess, Trojan, and Shadowsocks, and supported transports such as TCP, WebSocket, gRPC, TLS, and Reality where implemented by the chosen Xray version. Do not silently downgrade or misinterpret a transport.
- Reality is not ordinary TLS. Configure and validate its public key, short ID, server name, and flow correctly.
- For TLS, validate the peer certificate and SNI/hostname.
- Do not assume every URI is valid just because it parses.
- Preserve required URI fields such as path, serviceName, host, flow, encryption, fingerprint, and ALPN.
- Ensure all spawned Xray processes are terminated and temporary configs/secrets are cleaned up.

## SNI requirement
The requested preferred SNI is `www.speedtest.net`.
Do not blindly overwrite every node's SNI with it. First test whether the endpoint's certificate and server configuration support that SNI. Use `www.speedtest.net` only when the TLS handshake and certificate validation succeed with it. Otherwise retain the node's correct advertised serverName only if that also validates. Reject the node if no valid secure configuration exists. Never disable certificate validation to force acceptance.

## Pinned node: Elmoshy-A
- Read the exact pinned URI from the current `nodes.txt` (or current authoritative file) and preserve it byte-for-byte unless a necessary safe serialization fix is proven.
- Keep it as line 1 in every generated subscription, regardless of its test result.
- Test and report it separately; do not include it in the external Top 20 count or ranking.
- Do not invent a replacement URI or credentials.
- If it fails, keep it pinned but mark its check as failed in diagnostics and alert in the report. Never fabricate a passing status.

## Refresh schedule and workflow
Create a GitHub Actions workflow under `.github/workflows/` that:
- Runs every 6 hours using cron `0 */6 * * *`
- Supports manual `workflow_dispatch`
- Uses a concurrency group to prevent overlapping refreshes
- Has minimal required permissions
- Uses a stable Xray version and pinned action versions where practical
- Uses caching only where safe
- Runs on a suitable Ubuntu runner
- Has hard job/step timeouts and bounded network retries
- Uploads a diagnostic JSON/CSV artifact for each run, including candidate counts, rejection reasons, TLS status, exit country, latency, throughput samples, and selected nodes
- Updates the four output files only when generation and validation succeed
- Avoids unnecessary commits when generated output has not changed
- Commits changes with a clear bot commit message
- Never commits credentials, tokens, private keys, or temporary Xray configs/logs

## Required validation before publishing
Before writing final outputs:
- Confirm every external line is a unique URI and is in the accepted Top 20 set
- Confirm all external entries passed every acceptance gate
- Confirm ranking is strictly descending by median measured Mbps
- Confirm the pinned entry is exactly first and appears only once
- Confirm exactly 21 lines only when 20 eligible external nodes exist; otherwise pinned + actual passing nodes
- Decode `subs.txt` and compare it byte-for-byte with `nodes.txt`
- Confirm no diagnostic comments or invalid lines leaked into `nodes.txt` or `subs.txt`
- Confirm the names contain the correct verified country flag and measured Mbps
- Run a final parser/format check on every URI
- Do not publish partial or failed output

## Security and operational safeguards
These are third-party public proxy servers. Do not route personal credentials or sensitive traffic through them. Do not run arbitrary scripts fetched from candidate repositories. Treat candidate data as untrusted input. Avoid logging full share URIs because they contain credentials; redact UUIDs/passwords/tokens from logs and artifacts. Do not disable TLS verification. Respect source repository rate limits and use bounded downloads.

## README/report must state
- Only the three approved candidate repositories were used
- Refresh cadence is every 6 hours
- The pinned node is separate from the Top 20
- Ranking is based on measured download Mbps, not ping
- Test location/runner region and measurement endpoint
- Timestamp of last successful refresh
- Actual number of passing nodes
- That results are measurements from GitHub Actions infrastructure and may differ on the user's device/network

## Completion criteria
The task is complete only after the workflow and scripts are committed, a manual GitHub Actions run succeeds, generated files pass all validations, and the raw subscription URL serves the newly generated base64 content. If external nodes cannot be securely tested or 20 do not pass, report that honestly and do not fabricate results.

## Useful stable raw URLs
- Nodes: `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/nodes.txt`
- Subscription: `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/subs.txt`
- Test report/list: `https://raw.githubusercontent.com/Elmoshy/aenet-subs/main/test.txt`
