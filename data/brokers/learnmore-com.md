---
id: learnmore-com
name: "LearnMore"
domain: learnmore.com
category: people_search
people_search: true
tier: guided
priority: crucial
method: form
opt_out_url: "https://learnmore.com/opt-out"
opt_out_email: null
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: email_confirm
required_fields: [email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-21 by the daily maintainer from California's data broker registry (LearnMore, LLC; registry rights URL https://learnmore.com/privacy-rights/, contact compliance@learnmore.com). WebFetch and curl got HTTP 403, but a headless browser loaded the pages. learnmore.com is a people-search site: its home page has a name/city/state search, and the privacy-rights page says an opt-out 'will remove your data from our people search results, whether or not you are a member of the website' and can take 5-7 days. That page's 'Exert Right to Opt-out' button goes to https://learnmore.com/opt-out, a 'Suppression Center' for 'people search websites owned by LearnMore.com'. Its first step asks only for an email address and a Terms/Privacy consent checkbox, then sends a verification email with a link to continue. The later steps (presumably finding and choosing your listing) sit behind that email link and could not be seen. The page's stylesheet has CAPTCHA classes for the opt-out flow, so captcha is set to true and tier to guided per the when-in-doubt rule. The privacy-rights page also has separate 'Request a Copy of My Data' and 'Delete My User Data' (account deletion) buttons. Priority is crucial because this is a people-search site. Nothing was submitted; last_verified is null."
---

1. Go to https://learnmore.com/opt-out (the LearnMore Suppression Center).
2. Enter your email address, tick the box agreeing to the Terms of Service and Privacy Policy, and click Continue.
3. Open the verification email LearnMore sends and follow its link.
4. Follow the on-screen steps to find your listing and suppress it. Complete a CAPTCHA if one appears. Repeat for each listing that is you.
5. Allow 5-7 days for the listing to disappear from LearnMore's search results. Search engines may take longer.
