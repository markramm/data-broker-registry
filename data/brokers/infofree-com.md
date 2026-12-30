---
id: infofree-com
name: "Infofree.com"
domain: infofree.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: standard
method: form
opt_out_url: "https://privacycompliance.biz/"
opt_out_email: null
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
required_fields: [full_name, email, other]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch on infofree.com confirmed it sells access to consumer and business contact databases (advertised '245 Million Consumers', '50 Million Executives with Email', '22 Million Businesses') for sales-lead generation -- a genuine marketing data broker. Legacy CSV email (bob@infofree.com) looks like a personal/sales contact rather than a privacy channel, so not used as opt_out_email. The site's own footer 'Remove My Name/Opt-Out' link points to a shared multi-brand opt-out portal (privacycompliance.biz/other-dbusa/) covering Infofree and its sibling DatabaseUSA-family brands (AtoZdatabases, Salesflower, ResearchUSA, HDML). WebFetch on that portal confirmed a form requiring only email, full name, and state (a state field, mapped here to 'other' in required_fields), no CAPTCHA visible in the fetched content, and no login. Business/consumer contact list broker rather than a people-search product built around lookups, so priority standard. Updated 2026-12-05 by the daily maintainer after page-monitor #315: https://privacycompliance.biz/other-dbusa/ now returns HTTP 404 (plain fetch), although infofree.com's footer still links to it. The site root, https://privacycompliance.biz/ (HTTP 200), is now the portal's landing page: a menu of state- and brand-specific request pages plus a DatabaseUSA request form. The Infofree California page, 'California – Infofree' (https://privacycompliance.biz/?page_id=764, HTTP 200), is a CCPA/CPRA request page for Infofree.com with the same email / full name / state form and an invisible reCAPTCHA v3 (render=<sitekey>, no checkbox), so captcha stays false. The menu also lists Infofree pages for Colorado, Connecticut, Delaware, Indiana, Iowa, Kentucky, Maryland, Minnesota and other states. Nothing was submitted; last_verified null."
---

1. Go to the [DatabaseUSA-family privacy portal](https://privacycompliance.biz/). (The "Remove My Name/Opt-Out" link in infofree.com's footer points to an older address on this site that now shows "404 Not Found".)
2. In the menu, open the Infofree page for your state, such as "California – Infofree" (https://privacycompliance.biz/?page_id=764). If your state has no Infofree page, use the form on the portal's home page.
3. Enter your email address, full name, and state, then submit the request to opt out of the sale or sharing of your information and delete it.
4. No account, login, or CAPTCHA was found on the fetched form. Since this portal also covers sibling brands (AtoZdatabases, Salesflower, ResearchUSA, HDML), consider submitting once per brand if you want full coverage.
