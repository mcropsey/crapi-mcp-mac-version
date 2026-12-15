# crAPI MCP Server — remote deployment on macOS + Claude Desktop

> This is the **macOS** version of the guide (the MCP server runs on a Mac).
> The original RHEL/Rocky + systemd guide is kept as [`DEPLOY-linux.md`](DEPLOY-linux.md).
>
> | Linux                          | macOS (this guide)                                  |
> |--------------------------------|-----------------------------------------------------|
> | `dnf install python3.11`       | `brew install python@3.12`                          |
> | `/opt/crapi-mcp`, `crapimcp` user | `~/crapi-mcp`, runs as your user                 |
> | systemd `crapi-mcp.service`    | launchd `com.crapi.mcp.plist` (LaunchAgent)         |
> | `systemctl ...`                | `launchctl ...`                                     |
> | `journalctl -u crapi-mcp`      | `tail -f ~/crapi-mcp/logs/crapi-mcp.log`            |
> | firewalld                      | macOS Application Firewall (`socketfilterfw`)       |
> | `ss -tnp`                      | `lsof -nP -iTCP:8009`                               |
> | `tcpdump -i eth0`              | `tcpdump -i en0`                                    |

Runs the MCP server over **Streamable HTTP** and connects Claude Desktop to it
via a local `mcp-remote` bridge that talks **directly to the MCP Mac over the
LAN** — no SSH tunnel. Nothing is exposed to the public internet; the traffic
stays on your private network.

Typical layout:

```
Claude Desktop ─stdio─> mcp-remote (your laptop) ─HTTP (LAN)─> MCP Mac :8009 ─HTTP─> crAPI box :8888
                                                               192.168.1.102          192.168.1.101
```

Single-machine works too — run the server on the same Mac as Claude Desktop and
point `CRAPI_BASE` at wherever crAPI listens. **But note:** when a Mac connects to
its *own* LAN IP, macOS routes the traffic over the loopback interface (`lo0`),
not `en0`. That's fine functionally, but a network sensor watching the LAN will
not see it. Use two machines if you need sensor visibility. Port **8009** is used
(not 8000) to avoid colliding with common services.

> **Why direct, not an SSH tunnel?** With `ssh -L 8009:localhost:8009` the tunnel
> terminates on the MCP machine and re-originates the request to `127.0.0.1:8009`,
> so the cleartext MCP traffic only exists on its **loopback** interface; on the
> wire it's just SSH on port 22. A network/API sensor (e.g. Noname) watching the
> LAN interface never sees any `/mcp` traffic. Connecting **directly** to the IP
> puts `POST /mcp` on the real interface in cleartext, where a sensor can classify
> it. See the note at the end if you'd rather tunnel.

---

## 0. Prerequisites on the MCP Mac

- Homebrew (<https://brew.sh>). On Apple Silicon it lives in `/opt/homebrew`; on
  Intel Macs in `/usr/local` — adjust paths below accordingly.
- Keep the Mac awake so the server stays reachable:
  - **System Settings → Battery/Energy → Prevent automatic sleeping when the display is off**, or
  - `sudo pmset -a sleep 0 disablesleep 1` (revert with `sudo pmset -a sleep 1 disablesleep 0`).
- Give the Mac a stable IP (DHCP reservation on your router, or
  **System Settings → Network → Details → TCP/IP → Configure IPv4: Manually**).
  Find the current IP with `ipconfig getifaddr en0`.

## 1. Put the files on the MCP Mac

Copy `server.py`, `requirements.txt`, `crapi-mcp.env`, `com.crapi.mcp.plist` to
the Mac (AirDrop, `scp`, or `git clone`). Then:

```bash
mkdir -p ~/crapi-mcp/logs
cp server.py requirements.txt crapi-mcp.env ~/crapi-mcp/
chmod 600 ~/crapi-mcp/crapi-mcp.env      # it may hold MCP_AUTH_TOKEN
```

> Running as your own user via a LaunchAgent is the simplest macOS setup. A
> dedicated system user + LaunchDaemon is possible (see the end) but needs
> `dscl`/`sysadminctl` and offers little for a lab.

## 2. Python venv + dependencies

Don't use the Xcode `/usr/bin/python3` (it's 3.9). Install 3.11+ from Homebrew:

```bash
brew install python@3.12
cd ~/crapi-mcp
$(brew --prefix)/bin/python3.12 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
```

## 3. Configure

Edit `~/crapi-mcp/crapi-mcp.env`:

- `CRAPI_BASE` — where crAPI is reachable **from this Mac** (default
  `http://192.168.1.101:8888`).
