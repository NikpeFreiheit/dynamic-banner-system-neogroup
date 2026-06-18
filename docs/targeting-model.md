# Targeting Model

## Model

A banner is shown when its **targeting rule** matches the client's **display context**. Unlike an event-matching model (push), this is **context resolution (pull)**: the client sends a context, the service returns the single best-matching banner.

- Display context: `{ slot, platform, theme, locale, now }`.
- A banner carries dimension values: `slot`, `platform(s)`, `theme(s)`, `promo/campaign`, `active period (valid_from / valid_to)`, `priority`, `weight`, `status`.
- A banner is **eligible** when: `status = active` AND `now ∈ [valid_from, valid_to]` AND the context's platform is in the banner's platforms (or banner = `all`) AND theme matches AND (if locale used) locale matches.
- **Resolution:** among eligible banners for the slot, pick the highest `priority`. If priorities are equal, the MVP tie-break rule is an open question (see [open-questions.md #11](open-questions.md)); weight-based A/B split is Phase 2. If none match, return the slot's **default** banner.

## Dimensions

| Dimension | Values (MVP) | Notes |
|---|---|---|
| slot | welcome, completion | The two banners requested by marketing |
| platform | web, ios, android, all | `all` matches any client |
| theme | light, dark | Device- or product-driven (confirm) |
| promo / campaign | campaign ref or none | Drives active period & grouping |
| active period | valid_from / valid_to | Time-bound eligibility |
| priority | integer | Higher wins on overlap |
| weight | integer | A/B split within same priority (Phase 2) |

## Targeting matrix (example)

| slot | platform | theme | promo | period | priority | banner |
|---|---|---|---|---|---|---|
| welcome | ios | dark | Summer | 01.06–30.06 | 10 | summer_welcome_ios_dark |
| welcome | all | light | — (default) | always | 1 | default_welcome |
| completion | android | light | Cashback | 10.06–20.06 | 5 | cashback_done_android |
| completion | all | any | — (default) | always | 1 | default_completion |

## Resolution logic (for serving)

1. The consumer sends `{ slot, platform, theme, locale, now }`.
2. Filter banners: `slot` match, `status = active`, `now` in period, platform match (or `all`), theme match, (locale match if used).
3. Order by `priority` desc (then `weight` for A/B in Phase 2).
4. Return the winner's animated asset URL(s) + static fallback URL + metadata.
5. If no eligible banner → return the slot default.

## Concrete query & indexes
The MongoDB resolution query and indexes for this logic: see [data-model/document-model.md](data-model/document-model.md).
