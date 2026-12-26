---
id: networx-com
name: "Networx"
domain: networx.com
category: lead_generation
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://www.networx.com/do-not-sell"
opt_out_email: "privacy@networx.com"
phone: "(888) 612-8043"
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
notes: "Authored 2026-11-17 by the daily maintainer from California's data broker registry (Networx Systems Inc.; registry rights URL https://www.networx.com/privacy, email privacy@networx.com). Networx runs a home-improvement marketplace that matches homeowners with contractors; the privacy policy (fetched, HTTP 200) says it collects homeowners' name, email, phone, location and project details, and links 'Do Not Sell My Personal Info' to https://www.networx.com/do-not-sell. That page (rendered headless, HTTP 200) is a 'Privacy Rights Request Form' with five radio choices (opt out of sale/sharing, limit sensitive data, delete, access, correct), then Name and Email fields and a Submit button. No CAPTCHA widget or reCAPTCHA/hCaptcha script was found, so captcha is false and the tier is assisted. The same page offers email to privacy@networx.com and phone (888) 612-8043 as alternatives, and says Networx may contact you if it needs more information. Nothing was submitted; last_verified is null. Updated 2026-12-07 by the daily maintainer after page-monitor #334: the form was redesigned. Fetching https://www.networx.com/do-not-sell (curl, HTTP 200) showed the same five radio choices, but the Name input is now labelled 'Name (optional)', Email is the only required field (aria-required), the earlier 'More Info' box is gone, and the button reads 'Send'. Still no CAPTCHA script, so required_fields is now [email] and the tier stays assisted. WebFetch got HTTP 403 on the same URL. Nothing was submitted; last_verified stays null."
---

1. Go to https://www.networx.com/do-not-sell (the "Do Not Sell My Personal Info" link in Networx's site footer).
2. Choose "Opt-out of having your information sold to or shared with third parties". If you also want your records erased, send a second request with "Request that we delete your data".
3. Enter the email address you used when you asked Networx for contractor quotes. The Name field is optional, but filling it in helps Networx find your records. Click "Send".
4. Networx says it may contact you at that email if it needs more information to process the request, so watch your inbox.
5. If the form doesn't work, email privacy@networx.com asking Networx to stop selling or sharing your personal information, or call (888) 612-8043.
