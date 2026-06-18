# Glossary

## Project context

**Banner Service** — The system specified by this document. It stores banners and their targeting
parameters, lets marketing upload and customize banners through the banner management interface, and serves the
correct banner to a registration client for a given display context. It doesn't own the
registration flow; it is consumed by it.

**Registration product** — The existing web and mobile apps that show banners during user
registration. They request a banner from the Banner Service at each slot.

**Banner management interface** — The marketing-facing UI (a module of the existing internal system) used to upload
assets and configure banners: slot, platforms, themes, promotion, schedule, priority.

**Asset** — The media file rendered as the banner: an animated asset (format not fixed — see [open-questions.md](open-questions.md))
and a static fallback image.


## Targeting context

**Slot (placement)** — Where in the flow the banner is shown. MVP: `welcome`, `completion`.

**Platform** — The client requesting the banner: `web`, `ios`, `android`, or `all`.

**Theme** — The visual theme the client is rendering: e.g. `light`, `dark`.

**Promotion / Campaign** — A marketing campaign a banner belongs to, with its own active period.

**Active period** — The `valid_from` / `valid_to` window during which a banner is eligible.

**Priority / weight** — Tie-breaker when several banners match the same context: highest priority
wins; weight supports A/B split (Phase 2).

**Targeting rule** — The set of dimension values on a banner ({slot, platform(s), theme(s), promo,
period}) that decide whether it is eligible for a given display context.

**Resolution** — The query-time selection: given a display context, filter eligible banners and pick one winner (by priority / weight). This is context resolution (pull) — the banner is chosen when it is requested for a context, rather than pushed or precomputed in advance.

**Fallback** — The static image provided with every animated banner, shown when the animation can't be displayed or no animated banner is eligible.

**Display context** — The request payload from the client: `{ slot, platform, theme, locale, now }`.
