---
id: penlink-com
name: "Penlink"
domain: penlink.com
category: location_data_broker
people_search: false
tier: auto
priority: high
method: email
opt_out_url: "https://privacy.penlink.com/"
opt_out_email: "privacy@penlink.com"
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: identity_check
required_fields: [full_name, email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-23 by the daily maintainer from the California data broker registry row for Pen-Link, Ltd. (rights URL https://www.penlink.com/privacy-policy/, contact privacy@penlink.com). A headless render of the privacy notice (HTTP 200, 'Last updated: January 26th, 2026') says Penlink makes third-party and combined data available to its customers (law enforcement, government, defense, enterprise) as part of its platforms. That data can include name, email, phone, address, approximate date of birth, education and employment, social-media profile content, and 'historical information about the precise geolocation of your device'. The notice treats that as a possible 'sale' or 'sharing' and offers an opt-out from disclosure to customers and a way to limit use of sensitive PI. To exercise rights it says to use 'this form' (https://www.penlink.com/your-privacy-choices/#privacy-rights-request) or email privacy@penlink.com. Verification may involve your name and email, or your IMEI or other device ID. The your-privacy-choices page (HTTP 200) explains the three opt-outs, but its embedded request form didn't render for the headless browser. Its 'View Our Privacy Request Center' link goes to https://privacy.penlink.com/, a DataGrail request center (HTTP 200) with country/state pickers and Access, Access Categories, Deletion and Opt Out request buttons. I didn't open the individual request forms, so their fields and any CAPTCHA are unchecked. The email route is plain, so tier auto with method email. Priority high: the data includes historical device geolocation and is sold to law enforcement. Nothing was submitted; last_verified null."
---

1. Email privacy@penlink.com from the address you want them to reply to.
2. Say you are opting out of Penlink disclosing your personal information to its customers (the CCPA "sale/sharing" opt-out), asking it to limit use of your sensitive personal information including precise geolocation, and asking it to delete what it holds. Give your full name and state of residence.
3. To help them match location data, include your phone's mobile advertising ID (Android: Settings > Google > Ads; on iPhone use a third-party app). Penlink says it may verify you by name and email or by a device ID.
4. Or go to https://privacy.penlink.com/, pick your country and state, and start an "Opt Out Request" and then a "Deletion Request".
5. Answer any verification email Penlink sends.
