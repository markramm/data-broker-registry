---
id: bdex-com
name: "BDEX"
domain: bdex.com
category: marketing_data_broker
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://www.bdex.com/privacy-policy/data-sharing-opt-out/"
opt_out_email: "privacy@bdex.com"
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email]
readd_days: null
legal_basis: [ccpa, cpra]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Registered California data broker (CA registry row bdex.com, BDEX, LLC; rights_url https://www.bdex.com/privacy-policy/, contact privacy@bdex.com). BDEX sells a US consumer identity graph ('the US identity layer for brands, agencies and platforms'). The privacy-policy page itself only showed a 'please wait while the policy is loaded' stub (the text is served by a Termageddon embed), but its footer links 'Do Not Sell or Share My Personal Information' to /privacy-policy/data-sharing-opt-out/. Loaded that page in a headless browser on 2026-12-14: a 'Data Sharing Opt Out Form' with a required Email field and two checkboxes, 'Opt out of sharing my information on the BDEX platform' and 'Show me what information you have on file about me'. The form carries a Cloudflare Turnstile response field, so captcha is true and tier guided. The form asks only for email, so it is unclear how BDEX matches records keyed on name/address; that is worth checking by a human. Nothing was submitted. last_verified left null."
---

1. Go to the [BDEX data sharing opt-out form](https://www.bdex.com/privacy-policy/data-sharing-opt-out/).
2. Enter your email address.
3. Tick **Opt out of sharing my information on the BDEX platform**. You can also tick the option to see what BDEX has on file about you.
4. Complete the Cloudflare check if one appears, then submit.
5. The form only asks for an email address. If you want BDEX to also cover records tied to your name, postal address or other emails, write to privacy@bdex.com with that information and ask them to opt you out of sale and sharing.
