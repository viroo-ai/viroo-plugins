# viroo plugins

Make AI video ads and short videos without leaving your AI assistant.

[viroo.ai](https://viroo.ai) is an AI video generator. This repository packages its remote MCP server (`https://viroo.ai/api/mcp`) and six skills for Claude Code / Cowork, Codex, Cursor and Grok Build.

## What it makes

- **UGC video ads** with an AI creator talking about your product (TikTok, Reels, Meta, Shorts)
- **Viral video remakes**: a new video for your product in the style of a TikTok / Reels / Shorts link
- **Product videos** from one product photo (Shopify, Amazon, store pages, B-roll)
- **TikTok / Reels / Shorts and faceless videos** from an idea or script
- **Short drama and story scenes** with dialogue and sound
- **Animated photos**

Every video shows its credit price first and is only made after you say yes. Failed videos are refunded automatically. Videos use credits from your viroo.ai plan ([pricing](https://viroo.ai/en/pricing)).

## Install

**Claude Code**
```
/plugin marketplace add viroo-ai/viroo-plugins
/plugin install viroo-video@viroo-plugins
```
Then run `/mcp`, choose `viroo` and sign in.

**Claude (web / desktop)**: Settings → Connectors → Add custom connector → `https://viroo.ai/api/mcp`.

**Cursor**: add to `.cursor/mcp.json`
```json
{ "mcpServers": { "viroo": { "url": "https://viroo.ai/api/mcp" } } }
```

**Codex**
```
codex mcp add viroo --url https://viroo.ai/api/mcp
codex mcp login viroo
```

**ChatGPT**: Settings → Apps & Connectors → create a connector with `https://viroo.ai/api/mcp`.

## Skills

| Skill | Use it for |
|---|---|
| `viroo-ugc-ad` | Creator-style UGC ads from a product photo |
| `viroo-viral-video-remake` | A new video in the style of a viral TikTok / Reels / Shorts |
| `viroo-product-video` | Product showcase videos from a photo |
| `viroo-tiktok-video` | Vertical short videos from an idea or script |
| `viroo-story-scene` | Cinematic short-drama scenes |
| `viroo-animate-photo` | Bring a still photo to life |

## Links

- Guides: https://viroo.ai/en/ai-assistants
- Privacy: https://viroo.ai/en/privacy · Terms: https://viroo.ai/en/terms
- Support: contact@viroo.ai
