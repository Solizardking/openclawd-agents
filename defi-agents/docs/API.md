# Solizard Agents API

The Solizard Agents API is a static JSON API for 43 source agent definitions covering DeFi, portfolio management, trading, security, governance, crypto research, and Web3 developer workflows.

**Base URL:** `https://solizardking.github.io/agents`

## Endpoints

```text
GET /index.json
GET /index.{locale}.json
GET /{agent-id}.json
GET /{agent-id}.{locale}.json
GET /agents-manifest.json
GET /schema/clawdAgentSchema_v1.json
```

## Examples

```bash
curl https://solizardking.github.io/agents/index.json
curl https://solizardking.github.io/agents/defi-yield-farmer.json
curl https://solizardking.github.io/agents/wallet-security-advisor.zh-CN.json
curl https://solizardking.github.io/agents/agents-manifest.json
```

```javascript
const agents = await fetch("https://solizardking.github.io/agents/index.json").then((r) =>
  r.json(),
);

const securityAgents = agents.agents.filter((agent) =>
  agent.meta.tags.includes("security"),
);
```

## Supported Locales

- `en-US`
- `ar`
- `bg-BG`
- `zh-CN`
- `zh-TW`
- `de-DE`
- `es-ES`
- `fa-IR`
- `fr-FR`
- `it-IT`
- `ja-JP`
- `ko-KR`
- `nl-NL`
- `pl-PL`
- `pt-BR`
- `ru-RU`
- `tr-TR`
- `vi-VN`

## Agent Schema

```json
{
  "author": "solizardking",
  "config": {
    "systemRole": "Agent instructions",
    "openingMessage": "Optional welcome message",
    "openingQuestions": ["Optional starter question"]
  },
  "createdAt": "YYYY-MM-DD",
  "examples": [
    {
      "role": "user",
      "content": "Example prompt"
    }
  ],
  "homepage": "https://github.com/solizardking/agents",
  "identifier": "agent-id",
  "knowledgeCount": 0,
  "meta": {
    "title": "Agent title",
    "description": "Short description",
    "avatar": "symbol",
    "tags": ["defi", "security"],
    "category": "defi"
  },
  "pluginCount": 0,
  "schemaVersion": 1,
  "summary": "Longer summary",
  "tokenUsage": 150
}
```

## Categories

The current manifest groups agents into:

- `crypto`
- `defi`
- `education`
- `governance`
- `programming`
- `security`
- `tools`
- `trading`

Use `agents-manifest.json` for the authoritative list of categories, counts, and agent ids.

## Caching

All generated endpoints are static JSON files. A one-hour CDN/browser cache is a reasonable default:

```text
Cache-Control: public, max-age=3600
```
