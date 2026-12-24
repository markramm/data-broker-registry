---
id: simiocloud-com
name: SimioCloud
domain: simiocloud.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: standard
method: form
opt_out_url: "https://simiocloud.com/optout/"
opt_out_email: "Privacy@simiocloud.com"
phone: "866-600-3430"
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [full_name, email, address]
readd_days: null
legal_basis: [ccpa, cpra, vcdpa]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch on simiocloud.com/privacy-policy confirmed SimioCloud explicitly self-identifies: 'SimioCloud is a data broker under Texas law.' It operates a data-management/marketing platform (SimioAudience, SimioJourney, etc.) for client advertising campaigns. Directly fetched the opt-out form at simiocloud.com/optout/: no CAPTCHA, but requires full name, email, phone, and complete street address, with checkboxes to opt out of promotional communications and/or SimioCloud's data products specifically. Also reachable via Privacy@simiocloud.com or 866.600.3430. Updated 2026-12-24 by the daily maintainer after page-monitor #43: the 2026-12-23 snapshot and a direct fetch of simiocloud.com/optout/ the same day (HTTP 200) show the form no longer has a Phone field. Its required inputs are now first and last name, email (entered twice), street address, city, state and ZIP, the 'Who is opting out?' selector, and at least one of the two opt-out checkboxes. The 'Agent acting on behalf of' option and its agent fields are also gone. The reCAPTCHA is still the invisible type (wpforms-is-recaptcha-type-invisible), so captcha stays false. Nothing was submitted; last_verified null. Standard priority: B2B marketing-data platform, not a consumer people-search product, though it does hold real personal contact/address data on individuals for ad-targeting purposes."
---

1. Go to https://simiocloud.com/optout/.
2. Choose who is opting out (yourself, or someone you are guardian or power of attorney for, or a deceased family member), then fill in your first and last name, your email address (twice), and your street address, city, state and ZIP code. The form no longer asks for a phone number.
3. Check the box(es) for what you want to opt out of: promotional communications about SimioCloud's products, and/or SimioCloud's underlying data products themselves.
4. Accept the form's terms and conditions checkbox, then submit.
5. Alternatively, email Privacy@simiocloud.com or call 866-600-3430 to request the same opt-out or to exercise CCPA/CPRA/VCDPA access, deletion, or correction rights.
