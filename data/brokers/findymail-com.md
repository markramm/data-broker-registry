---
id: findymail-com
name: Findymail
domain: findymail.com
category: b2b_contact_data
people_search: false
tier: auto
priority: standard
method: email
opt_out_url: "https://www.findymail.com/ccpa/"
opt_out_email: "privacy@findymail.com"
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email]
readd_days: null
legal_basis: [ccpa, cpra]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-29 by the daily maintainer from California's data broker registry (Peanuts SaaS Studio SAS, d/b/a Findymail; rights URL https://www.findymail.com/ccpa/). Findymail is a B2B contact search engine (work emails and phone numbers for sales prospecting). A plain fetch of the CCPA page got a Cloudflare challenge (HTTP 403); a headless browser loaded it (HTTP 200, 'California Privacy Rights', last updated 12 Aug. 2026). It lists three equal routes for every right: the request form at https://app.findymail.com/optout (no account or payment), email to privacy@findymail.com naming the right and the email address or phone number to look up, and post to Peanuts SaaS Studio (Findymail), 3 ruelle des Carmelites, 59160 Capinghem, France. It says deletion removes the record from the search index and adds the identifier to a suppression list so it is not re-collected, and that California's DROP platform also reaches it. The app.findymail.com/optout form itself could not be loaded from here: it stopped at a Cloudflare Turnstile 'Performing security verification' page, so its fields and any CAPTCHA are unconfirmed. The entry therefore uses the email route (tier auto). B2B-only data, so priority is standard. Nothing was submitted; last_verified is null."
---

1. Email privacy@findymail.com. Say you are a California resident (if you are) and want your personal information deleted and suppressed, and that they should not sell or share it.
2. List each email address and phone number you want looked up and removed. Findymail indexes work contact details, so include your work email.
3. Reply to any follow-up asking you to confirm the request.
4. Alternatively, use the request form at https://app.findymail.com/optout (no account needed), which the CCPA page calls the fastest route. California residents can also send one deletion request to every registered broker through DROP at https://privacy.ca.gov.
