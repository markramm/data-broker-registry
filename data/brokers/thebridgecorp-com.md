---
id: thebridgecorp-com
name: BRIDGE
domain: thebridgecorp.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: high
method: portal
opt_out_url: "https://privacy.thebridgecorp.com/"
opt_out_email: null
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
required_fields: [email]
readd_days: null
legal_basis: [ccpa, gdpr]
last_verified: null
source: "dbw+tcp-research"
notes: "BRIDGE (thebridgecorp.com) is a people-based marketing/audience-matching data broker; its own site footer states it is 'a registered data broker in California, Oregon, Texas, and Vermont' and describes a database of '250 million verified humans' matched across offline and digital identifiers -- a real, high-impact broker, though not a public-facing individual people-search/lookup tool. WebFetch on https://thebridgecorp.com/opt-out/ rendered a real 'Do Not Sell or Share My Personal Information' form: fields are state of residency (CA resident / non-CA resident dropdown), email address, advertising ID (appears optional), request type (Request Information / Delete My Record / Opt Out), an attestation checkbox, and full name -- no CAPTCHA and no physical address required. Company also states it honors Global Privacy Control signals. Classified assisted tier given the confirmed no-CAPTCHA/no-ID form; high priority given the scale of the identity-matching database, though not people_search since it isn't a consumer-facing lookup product. last_verified left null since this was model-summarized page content, not a rendering I visually confirmed myself. Updated 2026-12-10 by the daily maintainer after page-monitor #365: https://thebridgecorp.com/opt-out/ now redirects to BRIDGE's own DataGrail 'Privacy Request Center' at https://privacy.thebridgecorp.com/, so the form described above is gone. Rendered headless (nothing submitted): the center asks for country and state of residence (pre-filled to United States / Alabama), then offers four request types: Update Inaccuracies, Access and Transfer, Deletion, and Opt Out ('opt-out of the sale and/or sharing of your personal information'). The Opt Out form (privacy.thebridgecorp.com/form/opt_out) asks whether you are the person or an authorized agent and for your email. First and last name, address, zip, phone, up to three advertising IDs and comments are all marked optional. No CAPTCHA was visible on the form page; the 'Review Request' step and anything after it, such as an email confirmation, were not seen. Tier stays assisted. last_verified left null."
---

1. Go to BRIDGE's Privacy Request Center at https://privacy.thebridgecorp.com/ (the old thebridgecorp.com/opt-out/ link now redirects here).
2. Set your country and state of residence; the page fills in United States and a default state, so change the state to yours.
3. Click "Start Opt Out Request".
4. Choose "Myself" and enter your email address. Name, address, zip, phone and advertising IDs are optional, but adding your name and your phone's advertising ID (IDFA/AAID) can help BRIDGE match your record.
5. Click "Review Request", check the details, and submit. Watch your inbox in case BRIDGE sends a confirmation link.
6. For a fuller removal, go back to the Privacy Request Center and also submit a "Deletion Request". BRIDGE also says it honors Global Privacy Control (GPC) browser signals.
