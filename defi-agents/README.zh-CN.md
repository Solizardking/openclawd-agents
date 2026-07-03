# Solizard Agents

Solizard 维护的 AI Agent JSON API 与 MCP 元数据目录，面向 DeFi、交易、投资组合管理、收益优化和区块链自动化场景。

官方仓库：<https://github.com/solizardking/agents>

## 内容

- `src/` 中的 43 个英文 Agent 源定义
- `locales/` 中的 18 种语言本地化结构
- `agents-manifest.json` 机器可读目录
- `schema/clawdAgentSchema_v1.json` JSON Schema
- `server.json` MCP 注册元数据
- GitHub Pages 与 Vercel 部署配置

## API

构建后，静态 API 会输出到 `public/`：

```text
GET /index.json
GET /index.{locale}.json
GET /{agent-id}.json
GET /{agent-id}.{locale}.json
GET /agents-manifest.json
GET /schema/clawdAgentSchema_v1.json
```

默认 GitHub Pages 地址：

```text
https://solizardking.github.io/agents/index.json
```

## 本地开发

```bash
bun install
bun run build
bun run test
```

翻译流程需要 `OPENAI_API_KEY`：

```bash
bun run format
bun run i18n:validate
```

## 许可

本项目使用 MIT 许可证。`LICENSE` 中保留原始 MIT 版权声明，因为 MIT 许可证要求衍生副本保留版权和许可声明。
