# Server-side GTM patterns for CCPA, Quebec Law 25, and the US multi-state privacy patchwork

> Part of the [TopAdsROI](https://www.topadsroi.com/) platform — server-side sGTM + CAPI · APAC + N. America.

A practitioner reference for **deploying server-side Google Tag Manager (sGTM) inside your own GCP project** to satisfy the privacy-regulation layer in 13 markets (APAC + N. America) — AU, NZ, JP, TW, HK, SG, TH, MY, VN, ID, PH, US, CA — with first-class focus on the North American compliance landscape that materialised 2023-2026.

## Topics covered

- CCPA / CPRA (California) compliance pattern
- US multi-state privacy patchwork (16+ states with rolling effective dates 2023-2026)
- Quebec Law 25 (full effect 2024-09)
- PIPEDA federal + provincial substantially-similar laws (BC PIPA, Alberta PIPA)
- COPPA (children < 13)
- FTC Section 5 / UDAP enforcement risk (Premom, GoodRx, Easy Healthcare)
- GPC (Universal Opt-Out Mechanism) signal handling
- Bilingual EN+FR for Quebec
- Canadian Anti-Spam Law (CASL) consent log
- Multi-region deployment: us-central1 + northamerica-northeast1

## Why server-side and why North America

In APAC and North America the regulatory layer makes the *deployment location* matter as much as the technology. Each market has shipped or is shipping a localised data-protection law that constrains where and how customer event data may be processed.

NA-specific dimensions:

- **No federal US privacy law** — instead 16+ states with their own omnibus laws
- **Quebec Law 25 cross-border restriction** — data must stay in Quebec or contractual equivalent
- **FTC Section 5** — eye-watering fines for letting health data flow to ad platforms ($200K Premom, $1.5M GoodRx)
- **GPC signal mandatory** in California, Colorado, New Hampshire (best practice elsewhere)
- **Children: < 16 (CA), < 13 (most), < 18 (Maryland strict)**

Three architectural choices:

1. **Vendor SaaS sGTM** — vendor runs the container on their cloud. Simple, but every event flows through a third party. For B2B in regulated markets (APAC FSI / healthcare / public sector + US CCPA / Quebec Law 25 / FTC-watched verticals) this is increasingly disqualifying.

2. **Self-host (open source)** — Snowplow, gtm-server-image. Full control, but 6-12 engineering months upfront + 2 FTE ongoing.

3. **BYOC (Build Your Own Cloud) managed** — vendor deploys the entire stack inside YOUR GCP project. Self-host benefits without the build cost. This is what TopAdsROI ships.

This repo collects practitioner notes for pattern 3 across the 13 markets we deploy in (APAC + N. America), with NA-specific deep dives.

## Content map

- `ccpa-implementation/` — CCPA / CPRA architecture pattern
- `multi-state-dsar/` — 16-state DSAR pipeline (BigQuery query templates per state)
- `quebec-law-25/` — Quebec Law 25 + bilingual + Montreal region SOP
- `gpc-signal-handling/` — Universal Opt-Out at sGTM container layer
- `coppa-vpc/` — COPPA verifiable parental consent integration patterns
- `ftc-section-5-risk/` — URL/payload sanitization to avoid Premom/GoodRx-style enforcement
- `pipeda-canadian-provincial/` — PIPEDA + BC PIPA + Alberta PIPA
- `casl-consent-log/` — Canadian Anti-Spam Law consent record schema

## License

Apache 2.0 (text + code samples). For the platform that operationalises these patterns across 13 markets (APAC + N. America), see <https://www.topadsroi.com/>.

## Related repos in this series

- [server-side-gtm-asia](https://github.com/topadsroi/server-side-gtm-asia) — APAC patterns
- [data-sovereignty-server-gtm-gcp](https://github.com/topadsroi/data-sovereignty-server-gtm-gcp) — sovereignty architecture
- [meta-capi-event-id-dedup](https://github.com/topadsroi/meta-capi-event-id-dedup) — Meta CAPI dedup patterns
- [tiktok-events-api-line-conversion-api-asia](https://github.com/topadsroi/tiktok-events-api-line-conversion-api-asia) — TikTok + LINE patterns
- [ccpa-quebec-multi-jurisdiction-sgtm](https://github.com/topadsroi/ccpa-quebec-multi-jurisdiction-sgtm) — **THIS REPO**
