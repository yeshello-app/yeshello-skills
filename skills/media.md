# Skill: Media

## How images work in YesHello

Every image in a card or service listing comes from the YesHello media library. Images are stored on a CDN as optimised AVIF files. The `cdnUrl` returned from import/upload is what goes into field data properties.

Three ways to get images into the library:
1. **Pexels stock photos** - search millions of free photos, import with one call
2. **Upload from URL** - download any image from the web, auto-optimised to AVIF
3. **User's existing library** - browse what's already uploaded

## Choosing the right images

When building a card or service listing, choose images that match the user's business and intent:
- **Hero/background:** landscape orientation, high quality, relevant to the industry (not generic stock)
- **Avatar/portrait:** square or portrait orientation, professional headshot or logo
- **Gallery items:** consistent style - all landscape OR all portrait, similar lighting/mood
- **Service thumbnails:** one per service, visually distinct so each service looks different in the list
- **Promo images:** attention-grabbing, action-oriented, matches the offer

Search with specific, descriptive queries rather than generic terms. "modern dental clinic reception" produces better results than "business". Include the industry, setting, mood, or action in the query.

Orientation matters - use `orientation: "landscape"` for hero backgrounds, `orientation: "portrait"` or `orientation: "square"` for avatars and thumbnails.

## Scrape Website Content

Read any URL and get clean markdown - essential before building a card from someone's website:
```
get_page_content(urls: ["https://example.com", "https://example.com/about"])
```
Returns per-page markdown with titles. Max 5 URLs. Consumes 1 import credit.

## Browse Media Library

```
list_media_folders()  -- see all folders with file counts
list_media(search: "cleaning", fields: "minimal", limit: 10)
list_media(folder: "Marketing", fields: "minimal", limit: 10)
```
Use `fields: "minimal"` for compact responses (id, cdnUrl, filename, title, dimensions, folder).

## Upload Image from URL

```
upload_media_from_url(url: "https://example.com/photo.jpg", title: "Hero photo")
```
Downloads the image, optimizes to AVIF, uploads to CDN. Returns `cdnUrl`. Max 15MB.

## Pexels Stock Photos

Requires user to have a Pexels API key (free at pexels.com/api - add in Settings > Integrations).

**Step 1: Search**
```
search_pexels(query: "tattoo studio", orientation: "landscape")
```
Returns photos with `alt` descriptions and `url` for import. Filters: orientation, size, color, per_page (1-80).

**Step 2: Import**
```
import_pexels_photo(url: "https://images.pexels.com/...", title: "Studio hero", altText: "Woman getting a tattoo")
```
Returns `cdnUrl` ready for card fields.

**Step 3: Use in card**
```
update_card_field(id: "cardId", fieldId: "field-hero", data: { avatarUrl: "cdnUrl" })       -- fancy-header
update_card_field(id: "cardId", fieldId: "field-hero", data: { heroImageUrl: "cdnUrl" })    -- standard-hero
```

## Pipeline: Images First, Then Build

```
# 1. Search all images needed
search_pexels(query: "hero image", orientation: "landscape")
search_pexels(query: "gallery photos", per_page: 6)

# 2. Import all selected photos
import_pexels_photo(url: hero.url, title: hero.alt)     -- cdnUrl_hero
import_pexels_photo(url: gallery1.url, title: g1.alt)   -- cdnUrl_g1
import_pexels_photo(url: gallery2.url, title: g2.alt)   -- cdnUrl_g2

# 3. NOW build the card with all cdnUrls ready
replace_card_fields(id: "cardId", fields: [...])
```

Searching and importing all images before building fields produces better results because all CDN URLs are ready when fields are created.

## Create Folder

```
create_media_folder(name: "Client Photos")
```
Returns folder ID. Use with upload or list_media.

## Image Fields in Cards

Use `cdnUrl` from media results as:
- `avatarUrl` in fancy-header (profile photo AND hero background)
- `heroImageUrl` in standard-hero (hero background)
- `coverUrl` in hero (wave theme)
- `cdnUrl` items in gallery
- `imageUrl` in promo-countdown
- `featuredImage` in listings
