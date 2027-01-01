---
id: n-focus-com
name: NFocus Consulting, Inc.
domain: n-focus.com
category: marketing_data_broker
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://www.n-focus.com/consumer-privacy-request/"
opt_out_email: null
phone: "800-675-5809"
captcha: false
id_required: false
phone_required: false
charges_fee: false
required_fields: [full_name, address, email]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+tcp-research"
notes: "NFocus Consulting is a marketing data/list-services company (data, demographics, and mapping products for direct-mail and marketing campaigns), not a background-check or people-search service -- so people_search is false and priority is high (real working opt-out, B2B data broker) rather than crucial. WebFetch confirmed a dedicated CCPA opt-out page at n-focus.com/do-not-sell-or-share-my-personal-information/: a web form requiring first/last name, mailing address, email, phone, preferred contact method, and a certification checkbox (with a note that NFocus may call/email to verify identity). No CAPTCHA was found on this form. The company's own site states 'The entity maintaining this website is a data broker under Texas law.' No dedicated opt-out email (e.g. consumer@n-focus.com from the legacy CSV) was found on the page -- the only channels are the web form, phone (800-675-5809), and a general contact form -- so opt_out_email is left null and method is form (no CAPTCHA/ID -> tier assisted). last_verified left null since this is a single WebFetch render, not human-confirmed. Updated 2027-01-01 by the daily maintainer after page-monitor #130 reported the old opt-out URL (/do-not-sell-or-share-my-personal-information/) now returns HTTP 404. The n-focus.com homepage now links to https://www.n-focus.com/consumer-privacy-request/ (HTTP 200, 'Consumer Privacy Request'), one form covering opt-out of sale/sharing, limit use of sensitive data, delete, know and correct. It requires first/last name, mailing address and email; phone is optional; it asks whether you are an authorized agent and has a certification checkbox. The old 'preferred contact method' field is gone. Its only CAPTCHA is an invisible reCAPTCHA v3 (ginput_recaptchav3) with no visible challenge, so captcha stays false. The page lists consumer@n-focus.com only for authorized agents sending more than 99 requests, so opt_out_email stays null. Fetched with curl; nothing was submitted; last_verified null."
---

1. Go to the [NFocus Consumer Privacy Request page](https://www.n-focus.com/consumer-privacy-request/).
2. Fill in your first and last name, mailing address (street, city, state, ZIP) and email address. Phone is optional.
3. Under "Consumer Privacy Request Options", tick "Request to Opt out of the sale or sharing of my personal information". You can also tick "Request to Delete any personal information about me".
4. Answer "No" to the authorized-agent question (unless you are filing for someone else), and tick the certification box.
5. Submit the form. NFocus says it may email you to verify your identity before processing the request.
6. If you prefer not to use the web form, you can instead call NFocus at 800-675-5809.
