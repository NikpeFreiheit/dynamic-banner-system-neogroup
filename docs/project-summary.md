# Project Summary

| Date | Version |
| --- | --- |
| 17 June 2026 | 0.1 |

| Project Topic | Solution for uploading and serving customizable animated banners during user registration |
| --- | --- |
| System Type | Banner content & delivery service |
| Stakeholder | Neo Group (Marketing department) |
| Prepared by | Veronika Gvozdeva, System Analyst |


## As is 

Currently, only one banner is displayed to the client throughout the entire registration process on the platform, and it has a static version. The banner is the same across all platforms and for all client behavior scenarios. Banners are uploaded by the marketing department into the internal system.

## To be
|  |  |
| --- | --- |
| Stakeholders goals | 1. Ability to customize the banner by parameters <br> - Promotions <br>- Display platform (Web / iOS / Android) <br> - Theme customization (?)<br> 2. Uploading banners through the internal system<br> 3. Customizing banners through the internal system |
| User goals | Receiving up-to-date and personalized information on the banner, as well as displaying the banner regardless of the platform on which the registration window or interaction with the Neo Group product is opened |
| Comparable systems | No analysis conducted |
| Competing systems | No analysis conducted |


## Scope assumptions

### In scope
Requirements for a Banner Service that lets the marketing department upload and customize banners through the banner management interface, and serves the correct banner to each registration client by display context. The MVP covers two slots (`welcome`, `completion`), three platforms (web / iOS / Android), animated assets with a static fallback, theming, promotion/campaign association with active periods,
and priority-based resolution.

### Out of scope (MVP)
- A/B testing by weight (Phase 2).
- Impression analytics / dashboards (Phase 2).
- Localization of banner content (Phase 2).
- Banners outside the registration flow (e.g. in-app messaging) (Phase 2).


## Solution Options

| Option | Concept | Time-to-market | Control / customization | Cost model | Vendor lock-in | Multi-platform + animation fit | 
| --- | --- | --- | --- | --- | --- | --- | 
| **Build** | Extend the internal system. | Long | Full | Capex on build + own maintenance | None | Built exactly to need |
| **Buy** | Adopt a ready product — headless CMS / content platform; marketing works in the vendor UI. | Fast | Limited to vendor features | Subscription (scales with usage) | High | Depends on vendor's format/targeting support |
| **Hybrid** | Headless CMS as the content/asset store + own thin targeting & delivery layer. | Medium | High on own layer | Subscription + partial build | Medium | Flexible: can control rendering & fallback |

## Solution Selection

### Option "Build"
The assignment already states that an internal system exists where the marketing department uploads banners. Buying a separate product (Option "Buy") would duplicate that system; the natural move is to **extend the existing internal system** with the banner capability (management module for upload, customization, and targeting; storage) rather than introduce a parallel tool.

### Storage — MongoDB
Banner settings are stored as JSON documents in **MongoDB**. The data is document-shaped: a small number of banners, read-heavy and rarely written, each a self-contained config with nested arrays (platforms, themes, assets). This maps to one document per banner and a single-collection resolution read (no joins). See [data-model](data-model/).

## Assumptions & dependencies
- **Internal system / SSO** — reused for authentication; the banner capability extends it.
- **Registration clients (web / iOS / Android)** — consume the delivery API.
- **Asset storage / CDN** — hosts banner assets (reuse existing or introduce — Open Questions).