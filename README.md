# YesHello Skills

Agent skills for the [YesHello MCP Server](https://yeshello.app/api/mcp) - digital business cards, lead capture forms, and service listings.

## What are Skills?

Skills are modular reference guides that extend an AI agent's capabilities when working with YesHello. Each skill provides field schemas, property names, workflows, and examples for a specific domain. The MCP server loads skills on demand via `load_skill_*` tools.

## Available Skills

| Skill | File | Tool | Description |
|-------|------|------|-------------|
| **Start** | [start.md](skills/start.md) | `start` | Skill index, available tools, URL patterns, and the recommended build workflow |
| **Cards** | [cards.md](skills/cards.md) | `load_skill_cards` | Field types and property names for all 3 zones (hero, fields, stickyBar), themes, hero types, live editing, vCard, fonts, complete build examples |
| **Forms** | [forms.md](skills/forms.md) | `load_skill_forms` | Form field types (text, email, phone, textarea, select, checkbox, radio), config structure, webhooks, linking forms to cards |
| **Service Listings** | [listings.md](skills/listings.md) | `load_skill_service_listings` | Service items, per-item images from media library, CTAs and forms, hero configuration, linking listings to cards |
| **Media** | [media.md](skills/media.md) | `load_skill_media` | Pexels stock photo search and import, media library, upload from URL, image-first build pattern |
| **Interactive** | [interactive.md](skills/interactive.md) | `load_skill_interactive` | Browser control, element highlighting with ~160 highlightable elements, guided tours, input filling |

## How Skills Work

Skills are loaded on demand by the AI agent when it needs domain-specific reference. For example, before building a card, the agent calls `load_skill_cards` to get the exact field types, property names, and zone rules. This keeps the agent's context focused and accurate.

```
1. User: "Build me a business card for my plumbing company"
2. Agent calls: start -> load_skill_media -> load_skill_cards
3. Agent searches Pexels, imports photos, creates card, adds fields one by one
4. Each field appears live in the user's builder with animation
```

## MCP Server

These skills are served by the YesHello MCP server at:

```
https://yeshello.app/api/mcp
```

The server provides 40+ tools for building and managing digital business cards, lead capture forms, and service listings. Skills are loaded via the `load_skill_*` tools and provide the detailed reference needed for each domain.

## Links

- [YesHello](https://yeshello.app) - Digital business cards platform
- [MCP Server Documentation](https://yeshello.app/dashboard/settings/ai-api) - Setup guide (requires account)

## License

MIT
