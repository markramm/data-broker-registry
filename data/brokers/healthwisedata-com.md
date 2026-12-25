---
id: healthwisedata-com
name: "HealthWise Data, LLC"
domain: healthwisedata.com
category: marketing_data_broker
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://healthwisedata.com/compliance-optout/"
opt_out_email: "privacy@healthwisedata.com"
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: email_confirm
required_fields: [full_name, email, address]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-25 by the daily maintainer from the California data broker registry row for HealthWise Data (rights URL https://www.healthwisedata.com, email privacy@healthwisedata.com). Rendered the home page, privacy policy and 'Your Privacy Choices' page headless (all HTTP 200). HealthWise sells consumer health behavior and lifestyle data: demographics, lifestyle, medication adherence and caregiver insights, and social and behavioral determinants of health. The policy describes data marketing to consumers and 'identity' graphs that link people across channels, so this is consumer data and priority is high. The policy says rights are exercised through the 'Your Privacy Choices' page (footer link, https://healthwisedata.com/compliance-optout/). That page lists the states whose residents have rights, including California. Its form asks for first and last name, email, a postal address (line 1 and 2, city, state, ZIP), a request type (Access, Delete, Correct, Opt Out of Sale/Sharing, Limit Use of Sensitive Information, Appeal, Other), optional details and whether you are an authorized agent. Before you can submit, it requires a Cloudflare Turnstile check and then a code emailed to the address you entered -> captcha true, email_confirm, guided. From the rendered page we couldn't tell which address fields are mandatory, so address is listed to be safe: the form uses it to find your record. privacy@healthwisedata.com is shown in the site footer. Nothing was submitted; last_verified is null."
---

1. Go to https://healthwisedata.com/compliance-optout/ (the "Your Privacy Choices" link in HealthWise Data's footer).
2. Enter your first and last name, your email, and your postal address. HealthWise uses these only to find your record, so use the address marketers mail you at.
3. Under "Request Type," choose "Delete My Data." Submit a second request with "Opt Out of Sale/Sharing" if you also want the sale opt-out recorded separately.
4. Answer "No" to the authorized-agent question if you're filing for yourself.
5. Complete the Cloudflare check, click "Send verification code," then enter the code HealthWise emails you.
6. Click "Submit for Review."
