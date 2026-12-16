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
| [Academic Claim Builder](https://github.com/eldenax/claim-builder) | `/plugin install academic-claim-builder@eldenax` | Builds arguments from loose claims, states a manuscript's contribution, and maps claims to sources. |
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
