# Open Raccoon

Send a coding task over MCP; get a pull request back. Each task runs Claude Code (through OpenClaw's [`acpx`](https://github.com/openclaw/acpx)) in its own locked-down container, on its own branch. You review the PR, ask for changes from the task page, and merge on GitHub yourself.

Design docs: [spec](docs/specs/2026-12-16-open-raccoon-mvp-spec.md) · [plan](docs/plans/2026-12-16-open-raccoon-mvp-plan.md) · [decisions](docs/source-decisions.md) · [product](PRODUCT.md)

## How it works

```
MCP client ─► Open Raccoon server ─► queue (Postgres)
                    │
                    ├─ git helper (token side, own container) clones the repo
                    ├─ agent container: acpx + Claude Code, no root, read-only root,
                    │   internal network only, HTTPS through an allowlist proxy
                    ├─ git helper (no token, no network) commits leftovers, bundles the branch
                    ├─ git helper (token side) checks the bundle and pushes
                    └─ opens the PR ─► you review ─► follow-up or merge
```

The GitHub token never enters the agent container or the agent's `.git`. Pushes that change `.github/workflows/` are refused.

## Requirements

- Linux with Docker (Compose v2), Node.js ≥ 22.13
- ~3 GB free disk (agent image ~1.1 GB plus task workspaces); the server stops picking tasks below `MIN_FREE_DISK_MB`
- A GitHub credential (see `.env.example`) and a Claude credential

## Setup

```bash
cp .env.example .env              # fill in tokens, repo, credentials
npm install
docker build -t open-raccoon/agent:0.1.0 images/agent
docker compose up -d              # Postgres + egress proxy
npm run build
npm start                         # http://127.0.0.1:4310
```

Sign in with `ADMIN_TOKEN`. To reach it from your laptop when the server is remote: `ssh -L 4310:127.0.0.1:4310 <server>`.

### Connect an MCP client

The `/mcp` endpoint accepts two kinds of credentials:

**OAuth (any MCP client, including claude.ai connectors).** The server is its own OAuth 2.1 authorization server with Dynamic Client Registration, so a client only needs the URL: it discovers the server (`/.well-known/oauth-protected-resource/mcp`), registers itself, and opens a browser where you approve it with your `ADMIN_TOKEN` (or just click Connect if you're signed in to the UI). PKCE S256 is required, refresh tokens rotate, and reusing an old one revokes the whole grant.

```bash
claude mcp add --transport http open-raccoon http://127.0.0.1:4310/mcp   # then /mcp in Claude Code to sign in
```

For claude.ai (Settings → Connectors → Add custom connector) the server must be reachable over **public HTTPS**, with `PUBLIC_URL` set to that address. Check which clients are connected, or remove one, with `GET /api/oauth/clients` and `DELETE /api/oauth/clients/:id` (signed in).

**Static token (header).** For scripts and clients that take a header:

```bash
claude mcp add --transport http open-raccoon http://127.0.0.1:4310/mcp \
  --header "Authorization: Bearer $MCP_TOKEN"
```

Tools: `create_task`, `list_tasks`, `get_task`, `send_message`, `cancel_task`.

### Claude subscription

`CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) uses your Claude plan's limits. It is fine for personal use. Before sharing Open Raccoon with others or running many tasks in parallel, switch to `ANTHROPIC_API_KEY` with a spend cap, and re-read Anthropic's current terms for automated use (support article 15036540) — they changed several times in 2026.

## Requirements for allowed repositories

- **Node.js projects** in this MVP (the agent image is Node-based).
- **Keep secrets out of `pull_request` CI jobs.** Agent code (tests, `package.json` scripts, local actions) runs in your CI for the PR. Use environments with required reviewers for anything that needs secrets.
- Optional `openraccoon.yaml` at the repo root: free-form notes (setup, test command) passed to the agent.

## Development

```bash
npm test               # unit + integration (needs the compose Postgres and Docker)
npm run typecheck
npm run checks         # agent image checks: offline session, egress rules, git helper security, npm via proxy
```

Try the UI without GitHub or Claude: `RACCOON_FAKE=1` (fake agent and local git). Demo data for screenshots: `DATABASE_URL=…/raccoon_demo npx tsx apps/server/src/dev/seed.ts`, then start with `RACCOON_FAKE=1 RACCOON_DEMO=1`.

## Host safety

Everything this project creates is named `raccoon-*` (containers, volumes, networks) and labelled `open-raccoon.*`. Never run global Docker cleanups (`docker system prune` etc.) on a shared host; Open Raccoon's janitor removes only its own workspaces.
# open-raccoon-test

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes, branch naming, and the review process.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for notable changes to this project.
