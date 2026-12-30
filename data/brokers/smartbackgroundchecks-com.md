---
id: smartbackgroundchecks-com
name: SmartBackgroundChecks
domain: smartbackgroundchecks.com
category: people_search
people_search: true
tier: guided
priority: crucial
method: form
opt_out_url: "https://www.smartbackgroundchecks.com/remove"
opt_out_email: null
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: email_confirm
required_fields: [email, full_name, address]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: badbool
notes: "Direct WebFetch of smartbackgroundchecks.com/optout returned HTTP 403 (bot-blocked) in this session. Cross-checked against multiple independent 2026 guides (OneRep, Optery, NewReputation, Incogni, mePrism, Clearnym, CrabClear) that consistently describe: enter email, agree to terms, solve CAPTCHA to start; then search by name+city+state to find your record; open it and click a removal button; then confirm via emailed link, with removal completing within about 72 hours. Several guides note SmartBackgroundChecks shares backend data with PeopleFinders, so opting out here may also clear a related PeopleFinders listing -- worth checking separately since that's a distinct site with its own opt-out. CAPTCHA-gated multi-step flow -> guided tier. 2026-12-11 maintainer update (Fixes #372): the page monitor's 2026-12-11 snapshot and a live fetch the same day (HTTP 200; /optout now redirects to /remove) show a different flow from the one above. Step one is a short form: first and last name (middle optional), the subject's email, an 'I authorize...' consent checkbox and a Cloudflare Turnstile 'security check'. Authorized agents give their own name and email too. SmartBackgroundChecks then emails a link to the actual opt-out form. The link must be used within 24 hours. That form asks for details that should match the record you want removed. Its fields weren't visible without the emailed link, so 'address' in required_fields is inferred from that wording and the earlier name+city/state search. listing_url was dropped because the page no longer mentions a profile URL or a removal button. After submitting you get a confirmation page and email, and the page says to allow 3 days for removal. The page now opens with 'Depending on your state of residence and applicable law, you may have the right to opt-out', so whether requests from every state are honored is unclear (see #340 for the same question on related sites). Nothing was submitted; last_verified stays null."
---

1. Go to the [SmartBackgroundChecks opt-out page](https://www.smartbackgroundchecks.com/remove) (the old /optout address redirects there).
2. Choose "The subject of the request", then enter your first and last name and an email address you can check.
3. Tick the authorization box, complete the security check, and submit.
4. Open the link SmartBackgroundChecks emails you within 24 hours. If it expires, request a new one.
5. On the opt-out form, enter your details exactly as they appear on the record you want removed. Missing or inaccurate details can make the removal fail.
6. You'll see a confirmation page and get a confirmation email. Allow about 3 days, then search the site again to make sure the record is gone.
7. SmartBackgroundChecks shares data with the related broker PeopleFinders. Once this listing clears, check PeopleFinders separately in case a linked listing remains.
