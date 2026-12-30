---
id: skydeo-com
name: Skydeo
domain: skydeo.com
category: adtech_audience_data
people_search: false
tier: assisted
priority: standard
method: form
opt_out_url: "https://skydeo.com/do-not-sell-my-personal-information/"
opt_out_email: "privacy@skydeo.com"
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch on skydeo.com/privacy-policy confirmed Skydeo is a mobile-audience-data company that collects device/location data via SDKs and resells targeted audience segments to advertisers/publishers; the policy states 'Skydeo is a registered data broker with the State of California.' Opt-out channels: a dedicated CCPA opt-out portal at skydeo.com/privacy-policy/opt-out/, email privacy@skydeo.com, a contact form at skydeo.com/contact, plus standard DAA AppChoices / device-level 'Limit Ad Tracking' / aboutads.info routes for interest-based-ad opt-out specifically. No CAPTCHA or ID mentioned in fetched text. Standard priority: mobile adtech audience broker, not a people-search/address product. Updated 2026-12-21 by the daily maintainer after page-monitor #44: the old portal URL skydeo.com/privacy-policy/opt-out/ now returns HTTP 404 (Page Not Found), although the privacy policy still links to it for authorized agents. WebFetch of skydeo.com/do-not-sell-my-personal-information/ (titled 'Do Not Sell My Personal Information - Skydeo', the site footer's 'CCPA' link) says to submit an opt-out request by entering your information on that page, but the form is script-injected and its fields and any CAPTCHA could not be seen; curl gets a Cloudflare challenge. skydeo.com/opt-out/ ('Opt-Out - Skydeo') asks you to use Contact Us and include your mobile advertising ID; skydeo.com/contact is a plain form (full name, email, company, message) with no CAPTCHA visible to WebFetch. privacy@skydeo.com is still listed in the privacy policy. A human should check what the Do Not Sell form asks for and whether it shows a CAPTCHA. Nothing was submitted."
---

1. Go to https://skydeo.com/do-not-sell-my-personal-information/ and fill in the opt-out request form there. If it asks for a CAPTCHA, complete it, then submit.
2. If the form doesn't load or doesn't work, email privacy@skydeo.com (or use the form at https://skydeo.com/contact) and ask Skydeo to opt you out of the sale of your personal information and delete it under the CCPA.
3. To have Skydeo remove your mobile advertising ID, follow https://skydeo.com/opt-out/: send a message through Contact Us that includes your device's advertising ID.
4. To stop interest-based mobile advertising more broadly, install the DAA's AppChoices app or turn on "Limit Ad Tracking" / "Delete advertising ID" in your device settings.
5. Watch for an email from Skydeo asking you to confirm the request.
