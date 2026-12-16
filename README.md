# eldenax-claude-plugins

Claude Code plugin marketplace.

## Setup

Add the marketplace once in Claude Code:

```
/plugin marketplace add eldenax/eldenax-claude-plugins
```

Then install plugins from it with `/plugin install <plugin>@eldenax`.

## Available plugins

| Plugin | Install | What it does |
|---|---|---|
| [PhilLit](https://github.com/AI-4-Phi/PhilLit) | `/plugin install phillit@eldenax` | Multi-agent system for authoring academic philosophy literature reviews. |
| [Second opinion](https://github.com/AI-4-Phi/second-opinion) | `/plugin install second-opinion@eldenax` | Get a second opinion from Kimi, Gemini, OpenAI, DeepSeek, xAI, GLM (z.AI), or MiniMax via API, or from Claude via the Claude Code CLI. |
| [Claim builder](https://github.com/eldenax/claim-builder) | `/plugin install claim-builder@eldenax` | Builds arguments from loose claims, states a manuscript's contribution, and maps claims to sources. |

## Updating

Plugins from third-party marketplaces do not auto-update by default:

```
/plugin marketplace update eldenax
/plugin update <plugin>@eldenax
```

Or enable auto-update for the `eldenax` marketplace in the `/plugin` → Marketplaces tab.
