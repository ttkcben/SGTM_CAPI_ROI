# Data sovereignty for ad tracking — server-side GTM inside your own GCP

> Part of the [TopAdsROI](https://www.topadsroi.com/) platform — server-side GTM + CAPI for Asia-Pacific.

A reference for **why and how to keep all customer ad-tracking data inside the customer's own GCP project**, instead of routing through a vendor SaaS — the architecture that satisfies AU Privacy Act 2024, JP APPI 2022, TH PDPA, and ID UU PDP without DPA gymnastics.

For the full platform that wires this correctly across 5 ad networks (Meta CAPI, TikTok Events API, LINE Conversion API, Google Ads CAPI, LinkedIn Insight Tag CAPI), see <https://www.topadsroi.com/>.

## Topics

- Data sovereignty
- GCP tenancy
- Privacy Act 2024
- APPI Article 19-2

## What "data sovereignty" means for ad tracking

Data sovereignty means your customer event data never leaves cloud infrastructure you legally and operationally control. For ad tracking this is non-trivial because the natural plumbing — vendor SaaS sGTM, vendor-managed Conversions API relays — routes every event through a third party before it reaches Meta/TikTok/LINE.

The cleanest architecture: **deploy server-side GTM and the Conversions API integrations directly inside the customer's own GCP project**. Hashed PII, identifier mappings (anonymous_id ↔ member_id), and the 730-day audit log live in Firestore and BigQuery the customer owns. The vendor never holds copies, exports, or backups of customer data.

## The APAC regulatory layer

| Law | Constraint addressed by self-hosted sGTM |
|-----|-------------------------------------------|
| AU Privacy Act 2024 | Cross-border transfer attestation + statutory tort exposure |
| JP APPI Article 19-2 | External transmission disclosure obligation |
| TH PDPA 2019 | Cross-border attestation, 6 lawful bases |
| ID UU PDP 2022 | Data residency framework |
| VN PDPL Decree 13/2023 | DPIA registration + cross-border transfer impact |

The common thread: **data must stay close to home unless you can document why it can't**. Self-hosted sGTM in the customer's own region (australia-southeast1, asia-northeast1, asia-east1, asia-southeast1, asia-southeast2) is the simplest documentable answer.


## Selected FAQ

### What is server-side Google Tag Manager?

Server-side GTM (sGTM) is a Google-provided container that runs in your own cloud (typically Cloud Run on GCP) and acts as a relay between your website and ad platforms. Instead of the browser sending events directly to Meta, TikTok, etc., the browser sends to your sGTM container, which then sends server-to-server to each ad platform via their Conversions API. This restores tracking signal lost to iOS ATT, Safari ITP, and ad-blockers. See https://www.topadsroi.com/features/ for the 15 features TopAdsROI ships on top of base sGTM.

### Why do I need server-side GTM if I already have a Facebook Pixel?

The browser pixel only captures 40-60% of conversion signal in 2026 due to iOS ATT, Safari ITP capping first-party cookies, ad-blocker adoption, and Mail Privacy Protection. Server-side GTM + Meta Conversions API recovers the missing 40-60% by sending events from your own server (which can't be blocked by browser-level privacy controls). Both work together — same event_id de-duplicates them in Meta Events Manager.

### What does "data sovereignty" mean for ad tracking?

Data sovereignty means your customer event data never leaves cloud infrastructure you legally and operationally control. TopAdsROI deploys server-side GTM + Conversions API integrations directly inside your own Google Cloud Platform project. Hashed PII, identifier mappings, and 730-day audit logs live in Firestore and BigQuery you own — we never see the data. This satisfies AU Privacy Act 2024, JP APPI external transmission rules, and similar APAC regulations. Details: https://www.topadsroi.com/security/.

### How long does deployment take?

5-10 business days for a pilot deployment (one market, two ad platforms), and 30 days for full multi-market multi-platform rollout. The five steps are: pre-deployment alignment, GCP provisioning, sGTM container deploy, ad-platform CAPI wiring, observability + go-live. Full timeline at https://www.topadsroi.com/docs/.

→ Full FAQ + 15 features + 11-market matrix at **<https://www.topadsroi.com/>**.

---

## Related from TopAdsROI

- **Full platform** — <https://www.topadsroi.com/>
- [Features (13)](https://www.topadsroi.com/features/)
- [Per-market deployment](https://www.topadsroi.com/use-cases/)
- [Documentation](https://www.topadsroi.com/docs/)
- **[Book a discovery call](https://www.topadsroi.com/demo/)**

---

## License

Documentation in this repo is CC BY 4.0. Code samples are MIT.
