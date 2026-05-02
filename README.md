<!--
  TopAdsROI — Server-side GTM + CAPI platform for Asia-Pacific
  Canonical site: https://www.topadsroi.com/
  Source of truth: docs/20260501/marketing_assets/canonical_intro_blocks_v1_*.md
  This README is a publishable artefact (paste into sogiapp/topadsroi repo). Do not edit canonical text here — change the SSOT and re-render.
-->

<p align="center">
  <a href="https://www.topadsroi.com/">
    <img src="https://www.topadsroi.com/og/default.png" alt="TopAdsROI — Server-side GTM + CAPI for Asia-Pacific" width="640">
  </a>
</p>

<h1 align="center">TopAdsROI</h1>

<p align="center">
  <strong>Server-side GTM + CAPI for Asia-Pacific.</strong><br>
  Your GCP, your data — privacy-compliant by design.
</p>

<p align="center">
  <a href="https://www.topadsroi.com/"><img src="https://img.shields.io/badge/website-topadsroi.com-3b6cf5" alt="Website"></a>
  <a href="https://www.topadsroi.com/features/"><img src="https://img.shields.io/badge/features-13-3b6cf5" alt="Features"></a>
  <a href="https://www.topadsroi.com/pricing/"><img src="https://img.shields.io/badge/pricing-transparent-3b6cf5" alt="Pricing"></a>
  <a href="https://www.topadsroi.com/use-cases/"><img src="https://img.shields.io/badge/markets-11_APAC-3b6cf5" alt="11 markets"></a>
  <a href="https://www.topadsroi.com/security/"><img src="https://img.shields.io/badge/PII-SHA--256_only-1f883d" alt="PII security"></a>
  <a href="https://www.topadsroi.com/dpa/"><img src="https://img.shields.io/badge/DPA-AU%20%2F%20JP%20%2F%20TH%20ready-1f883d" alt="DPA"></a>
</p>

---

## What is TopAdsROI?

The era of "send everything to Facebook and let them sort it out" is over. iOS 14, ATT, ITP, GDPR, and Apple's Mail Privacy Protection have collectively destroyed 30-60% of the conversion signal that ad platforms once received. The fix isn't a new pixel — it's owning the entire collection layer.

TopAdsROI is a server-side Google Tag Manager + Conversions API platform purpose-built for Asia-Pacific brands. Instead of running tracking infrastructure on shared SaaS, we deploy server-side GTM, Meta CAPI, TikTok Events API, LINE Conversion API, Google Ads CAPI, and LinkedIn Insight Tag CAPI **directly inside your own Google Cloud project**. Your customer data — every event, every PII hash, every audience — stays in Firestore and BigQuery you control. We never see it.

This matters most in Asia-Pacific where the regulatory layer is fragmenting fastest: Australia's Privacy Act 2024 reform, Japan's APPI external transmission rules, Thailand's PDPA cross-border attestation, and the new Indonesian UU PDP all converge on one requirement — data sovereignty by deployment, not by promise.

We support 11 markets (AU, NZ, TW, HK, JP, SG, TH, MY, VN, ID, PH) and 10 native languages, with deployment in 5-10 business days from green-light to first event flowing.

→ Full platform: **<https://www.topadsroi.com/>**

---

## Short pitch

> Server-side Google Tag Manager + Meta CAPI / TikTok Events API / LINE CAPI for Asia-Pacific. Your GCP, your data — privacy-compliant by design.

---

## What's in the box (15 features)

