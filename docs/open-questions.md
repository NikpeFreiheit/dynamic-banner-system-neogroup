# Open Questions

Items underdefined in the assignment, to confirm with marketing / engineering before build.

1. **Animation format support.** Which formats can the web, iOS, and Android registration clients render natively today (Lottie / GIF / video)? Determines the asset pipeline and fallback rules.
2. **Asset size / performance budget.** Acceptable animated-asset size on mobile networks, to fix NFR-010.
3. **Theme source.** Is theme driven by device setting (system dark/light) or a product setting? Affects the display context.
4. **Asset hosting.** Reuse an existing CDN / asset store, or introduce one?
5. **Management interface surface.** Is this a new build, or a module inside the existing internal system?
6. **A/B testing.** Required in MVP or Phase 2?
7. **Localization.** Is per-locale banner content needed in MVP?
8. **Resolution auth.** Is the delivery/resolution endpoint public or bound to the registration session?
9. **Default banner ownership.** Who maintains the slot default banners, and can they be themed/per-platform too?
10. **Analytics scope.** Are impression metrics needed, and in which phase?
11. **Priority tie-break.** When two or more eligible banners share the same priority for a display context, which one wins? Weight-based A/B resolution is Phase 2, so the MVP needs a rule — either priority is unique per slot (enforced on save), or a deterministic tie-break applies (e.g. the most recently updated banner wins). To confirm with marketing / engineering.
12. **Serving availability / SLA.** What availability target (if any) is required for the banner serving path? A concrete SLA should be agreed with stakeholders rather than assumed.
13. **Performance targets.** What latency target for banner serving (resolution), and what responsiveness target for the management interface, are required? Not specified in the assignment; to be agreed with stakeholders.




