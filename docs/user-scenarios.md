# User scenarios

## Marketing Manager Scenario
A Marketing User accesses the banner management interface in the system to configure banner parameters: targeting rules (platform, theme, promotion), active period schedule, priority level, and asset media files (including the animated banner and its static fallback).

The user can also manage the full lifecycle of the banners by editing, enabling, disabling, or archiving existing entries to keep the content accurate.

When a Marketing User saves and activates a banner, the system validates the configuration and makes the banner available for serving, without requiring engineering intervention. The choice between overlapping banners — by targeting match and priority — is resolved at request time, when a banner is requested for a specific display context.

## End User (Web) Scenario
A user initiates the registration flow on the web platform. At the welcome slot, the system evaluates the user's platform, current UI theme (Light / Dark), and active promotions, and serves the eligible web-targeted welcome banner.

Upon successfully finishing the registration, the system re-evaluates the same parameters (platform, theme, and promotions) and serves the corresponding completion banner.

## End User (Mobile — iOS / Android) Scenario
A user opens the mobile application (iOS or Android) to start the registration flow. The system evaluates the mobile platform, the UI theme, and active promotions, and serves the targeted welcome banner.

For every animated banner the system provides both the animation and a static fallback, so the appropriate asset can be shown if the animation can't be displayed.

Upon completing the registration, the user encounters the targeted completion banner, selected by the same targeting and priority logic.