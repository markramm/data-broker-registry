---
id: heartbeat-ai
name: Heartbeat.ai
domain: heartbeat.ai
category: recruiting_data
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://heartbeat.ai/optout"
opt_out_email: "contact@heartbeat.ai"
phone: "855-512-9715"
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [full_name, email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-04 by the daily maintainer from California's data broker registry (row heartbeat.ai, Heartbeat.AI Inc; rights_url lists https://heartbeat.ai/policy, /policy-ccpa and /optout). Heartbeat sells a recruiting search tool built on profiles of healthcare and medical professionals: name, employer and job title, email addresses, direct and mobile phone numbers, and social profile links ('Free sample of verified cells'). Priority is high: B2B recruiting data, but about individual clinicians and including personal cell numbers. A plain fetch of https://heartbeat.ai/optout (HTTP 200, title 'Privacy Request and Opt-Out') shows a 'Do Not Sell or Share My Personal Information' form. First name, last name and email are required. Phone, address, city, country, ZIP and LinkedIn/Facebook/Twitter URLs are optional. The page says the form suppresses matched information from Heartbeat products within 7 business days. Rendered, the page loads reCAPTCHA v3 (api.js?render=<sitekey>, only the corner badge shows), which runs invisibly, so captcha is false. The CCPA supplement (https://heartbeat.ai/policy-ccpa, HTTP 200) points to this form for opting out of sale. For access or deletion it says to email contact@heartbeat.ai or call toll free +1 (855) 512-9715. For people who aren't Heartbeat users, it verifies a request by asking for two pieces of information already in your profile, such as email address or phone number. Nothing was submitted; last_verified is null."
---

1. Go to https://heartbeat.ai/optout.
2. Enter your first name, last name and email. Add the phone number and, if you have one, the LinkedIn URL you use professionally. These help Heartbeat find your profile; the policy says it matches requests on information it already holds.
3. Click "Remove". Heartbeat says suppression takes up to 7 business days.
4. To have your data deleted as well (not just suppressed), email contact@heartbeat.ai or call 855-512-9715 and ask for deletion under the CCPA. Expect to confirm two details from your profile, such as your email and phone number.
