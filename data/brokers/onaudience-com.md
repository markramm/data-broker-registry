---
id: onaudience-com
name: "OnAudience"
domain: onaudience.com
category: advertising_adtech
people_search: false
tier: auto
priority: standard
method: email
opt_out_url: "https://onaudience.com/do-not-sell-data/"
opt_out_email: "privacy@privacy.onaudience.com"
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [other]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Listed in the California data broker registry (ONAUDIENCE LTD, privacy@onaudience.com). Fetched the rights URL onaudience.com/do-not-sell-my-personal-info/ on 2026-11-21 (HTTP 200). It says California residents can stop OnAudience selling their personal information, either with its 'opt-out automatic tools' or by contacting its data protection officer at privacy@onaudience.com. It needs your Advertising Identifier, and says it holds no names, emails, addresses or phone numbers and can't find you by them. The footer's 'Opt-out' page (onaudience.com/opt-out/), rendered in a headless browser on 2026-11-21 without submitting anything, offers three options: opt out of OnAudience products by email (an email field), opt out of its third-party cookie, and opt out of its Mobile ID (device type plus device ID). Those forms load a reCAPTCHA. The email route to privacy@onaudience.com has no CAPTCHA, so method is email and tier auto, and captcha refers to that route. required_fields is 'other' for the advertising ID. Ad-tech audience data, so priority standard. Not walked through by a human: last_verified null. Updated 2026-12-05 by the daily maintainer after page-monitor #316: /do-not-sell-my-personal-info/ now returns HTTP 404 ('Strona nie została znaleziona'), and /opt-out/ redirects to /opt-out-confirmation/. The privacy policy (https://onaudience.com/privacy-policy/) now links https://onaudience.com/do-not-sell-data/ (HTTP 200, 'Your Privacy Rights (CCPA, GDPR & Applicable Laws)'). That page has one multi-step request form: choose opt out / access / delete / correct, then Cookie, Mobile Advertising ID (AdID or IDFA) or Email, then a region (California, Europe, rest of world). The email option hashes your address and sends a confirmation email you must click. The form loads reCAPTCHA Enterprise in its invisible score mode (render=<sitekey>, no checkbox). Under 'Alternative Submission Methods' it gives privacy@privacy.onaudience.com, which is also the address the old page showed, so opt_out_email now uses it; the CA registry lists privacy@onaudience.com. The page also points California residents to the state's DROP platform (databroker.ca.gov). Nothing was submitted."
---

1. Find your device's advertising ID. On iOS: Settings → Privacy & Security → Apple Advertising. On Android: Settings → Google → Ads (or Settings → Privacy → Ads).
2. Email privacy@privacy.onaudience.com. Say you are a California resident opting out of the sale of your personal information (or asking for deletion), and include the advertising ID(s) from step 1.
3. Alternatively, use the form at https://onaudience.com/do-not-sell-data/: choose what you want (opt out, access, delete), then how (Cookie, Mobile Advertising ID or Email), then your region. The email option sends a confirmation link you must click. The cookie option sets an opt-out cookie in the browser you are using.
4. California residents can also send one deletion request to all registered data brokers, OnAudience included, through the state's DROP platform at https://databroker.ca.gov.
5. Cookie opt-outs only cover the browser you used. If you clear cookies, set it again.
