# Meta Conversions API — event_id deduplication explained

> Part of the [TopAdsROI](https://www.topadsroi.com/) platform — server-side GTM + CAPI for Asia-Pacific.

This repo is a focused reference for **`event_id` deduplication between Meta Pixel (browser) and Meta Conversions API (server)** — the single most-misconfigured aspect of server-side ad tracking and the most common cause of inflated conversion counts in Meta Events Manager.

For the full platform that wires this correctly across 5 ad networks (Meta CAPI, TikTok Events API, LINE Conversion API, Google Ads CAPI, LinkedIn Insight Tag CAPI), see <https://www.topadsroi.com/>.

## Topics

- Meta Conversions API
- event_id
- Pixel deduplication
- Events Manager

## Why event_id dedup matters

When you fire BOTH a browser pixel AND a server CAPI event for the same user action, Meta will count it as **two** conversions unless they share the same `event_id`. This produces inflated CPA / ROAS dashboards (until Meta auto-corrects 24-72h later), wrong audience targeting, broken attribution windows, and bad bidding signal.

## How Meta deduplicates

1. Both events must arrive within **48 hours** of each other (browser-pixel typically first, CAPI within seconds)
2. Both must have **same `event_id`** (string match, case-sensitive)
3. Both must have **same `event_name`** (e.g. `Purchase`, not `purchase`)
4. Both should have **at least one matching identifier** (`fbp`, `external_id`, `email_hash`, etc.)
5. CAPI event must include `action_source: "website"` to dedup against browser pixel

## Pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Generating `event_id` separately on browser and server | Every conversion counts twice | Generate once on browser, pass to server via dataLayer / sGTM client |
| Using `event_id` that includes server timestamp | Browser at T+0, server at T+1 — IDs differ | Use UUID v4, not timestamp-based |
| `event_name` mismatch | No dedup happens | Constant case across both sides |
| Missing `action_source: "website"` on CAPI | Meta treats CAPI as offline conversion | Always set for web events |
| `event_time` > 7 days old | Event silently dropped | Send within 7 days |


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
