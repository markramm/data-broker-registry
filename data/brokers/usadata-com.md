---
id: usadata-com
name: "USADATA, Inc."
domain: usadata.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://privacy.usadata.com/"
opt_out_email: null
phone: "866-804-6629"
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [full_name, address, email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch on usadata.com/privacy-policy confirms USADATA describes itself as a marketing and data services provider ('a leader of providing marketing and data services'). The site's /ccpa page (fetched) gives two submission channels for California rights requests: email privacy@usadata.com and postal mail to USADATA, Inc., Attn: CCPA/Privacy, 875 3rd AVE STE 402 FL 4, New York, NY 10022. No CAPTCHA is mentioned; the page states the business verifies identity before complying but does not describe a dedicated web form -- email is the plain self-serve channel, so tier is auto. Notably USADATA's own privacy policy directs consumers to also opt out directly with its underlying data providers Acxiom (isapps.acxiom.com/optout/optout.aspx) and Data Axle (data-axle.com/do-not-sell-my-data), since USADATA states it sources from 'a limited set of reputable third-party data sources' -- both are separately listed brokers in this dataset. Marketing-list aggregator rather than a public people-search tool, so people_search is false and priority is high rather than crucial. last_verified left null (page content reconstructed via WebFetch summarization, not manually rendered). Update 2026-12-22 (daily maintainer, page-monitor #462): the /ccpa notice was rewritten ('Last updated December 21, 2026'). Its 'Submitting Consumer Rights Requests' section now names two channels for opt-out, delete and know requests: the online privacy request form at privacy.usadata.com and an automated phone line, (866) 804-6629. It no longer lists privacy@usadata.com or a postal address; yourdata@usadata.com is given for privacy questions and Shine the Light requests. The notice now says USADATA is registered as a data broker in California and Texas, applies a request to data passing through its systems but does not pass it on to its data providers, and points to DROP. privacy.usadata.com was rendered headless (HTTP 200): a form with a request-type dropdown (opt out and delete / opt out / delete / know), then first name, last name, street address, state and ZIP (required), city, email (labelled required, used to find records) and optional phone, plus an authorized-agent checkbox. No CAPTCHA widget or script was seen, so method is form and tier assisted. Nothing was submitted; last_verified stays null."
---

1. Go to USADATA's privacy request form at https://privacy.usadata.com/.
2. Under "What would you like to do", choose "Opt out and delete my information".
3. Enter your first and last name, street address, city, state and ZIP code, and your email address (USADATA uses it to find your records). Phone is optional.
4. Submit the form. USADATA says opt-outs are applied when received and other requests are answered within 45 days, by email.
5. Alternatively, call USADATA's automated privacy line at (866) 804-6629, which is open at any hour.
6. USADATA doesn't pass your request on to the companies it gets data from, so also opt out directly with its national providers, such as Acxiom (its own entry here) and Data Axle (listed here under InfoUSA).
