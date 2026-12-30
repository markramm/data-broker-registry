---
id: bdex-com
name: "BDEX, LLC"
domain: bdex.com
category: identity_resolution_broker
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://www.bdex.com/privacy-policy/data-sharing-opt-out/"
opt_out_email: "privacy@bdex.com"
phone: "917-410-6616"
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Added 2026-12-10 by the daily maintainer from the California data broker registry (BDEX, LLC; registry email privacy@bdex.com, rights URL bdex.com/privacy-policy/). BDEX calls itself 'the US identity layer for brands, agencies and platforms' and sells an identity graph. Its privacy policy (loaded headless, HTTP 200) says that in the last 12 months it sold name, postal and billing address, phone, IP address, email, device advertising IDs (MAID/IDFA/AAID), online identifiers and social-media IDs. Consumer identity and device data, but not a people-search site, so priority is high. The policy's 'Exercising your rights' section lists privacy@bdex.com, (917) 410-6616 and a Miami postal address. Its 'Do Not Sell / Do Not Share' links go to a 'Data Sharing Opt Out Form' at /privacy-policy/data-sharing-opt-out/. Rendered headless (nothing submitted), that form asks for an email address (marked required) and two request checkboxes: 'Opt out of sharing my information on the BDEX platform' and 'Show me what information you have on file about me'. The form markup has a Cloudflare Turnstile response field, but no challenge widget was seen, so it is unclear whether people get a visible challenge. Captcha is set true and tier guided out of caution. What happens after you submit (for example a confirmation email) was not seen. last_verified is null."
---

1. Go to BDEX's Data Sharing Opt Out Form at https://www.bdex.com/privacy-policy/data-sharing-opt-out/ (the "Do Not Sell or Share My Personal Information" link in the site footer leads here).
2. Enter your email address.
3. Tick "Opt out of sharing my information on the BDEX platform". You can also tick "Show me what information you have on file about me" if you want to see what BDEX holds.
4. Complete the security check if one appears, then submit.
5. BDEX matches on identifiers such as phone, postal address and device IDs as well as email. If you want the opt-out to cover those too, or to ask for deletion, also email privacy@bdex.com or call (917) 410-6616 and say which rights you are using.
