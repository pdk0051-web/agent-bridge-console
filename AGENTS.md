# AGENTS.md — install & run playbook for AI agents

This file tells a **command-capable** AI coding agent (Claude Code, Codex, or
similar) how to install, launch, and verify **agent-bridge-console** on the user's
computer with as little help from the user as possible. If you are such an agent
and the user handed you this repository (or its URL) and asked you to "install /
set it up / run it," follow this playbook top to bottom.

> Just chatting, with no ability to run commands? You can't install this — tell the
> user they need a command-capable agent (e.g. Claude Code or Codex) and point them
> at the README **Quick start** (`npx agent-bridge-console setup`) instead.

## Principles (read first)

1. **Do everything you can yourself** — clone, install deps, run tests, boot the
   server, verify over HTTP/WebSocket, read and parse logs. Don't hand a step to the
   user that you are able to do.
2. **Ask before these (approval gate).** Report what you're about to do, why, and its
   effect in 1–2 lines, then wait for a yes:
   - installing anything **globally** (`npm i -g …`, a tunnel CLI),
   - opening an **internet tunnel** (it makes this machine reachable from outside),
   - changing firewall or system settings.
3. **Only the user can do these — ask for exactly that one step and nothing more:**
   - **log in** to the agent CLI in a browser (OAuth): run `claude` (or `codex`) once
     and sign in,
   - click **Allow** on a Windows Firewall popup (LAN use),
   - **scan a QR** with their phone.
4. **Report each step as PASS / FAIL / skipped with one line of evidence.** Never
   claim a success you didn't actually observe; don't fill gaps with guesses.
5. **Never expose the machine without an explicit yes.** Default to localhost. Don't
   run an unknown `npx`, and don't download a binary the user hasn't approved.

## Steps

### 0 — Environment

Confirm `node -v` (must be **18+**), `npm -v`, `git --version`. If Node is missing,
[approval] offer to install it (`winget install OpenJS.NodeJS.LTS` on Windows,
`brew install node` on macOS, or nvm), otherwise point the user to <https://nodejs.org>.

### 1 — Get the code + dependencies

```bash
git clone https://github.com/pdk0051-web/agent-bridge-console.git
cd agent-bridge-console
npm ci        # or: npm install
```

`node-pty` ships prebuilt binaries for common platforms, so this usually needs no
compiler. If the build fails, see **README → Install** for the per-OS toolchain.

### 2 — Test (proves the install is sound)

```bash
npm test
```

Expect both suites to pass (`stage4-smoke` + `stage4-boot`), exit 0. If a suite fails,
**stop and show the user the failing output** — don't continue past a failed test.

### 3 — Launch

Non-interactive — best for you to run unattended (zero prompts, **localhost only,
no tunnel, no global install**):

```bash
node bin/agent-bridge-console.js setup --yes
```

The banner prints the access **URL** and **token**. Run it in the background / a separate
process so you can keep working while it serves. If the banner scrolled away, the token is
also saved to `.data/auth.json`.

> **Port 3001 already in use, or want a fixed token?** On the `setup` path set these with
> **environment variables, not flags** (the `setup` subcommand reads `PORT` / `BRIDGE_AUTH_TOKEN`
> from the env and ignores bare `--port` / `--token`):
> `PORT=8080 BRIDGE_AUTH_TOKEN=<your-token> node bin/agent-bridge-console.js setup --yes`
> — PowerShell: `$env:PORT=8080; node bin/agent-bridge-console.js setup --yes`.
> (The bare `--port` / `--token` flags work on the plain `node bin/agent-bridge-console.js`
> launcher, which is also localhost-only by default.)

### 4 — Verify the terminal works (no browser required)

Open a WebSocket to `ws://127.0.0.1:<port>/ws?token=<TOKEN>`, send
`{"type":"init","cols":80,"rows":24}` then `{"type":"input","data":"echo HELLO_ABC\r"}`,
and confirm `HELLO_ABC` comes back in an `output` message. That proves the terminal is
live. **End every input line with `\r`** (carriage return) — `\n` types the text but
does not run it on Windows `cmd.exe`.

### 5 — Launch an AI agent inside the bridge

- Check the agent CLI is on PATH (`claude` and/or `codex`). If neither is installed:
  [approval] `npm i -g @anthropic-ai/claude-code` **or** `npm i -g @openai/codex`
  (ask the user which they want; install only what they approve). Use **exactly** these
  two package names — if an install fails, report it to the user rather than substituting
  a similarly-named package.
- [user step] Ask the user to run that CLI once and **log in** (browser OAuth) — you
  cannot do this for them.
- Then start it: WebSocket `{"type":"startAgent","agentId":"claude"}` (or `"codex"`),
  or the **Start** button in the browser UI. The agent's welcome / "trust this folder"
  screen appearing in the terminal = success.

### 6 — Recommend how to reach it, then set that up — approval gate

