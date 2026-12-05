---
id: irys-us
name: "Irys, Inc."
domain: irys.us
category: location_data_broker
people_search: false
tier: auto
priority: high
method: email
opt_out_url: "https://irys.us/do-not-sell-ccpa"
opt_out_email: "privacy@irys.us"
phone: null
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
notes: "Authored 2026-12-02 by the daily maintainer from California's data broker registry (row irys.us, Irys, Inc; rights_url https://irys.us/do-not-sell-ccpa). Rendered that page in a headless browser (HTTP 200, title 'Do Not Sell (CCPA) - irys'; the statement says 'Last Updated January 17, 2026'). Irys says it compiles location-centric data about 'the movement, activities, and places people visit', received from data partners such as mobile app publishers, so it is a device-location broker: people_search false, priority high. The page offers two routes: email privacy@irys.us to opt out of collection and sharing, request deletion or request access, or use the Irys privacy portal at https://dsr.trustsuperset.com/?orgId=0d0512a8-9337-4cb5-9369-acf2ef40a077. Rendered, that portal form asks for first/last name, email (required), request type (erasure, opt-out of sales, and others), country, state and a mobile advertising ID (required), and it shows a Cloudflare Turnstile 'verify you're human' check. The CCPA section says to email your iOS IDFA or Android advertising ID to privacy@irys.us and that Irys confirms removal of the device within one business day. Because the plain email route has no CAPTCHA, tier is auto; 'other' in required_fields is the advertising ID. Nothing was submitted or sent; last_verified is null."
---

1. Find your phone's advertising ID. On Android it is under Settings > Google > Ads (or Settings > Privacy > Ads). iPhone doesn't show it in Settings; Irys's page suggests using a third-party app that displays it. Read that app's terms before installing it.
2. Email privacy@irys.us. Say you are opting out of the collection, sale and sharing of your data and asking Irys to delete the location and device data it holds about you. If you live in California, say you are making the request under the CCPA.
3. Paste your advertising ID into the email. Irys matches its records to devices, so the ID is what it needs.
4. Irys says it confirms within one business day that your device has been removed. Keep that reply.
5. If you prefer a form, the Irys privacy portal at https://dsr.trustsuperset.com/?orgId=0d0512a8-9337-4cb5-9369-acf2ef40a077 asks for your email, the request type and the advertising ID, and shows a "verify you're human" check.
6. Afterwards, reset or delete your phone's advertising ID and limit app location access, so new data is harder to link to you.
