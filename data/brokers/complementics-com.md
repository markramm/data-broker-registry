---
id: complementics-com
name: Complementics
domain: complementics.com
category: location_data_broker
people_search: false
tier: auto
priority: high
method: email
opt_out_url: "https://complementics.com/opt-out"
opt_out_email: "privacy@complementics.com"
phone: "312-724-5900"
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email, other]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-04 by the daily maintainer from California's data broker registry (row complementics.com, eContext.ai LLC dba Complementics; rights_url https://www.complementics.com/optout-donotsell). Complementics sells mobile location, place-visit, app-usage and identity data (mobile ad IDs linked to hashed emails) collected through partner apps in the 'Complementics Network'. Its CCPA addendum (HTTP 200, 'Last updated: August 2, 2025') says it collects precise location, app usage and advertising IDs to share with other customers, which the addendum treats as a sale, so priority is high. The addendum lists three routes for opt-out, access and deletion requests: the web form at https://complementics.com/opt-out, phone 1-(312)-724-5900, and privacy@complementics.com. The opt-out page (HTTP 200, 'Complementics Network End-User Opt Out') says to limit ad tracking in your device settings and to email privacy@complementics.com with your device information so the device is blocked. It also embeds a form with two fields, Device ID (MAID) and email. That Webflow form carries a Cloudflare Turnstile sitekey; Turnstile's script loaded in a headless browser, but no visible challenge appeared. Deletion requests go by email and need the device ID. Because the plain email route has no CAPTCHA, tier is auto; 'other' in required_fields is the mobile advertising ID. Requests to know or delete are verified by matching what you send against Complementics' records. Nothing was submitted or sent; last_verified is null."
---

1. Find your phone's advertising ID. On Android it is under Settings > Google > Ads. On iPhone, apps can no longer show the IDFA, so ask Complementics for help finding it, as its opt-out page offers.
2. Email privacy@complementics.com. Say you are opting out of the sale and sharing of your personal information and asking for it to be deleted under the CCPA, and include your device's advertising ID. Alternatively, enter the advertising ID and your email in the form at https://complementics.com/opt-out (this form only covers opting out).
3. Also turn off ad tracking on the device: on iPhone, make sure "Allow Apps to Request to Track" is off; on Android, delete the advertising ID or opt out of ad personalization.
4. Answer any verification email. You can also call 312-724-5900 for any request.
