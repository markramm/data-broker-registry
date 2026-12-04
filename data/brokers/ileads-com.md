---
id: ileads-com
name: iLeads
domain: ileads.com
category: lead_generation
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://ileads.com/submit-request"
opt_out_email: "Inquiries@iLeads.com"
phone: "877-245-3237"
captcha: true
id_required: false
phone_required: true
charges_fee: false
verification: null
required_fields: [full_name, address, email, phone]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-04 by the daily maintainer from California's data broker registry (row ileads.com, iLeads.com, LLC; rights_url https://ileads.com/submitrequest/, which redirects to https://ileads.com/submit-request; registry contact remove@ileads.com). The homepage describes mortgage, insurance and solar leads, aged leads, marketing lists and property-data append ('Send a name, phone, email, or address; get the deciding fields'), all keyed to homeowners and property records, so priority is high. It is not a public people-search site, so it is not crucial. A plain fetch of the submit-request page (HTTP 200) shows a CCPA form. Its required fields are request type (Data Deletion / Data Access / Right to Know / Do Not Sell My Information), first and last name, property address, city, ZIP, email and phone; state is optional. Rendered in a headless browser, the form shows a visible Google reCAPTCHA v2 checkbox (api.js render=explicit, a 304x78 anchor frame). The privacy policy (https://ileads.com/privacy) also says reCAPTCHA protects this form, so captcha is true and tier is guided. Phone is a required field on the form, so phone_required is true. The policy lists this web form as the way to submit a verifiable request and says verification uses your name, address, email and/or phone. It separately says that to opt out of sharing with partners you can email Inquiries@iLeads.com; phone 877-245-3237. The registry's remove@ileads.com address is not mentioned on the site, so it is not used here. Nothing was submitted; last_verified is null."
---

1. Go to https://ileads.com/submit-request.
2. Tick "Data Deletion" and "Do Not Sell My Information".
3. Enter your first and last name, the property address, city and ZIP, your email and your phone number. All of these are required; state is optional.
4. Tick the "I'm not a robot" check and submit.
5. Answer any verification message iLeads sends. If the form doesn't work, email Inquiries@iLeads.com or call 877-245-3237 and ask iLeads to delete your information and stop selling or sharing it under the CCPA.
