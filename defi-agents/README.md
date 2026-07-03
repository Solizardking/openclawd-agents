# Solizard Agents

Solizard-maintained JSON API and MCP-ready catalog of specialized AI agents for DeFi, trading, portfolio management, yield optimization, and blockchain automation.

Canonical repository: <https://github.com/solizardking/agents>

## What Is Included

- 43 source agent definitions in `src/`
- 18-language locale structure in `locales/`
- Machine-readable catalog metadata in `agents-manifest.json`
- JSON schema in `schema/clawdAgentSchema_v1.json`
- MCP registry metadata in `server.json`
- GitHub Pages and Vercel deployment configuration

The current catalog includes agents for DeFi yield, bridge security, wallet safety, token unlocks, gas optimization, governance, portfolio review, Pump SDK development, and general crypto market analysis.

## API Shape

When built, the static API is served from `public/`:

```text
GET /index.json
GET /index.{locale}.json
GET /{agent-id}.json
GET /{agent-id}.{locale}.json
GET /agents-manifest.json
GET /schema/clawdAgentSchema_v1.json
```

Default GitHub Pages URL:

```text
https://solizardking.github.io/agents/index.json
```

## Local Development

```bash
bun install
bun run build
bun run test
```

Translation workflows use `OPENAI_API_KEY` and are intentionally separate from the static build:

```bash
bun run format
bun run i18n:validate
```

## Add Or Edit An Agent

1. Create or edit an English source file in `src/{agent-id}.json`.
2. Keep `identifier` stable once published.
3. Use `author: "solizardking"` for Solizard-maintained agents.
4. Run `bun run build` to refresh generated `public/` output.
5. Run `bun run test` before publishing.

Each source agent follows the schema:

```json
{
  "author": "solizardking",
  "config": {
    "systemRole": "You are a focused agent..."
  },
  "createdAt": "YYYY-MM-DD",
  "homepage": "https://github.com/solizardking/agents",
  "identifier": "agent-id",
  "meta": {
    "title": "Agent Title",
    "description": "Short description",
    "avatar": "symbol",
    "tags": ["defi", "security"],
    "category": "defi"
  },
  "schemaVersion": 1
}
```

## Deployment

GitHub Pages is the default deployment target. Do not commit a `CNAME` file unless a Solizard-controlled custom domain is ready.

For Vercel:

- Framework: Other
- Build command: `bun run build`
- Output directory: `public`

## Ownership And License

This repository is maintained for `github.com/solizardking/agents`.

The project is MIT licensed. The original MIT copyright notice is retained in `LICENSE` because MIT requires the copyright and permission notice to stay with derivative copies.
