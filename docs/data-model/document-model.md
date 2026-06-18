# Data Model (Document — MongoDB)

Solution = **Build**: extend the existing internal system; banner settings are stored as JSON
documents in **MongoDB**. Banners are few, read-heavy, rarely written, and each is a self-contained
config with nested arrays (platforms, themes, assets) — a natural document, not a normalized schema.

## Collections
- **banners** — one document per banner (targeting + embedded assets).
- **campaigns** — promotions; referenced by banners (own active period, reusable across banners).
- **impressions** — analytics events (Phase 2).

**Embedding vs referencing:** assets are **embedded** in the banner (always read together at
resolution, never queried alone). Campaigns are **referenced** (reused and managed separately). The
banner also carries its own effective `validFrom` / `validTo`, so resolution is a single-collection
read with no `$lookup`.

## Banner document (example)
```json
{
  "_id": "summer_welcome_ios_dark",
  "name": "Summer welcome (iOS, dark)",
  "slot": "welcome",
  "status": "active",
  "priority": 10,
  "weight": null,
  "campaignId": "summer-2026",
  "platforms": ["ios"],
  "themes": ["dark"],
  "locales": ["en"],
  "validFrom": "2026-06-01T00:00:00Z",
  "validTo":   "2026-06-30T23:59:59Z",
  "assets": {
    "animation": { "format": "<animation-format>", "url": "https://cdn/.../summer_welcome_animation", "byteSize": 430000 },
    "fallback":  { "format": "png",    "url": "https://cdn/.../summer_welcome.png",  "byteSize": 90000 }
  },
  "createdBy": "marketing.user",
  "createdAt": "2026-05-20T12:00:00Z"
}
```

## Campaign document (example)
```json
{
  "_id": "summer-2026",
  "name": "Summer 2026",
  "status": "active",
  "validFrom": "2026-06-01T00:00:00Z",
  "validTo":   "2026-06-30T23:59:59Z"
}
```

## Resolution query (single collection)
For display context `{ slot, platform, theme, now }`:
```js
db.banners.find({
  slot: ctx.slot,
  status: "active",
  validFrom: { $lte: ctx.now },
  validTo:   { $gte: ctx.now },
  $or: [ { platforms: ctx.platform }, { platforms: "all" } ],
  themes: ctx.theme
}).sort({ priority: -1 }).limit(1)
```
If no document matches, return the slot's **default** banner.

## Indexes
- `{ slot: 1, status: 1, priority: -1 }` — primary resolution path.
- `{ validFrom: 1, validTo: 1 }` — period filtering (optional, depending on selectivity).
