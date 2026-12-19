# Abyssinian | Systems

Abyssinian Systems builds managed operating layers for teams that run production software: identity, abuse defense, observability, support, billing, and a single portal to control them. Alongside the SaaS portfolio, it ships open-source software for running Windows programs on Linux and for native creative work.

Every product owns one boundary. Services can be adopted independently and are managed from one place.

## SaaS Portfolio

| Product | Owns | Services |
| --- | --- | --- |
| **Abyssinian Nexus** | Identity and authorization. OAuth 2.0 and OpenID Connect for internal and external clients. | Nexus |
| **Abyssinian Citadel** | Abuse detection, scoring, and evidence retention. | AbyssSentry, AbyssForge, AbyssLedger |
| **AbyssBastion** | Observability and reliability. | AbyssBeacon, AbyssWatch, AbyssLode, AbyssSpire, AbyssScout, AbyssVigil |
| **Abyssinian Envoy** | Customer communication, support, and feedback. | AbyssDocket |
| **Abyssinian Exchequer** | Billing and subscription lifecycle. | Exchequer Ledger |
| **Abyssinian Tower** | The unified customer portal. One sign-in through Nexus, one control plane for every subscribed product. | Tower Portal |

### Bastion at a glance

- **AbyssBeacon**: public status pages
- **AbyssWatch**: uptime monitoring
- **AbyssLode**: log ingestion and search
- **AbyssSpire**: metrics and infrastructure monitoring
- **AbyssScout**: distributed tracing
- **AbyssVigil**: on-call and incident response

### Delivery posture

- Rapid onboarding with predictable operational support.
- Dual-use: services run inside the Abyssinian Systems platform and are sold as standalone products.
- Customers control their tenants. The platform owns the boundaries between them.

## Open Source

Released under GPL-3.0-or-later. Self-hosted, not SaaS.

| Project | Summary |
| --- | --- |
| **Abyssinian Bathyal** | A Rust runtime that runs unmodified 64-bit and 32-bit Windows PE programs by acting as the NT kernel and its core services. Guest code runs natively; every system call is answered by Bathyal. Compatibility is defined by tests recorded on real Windows. Linux first, its own kernel later. |
| **Hadal** | A suite of 13 native desktop creative apps for macOS, Windows, and Linux. One shell, one theme, one interaction model, one automation language. Every action is a typed command and every edit stack saves as a plain-text recipe. |

## Principles

- **Clear boundaries.** Each product family owns one domain. Overlap is resolved by recorded decision, not by drift.
- **Auditable by default.** Decisions, evidence, and behavior are recorded and traceable.
- **Operator-first.** Documentation reads like setup instructions, because that is what operators need.
