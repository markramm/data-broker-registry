---
id: abovedata-io
name: "Above Data, Inc."
domain: abovedata.io
category: adtech_data_broker
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://www.abovedata.io/opt-out"
opt_out_email: "privacy@abovedata.io"
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [full_name, email]
readd_days: null
legal_basis: [ccpa, cpra]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Registered California data broker (CA registry row abovedata.io, rights_url /opt-out/ and /privacy-policy/). Above Data markets a 'signal layer' / signal network of data for ad targeting. Loaded https://www.abovedata.io/opt-out/ in a headless browser on 2026-11-18. It redirected to /opt-out, a 'Data Subject & Opt Out Request Form' with required first name, last name and email; optional company and country; and checkboxes for Opt Out of Targeted Advertising, Access, Deletion and Correction. The page says Above Data will verify identity from what you provide and respond within 30 days. The form loads Google reCAPTCHA Enterprise ('Protected by reCAPTCHA' badge, invisible mode). No challenge was shown on load, but one can appear on submit, so captcha is set to true and tier guided per the 'when in doubt, guided' rule. The page also gives privacy@abovedata.io. Nothing was submitted. last_verified left null. Re-checked 2026-12-31 after the page monitor flagged a change (#508): the page is now titled 'Do Not Sell or Share My Personal Information', the opt-out checkbox is renamed 'Do not sell or share my personal information' (noted as including targeted-advertising opt-out), and the page now says Above Data does not verify identity for opt-outs (it may for other requests) and will respond within the time the law requires instead of 30 days. The fields (first name, last name, email, optional company, country) and the reCAPTCHA badge are unchanged. The page also adds a Texas data broker notice and names privacy@abovedata.io for appeals and authorized-agent requests. Fetched the live page with WebFetch; nothing was submitted. last_verified left null."
---

1. Go to the [Above Data opt-out request form](https://www.abovedata.io/opt-out).
2. Enter your first name, last name, email address and country. Company is optional.
3. Tick **Do not sell or share my personal information** (this also covers targeted advertising), and also **Request deletion of information about me** if you want your data removed.
4. Submit the form. It is protected by reCAPTCHA, so you may be asked to solve a challenge.
5. Above Data says it does not verify your identity for an opt-out (it may for deletion or access requests) and will respond within the time the law requires. If you can't get through the form, email privacy@abovedata.io with the same request.
