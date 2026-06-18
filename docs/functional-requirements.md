# Functional Requirements

## Scope and conventions

- MVP slots: `welcome`, `completion`.
- MVP platforms: web, iOS, Android.
- MVP themes: light, dark.
- Priority: **MUST** = required for MVP; **SHOULD** = expected in MVP but degradable; **Phase 2** = explicitly out of MVP.
- Role: **Marketing** (upload and manage banners). User and role management is handled by the existing internal system / SSO.
- Targeting model and resolution: see [targeting-model.md](targeting-model.md). Asset rules: see [banner-assets.md](banner-assets.md).

---

## 1. Access

| ID | Priority | Requirement |
|---|---|---|
| FR-001 | MUST | The banner management interface is a module of the existing internal system; user authentication and authorization are inherited from it (session / SSO), and management actions are limited to authorized marketing users. |

---

## 2. Banner management

| ID | Priority | Requirement |
|---|---|---|
| FR-010 | MUST | A Marketing user can create a banner for a given slot (`welcome` / `completion`). |
| FR-011 | MUST | A Marketing user can view a list of banners with their slot, platforms, theme, promo, status, period, priority. |
| FR-012 | MUST | A Marketing user can edit a banner's parameters. |
| FR-013 | MUST | A Marketing user can enable / disable a banner without deleting it. |
| FR-014 | MUST | A Marketing user can archive / delete a banner. |

---

## 3. Banner customization & assets

| ID | Priority | Requirement |
|---|---|---|
| FR-020 | MUST | A banner targets one slot and one or more platforms (web / iOS / Android, or `all`). |
| FR-021 | MUST | A banner targets one or more themes (light / dark). |
| FR-022 | MUST | A banner can be associated with a promotion / campaign. |
| FR-023 | MUST | A banner has an uploaded animated asset and a static fallback (see [banner-assets.md](banner-assets.md)). |
| FR-024 | SHOULD | A Marketing user can preview the banner before publishing. |

---

## 4. Targeting & resolution

| ID | Priority | Requirement |
|---|---|---|
| FR-030 | MUST | For a display context `{slot, platform, theme, locale, now}`, the system returns at most one banner, selected per [targeting-model.md](targeting-model.md). |
| FR-031 | MUST | A banner is eligible only when active and `now` is within its active period, and its platform/theme/promo match the context. |
| FR-032 | MUST | When several banners are eligible, the highest-priority one is returned. |
| FR-033 | MUST | When no promo banner is eligible, the default banner for the slot is returned. |

---

## 5. Delivery (serving)

| ID | Priority | Requirement |
|---|---|---|
| FR-040 | MUST | The system exposes the resolved banner for a display context via the delivery API, returning references to **both** the animated asset and the static fallback, so the consumer can degrade gracefully if it can't render the animation. |

---

## 6. Scheduling & promotions

| ID | Priority | Requirement |
|---|---|---|
| FR-050 | MUST | A banner / campaign has an active period (`valid_from` / `valid_to`); eligibility is time-bound. |
| FR-051 | SHOULD | A banner can be scheduled in advance (status `scheduled` before it goes active). |

---

## 7. Analytics (impressions)

| ID | Priority | Requirement |
|---|---|---|
| FR-060 | Phase 2 | The system records banner impressions (banner, slot, platform, timestamp) for reporting. |
| FR-061 | Phase 2 | A/B testing by weight between banners in the same context. |