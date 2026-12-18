---
id: sojern-com
name: Sojern
domain: sojern.com
category: advertising_adtech
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://privacy.sojern.com/"
opt_out_email: "sojernprivacy@sojern.com"
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email, other]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-18 by the daily maintainer from the California data broker registry row for Sojern, Inc. (rights URL https://www.sojern.com/privacy/privacy-policy). Sojern is a travel-advertising company: its pixels, SDKs and ad tags collect browsing, travel-intent and device data (cookie IDs, mobile ad IDs, IP addresses) and build travel audience segments. Rendered these pages headless, all HTTP 200: (1) https://www.sojern.com/privacy/opt-out-data ('Opt Out, Delete, or Export Your Data'). It says to use Sojern's tool on each device, that 'Opt Out' stops targeted advertising on that device, and that opting out also counts as an opt-out of sale/sharing under US privacy laws; 'Delete' is reviewed by Sojern before it is processed. The tool is embedded from https://privacy.sojern.com/. (2) https://privacy.sojern.com/ itself: pick an ID type (Cookie, Mobile, Email, IP Address); Mobile asks for the advertising ID and Apple/Android; Email asks for an email address; then one of three buttons, Export, Delete or Opt Out. The page loads a Cloudflare Turnstile widget (cf-turnstile-response field), so captcha is true and tier is guided. (3) https://www.sojern.com/privacy/u-s-state-privacy-notice (last updated 2026-09-29): Sojern says it sells/shares identifiers, commercial information, internet activity, general geolocation and inferences; rights can be exercised through the Privacy Center, the 'Your Privacy Choices' footer link, Global Privacy Control, or email to sojernprivacy@sojern.com; know/delete/correct requests may need identity verification, possibly government ID. It reported 284,690 opt-out requests in the prior year. Consumer-facing ad data with a working opt-out -> high. Nothing was submitted. last_verified left null."
---

1. Turn on Global Privacy Control in each browser you use if it supports it. Sojern treats it as an opt-out of sale, sharing and targeted advertising for that browser.
2. In each browser, go to https://privacy.sojern.com/ (also reachable from "Opt Out, Delete, or Export Your Data" at https://www.sojern.com/privacy/opt-out-data). Choose "Cookie" as the ID type, complete the Cloudflare check, and click "Opt Out". Click "Delete" as well if you want the data removed.
3. For each phone, find its advertising ID (Android: Settings -> Google -> Ads, or Settings -> Privacy -> Ads). On the same page choose "Mobile", pick Apple or Android, paste the ID, and click "Opt Out" and then "Delete". On iPhone you can instead turn off "Allow Apps to Request to Track" under Settings -> Privacy & Security -> Tracking.
4. To cover data tied to your email address, choose "Email", enter it, and click "Opt Out" and "Delete". Sojern reviews deletion requests before acting and may ask you to confirm your identity.
5. Opt-outs are per browser and per device. Repeat them after clearing cookies, on new devices, or after resetting your advertising ID.
6. Alternative: email sojernprivacy@sojern.com asking Sojern to stop selling or sharing your data and to delete it.
