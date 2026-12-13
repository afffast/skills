<p align="center">
  <a href="https://afffast.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://www.afffast.com/brand/afffast-logo-dark.svg">
      <img src="https://www.afffast.com/brand/afffast-logo.svg" alt="AffFast" width="260" height="60">
    </picture>
  </a>
</p>

<h1 align="center">AffFast skills for AI agents</h1>

<p align="center">
  Ask your AI agent about your affiliate revenue. Read conversions and clicks, compare networks, and make tracked links with the AffFast API.
</p>

<p align="center">
  <a href="https://github.com/afffast/skills/actions/workflows/ci.yml"><img src="https://github.com/afffast/skills/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-107a5a" alt="MIT license"></a>
  <a href="https://docs.afffast.com/docs/mcp"><img src="https://img.shields.io/badge/MCP-com.afffast%2Fmcp-107a5a" alt="MCP server"></a>
  <a href="https://mcptry.com/servers/com.afffast/mcp"><img src="https://mcptry.com/badge/com.afffast/mcp" alt="mcptry status and score"></a>
</p>

<p align="center">
  <a href="https://docs.afffast.com/docs/ai"><b>AI docs</b></a> ·
  <a href="https://docs.afffast.com/docs/mcp">MCP server</a> ·
  <a href="https://docs.afffast.com/reference">API reference</a> ·
  <a href="https://afffast.com">Website</a>
</p>

---

This repository has:

| Part                   | What it gives your agent                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Skill `afffast`**    | The rules of the AffFast API and the steps of common tasks: authentication, pagination, errors, stats, links. |
| **Claude Code plugin** | The skill and the hosted AffFast MCP server in one install. You sign in with OAuth. You need no API key.      |
| **MCP Registry entry** | `server.json`, the listing of the hosted server in the official MCP Registry (`com.afffast/mcp`).             |

## Install

### Claude Code (plugin: skill and MCP server)

```text
/plugin marketplace add afffast/skills
/plugin install afffast@afffast
```

Then run `/mcp`, select **afffast** and sign in to AffFast. Choose a workspace and the access (read only, or read and write).

### Any agent (skill only)

```sh
npx skills add afffast/skills
```

This installs the skill into the agents that it finds, for example Claude Code, Cursor, Codex, GitHub Copilot and Gemini CLI. For the API calls, put an API key of your workspace in the environment variable `AFFFAST_API_KEY`. Never paste a key into the chat.

### The MCP server only

The URL is `https://api.afffast.com/mcp` (Streamable HTTP). Clients that support OAuth need only the URL. The [MCP docs](https://docs.afffast.com/docs/mcp) have the steps for Claude, ChatGPT, Codex, VS Code, Windsurf and other clients.

## Try it

- "What was my revenue by network this month?"
- "Which programs had the most declined conversions in the last 90 days?"
- "Make a tracked link to https://example.com/product for my site."
- "Show the conversions of yesterday that are still pending."

Use a test workspace with the **Sandbox Network** to try it with realistic fake data. It needs no network account.

## Requirements

- An AffFast account. The API, webhooks and the MCP server are on all plans.
- An owner or admin can turn off **Allow AI apps** in the workspace settings. Then the MCP sign-in gets `403`. API keys still work.

## Layout

```text
.claude-plugin/marketplace.json   The Claude Code marketplace with the plugin "afffast"
skills/afffast/SKILL.md           The skill
server.json                       The MCP Registry entry
```

This repository is a mirror. The AffFast team writes the skill together with the [docs](https://docs.afffast.com/docs/ai), so the skill is also at `https://docs.afffast.com/skills/afffast/SKILL.md`. Read [CONTRIBUTING](https://github.com/afffast/.github/blob/main/CONTRIBUTING.md) before you open a pull request.

## License

[MIT](LICENSE) © AffFast
