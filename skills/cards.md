# Skill: Cards

## What is a card?

A digital business card - a mobile-first single-page micro-site with a shareable link. It contains a hero section (name, photo, wave design), content sections (about, gallery, services, FAQ, videos, payments), and a sticky bottom navigation bar (call, QR, share, save contact, messenger).

Cards are built from fields. Each field is a section on the card (e.g. an "about" field is the About section, a "gallery" field is the photo gallery). Fields are placed in zones:

- **hero** (top, max 1) - the header with name, photo, and wave design
- **fields** (middle, max 20) - all content sections stacked vertically
- **stickyBar** (bottom, max 1) - persistent action bar that stays visible when scrolling

4 themes available: **professional**, **minimal** , **cinematic** , **wave** . Each theme renders the same fields with different visual styling. Theme is chosen at card creation.

## Building approach

Adding fields sequentially with `add_card_field` (one at a time) is the recommended approach. Each field gets individual attention - better content, correct property names, and the user watches the card being built live section by section. The bulk tools (`build_card`, `update_and_publish_card`) exist for one-shot rebuilds but produce less polished results.

## Live editing

Every change made through MCP appears live in the user's browser with animation. When a field is added, it appears with a highlight effect. When text is updated, the user sees a typing animation. The user can split their screen with the AI chat and the builder side by side to watch the card being built in real time.

`get_browser_state` detects if the user has the builder open, which card, which field is selected, and any text they have highlighted. This enables "fix what I'm looking at" interactions.

## Understanding user context

`get_browser_state` returns which card the user has open, which field is selected, any text they have highlighted, and the current field data. When the user says "fix this", "change the title", or "rewrite what I highlighted", `get_browser_state` provides the context:
- `resourceId` - which card (shortId)
- `selectedField` - which field is expanded in the editor
- `selectedText` - highlighted text (max 500 chars)
- `fields` - all fields with current data
- `allTabs` - all open builder tabs (may have multiple cards open)

## Card Editing Workflow

### Before editing: get the schema
```
get_card_schema(id: "cardShortId")
```
Returns: zone config, field schemas with exact property names, current data, available resources (forms, listings, review feeds).

### Edit a single field
```
update_card_field(id: "cardId", fieldId: "field-xxx", data: { title: "New Title" })
```
Data is MERGED with existing. Only send properties you want to change.

### Add a new field
```
add_card_field(id: "cardId", type: "about", zoneId: "fields", data: { title: "About", content: "..." })
```

### Reorder fields
```
reorder_card_fields(id: "cardId", fields: [
  { id: "field-a", zoneId: "fields", sortOrder: 0 },
  { id: "field-b", zoneId: "fields", sortOrder: 1 }
])
```
IMPORTANT: Include ALL fields in the zone, not just the ones you're moving.

### Replace all fields at once
```
replace_card_fields(id: "cardId", fields: [...])
```
Each field needs: id, fieldType, zoneId, sortOrder, data.

> Bulk one-go tools below (`update_and_publish_card`, `build_card`) are for full rebuilds or when the user EXPLICITLY asks to build everything at once. Default to adding fields one at a time (see "Complete Example" below).

### Update and publish in one call
```
update_and_publish_card(id: "cardId", fields: [...], metadata: {...}, publish: true)
```

### Build a complete card in one call
```
build_card(themeId: "minimal", fields: [...], metadata: {...}, publish: true)
```

## Live Editing

When the user has the card builder open in their browser, every edit appears instantly. Use `get_browser_state` to check. The user watches the card being built live.

## Themes

Available: professional, minimal, wave, cinematic.
The `create_card` response includes `themeInfo.heroFieldType` - always use this for the hero field.

## Field Types Reference

### Zone: hero (max 1 field)

| Theme | Hero type | Notes |
|-------|-----------|-------|
| minimal | fancy-header, standard-hero | |
| professional | fancy-header, standard-hero | |
| cinematic | fancy-header, standard-hero | |
| wave | hero | Different type! NOT fancy-header |

- **fancy-header** (minimal, professional, cinematic): required {name}. Optional: title, company, avatarUrl (profile photo AND hero background), logoUrl, heroVideoUrl, heroHeight, heroMediaType ("image"|"video"|"none"), wavePreset, waveHeight, waveWidth, waveFlipped, strokeEnabled, strokeStartWidth, strokeEndWidth. NOTE: fancy-header does NOT have heroImageUrl - use avatarUrl for the hero background image.
- **standard-hero** (minimal, professional, cinematic): required {heroImageUrl OR heroVideoUrl}. Optional: heroTitle, heroSubtitle, heroHeight, heroMediaType, heroTextPosition, wavePreset, avatarUrl.
- **hero** (wave ONLY): required {name}. Optional: title, company, avatarUrl, logoUrl, bio (max 500 chars), coverUrl (cover image - NOT heroImageUrl), skills (string[]), heroHeight.
- **header**: required {name}. Optional: title, company, avatarUrl, bio.

### Zone: fields (max 20 fields) - with data examples

**about** (max 500 chars):
```
data: { title: "About Me", content: "I build things that work..." }
```