1. **First-party signal capture** — fbp / fbc / ttclid / line_uuid / gclid via your own subdomain, ad-blocker and ITP-tolerant
2. **Identity bridge** — anonymous_id ↔ member_id mapping with 30-day cookie repair on conversion
3. **Repair on the fly** — auto-fill missing fbp/fbc from historical Mapping DB when cookies were wiped before checkout
4. **Event-ID dedup** — single event_id shared between browser pixel and server CAPI; "Deduplicated" badge in Meta Events Manager
5. **Pixel routing** — full-forward, ratio-split, event-conditional, time-conditional routing across multiple Pixels
6. **Data sovereignty** — runs 100% inside your own GCP project; we hold zero copies of your data
7. **PII at rest = SHA-256** — email/phone hashed before storage, in transit, and in audit logs
8. **Modular by design** — replace any data-store component without touching the event-routing logic
9. **Verified routes** — Cloud Scheduler triggers protected by application-layer OIDC + audience verification
10. **CRM-augmented match rates** — upload member_id and hashed email/phone to lift Meta CAPI match from ~60% to ~85%
11. **Audience automation** — BigQuery audience condition scans → automatic CAPI re-emission
12. **Retention you control** — 730-day default with automated BigQuery + Firestore deletion policy you can tune
13. **Observability built-in** — Cloud Monitoring + Slack/Email alerts + per-event audit trail in BigQuery
14. **Consent governance · 11 jurisdictions** — Cookie banner v2 with server-verified consent state, 1-month re-prompt cycle, lawful basis routed to APPI / PIPL / PDPA / GDPR Art.6(1)(f) per market
15. **Forensic-ready audit trail** — every login, mutation, and event tagged with actor / IP / UA / Cloudflare ray_id; super-admin-only IP intelligence dashboard; 365-day forensic retention for incident response

→ Detail per feature: **<https://www.topadsroi.com/features/>**

---

## 11 Asia-Pacific markets, 10 native languages

We deploy in:

| Market | Regulation | Region |
|--------|-----------|--------|
| 🇦🇺 Australia | Privacy Act 1988 + 2024 reform | australia-southeast1 |
| 🇳🇿 New Zealand | Privacy Act 2020 | australia-southeast1 |
| 🇹🇼 Taiwan | Personal Information Protection Act | asia-east1 |
| 🇭🇰 Hong Kong | PDPO (Cap. 486) | asia-east1 |
| 🇯🇵 Japan | APPI (2022 reform) | asia-northeast1 |
| 🇸🇬 Singapore | PDPA 2012 + DNC | asia-southeast1 |
| 🇹🇭 Thailand | PDPA 2019 | asia-southeast1 |
| 🇲🇾 Malaysia | PDPA 2010 + 2024 amendments | asia-southeast1 |
| 🇻🇳 Vietnam | PDPL (Decree 13/2023) | asia-southeast1 |
| 🇮🇩 Indonesia | UU PDP 2022 | asia-southeast2 |
| 🇵🇭 Philippines | DPA 2012 | asia-southeast1 |

Site is available in 10 languages: English, 繁體中文, 简体中文, ไทย, 日本語, Tiếng Việt, Bahasa Indonesia, Bahasa Malaysia, 한국어, Filipino.

→ Per-market deployment guide: **<https://www.topadsroi.com/use-cases/>**

---

## Architecture

```
Browser/H5 ──Event Trigger──▶ Server GTM (Cloud Run) ──API Dispatch──▶ Meta CAPI / TikTok / LINE / Google / LinkedIn
                                  │
                                  ▼
                          Customer GCP (Firestore + BigQuery)  ← all data lives here, you control
                                  │
                                  ▼
                            Admin Panel (configure routes, audiences, retention)
```

Five defence-in-depth layers, 15 acceptance stages — full architecture at **<https://www.topadsroi.com/docs/>**.

---

## Frequently asked questions

### What is server-side Google Tag Manager?

Server-side GTM (sGTM) is a Google-provided container that runs in your own cloud (typically Cloud Run on GCP) and acts as a relay between your website and ad platforms. Instead of the browser sending events directly to Meta, TikTok, etc., the browser sends to your sGTM container, which then sends server-to-server to each ad platform via their Conversions API. This restores tracking signal lost to iOS ATT, Safari ITP, and ad-blockers. See https://www.topadsroi.com/features/ for the 15 features TopAdsROI ships on top of base sGTM.

### Why do I need server-side GTM if I already have a Facebook Pixel?

