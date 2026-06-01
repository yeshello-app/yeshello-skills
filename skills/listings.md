# Skill: Service Listings

## What is a Service Listing?

A service listing is a standalone page that showcases a business's services with individual pricing, images, descriptions, and call-to-action buttons. It's a separate resource from the card - built in its own builder, published with its own URL, then linked to a card via the `services` field.

A single listing is a container that holds multiple services. Think of it like a restaurant menu (one menu, many dishes) or a salon price list (one list, many treatments).

Example: "ABC Carpet Cleaning" is ONE listing containing services like:
- Deep Clean ($150)
- Stain Removal ($80)
- Upholstery Cleaning ($120)

Each service has its own thumbnail, description, price, specs, and CTA button. Visitors browse the list, tap a service for details, and take action (book, enquire, call, etc.).

## Live editing

Every change appears live in the user's browser. When a service item is added via `add_service_item`, it appears in the listing builder with a highlight effect. When items are updated, the changes reflect instantly. The user can split their screen with the AI chat and the listing builder side by side to watch it being built.

Changes to service items also trigger live updates on any card that has the listing linked via a `services` field.

## Building approach

Adding services sequentially with `add_service_item` (one at a time) is the recommended approach. Each service gets individual attention - better titles, descriptions, images, and pricing. There is no bulk build tool for listings - sequential is the only option.
```
1. create_service_listing(title: "Web Design", type: "service")   -- returns schema inline, NO items yet
2. update_service_listing(id, heroTitle: "...", heroImage: "cdnUrl")  -- set hero/settings
3. add_service_item(id, title: "Service A", price: "$100", ...)   -- one at a time, appears live
4. add_service_item(id, title: "Service B", price: "$200", ...)
5. publish_service_listing(id)
```

Passing description/summary/price to `create_service_listing` auto-promotes them into a default item. Pass only `title` and `type`, then add services with `add_service_item`.

In a full build (card + services + form), build the listing and form BEFORE the card, then link them via the `services` field on the card with `listingIds`.

## Service Item Operations (atomic)

```
add_service_item(id, title, price?, summary?, status?, description?, featuredImage?, gallery?, ctaLabel?, ctaType?, ctaValue?, ctaMessengerType?, details?, videos?)
update_service_item(id, itemId, title?, price?, featuredImage?, ...)  -- partial merge
remove_service_item(id, itemId)
```
- Backend auto-generates item IDs and sort order
- Partial updates merge with existing data
- Max 10 items per listing
- Per-item content: `featuredImage` (single CDN URL), `gallery` (multiple images), `details` ([{label, value}]), and a CTA. See the two sections below - images and CTAs are NOT optional polish, they are what makes a service item look real.

## Service Item Fields - what each one is for and how to fill it

A service item with only a title and price looks thin. The optional fields are what make it look professional - images, summaries, specs, and CTAs make a real difference. Prices, durations, and specific claims should come from the user.

How each field renders - the compact LIST view shows title + summary + price + status + thumbnail; the rest appears on the item's DETAIL view:
- **`title`** (required) - the bold service name in the list. SHORT and punchy, a few words ("Strategic Advisory", "Investor Connections"). Never a sentence.
- **`summary`** - the single grey line under the title in the list, and it TRUNCATES. A short tagline / strapline that sells the service at a glance ("Clarity on where to go, how to get there, and what to avoid"). Not a paragraph.
- **`price`** - the orange price line. Short pricing text: "$1,200", "from $75", or "Contact for quote" when there is no fixed price.
- **`status`** - the small badge with a coloured dot beside the price ("Popular", "High Demand", "New", "Exclusive", "Limited spots"). A 1-2 word merchandising label. Optional - only when it adds real signal.
- **`description`** - the fuller paragraph on the DETAIL view (NOT shown in the compact list). The ONLY place for the longer copy - who it is for, what they get. 1-3 sentences.
- **`featuredImage`** - the item's thumbnail in the list and lead image on detail. One CDN URL from the media library. Give every item one. (See "Images for Service Items".)
- **`videos`** (Featured Video) - optional demo / walkthrough clip, a YouTube or Vimeo URL. Tier-gated. Use when a visual intro helps.
- **`gallery`** - extra images on the detail view (up to 10). Optional - examples / portfolio.
- **`details`** (Specifications) - label/value rows on detail (Format: "Advisory session or retainer", Duration: "60-90 min sessions", Includes: "Action plan & resource referrals"). The concrete specs a buyer scans. Keep labels 1-2 words and values short.
- **`ctaLabel` / `ctaType` / `ctaValue`** (Call to Action) - the action button. `ctaLabel` is the short, action-led button text ("Book a Session", "Enquire", "Get a Quote"). `ctaType` + `ctaValue` is HOW the visitor acts - ASK the user the lead path. (See "CTAs & Forms for Service Items".)

## Images for Service Items (REQUIRED - use the media library)

