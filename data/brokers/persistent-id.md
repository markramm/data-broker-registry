---
id: persistent-id
name: "Persistent.id (Command Precision Inc.)"
domain: persistent.id
category: identity_resolution_broker
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://persistent.id/opt-out"
opt_out_email: "privacy@persistent.id"
phone: null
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
notes: "Added 2026-12-10 by the daily maintainer from the California data broker registry (Command Precision Inc. d/b/a Persistent.id; registry email privacy@persistent.id, rights URL persistent.id/privacy-policy). Its products include a 'Persistent ID Graph', shopper audiences and intent signals, and the privacy policy (loaded headless, HTTP 200) says it collects data from public databases, marketing partners and other outside sources, including demographic data such as age, date of birth, gender and marital status. Consumer identity and audience data, not a people-search site, so priority is high. The policy says the easiest way to exercise your rights is https://persistent.id/opt-out, or email privacy@persistent.id. That page ('Your privacy choices') embeds a TrustSuperset request form (dsr.trustsuperset.com) and says a Global Privacy Control signal counts as an opt-out of sale/sharing. The page also has a separate 'talk to an expert' sales form; don't use that one. Rendered the embedded form headless (nothing submitted): required email address and request type (options include 'Right to Opt-out of Sales' and 'Right to Erasure'); optional first and last name, state/region, individual-or-agent and country. The form has a Cloudflare Turnstile response field, but no challenge widget was seen, so captcha is set true and tier guided out of caution. The policy says Persistent.id will verify your identity before acting on a request. How it does that was not seen. last_verified is null."
---

1. Go to https://persistent.id/opt-out ("Your privacy choices"). Use the privacy request form on that page, not the "talk to an expert" sales form. If it doesn't load, use the page's "Open the request form in a new tab" link.
2. Enter your email address; adding your first and last name and state helps them find you.
3. For "Request Type", choose "Right to Opt-out of Sales". Choose "Individual (the data subject)" and your country.
4. Complete the security check if one appears and click "Submit Request".
5. To have your data deleted as well, submit a second request choosing "Right to Erasure".
6. Persistent.id says it will verify your identity before acting, so watch your email for a follow-up. You can also send the same request to privacy@persistent.id.
