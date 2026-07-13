# CLAUDE.md

**Installing or running this project for a user?** Follow the step-by-step playbook in
**[AGENTS.md](AGENTS.md)** — clone → `npm ci` → `npm test` →
`node bin/agent-bridge-console.js setup --yes` → verify over WebSocket. It marks the few
steps only the user can do (browser OAuth login, approvals for global installs or an
internet tunnel, scanning a phone QR). Do everything else yourself and report each step
with evidence.

**Recommending how the user reaches it?** When they want to open the bridge from a phone
or another machine, your job is to **recommend** the right connection method for them, not
silently default — follow **AGENTS.md Step 6**. For one personal user who wants their phone
to reach it from anywhere, that's usually **Tailscale (private)**, and you should offer to
install it for them if it's missing.

**Developing this project?** It's a Node 18+ app: `npm ci`, then `npm test`
(`stage4-smoke` + `stage4-boot`). Layout: server is `server/index.js`; the CLI launcher
and setup wizard are in `bin/`; the browser UI is `client/index.html`; docs are in
`docs/`. Keep changes additive, don't modify server behavior without reason, and run the
tests before proposing a diff.
