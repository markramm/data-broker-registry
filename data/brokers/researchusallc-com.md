---
id: researchusallc-com
name: "ResearchUSA (now DatabaseUSA)"
domain: researchusallc.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://ccpa-optout.com/databaseusa-ccpa/"
opt_out_email: null
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
required_fields: [full_name, email]
readd_days: null
legal_basis: [ccpa, cpra, vcdpa, cdpa, gdpr]
last_verified: null
source: "dbw+tcp-research"
notes: "Curled researchusallc.com directly: page title is 'ResearchUSA is now DatabaseUSA' and the page body is a JS redirect to databaseusa.com/index.php/researchusa/, confirming ResearchUSA (the entity behind researchusallc.com) has been folded into DatabaseUSA, a B2B/consumer marketing-data broker. DatabaseUSA's site links to a dedicated state-by-state privacy-rights portal at privacycompliance.biz, including a California/CCPA opt-out page that resolves to ccpa-optout.com/databaseusa-ccpa/ -- fetched that page directly and found a Contact Form 7 web form (with reCAPTCHA field present in the HTML) requiring only full name and email, plus a general 'Remove My Name/Opt-Out' path at privacycompliance.biz/other-dbusa/ for residents of states without a specific statute page. No ID or phone required. Tier assisted (simple form, CAPTCHA-gated) rather than guided since fields are minimal. Updated 2026-12-05 by the daily maintainer (see page-monitor #307/#315 on the sibling DatabaseUSA and Infofree entries): the general page https://privacycompliance.biz/other-dbusa/ that step 3 linked now returns HTTP 404, so step 3 points to the hub's state pages instead. 'California – Researchusallc' (https://privacycompliance.biz/?page_id=974, HTTP 200, title 'ccpa opt-out | ResearchUSAllc.com') is a ResearchUSAllc CCPA/CPRA request page with an email / full name form. ccpa-optout.com, the opt_out_url, could not be reached from the maintainer's network today (connection dropped twice), and the page monitor has also missed it twice, so it is unconfirmed rather than known broken and was left unchanged. Nothing was submitted; last_verified null."
---

1. Note that researchusallc.com is a legacy/rebranded domain -- it now redirects to DatabaseUSA.com, and opt-outs are processed through DatabaseUSA's privacy-compliance portal, not on researchusallc.com itself.
2. If you are a California resident, go to the [DatabaseUSA CCPA opt-out page](https://ccpa-optout.com/databaseusa-ccpa/).
3. If you live in a different state, use the corresponding state-specific page linked from [DatabaseUSA's privacy compliance hub](https://privacycompliance.biz/), such as "California – Researchusallc" (https://privacycompliance.biz/?page_id=974). If your state isn't listed, use the form on the hub's home page. (The general "Remove My Name/Opt-Out" page at privacycompliance.biz/other-dbusa/ now shows "404 Not Found".)
4. Fill in your full name and email address in the form and complete the reCAPTCHA verification.
5. Submit the request. DatabaseUSA may follow up by email to verify your identity before removing your information from marketing data files.
6. Re-check periodically, since marketing data brokers regularly re-license and re-append consumer data from third-party sources.
