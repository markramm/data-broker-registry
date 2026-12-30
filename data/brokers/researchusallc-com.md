---
id: researchusallc-com
name: "ResearchUSA (now DatabaseUSA)"
domain: researchusallc.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://privacycompliance.biz/?page_id=974"
opt_out_email: null
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
required_fields: [full_name, email]
readd_days: null
legal_basis: [ccpa, cpra, vcdpa, cdpa, gdpr]
last_verified: null
source: "dbw+tcp-research"
notes: "Curled researchusallc.com directly: page title is 'ResearchUSA is now DatabaseUSA' and the page body is a JS redirect to databaseusa.com/index.php/researchusa/, confirming ResearchUSA (the entity behind researchusallc.com) has been folded into DatabaseUSA, a B2B/consumer marketing-data broker. DatabaseUSA runs a state-by-state privacy-rights hub at privacycompliance.biz. Updated 2026-12-05 by the daily maintainer (page-monitor #307/#315 on the sibling DatabaseUSA and Infofree entries): the general page https://privacycompliance.biz/other-dbusa/ now returns HTTP 404. Updated 2026-12-06 by the daily maintainer (page-monitor #325): the old opt_out_url, ccpa-optout.com/databaseusa-ccpa/, has been unreachable to the page monitor for 3 runs in a row, and from the maintainer's network a TLS fetch is reset by the server and plain HTTP returns 503. The 'CCPA/CPRA Privacy Policy' links on databaseusa.com/index.php/researchusa/ now point to privacycompliance.biz/databaseusa-ccpa/ and similar paths, which return HTTP 404. The hub home page (https://privacycompliance.biz/, HTTP 200) links 'California – Researchusallc' (https://privacycompliance.biz/?page_id=974, HTTP 200, title 'ccpa opt-out | ResearchUSAllc.com'), a ResearchUSAllc CCPA/CPRA request page whose Contact Form 7 form asks for email, full name and state; it also links Researchusallc pages for Colorado, Connecticut, Delaware, Indiana, Iowa, Kentucky, Maryland, Minnesota and other states. opt_out_url now points to the California page. Its reCAPTCHA is v3 (cf7sr-v3 token, api.js?render=), which runs invisibly, so captcha is now false, matching the DatabaseUSA entry. Nothing was submitted; last_verified null."
---

1. Note that researchusallc.com is a legacy/rebranded domain -- it now redirects to DatabaseUSA.com, and opt-outs are processed through DatabaseUSA's privacy-compliance hub at privacycompliance.biz, not on researchusallc.com itself.
2. If you are a California resident, go to the "California – Researchusallc" page at https://privacycompliance.biz/?page_id=974.
3. If you live in a different state, open [DatabaseUSA's privacy compliance hub](https://privacycompliance.biz/) and pick the "<your state> – Researchusallc" page from the menu. If your state isn't listed, use the form on the hub's home page. (The old ccpa-optout.com page and the general "Remove My Name/Opt-Out" page at privacycompliance.biz/other-dbusa/ no longer load.)
4. Fill in your email address, full name and state.
5. Submit the request. DatabaseUSA may follow up by email to verify your identity before removing your information from marketing data files.
6. Re-check periodically, since marketing data brokers regularly re-license and re-append consumer data from third-party sources.