Service items look empty and unfinished without images. Give every item a relevant photo.
- `featuredImage` - one CDN URL, the item's main image. Use with `add_service_item` or `update_service_item`.
- `gallery` - multiple images per item: array of `{id, cdnUrl, filename, caption?}` (max 10), via `add_service_item` / `update_service_item`.

Images come from the YesHello media library. Use `search_pexels` -> `import_pexels_photo` to get CDN URLs, then use those in `featuredImage` and `gallery`. Choose a query that matches each service (e.g. "garden design", "hedge trimming"). Searching and importing all images before building items produces better results.

`import_pexels_photo` returns `{id, cdnUrl, filename}` - exactly the shape one `gallery` entry needs. See `load_skill_media` for the full image workflow.

## Listing Types

- **service**: professional services (has items array)
- **product**: physical/digital products
- **property**: real estate
- **event**: events (requires date field)

## CTAs & Forms for Service Items - ASK THE USER FIRST

Each item has its own CTA button (`ctaLabel` + `ctaType` + `ctaValue`). Before you build the items, ASK the user how a visitor should act on a service - do NOT assume:
- A booking / quote / contact **form**? And: one unified form for every service, or a different form per service?
- Or a direct action instead - call, WhatsApp, email, or a booking link?

CTA types (`ctaType`):
- **form**: opens a YesHello form modal. `ctaValue` = the form's shortId. Put the SAME shortId on every item for a unified form, or different shortIds for per-service forms. (If you set nothing, items default to `ctaType: form`, `ctaValue: default_form`.)
- **link**: external URL (`ctaValue` = full URL)
- **messenger**: messaging app (`ctaValue` = phone/username, `ctaMessengerType` = whatsapp|line|viber|telegram|signal)
- **email**: compose email (`ctaValue` = email address)
- **phone**: dial (`ctaValue` = phone number)
- **booking**: booking page (`ctaValue` = booking URL)

To wire up a form CTA: `load_skill_forms`, create the form (`create_form` / `build_form`), take the returned shortId, then set `ctaType: "form"` and `ctaValue: "<form shortId>"` on the items. A service's form can collect details specific to that service (e.g. a "project details" field), or you can reuse one general enquiry form across all of them - ask which the user prefers.

## Link Listings to Card

Add a services field to the card:
```
add_card_field(id: "cardId", type: "services", zoneId: "fields", data: {
  title: "Our Services",
  listingIds: ["listing-id-1", "listing-id-2"]
})
```

## Other Operations

```
get_service_listing_schema(id: "listingId")  -- field definitions, CTA types, validation limits
duplicate_service_listing(id: "listingId")
delete_service_listing(id: "listingId")
list_service_listings()
get_service_listing(id: "listingId")
update_service_listing(id: "listingId", heroTitle: "...", heroImage: "cdnUrl")
```

## Complete Example: Build a Service Listing

```
# 1. Images first
search_pexels(query: "web design workspace", orientation: "landscape")
search_pexels(query: "mobile app development")
import_pexels_photo(url: "...", title: "Web Design")        -- cdnUrl_web
import_pexels_photo(url: "...", title: "App Dev")            -- cdnUrl_app
import_pexels_photo(url: "...", title: "SEO")                -- cdnUrl_seo

# 2. Create the listing container (title + type only)
create_service_listing(title: "Digital Services", type: "service")   -- returns shortId

# 3. Set hero section
update_service_listing(id: "shortId", heroTitle: "Our Digital Services", heroSubtitle: "Web, Mobile & SEO", heroImage: "cdnUrl_web")

# 4. Add services one at a time
add_service_item(id: "shortId",
  title: "Website Design",
  price: "from $2,500",
  status: "Popular",
  summary: "Custom responsive websites built for conversions",
  description: "We design and build modern websites...",
  featuredImage: "cdnUrl_web",
  details: [{ label: "Timeline", value: "4-6 weeks" }, { label: "Includes", value: "Design + Development + Hosting" }],
  ctaLabel: "Get a Quote", ctaType: "form", ctaValue: "formShortId"
)

add_service_item(id: "shortId",
  title: "Mobile App",
  price: "from $5,000",
  summary: "iOS and Android apps",
  featuredImage: "cdnUrl_app",
  ctaLabel: "Enquire", ctaType: "email", ctaValue: "hello@example.com"
)

add_service_item(id: "shortId",
  title: "SEO Optimisation",
  price: "$500/month",
  status: "New",
  summary: "Rank higher, get more traffic",
  featuredImage: "cdnUrl_seo",
  ctaLabel: "Book a Call", ctaType: "booking", ctaValue: "https://cal.com/username/30min"
)

# 5. Publish
publish_service_listing(id: "shortId")

# 6. Link to card
add_card_field(id: "cardShortId", type: "services", zoneId: "fields", data: {
  title: "Our Services", listingIds: ["shortId"]
})
```