**This is the step people most often get wrong, so don't skip it and don't silently
default — your job is to _recommend_ the right connection method for _this_ user, then set
it up for them.** After Step 3 the bridge is already live on localhost. If that's all they
need, go to Step 7. Otherwise ask **one** plain question — _"Where do you want to reach the
bridge from?"_ — and pick the fitting option from the table and set-up notes below.

| The user's answer | Recommend | Why | Where it reaches |
|---|---|---|---|
| "Just this computer." | **Localhost** (already running) | Nothing leaves the machine. | this machine only |
| "My phone / laptop on the **same Wi-Fi**." | **LAN** — rebind to `0.0.0.0` | No third party; only devices on your network can reach it. | local network |
| "My phone, **anywhere**, and it's just me." | **Tailscale (private)** ⭐ _best for personal remote_ | An encrypted private mesh between your own devices; it never faces the open web, and you get a stable name. | your tailnet only |
| "Send someone a **temporary link** / a quick demo." | **Cloudflare Quick Tunnel** | A zero-account public `https://…` address in seconds; ephemeral. | anyone with the link |
| "A **permanent public** address on my own domain." | **cloudflared named** or **Dev Tunnels** | Stable hostname you control. | anyone with the link |

> **The rule that drives the recommendation:** any **public** option exposes a live shell
> to the open web — so for one personal user, **prefer Tailscale or LAN**, which never face
> the open web. Pick a public option only when the user truly needs to share a link, and
> then set up a sign-in gate first (see the public steps below). State that trade-off in one
> line before you set anything up.

Then set up the method you recommended. Any method that changes the bind or opens a public
address needs you to **first stop the localhost server from Step 3** (Ctrl-C / kill it) —
only one process can hold the port — and relaunch.

**LAN (same Wi-Fi):**
- Relaunch bound to all interfaces: `HOST=0.0.0.0 node bin/agent-bridge-console.js` (or set
  `"host": "0.0.0.0"` in `config.json`). The banner warns you're off localhost — expected.
- [user step] On Windows, the user clicks **Allow** on the Firewall popup (LAN access).
- The phone opens `http://<this-machine-LAN-IP>:<port>?token=<TOKEN>` — find the IP with
  `ipconfig getifaddr en0` (macOS) / `hostname -I` (Linux) / `ipconfig` (Windows).

**Tailscale (private — recommended for "just me, anywhere"):**
1. **Is it installed?** Check `tailscale version`. If missing, [approval] install it — don't
   silently download a binary:
   - macOS: `brew install tailscale` (CLI) — or the Mac App Store app.
   - Windows: `winget install tailscale.tailscale`.
   - Linux: `curl -fsSL https://tailscale.com/install.sh | sh` (show the user the command and
     get a yes before running a piped installer).
2. [user step] The user runs `tailscale up` and signs in, **and installs the Tailscale app on
   their phone and signs into the same account** — both devices must be on one tailnet. You
   can't do the phone or the sign-in for them; ask for exactly that.
3. Get this machine's tailnet address: `tailscale ip -4` (looks like `100.x.y.z`).
4. Relaunch bound to it: `HOST=<that-100.x.y.z> node bin/agent-bridge-console.js` (or set
   `host` in `config.json`). Now **only devices in your tailnet** can reach it — it doesn't
   face the open web, so the plain address is enough.
5. The phone (same tailnet) opens `http://<100.x.y.z>:<port>?token=<TOKEN>`.

> _Public variant:_ a public `*.ts.net` link is **Tailscale Funnel** (`--tunnel tailscale`),
> which **does** face the open web — treat it like the public options below and set up a
> sign-in gate first.

**Public options (Cloudflare Quick / Dev Tunnels / cloudflared-named):**
- [approval] **Set up a sign-in gate first.** A public address sits one step from the open
  web, so point the user at **docs/SECURITY.md** and help them enable a sign-in before it
  goes up.
- [approval] Open it on a fresh launch (not `setup --yes`, which stays local): `node
  bin/agent-bridge-console.js --tunnel cloudflare-quick` (needs `cloudflared`; [approval]
  install it first if missing — do **not** silently download it). A public `https://…`
  address prints. Swap the provider id for `devtunnel` or `cloudflared-named` for a stable
  hostname.

**Phone QR (any remote method):** in the UI, **📱 Connect a device** → [user step] the user
scans the QR with their phone camera.

### 7 — Hand off

Tell the user the local URL + token, what's running, and the one or two things they
did themselves (login, any approval). Stop the server (Ctrl-C / kill the process) when
they're done.

## Good to know

- `setup --yes` is safe to run unattended: it never installs anything globally and
  never opens a tunnel — localhost only by design.
- Everything `setup` does is also reachable with plain flags + `npm start`; nothing here
  changes how the server runs.
- Full human walkthrough: **docs/GETTING-STARTED.md** · security model: **docs/SECURITY.md**.
