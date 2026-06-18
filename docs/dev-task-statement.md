# Developer Task Statement (sample)

(One story decomposed for developers as a template)

## Task
Implement the banner resolution endpoint in the Delivery API: for a given display context, return the single eligible banner (or the slot default), with references to both its animated asset and its static fallback.

## Endpoint
`GET /banners/resolve?slot={welcome|completion}&platform={web|ios|android}&theme={light|dark}&locale={code}`
(contract: see [api-specification.md](api-specification.md))

## Behaviour
- Select banners per [targeting-model.md](targeting-model.md) and the query in [data-model/document-model.md](data-model/document-model.md): `status = active`, `now` within `[validFrom, validTo]`, platform matches (or `all`), theme matches.
- Order eligible banners by `priority` (descending) and return the top one.
- If none are eligible, return the slot's default banner.
- The response includes both `assets.animation` and `assets.fallback` references plus metadata.

## Acceptance criteria
- Given a context with one active, in-period matching banner, that banner is returned.
- Given several eligible banners, the highest-priority one is returned (equal-priority tie-break: see [open-questions.md #11](open-questions.md)).
- Given no eligible banner, the slot default is returned.
- Every response includes a static fallback reference ([NFR-011 / NFR-020](non-functional-requirements.md)).
- Banners that are inactive or outside their active period are never returned.
- Serving latency meets the agreed target (see [open-questions.md #13](open-questions.md)).

## Out of scope
- How the consumer renders the banner (registration-client responsibility).
- Impression tracking (Phase 2).
- A/B weighting (Phase 2).