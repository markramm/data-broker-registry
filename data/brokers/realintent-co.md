---
id: realintent-co
name: Real Intent
domain: realintent.co
category: real_estate_data
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://www.realintent.co/do-not-sell"
opt_out_email: null
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-03 by the daily maintainer from California's data broker registry (row realintent.co, REAL INTENT INC; rights_url https://www.realintent.co/privacy-policy and https://www.realintent.co/do-not-sell). The homepage (HTTP 200) markets 'intent data' to real estate agents: it says it tracks households looking to buy or sell a home by zip code and sells leads with email, phone number and address, drawn from '280M+ consumer profiles'. That is consumer data sold to third parties, so priority is high; it is not a public people-search site, so not crucial. The /do-not-sell page (HTTP 200, rendered in a headless browser) embeds a Fillout form (https://embed.fillout.com/t/mkg26nYjCdus) titled 'Do Not Sell Information'. It says California residents can opt out of sales by filling it in, that Real Intent will honor the request by removing your profile from its services, and that it keeps the email you enter only to record the opt-out. The form has one required field, your email address, and no CAPTCHA widget rendered. The same embed also covers limiting the use of sensitive personal information. The privacy policy page returned HTTP 500 ('An error occurred while loading Privacy Policy'), so I couldn't read its rights section or any verification step. Footer contact: contact@realintent.co, +1 (949) 258-7296. Nothing was submitted; last_verified is null."
---

1. Go to https://www.realintent.co/do-not-sell.
2. In the "Do Not Sell Information" form on that page, enter your email address. Real Intent says it removes your profile from its services and keeps the email only to remember your opt-out.
3. Submit the form. Use an email Real Intent may already have tied to your household, since that is what it matches on.
4. If the form doesn't load, email contact@realintent.co and ask them to delete your profile and stop selling or sharing your information under the CCPA.
