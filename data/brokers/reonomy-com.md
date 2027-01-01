---
id: reonomy-com
name: "Reonomy"
domain: reonomy.com
category: commercial_real_estate_data
people_search: false
tier: auto
priority: standard
method: email
opt_out_url: "https://www.reonomy.com/legal/california-resident-privacy-notice/"
opt_out_email: "privacy@reonomy.com"
phone: "800-608-0496"
captcha: false
id_required: false
phone_required: false
charges_fee: false
required_fields: [full_name, email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+ca-registry+tcp-research"
notes: "Fetched reonomy.com and reonomy.com/legal/privacy-policy/. Reonomy is a commercial real-estate data platform (property ownership records, LLC/holding-company structures, business decision-maker contacts) for CRE professionals, not a consumer people-search site. Its own privacy policy's CCPA disclosure table marks 'identifiers,' 'commercial information,' and 'professional data' as having been sold in the past 12 months, and directs consumers to a separate 'Location-Based Rights Notice' for the actual opt-out mechanism -- that notice page was not located at a stable URL during this session (searches for /legal/privacy-policy/ and /privacy-policy/ returned inconsistent results), so opt_out_url is a verify-placeholder and last_verified is null. The policy does give a working contact address (support@reonomy.com) for rights requests, which is what this entry uses as the actionable channel meanwhile. Standard priority: B2B commercial-property data, not personal address/identity resale to the public, despite the technical 'sale of identifiers' disclosure. Updated 2027-01-01 by the daily maintainer: California's data broker registry (row added 2026-12-31, Scryer, Inc. dba Reonomy) lists https://www.reonomy.com/legal/california-resident-privacy-notice/ and privacy@reonomy.com. Fetched that page (HTTP 200, 'Location Based Rights - CCPA | Reonomy'): it is the Location-Based Rights Notice the earlier pass could not find, so it replaces the placeholder opt_out_url. Its 'Submit requests' section offers a Privacy Web Form (a OneTrust form), a phone line (+1 800 608 0496) and email to privacy@reonomy.com, so opt_out_email moves from support@ to privacy@. The notice says no identity verification is needed to opt out of sale or sharing, and that GPC signals are honored. A headless render of the OneTrust form showed requester type (California Consumer / Authorized Agent), right (Access / Delete / Do Not Sell), delivery method, and required first/last name, address, city, state, ZIP, phone, email and request details, plus a hidden BotDetect CAPTCHA field; the form is limited to California residents, so the email route stays the primary channel (tier auto, captcha false). Nothing was submitted; last_verified null."
---

1. Email privacy@reonomy.com and ask Reonomy to stop selling or sharing your personal information (you can also ask it to delete your information). Reonomy's notice says it does not need to verify your identity for an opt-out of sale or sharing.
2. Include your full name and the email address(es) and contact details you believe Reonomy holds (for example as a property owner, LLC member, or business contact in its commercial real-estate data).
3. California residents can use the "Privacy Web Form" linked from https://www.reonomy.com/legal/california-resident-privacy-notice/ instead, or call 800-608-0496.
4. Requests to access, delete or correct data may need more verification. Reonomy says it confirms receipt within 10 business days and responds within 45 days.
5. Reonomy also honors Global Privacy Control (GPC) browser signals as an opt-out of sale or sharing.