**rich-text** (max 10000 chars, markdown: **bold**, *italic*, #### H4, - list, [link](url)):
```
data: { title: "Our Philosophy", content: "**Quality first.** We believe in..." }
```

**action-buttons**:
```
data: { layout: "grid", buttons: [
  { type: "call", label: "Call Us", value: "+1234567890" },
  { type: "email", label: "Email", value: "hello@example.com" },
  { type: "link", label: "Website", value: "https://example.com" },
  { type: "save", label: "Save Contact", value: "" },
  { type: "share", label: "Share Card", value: "" }
]}
```

**social-links** (max 5):
```
data: { displayStyle: "icons", links: [
  { platform: "linkedin", url: "https://linkedin.com/in/username" },
  { platform: "instagram", url: "https://instagram.com/username" },
  { platform: "youtube", url: "https://youtube.com/@channel" },
  { platform: "custom", url: "https://example.com", label: "Portfolio" }
]}
```

**faq** (max 10 items, question max 200, answer max 1000):
```
data: { title: "FAQ", items: [
  { question: "How does it work?", answer: "Simply tell AI what you need..." },
  { question: "How much does it cost?", answer: "Free tier includes..." }
]}
```

**form-button** (requires a published form):
```
data: { label: "Get in Touch", formShortId: "2wUSbP", modalTitle: "Contact Us" }
```

**gallery** (max 50 items, images from media library):
```
data: { title: "Our Work", layout: "masonry", columnsPerRow: 3, enableLightbox: true, showCaptions: true, items: [
  { cdnUrl: "https://bxflow.b-cdn.net/.../photo.avif", caption: "Project One" },
  { cdnUrl: "https://bxflow.b-cdn.net/.../photo2.avif", caption: "Project Two" }
]}
```

**video** (max 10 items, YouTube or Vimeo):
```
data: { title: "Watch", items: [
  { url: "https://www.youtube.com/watch?v=abc123", title: "Demo Video" },
  { url: "https://vimeo.com/123456", title: "Behind the Scenes" }
]}
```

**promo-countdown** (requires a published form for the CTA):
```
data: { headline: "Limited Offer", description: "Book this week and save 20%",
  buttonText: "Claim Now", formShortId: "2wUSbP", modalTitle: "Get Your Offer",
  badgeText: "This Week", badgeColor: "danger",
  countdownEnabled: true, countdownDurationHours: 72, countdownBehavior: "reset",
  benefitText: "Free consultation included", mediaType: "image", imageUrl: "cdnUrl" }
```

**services** (requires published listing IDs - accepts shortId or UUID):
```
data: { title: "Our Services", subtitle: "What we offer", listingIds: ["GTF4zh", "ABC123"] }
```

**google-reviews** (requires a review feed):
```
data: { feedId: "feed-uuid", layoutOverride: "carousel", widgetTitleOverride: "Client Reviews" }
```

**cal-embed** (requires valid Cal.com booking URL):
```
data: { title: "Book a Meeting", calLink: "username/30min", layout: "month_view", theme: "auto" }
```

**payments** (max 8 items):
```
data: { title: "Pay With", displayStyle: "buttons", items: [
  { gateway: "paypal", url: "https://paypal.me/username", label: "PayPal" },
  { gateway: "stripe", url: "https://buy.stripe.com/xxx", label: "Card" },
  { gateway: "wise", url: "https://wise.com/pay/xxx", label: "Wise" }
]}
```

**spacer**:
```
data: { height: 24 }
```

### Zone: stickyBar (max 1 field)
- **bottom-nav**: {tabs: [{type: "call"|"qrcode"|"save"|"form"|"share"|"messenger"|"services", enabled, messengerPlatform?: "whatsapp"|"telegram"|"messenger"|"viber"|"line", messengerLink?, phoneNumber?, formShortId?, serviceShortId?}], tabOrder: [...], activeTab, hideAll?}.

### Available Fonts
Free: inter, roboto, open-sans, lato, montserrat, poppins, nunito, raleway, ubuntu, work-sans, dm-sans, source-sans-3, plus-jakarta-sans, noto-sans, oswald, teko, afacad
Premium: playfair-display, merriweather, cormorant-garamond, eb-garamond, crimson-text, quattrocento, cinzel, arvo, pinyon-script, dancing-script, great-vibes, parisienne, josefin-sans, quicksand, libre-baskerville

## Complete Example: Build a Card (sequential - the default)

Build ONE field at a time so each is focused and the user watches it appear live. Use the bulk `update_and_publish_card` / `build_card` ONLY if the user explicitly asks for a one-shot build.

```
# 1. Setup
get_account()
create_card(themeId: "professional")    -- get shortId + themeInfo.heroFieldType

# 2. IMAGES FIRST (gather ALL images before adding any field)
search_pexels(query: "plumber working", orientation: "landscape")
import_pexels_photo(url: hero_url, title: hero_alt)      -- cdnUrl_hero
import_pexels_photo(url: avatar_url, title: avatar_alt)  -- cdnUrl_avatar

# 3. Add fields ONE AT A TIME (each appears live in the builder)
add_card_field(id: "SHORT_ID", type: "fancy-header", zoneId: "hero", data: { name: "Mike", avatarUrl: cdnUrl_hero })
add_card_field(id: "SHORT_ID", type: "about", zoneId: "fields", data: { title: "About", content: "..." })
add_card_field(id: "SHORT_ID", type: "action-buttons", zoneId: "fields", data: { buttons: [...] })
add_card_field(id: "SHORT_ID", type: "bottom-nav", zoneId: "stickyBar", data: { tabs: [...] })

# 4. Publish, then give the edit URL first: /dashboard/builder/SHORT_ID
publish_card(id: "SHORT_ID")

# One-shot alternative - ONLY when the user explicitly asks to build it all at once:
# update_and_publish_card(id: "SHORT_ID", fields: [...], metadata: {...}, publish: true)
```
