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
| [AI Use Compass](https://github.com/eldenax/ai-use-compass) | `/plugin install ai-use-compass@eldenax` | Documents how you used AI in a paper or thesis, checks it against suggested norms, and writes an AI use log and a journal declaration (English, Norwegian, Swedish). |

## Without Claude Code

The AI Use Compass is also a web page anyone can use in a browser: https://eldenax.github.io/ai-use-compass/

## Updating

Plugins from third-party marketplaces do not auto-update by default:

```
/plugin marketplace update eldenax
/plugin update <plugin>@eldenax
```

Or enable auto-update for the `eldenax` marketplace in the `/plugin` → Marketplaces tab.