- `MCP_PORT` — defaults to `8009`.
- `MCP_AUTH_TOKEN` — optional but recommended. Generate with
  `openssl rand -hex 24`; forces clients to send `Authorization: Bearer <value>`.
- `MCP_SESSION_ID_FILE` — if you uncomment it, change the path to
  `/Users/<you>/crapi-mcp/.mcp_session_id` (there's no `/opt/crapi-mcp` on macOS).

`server.py` loads `crapi-mcp.env` from its own directory automatically, so
launchd doesn't need an equivalent of systemd's `EnvironmentFile`.

If crAPI is on a different box, confirm this Mac can reach it:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://192.168.1.101:8888
```

Any HTTP code (200/302/404...) = reachable. A hang or `000` = something between
the machines is blocking it.

Quick foreground test before making it a service (Ctrl+C to stop):

```bash
cd ~/crapi-mcp && .venv/bin/python server.py
```

You don't paste a crAPI token into the code — call the `login` tool from
Claude and the server keeps the session token in memory.

## 4. Allow inbound connections (macOS firewall)

If the macOS Application Firewall is **off** (default on many Macs), skip this.
Check:

```bash
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
```

If it's on, allow the Python binary that will listen on 8009. The venv's
`python` is a symlink, and the firewall wants the **real** binary:

```bash
PY=$(python3 -c 'import os,sys;print(os.path.realpath(sys.argv[1]))' ~/crapi-mcp/.venv/bin/python)
echo $PY
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add "$PY"
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --unblockapp "$PY"
```

(Alternatively, the first time the server starts you'll get an "Allow incoming
network connections?" popup — click **Allow**. A launchd background job may not
be able to show that popup, so the command above is more reliable.)

Re-run the two `socketfilterfw` commands after `brew upgrade python@3.12`
changes the binary path. Also: if **"Block all incoming connections"** or
**Stealth Mode** is enabled, per-app allow rules won't help — turn those off.

## 5. Install and start the service (launchd)

```bash
sed "s|__HOME__|$HOME|g" com.crapi.mcp.plist > ~/Library/LaunchAgents/com.crapi.mcp.plist
plutil -lint ~/Library/LaunchAgents/com.crapi.mcp.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.crapi.mcp.plist
launchctl print gui/$(id -u)/com.crapi.mcp | grep -E 'state|pid'   # expect: state = running
```

Day-to-day commands:

| Action   | Command |
|----------|---------|
| Restart  | `launchctl kickstart -k gui/$(id -u)/com.crapi.mcp` |
| Stop/uninstall | `launchctl bootout gui/$(id -u)/com.crapi.mcp` |
| Start again | `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.crapi.mcp.plist` |
| Logs     | `tail -f ~/crapi-mcp/logs/crapi-mcp.log` |

> A LaunchAgent starts when you **log in**. For a headless Mac, enable automatic
> login (System Settings → Users & Groups) or use the LaunchDaemon variant at the
> end of this guide.

On macOS 13+ you may see a "Background Items Added" notification — that's
expected; it's listed under System Settings → General → Login Items.

Smoke-test on the Mac:

```bash
curl -s http://127.0.0.1:8009/healthz          # -> ok
curl -s -X POST http://127.0.0.1:8009/mcp/ \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"t","version":"0"}}}'
```

A reply containing `"serverInfo":{"name":"crapi"...}` means it works. If you set
MCP_AUTH_TOKEN, add `-H "Authorization: Bearer YOUR_TOKEN"`.

Then confirm the MCP Mac is reachable **from the Claude Desktop machine** over the
LAN (this is the path Claude will use — not loopback):

```bash
curl -s http://192.168.1.102:8009/healthz       # -> ok
```

If that hangs or refuses, revisit the firewall (section 4).

---

## 6. Connect Claude Desktop (macOS)

Claude Desktop's built-in "Custom Connectors" connect **from Anthropic's cloud**,
which would require exposing this server to the public internet — not what you
want for a vuln-lab attack proxy. Instead, bridge locally with `mcp-remote`
(needs Node.js on the Claude Desktop machine: `node --version`, else
`brew install node`), pointed directly at the MCP Mac's LAN IP.

### Claude Desktop config

`~/Library/Application Support/Claude/claude_desktop_config.json` — add the
`crapi` block (keep any other settings/servers already in the file):

```json
{
  "mcpServers": {
    "crapi": {
      "command": "/opt/homebrew/bin/npx",
      "args": ["-y", "mcp-remote", "http://192.168.1.102:8009/mcp", "--allow-http"]
    }
  }
}
```

Three things that matter here:

- **Use the server's IP, not `localhost`.** `http://192.168.1.102:8009/mcp` sends
  the request across the LAN to the real interface.
- **`--allow-http` is required.** `mcp-remote` refuses a plain `http://` URL to any
  non-localhost host unless you pass this flag — without it you get
  `Error: Non-HTTPS URLs are only allowed for localhost or when --allow-http flag is provided`
  and Claude shows "Server disconnected."
- **Use the full path to npx** (find it with `which npx`; `/opt/homebrew/bin/npx`
  on Apple Silicon, `/usr/local/bin/npx` on Intel) — Claude Desktop launches with
  a minimal PATH. Add `"--header", "Authorization: Bearer YOUR_TOKEN"` to args if
  you set MCP_AUTH_TOKEN.

> **Security note:** `--allow-http` means the MCP traffic crosses your LAN in
> cleartext. That's what lets a sensor classify it — but anyone on that segment
> can also read and drive these deliberately-vulnerable crAPI tools. Set
> `MCP_AUTH_TOKEN` (section 3) and add the `Authorization` header above.

Save → **Cmd+Q** Claude Desktop (full quit) → reopen → wait ~15s → ask
"what crapi tools do you have?"

### Verify it's actually on the wire (not loopback)

On the **MCP Mac**, while a tool is running:

```bash
# the peer should be the Claude Desktop machine's IP, NOT 127.0.0.1
sudo lsof -nP -iTCP:8009 -sTCP:ESTABLISHED
```

You want to see a peer like `192.168.1.188` on the `Python` process. If you see
`127.0.0.1`, an SSH tunnel is still in the path — kill it on the client with
`pkill -f 'ssh.*-L.*8009'` and make sure the config points at the IP.

To see the actual request on the wire (use `networksetup -listallhardwareports`
or `route get default | grep interface` to find the right interface — usually
`en0`; Wi‑Fi vs Ethernet can differ):

```bash
sudo tcpdump -i en0 -nn -A 'tcp port 8009'
```

Trigger a tool from Claude — you should see `POST /mcp` with `Host: 192.168.1.102:8009`
and a paired `200 OK`.

---

## Heartbeat / sweep scripts (optional)

`mcp-heartbeat/` contains launchd equivalents of the systemd units:
`com.crapi.mcp-heartbeat.plist` and `com.crapi.mcp-sweep.plist`. The scripts use
only the Python standard library, so the system `/usr/bin/python3` is fine.

```bash
mkdir -p ~/mcp-heartbeat/logs
cp mcp-heartbeat/*.py ~/mcp-heartbeat/
cd mcp-heartbeat
# edit MCP_URL in both plists first if your server isn't 192.168.1.102
for n in mcp-heartbeat mcp-sweep; do
  sed "s|__HOME__|$HOME|g" com.crapi.$n.plist > ~/Library/LaunchAgents/com.crapi.$n.plist
  launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.crapi.$n.plist
done
tail -f ~/mcp-heartbeat/logs/mcp-heartbeat.log ~/mcp-heartbeat/logs/mcp-sweep.log
```

Where `mcp-heartbeat/USAGE.md` says `systemctl`/`journalctl`, use the
`launchctl`/`tail -f` equivalents from section 5.

---

## Troubleshooting: MCP entry + tools appear, then disappear

### Root cause analysis (full history)

Three successive bugs were diagnosed and fixed:

**Bug 1 — GET /mcp → 405 (v1 stateless mode)**
The first build ran the transport in `stateless=True` mode. The MCP SDK rejects all
GET requests with 405 in stateless mode. `mcp-remote` sends a GET /mcp *before*
`initialize` to open the SSE stream, so every reconnect produced a bare GET→405 on
`/mcp` — a non-qualifying packet that untags the API under IC-75487.

Fix (v2): switched to `stateless=False` (stateful). The SDK then handles the
post-session GET as a live SSE stream (200). A new interceptor (`_presession_get_ok`)
was added to return 200 for the *pre-session* GET. This fixed the 405 issue.

**Bug 2 — New random session ID on every `initialize` (v2 stateful mode)**
Stateful mode mints a fresh random `mcp-session-id` for each `initialize` call. With
`--loop` on the heartbeat/sweep, every 45-second cycle started a new `initialize`
and got a new random ID. Additionally `_presession_get_ok` generated *another*
random uuid4 per GET. Noname keyed its inventory on `mcp-session-id` and saw a
different "server" on every cycle, dropping and re-creating the tool inventory.

The `MCP_SESSION_ID` env var was set in `crapi-mcp.env` but was never read by
`server.py`. This was the central oversight.

**Bug 3 — `--loop` re-initialized every cycle (scripts)**
`--loop` called `run_cycle()` in a loop, and `run_cycle()` did a full `initialize`
every call — short sessions at regular intervals, amplifying Bug 2.

### Current fix (v3 — all three bugs resolved)

`server.py`:
- `stateless=True` — no per-session state. Clients reconnect freely, no 404 "expired session".
- `_get_ok()` — intercepts **all** GET requests and returns 200 with the pinned session ID.
- `_wrap_send_inject_session_id()` — injects `MCP_SESSION_ID` (from `crapi-mcp.env`) into **every** POST response header, so every client always receives the same stable `mcp-session-id`.
- `MCP_SESSION_ID` is now read and used. If unset, a random id is minted once per process.

Scripts:
- `--loop` now initializes **once** and reuses the session; re-initializes only on 404.

### Verify the session ID is pinned

```bash
init() {
  curl -sD - -o /dev/null -X POST http://127.0.0.1:8009/mcp \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"t","version":"0"}}}' \
    | grep -i mcp-session-id
}
SID1=$(init); echo $SID1
# Restart the service:
launchctl kickstart -k gui/$(id -u)/com.crapi.mcp && sleep 2
SID2=$(init); echo $SID2
[ "$SID1" = "$SID2" ] && echo "PASS: session ID is stable" || echo "FAIL: IDs differ"
```

To intentionally create a fresh Inventory entry (e.g. after a lab rebuild), change
`MCP_SESSION_ID` in `crapi-mcp.env` and restart the service.

## Notes

- The original file had a hardcoded crAPI JWT. It's now read from `CRAPI_TOKEN`
  (env) and normally unused — just `login`. Don't commit tokens to git.
- Single worker is intentional: the live crAPI session token lives in process
  memory, so multiple workers wouldn't share it.
- Logs: `~/crapi-mcp/logs/crapi-mcp.log` (server),
  `~/Library/Logs/Claude/mcp-server-crapi.log` (Claude Desktop client).
- The client log line `Using MCP server command:` should read
  `npx ... mcp-remote http://192.168.1.102:8009/mcp` — if it shows anything else,
  Claude loaded a stale/duplicate config. Keep exactly one `crapi` entry and fully
  quit/relaunch.
- Port already in use? `lsof -nP -iTCP:8009 -sTCP:LISTEN` shows who has it.
- Service won't start? `launchctl print gui/$(id -u)/com.crapi.mcp` shows
  `last exit code`; check the log file. A common cause is a wrong path in the
  plist (re-run the `sed` step) or macOS privacy blocking access to `~/Downloads`
  / `~/Documents` — keep the install in `~/crapi-mcp`, not in those folders.

### Optional: run at boot without login (LaunchDaemon)

```bash
sed "s|__HOME__|$HOME|g" com.crapi.mcp.plist \
  | sudo tee /Library/LaunchDaemons/com.crapi.mcp.plist >/dev/null
# run as your user rather than root:
sudo /usr/libexec/PlistBuddy -c "Add :UserName string $(whoami)" /Library/LaunchDaemons/com.crapi.mcp.plist
sudo chown root:wheel /Library/LaunchDaemons/com.crapi.mcp.plist
sudo chmod 644 /Library/LaunchDaemons/com.crapi.mcp.plist
launchctl bootout gui/$(id -u)/com.crapi.mcp 2>/dev/null   # remove the agent version
sudo launchctl bootstrap system /Library/LaunchDaemons/com.crapi.mcp.plist
```

Manage it with `sudo launchctl kickstart -k system/com.crapi.mcp` /
`sudo launchctl bootout system/com.crapi.mcp`.

### Optional: SSH tunnel instead of direct (no sensor visibility)

Enable SSH on the MCP Mac (**System Settings → General → Sharing → Remote Login**),
then from the client:

```bash
ssh -N -L 8009:localhost:8009 <user>@192.168.1.102      # leave open
```

and point Claude at `http://localhost:8009/mcp` (drop `--allow-http`). **Trade-off:**
the cleartext MCP traffic then lives only on the MCP Mac's loopback interface, so a
LAN sensor will **not** see it. Don't do both at once — a leftover tunnel grabbing
local 8009 will silently override the direct config.

- Changed SSH host key warning after a rebuild is expected — clear it with
  `ssh-keygen -R <ip>` and reconnect.