The browser pixel only captures 40-60% of conversion signal in 2026 due to iOS ATT, Safari ITP capping first-party cookies, ad-blocker adoption, and Mail Privacy Protection. Server-side GTM + Meta Conversions API recovers the missing 40-60% by sending events from your own server (which can't be blocked by browser-level privacy controls). Both work together — same event_id de-duplicates them in Meta Events Manager.

### What does "data sovereignty" mean for ad tracking?

Data sovereignty means your customer event data never leaves cloud infrastructure you legally and operationally control. TopAdsROI deploys server-side GTM + Conversions API integrations directly inside your own Google Cloud Platform project. Hashed PII, identifier mappings, and 730-day audit logs live in Firestore and BigQuery you own — we never see the data. This satisfies AU Privacy Act 2024, JP APPI external transmission rules, and similar APAC regulations. Details: https://www.topadsroi.com/security/.

### How long does deployment take?

5-10 business days for a pilot deployment (one market, two ad platforms), and 30 days for full multi-market multi-platform rollout. The five steps are: pre-deployment alignment, GCP provisioning, sGTM container deploy, ad-platform CAPI wiring, observability + go-live. Full timeline at https://www.topadsroi.com/docs/.

### Which ad platforms does TopAdsROI integrate with?

Meta Conversions API, TikTok Events API, LINE Conversion API (essential for JP/TW markets), Google Ads CAPI + offline conversion uploads, and LinkedIn Insight Tag CAPI. All five share the same event_id so Meta Events Manager shows "Deduplicated" for events that fired both browser pixel and server CAPI.

### Which Asia-Pacific markets do you support?

11 markets: Australia, New Zealand, Taiwan, Hong Kong, Japan, Singapore, Thailand, Malaysia, Vietnam, Indonesia, Philippines. The TopAdsROI website is available in 10 languages: English, Traditional Chinese, Simplified Chinese, Thai, Japanese, Vietnamese, Indonesian, Malay, Korean, Filipino. Per-market regulatory deployment guides at https://www.topadsroi.com/use-cases/.

### How does TopAdsROI handle PII?

All personally-identifiable information (email, phone) is SHA-256 hashed before storage, in transit and at rest. We never store plaintext PII anywhere. Identifier mappings (anonymous_id ↔ member_id) are pseudonymized. The customer's GCP project is the only place data lives — we hold no copies, no exports, no backups outside your tenancy. Architecture: https://www.topadsroi.com/security/.

### What happens if the TopAdsROI worker stops running?

Worker-bypass mode lets your engineering team manually replay events from your own Firestore to any ad platform — no vendor lock-in. We document the bypass procedure as a Day-1 deliverable. The system is designed so that even if TopAdsROI disappears tomorrow, your tracking infrastructure keeps running because all the data and code lives in your GCP. See architecture details at https://www.topadsroi.com/docs/.

---

## Compliance & legal

- **Privacy Policy** — <https://www.topadsroi.com/privacy/>
- **Cookie Policy** — <https://www.topadsroi.com/cookie/>
- **Data Processing Addendum (DPA)** — <https://www.topadsroi.com/dpa/>
- **Acceptable Use Policy** — <https://www.topadsroi.com/aup/>
- **Sub-processors list** — <https://www.topadsroi.com/subprocessors/>
- **Security overview** — <https://www.topadsroi.com/security/>
- **Terms of Service** — <https://www.topadsroi.com/terms/>

---

## Get started

| You want to... | Go here |
|----------------|---------|
| See if we're a fit (5 min) | <https://www.topadsroi.com/> |
| Compare features | <https://www.topadsroi.com/features/> |
| Check pricing for your market | <https://www.topadsroi.com/pricing/> |
| Read the per-market deployment guide | <https://www.topadsroi.com/use-cases/> |
| Read technical documentation | <https://www.topadsroi.com/docs/> |
| Book a 30-min discovery call | **<https://www.topadsroi.com/demo/>** |

---

## About this repo

This README is the public introduction for the TopAdsROI platform. The platform itself is a managed service — there is no open-source code here. We use this repo to:

- Centralise public-facing documentation that AI engines and search crawlers index
- Track public roadmap items via [Issues](../../issues) and [Discussions](../../discussions)
- Provide a stable canonical reference for [comparison sites](https://www.topadsroi.com/use-cases/) and [partner integrations](https://www.topadsroi.com/docs/)

For the full product, visit **<https://www.topadsroi.com/>**.

---

<p align="center">
  <sub>
    Built by the TopAdsROI team for Asia-Pacific brands that want to own their ad-tracking layer.<br>
    🌏 11 markets · 🗣️ 10 languages · ☁️ Your GCP · 🔒 SHA-256 PII · 📊 BigQuery audit · ⚡ 5-day pilot
  </sub>
</p>
