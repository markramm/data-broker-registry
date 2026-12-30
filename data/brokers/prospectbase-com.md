---
id: prospectbase-com
name: "ProspectBase (ProspectBase UK Limited)"
domain: prospectbase.com
category: b2b_contact_data
people_search: false
tier: guided
priority: standard
method: form
opt_out_url: "https://www.prospectbase.com/opt-out"
opt_out_email: "privacy@prospectbase.com"
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [full_name, email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-28 by the daily maintainer from the California data broker registry row for ProspectBase UK Limited (rights URLs https://www.prospectbase.com and https://www.prospectbase.com/ccpa, email privacy@prospectbase.com). ProspectBase sells B2B lead generation (content syndication, display/audio/CTV/social advertising, email marketing) to business contacts. Both of its forms say it holds only business email addresses, not personal ones, so priority standard. Rendered https://www.prospectbase.com/ccpa headless (HTTP 200): a 'Do not sell or share my personal information' form for California residents with required First name, Surname and Business Email, an optional phone number, a required checkbox confirming you are a California resident, and a Google reCAPTCHA -> captcha true, guided. It says submitting opts you out and has your details removed from its databases. It links residents of other states to https://www.prospectbase.com/opt-out, which was also rendered headless (HTTP 200): the same fields plus optional Company, a required Country (and a State list), a required 'information is true' checkbox and the same reCAPTCHA; it says the request removes you from the database. The general form works for everyone, so it is opt_out_url. Neither page mentions a confirmation email, so verification is left null. Nothing was submitted. last_verified left null."
---

1. Go to https://www.prospectbase.com/opt-out (California residents can use https://www.prospectbase.com/ccpa instead; it asks the same things).
2. Enter your first name, surname and business email address. ProspectBase says it holds only business emails, so a personal address won't match. Phone and company are optional.
3. Choose your country (and state, if in the US).
4. Tick the box confirming the information is true, complete the reCAPTCHA and submit.
5. If you have worked at more than one company, submit a request for each business email.
6. For questions or if the form fails, email privacy@prospectbase.com with your name, business email and a request to opt out and be removed from their database.
