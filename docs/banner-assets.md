# Banner Assets & Customization

## Asset types per banner
- **Animated asset** — the primary banner content.
- **Static fallback** — a static image, required for every animated banner; used when the animation
  can't be shown or no animated banner is eligible.

## Animation format
The requirement is that the system supports **animated** banners, each with a required **static fallback**. The assignment does not specify an animation format, and this requirement deliberately does **not** fix one: the choice of format is a design / implementation decision that depends on what the consuming clients can render (see [Open Questions](open-questions.md)). No specific format or render library is mandated here.

Regardless of the chosen format:
- a static fallback image is required for every animated banner;
- the asset must respect the per-platform size / dimension budgets below.

## Size & dimension budgets (targets — confirm)
| Platform | Max animated size | Notes |
|---|---|---|
| Mobile (iOS / Android) | ≤ 500KB | Keep light for mobile networks |
| Web | ≤ 1MB | — |

- Dimensions / aspect ratio per slot
- Uploads validated on type, size, and dimensions; over-budget uploads rejected or flagged.

## Theming
- A banner targets one or more themes (light / dark). A campaign may provide a variant per theme.
- Theme is part of the display context; resolution returns the variant matching the requested theme.