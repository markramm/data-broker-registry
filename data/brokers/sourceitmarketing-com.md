---
id: sourceitmarketing-com
name: SOURCEit Marketing
domain: sourceitmarketing.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: standard
method: form
opt_out_url: "https://sourceitmarketing.com/privacy/"
opt_out_email: null
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
required_fields: [email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch confirmed sourceitmarketing.com (redirects at the bare domain to sourceit.co, a SaaS portfolio site for sales/marketing tools) has a distinct 'Do Not Sell My Personal Information' page at sourceitmarketing.com/privacy/ with a working self-serve mechanism: a 'Check/Manage/Delete your Data Record' form that takes an email address, checks it against their database, and emails a link to view/remove the record; a secondary manual-request form is also offered with fields for contact email, the email address(es) to investigate/remove, a subject dropdown including 'Opt out of sale or sharing of personal information', and a California-residency checkbox. No CAPTCHA or ID requirement was described for the self-serve check form. No dedicated opt-out phone or email address was found on the page itself, so opt_out_email is left null and method is form. Did not render the live page directly (relied on fetch-tool summary), so last_verified left null. Maintainer update 2026-12-03 (refs #45): a plain fetch of https://sourceitmarketing.com/privacy/ (HTTP 200) shows two forms. The self-serve 'Check/Manage/Delete your Data Record' form (posts to index.php?action=checkemail; fields: email and a California checkbox) has no CAPTCHA. The manual 'Contact Us' request form below it (index.php?action=contact) carries a visible hCaptcha widget (div.h-captcha with a sitekey). captcha stays false because the main route (steps 2-3) has none; step 4 now says the fallback has a CAPTCHA. This is why the page monitor keeps reporting 'page loads a CAPTCHA but entry says captcha: false'. Nothing was submitted."
---

1. Go to the "Do Not Sell My Personal Information" page at https://sourceitmarketing.com/privacy/.
2. Use the "Check/Manage/Delete your Data Record" tool: enter your email address to check whether SOURCEit has a record on you.
3. If a record is found, you'll receive an email with a link to view and remove your data -- follow that link to complete the deletion.
4. If you'd rather not use the instant-check tool, use the manual request form instead: enter your contact email, the email address(es) you want investigated or removed, select "Opt out of sale or sharing of personal information" from the subject dropdown, check the California-residency box if applicable, and add any details in the comments field. This form has a CAPTCHA (hCaptcha) you'll need to solve.
5. Submit the manual request and allow time for SOURCEit to process it, since the page notes this path is a manual review rather than an instant removal.
