# YesHello

Digital business cards, lead capture forms, and service listings.

## What start returns

This tool returns the skill index, available tools, URL patterns, and the recommended build workflow. `get_browser_state` returns which card, form, or listing the user currently has open in the builder, along with field data and theme info.

```
start                 -- skill index and build workflow (this response)
get_browser_state     -- what the user has open in the browser
load_skill_<X>        -- detailed reference for a specific domain
```
## Live editing

When the user has the builder open, edits via `add_card_field`, `update_card_field`, and `add_service_item` appear in real time with highlighting and animation. For the best experience, the user can split their screen with the AI chat on one side and the YesHello builder on the other, with the phone preview visible - every change appears live as it's made.
## The 3 builders

YesHello has 3 independent builders, each for a different resource type:

| Builder | What it is | Container model | Tools |
|---------|-----------|-----------------|-------|
| **Card Builder** | Digital business card | One card contains multiple fields (hero, about, gallery, services link, etc.) | `create_card`, `add_card_field`, `update_card_field` |
| **Service Listing Builder** | Service catalogue | One listing holds multiple services. E.g. "ABC Carpet Cleaning" contains: Deep Clean ($150), Stain Removal ($80), Upholstery ($120) | `create_service_listing`, `add_service_item`, `update_service_item` |
| **Form Builder** | Lead capture form | One form contains multiple input fields | `create_form`, `update_form` |

A single service listing holds multiple individual services. Create the listing container first (`create_service_listing`), then add services one at a time (`add_service_item`). Each service has its own title, price, image, description, and CTA button.

## Available skills

Each skill returns the detailed reference for one domain - field property names, schemas, and workflows.

| Skill | Tool | What it covers |
|-------|------|----------------|
| **Cards** | `load_skill_cards` | Field types, zones, themes, hero types, vCard, live editing |
| **Forms** | `load_skill_forms` | Form field types, config structure, webhooks, linking to cards |
| **Listings** | `load_skill_service_listings` | Service items, per-item images, CTAs, hero config, linking to cards |
| **Media** | `load_skill_media` | Pexels stock photos, media library, upload from URL |
| **Interactive** | `load_skill_interactive` | Browser control, element highlighting, guided tours, input filling |

## get_browser_state - understanding the user's context

`get_browser_state` returns what the user currently has open in the browser. Use it to understand what the user is referring to when their request is ambiguous (e.g. "fix this", "update the title", "rewrite what I'm looking at").

It returns:
- **page** - which builder is open (card-builder, form-builder, listing-builder)
- **resourceId** - the shortId of the card/form/listing being edited
- **fields** - all fields on the card with their current data
- **selectedField** - which field the user has selected/expanded in the editor panel
- **selectedText** - any text the user has highlighted (max 500 chars)
- **activeTab** - which editor tab is open (fields, display, card, vCard, SEO)
- **configInputs** - visible input values in the editor panel
- **allTabs** - all open YesHello tabs (the user may have multiple builders open)
- **unsavedChanges** - whether the card has unsaved edits

When the user says "change this" or "fix what I highlighted", `get_browser_state` provides the context to understand what "this" refers to.

## Tools by workflow (with quick examples)

### Cards
```
create_card(themeId: "professional")                                              -- returns shortId
get_card_schema(id: "shortId")                                                    -- field schemas + zones
add_card_field(id: "shortId", type: "about", zoneId: "fields", data: {title: "About", content: "..."})
update_card_field(id: "shortId", fieldId: "field-xxx", data: {title: "New Title"})
delete_card_field(id: "shortId", fieldId: "field-xxx")
reorder_card_fields(id: "shortId", fields: [{id: "f1", zoneId: "fields", sortOrder: 0}, ...])
update_card(id: "shortId", metadata: {title: "Page Title", description: "SEO desc"})
update_card_vcard(id: "shortId", firstName: "John", lastName: "Doe", phones: [{value: "+1234", type: "work"}])
publish_card(id: "shortId")
list_cards()
get_card(id: "shortId")
```

