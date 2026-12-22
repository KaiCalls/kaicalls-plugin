<p align="center">
  <a href="https://www.kaicalls.com/ai-agents?utm_source=github&utm_medium=readme">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KaiCalls/kaicalls-plugin/main/assets/hero-dark.webp">
      <img src="https://raw.githubusercontent.com/KaiCalls/kaicalls-plugin/main/assets/hero-light.webp" alt="KaiCalls. Give your agent a phone. One plugin for Claude Code, Codex and Cursor. Your agent asks, Kai makes the call." width="100%">
    </picture>
  </a>
</p>

Your agent can write and search. With this plugin it can also phone a business. Give it a number and a question. Kai makes the call, and your agent gets back what the business said, in writing.

It connects to the hosted KaiCalls server at `https://www.kaicalls.com/api/mcp`, so there's nothing to run yourself. You sign in to KaiCalls the first time you use it.

## Install

**Claude Code**

```bash
claude plugin marketplace add KaiCalls/kaicalls-plugin
claude plugin install kaicalls@kaicalls
```

Start a new session and run `/kaicalls:connect`.

**Codex**

```bash
codex plugin marketplace add KaiCalls/kaicalls-plugin
```

Open the plugin directory, choose the KaiCalls marketplace and install KaiCalls.

**Cursor**

The Cursor manifest is in [`plugins/kaicalls/.cursor-plugin`](plugins/kaicalls/.cursor-plugin). You can also [add the server to Cursor in one click](https://github.com/KaiCalls/kaicalls-mcp#connect-in-one-minute).

## Then ask

> Call +1 512 555 1234 and ask if they have a 50-gallon gas water heater in stock.

Your agent confirms the number and the question with you, Kai makes the call, and the answer comes back in the chat.

## What's inside

| Piece | What it does |
|---|---|
| `/kaicalls:connect` | Signs you in and checks the connection |
| `/kaicalls:make-call` | Places a call after you approve it |
| `/kaicalls:recent-calls` | Reviews what happened on your calls |
| Skills | Teach your agent to use KaiCalls, its REST API and signup |

These are real calls to real people. The plugin tells your agent to get your approval first. More in [SECURITY.md](plugins/kaicalls/SECURITY.md).

## Which KaiCalls repo do I want?

| You use | Get |
|---|---|
| Any MCP client, or the full tool list | [kaicalls-mcp](https://github.com/KaiCalls/kaicalls-mcp) |
| JavaScript or TypeScript | [`npm install kaicalls`](https://www.npmjs.com/package/kaicalls) |
| Python, LangChain, OpenAI Agents or CrewAI | [`pip install kaicalls`](https://pypi.org/project/kaicalls/) |
| n8n | [n8n-nodes-kaicalls](https://github.com/KaiCalls/n8n-nodes-kaicalls) |
| WordPress | [KaiCalls AI Intake](https://wordpress.org/plugins/kaicalls-ai-intake/) |

## Check your changes

```bash
claude plugin validate . --strict
claude plugin validate plugins/kaicalls --strict
```

Questions? Email [support@kaicalls.com](mailto:support@kaicalls.com). [Privacy](https://www.kaicalls.com/privacy-policy) · [Terms](https://www.kaicalls.com/terms-of-service)
