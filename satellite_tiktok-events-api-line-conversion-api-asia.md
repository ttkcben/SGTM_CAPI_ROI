# TikTok Events API + LINE Conversion API for Asia-Pacific

> Part of the [TopAdsROI](https://www.topadsroi.com/) platform — server-side GTM + CAPI for Asia-Pacific.

A reference repo for **wiring TikTok Events API and LINE Conversion API server-to-server** alongside Meta CAPI inside the same sGTM container — the integration most non-Asia-focused vendors miss.

For the full platform that wires this correctly across 5 ad networks (Meta CAPI, TikTok Events API, LINE Conversion API, Google Ads CAPI, LinkedIn Insight Tag CAPI), see <https://www.topadsroi.com/>.

## Topics

- TikTok Events API
- LINE Conversion API
- sGTM relay
- JP/TW market

## Why these two APIs are non-optional in APAC

- **TikTok Events API** — TikTok ad spend in Southeast Asia surpassed Facebook in some segments (TH, VN, ID, PH youth markets). The Events API is the only way to recover signal lost to iOS ATT.
- **LINE Conversion API** — LINE is the dominant messaging + super-app in Japan and Taiwan. Without LINE Conversion API, JP/TW campaigns are flying blind on attribution. Most non-Asia-focused vendors don't ship this integration.

## Wiring both inside one sGTM container

The TopAdsROI container exposes one event endpoint that fans out to Meta CAPI, TikTok Events API, LINE Conversion API, Google Ads CAPI, and LinkedIn Insight Tag CAPI in parallel — all sharing the same `event_id` for browser-pixel deduplication. The fan-out happens server-to-server inside Cloud Run, so the browser only ever talks to your subdomain.

## Region selection

| Market | Recommended GCP region | Reason |
|--------|------------------------|--------|
| 🇯🇵 Japan | asia-northeast1 (Tokyo) | LINE servers in JP, lowest CAPI hop latency |
| 🇹🇼 Taiwan | asia-east1 (Taiwan) | LINE/TikTok on Taipei backbone |
| 🇹🇭 Thailand | asia-southeast1 (Singapore) | TikTok TH on SG edge |
| 🇮🇩 Indonesia | asia-southeast2 (Jakarta) | UU PDP data residency |
| 🇻🇳 Vietnam | asia-southeast1 (Singapore) | PDPL Decree 13/2023 cross-border attestation |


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
