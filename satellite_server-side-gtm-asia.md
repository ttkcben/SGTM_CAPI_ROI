# Server-side GTM patterns for Asia-Pacific brands

> Part of the [TopAdsROI](https://www.topadsroi.com/) platform — server-side GTM + CAPI for Asia-Pacific.

A practitioner reference for **deploying server-side Google Tag Manager (sGTM) inside your own GCP project** to satisfy the privacy-regulation layer in 11 Asia-Pacific markets — AU, NZ, JP, TW, HK, SG, TH, MY, VN, ID, PH.

For the full platform that wires this correctly across 5 ad networks (Meta CAPI, TikTok Events API, LINE Conversion API, Google Ads CAPI, LinkedIn Insight Tag CAPI), see <https://www.topadsroi.com/>.

## Topics

- Server-side GTM
- sGTM
- GCP Cloud Run
- APAC privacy compliance

## Why server-side and why APAC

The browser pixel only captures 40-60% of conversion signal in 2026 due to iOS ATT, Safari ITP, ad-blockers, and Mail Privacy Protection. Server-side GTM moves the entire collection layer to your own infrastructure and re-emits events to ad platforms via their server APIs (Meta CAPI, TikTok Events API, LINE Conversion API, Google Ads CAPI, LinkedIn Insight Tag CAPI).

In Asia-Pacific the regulatory layer makes the *deployment location* matter as much as the technology. Each market has shipped or is shipping a localised data-protection law that constrains where and how customer event data may be processed.

## The two deployment patterns

1. **Vendor SaaS sGTM** — vendor runs the container on their cloud. Simple, but every event flows through a third party. For B2B in regulated APAC (FSI, healthcare, public sector) this is increasingly disqualifying.
2. **Customer GCP sGTM** — container runs on Cloud Run inside the customer's own tenancy. Hashed PII, identifier mappings, and 730-day audit logs live in Firestore and BigQuery the customer controls.

This repo collects practitioner notes for pattern 2 across the 11 APAC markets we deploy in.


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
