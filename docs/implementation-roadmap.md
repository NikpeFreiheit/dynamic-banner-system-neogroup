# Implementation Roadmap

## Stages — from concept to release

1. **Discovery** — confirm Open Questions (animation formats per platform, asset budgets, theme
   source, asset hosting, A/B & localization scope); finalize requirements and targeting model.
2. **Design** — UX of the banner management interface + banner display; solution selection (build/buy/hybrid);
   architecture (C4), data model, API contract.
3. **Development** — banner-service + DB; management interface; delivery/resolution API; clients consume the resolve API; asset storage/CDN wiring.
4. **QA** — targeting/resolution correctness, fallback behavior, performance budget, cross-platform
   rendering, upload validation.
5. **Release & rollout** — ship default banners first, then enable promo targeting; monitor.

## MVP (Must-have)
- Banner CRUD for marketing; enable / disable / archive (FR-010..014).
- Slots: welcome, completion. Platforms: web, iOS, Android. Themes: light, dark.
- Animated asset + required static fallback (FR-023, NFR-011).
- Promotion/campaign association with active periods (FR-022, FR-050).
- Context resolution by priority with slot default (FR-030..033).
- Serving returns the resolved banner with both animation and static-fallback references (FR-040, NFR-011/020).
- Authentication and authorization inherited from the internal system / SSO (FR-001).

**MVP success criteria**
- Marketing can upload and target an animated banner without engineering.
- The correct banner resolves per { slot, platform, theme, promo, time }; default shows otherwise.
- Every banner response includes a static fallback, so a renderable asset is always available.

## Phase 2 (Should-have)
- A/B testing by weight; impression analytics & dashboards.
- Localization of banner content.
- Additional slots / placements; richer scheduling (recurring campaigns).

## Future (Could-have)
- Audience-segment targeting; personalization.
- Reuse of the banner service beyond registration (in-app messaging).
