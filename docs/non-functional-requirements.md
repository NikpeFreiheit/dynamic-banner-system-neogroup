# Non-Functional Requirements

## Conventions
- Priority: **MUST** = required for MVP; **SHOULD** = expected but degradable.

## Performance
| ID | Priority | Requirement |
|---|---|---|
| NFR-001 | MUST | Banner serving (resolution) is fast enough that fetching a banner adds no noticeable delay for the consumer. See [open-questions.md #13](open-questions.md)|
| NFR-002 | SHOULD | The management interface stays responsive for interactive use (listing, creating, editing banners). See [open-questions.md #13](open-questions.md) |

## Asset constraints (animation)
| ID | Priority | Requirement |
|---|---|---|
| NFR-010 | MUST | Each animated banner must respect a per-platform size and dimension budget that keeps it lightweight on the target platforms. The concrete budget values are to be defined — they depend on the chosen animation format and the acceptable load on target networks / devices (see [open-questions.md #2](open-questions.md)). Uploads exceeding the budget are rejected or flagged. |
| NFR-011 | MUST | A static fallback is required for every animated banner; the system stores and serves both, so a renderable asset is always available. |
| NFR-012 | SHOULD | On upload, assets are validated against the per-platform size / dimension budgets and the accepted animation format(s); the accepted-format set is enforced once the format decision is made (see [open-questions.md #1](open-questions.md)). |

## Reliability
| ID | Priority | Requirement |
|---|---|---|
| NFR-020 | MUST | The serving API always returns a usable result — the eligible banner or the slot default — and every banner response includes a static fallback reference, so a renderable asset is always available. |
| NFR-021 | SHOULD | The banner serving path should be reliably available; the required availability target / SLA is to be agreed with stakeholders rather than assumed (see [open-questions.md #12](open-questions.md)). |

## Security
| ID | Priority | Requirement |
|---|---|---|
| NFR-030 | MUST | Management interface access is authenticated and authorized via the internal system / SSO (FR-001). |
| NFR-031 | MUST | Asset uploads are validated by type and size; uploaded files are served as inert media and can't execute. |

## Usability
| ID | Priority | Requirement |
|---|---|---|
| NFR-040 | SHOULD | A non-technical marketing user can upload and target a banner without engineering involvement. |

## Maintainability & extensibility
| ID | Priority | Requirement |
|---|---|---|
| NFR-050 | SHOULD | The targeting model is generic: adding a platform, theme, or slot is a configuration change, not banner-specific code. |
| NFR-051 | SHOULD | Adding an animation format is isolated to the asset layer. |