### Service listings
```
create_service_listing(title: "Web Design", type: "service")                      -- returns shortId
add_service_item(id: "shortId", title: "Landing Page", price: "$500", summary: "...", featuredImage: "cdnUrl")
update_service_item(id: "shortId", itemId: "item-xxx", price: "$600")
remove_service_item(id: "shortId", itemId: "item-xxx")
update_service_listing(id: "shortId", heroTitle: "Our Services", heroImage: "cdnUrl")
publish_service_listing(id: "shortId")
list_service_listings()
get_service_listing(id: "shortId")
```

### Forms
```
create_form(name: "Contact Form")                                                 -- returns shortId
update_form(id: "shortId", config: {fields: [{id: "field-name", type: "text", label: "Name"}]})
publish_form(id: "shortId")
list_forms()
list_form_submissions(formId: "shortId")
```

### Media
```
search_pexels(query: "modern office", orientation: "landscape")                   -- returns photo URLs
import_pexels_photo(url: "https://images.pexels.com/...", title: "Office")        -- returns cdnUrl
upload_media_from_url(url: "https://example.com/photo.jpg", title: "Hero")        -- returns cdnUrl
list_media(search: "office", fields: "minimal")
list_media_folders()
```

### Browser
```
get_browser_state()                       -- what page/card/field the user has open
highlight_element(selector: "cardTitle")  -- highlight an element in the builder
highlight_tour(steps: [{selector: "heroSection", tooltip: "This is the hero"}])
fill_input(selector: "aboutContent", value: "New text here")
```

### Account
```
get_account()        -- user profile, tier, handle
get_account_usage()  -- quota limits and current usage
```

### Bulk tools (replace entire fields array)
```
build_card(themeId: "professional", fields: [...], publish: true)
build_form(name: "Contact", config: {...}, publish: true)
update_and_publish_card(id: "shortId", fields: [...], metadata: {...}, publish: true)
replace_card_fields(id: "shortId", fields: [...])
```

### Skills (load detailed reference for a domain)
```
load_skill_cards              -- field types, property names, zones, themes
load_skill_service_listings   -- service items, CTAs, hero config
load_skill_forms              -- form fields, webhooks, config structure
load_skill_media              -- Pexels, media library, upload workflow
load_skill_interactive        -- browser control, element highlighting
```

## Account tools (available without start)

```
get_account()        -- user profile, tier, handle
get_browser_state()  -- what page the user has open
```

## Building a card from a URL

1. `get_page_content(urls: ["https://example.com"])` - scrape the website
2. `load_skill_cards` - load the card building reference
3. Follow the card building workflow in the skill

## Full build workflow

Building sequentially (one field and one item at a time) produces better results than bulk calls because each piece gets individual attention and changes appear live in the builder with visual feedback.

Components to consider based on the request:
- **Card** - the hub, contains all fields
- **Service listing** - for businesses with distinct services, products, or events worth itemizing
- **Lead form** - for form-based lead capture (alternatively: direct contact via call, WhatsApp, or email)
- **Gallery** - for businesses with photos worth showcasing

Recommended sequence:
1. `get_page_content` / read the brief; `get_browser_state`.
2. `load_skill_media` -> `search_pexels` + `import_pexels_photo` for images first; collect the cdnUrls.
3. If listing needed: `load_skill_service_listings` -> `create_service_listing`, then `add_service_item` one at a time, then `publish_service_listing`.
4. If form needed: `load_skill_forms` -> build the form; keep its shortId.
5. `load_skill_cards` -> `create_card`, then add fields one at a time with `add_card_field` (hero first). Wire in the `services` field (published listingIds) and/or a form CTA (published form shortId).
6. `publish_card`. Return the edit URL (`/dashboard/builder/{shortId}`) first.

## Images

Images in card fields and service items come from the YesHello media library. Use `search_pexels` -> `import_pexels_photo` to get CDN URLs, then use those URLs in field data. Search and import images before building fields.

## Schemas

`get_card_schema`, `get_form_schema`, and `get_service_listing_schema` return the exact property names each field type accepts. Call the relevant schema tool before editing to get the correct payload shape.



## URL patterns

- Edit: `https://yeshello.app/dashboard/builder/{shortId}`
- Public: `https://yeshello.app/c/{shortId}`
- Handle: `https://yeshello.app/u/{handle}/c/{slug}`
