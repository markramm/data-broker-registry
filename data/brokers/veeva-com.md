---
id: veeva-com
name: "Veeva Systems"
domain: veeva.com
category: b2b_saas_with_consumer_adtech
people_search: false
tier: guided
priority: standard
method: portal
opt_out_url: "https://www.veeva.com/privacy/do-not-sell-share/"
opt_out_email: null
phone: "1-877-807-3230"
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email, other]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch confirms Veeva Systems is fundamentally B2B enterprise software for the life-sciences/pharma industry (clinical trials, regulatory submissions, quality management, commercial CRM) -- matching the hint that it is likely not a consumer broker. However, its privacy notice discloses a secondary consumer-data business: 'healthcare marketing and analytic products' that source 'demographic and consumer information from third-party consumer data partners' to build ad-targeting audience segments, and it explicitly states 'Any U.S. resident may opt out of the sale or sharing of their personal information within our consumer-based advertising products.' The opt-out is via a dedicated page (veeva.com/privacy/do-not-sell-share/) that routes into a OneTrust privacy portal (privacyportal.onetrust.com) where the requester selects a relationship type ('Consumer' vs 'Healthcare Professional or Scientific Expert'), or by calling 1-877-807-3230. Exact form fields/CAPTCHA on the OneTrust portal itself were not directly observed (page summarized rather than fully rendered), and OneTrust portals commonly require email verification -- classified guided out of caution given the multi-step portal + relationship-type branching. Primarily B2B with only a secondary consumer-ad data flow -> priority standard. last_verified left null. Updated 2026-12-10 by the daily maintainer after page-monitor #368: the page (updated December 9, 2026) now has a separate opt-out link for consumers. It goes straight to a OneTrust form titled 'Opt-Out Requests for U.S. Residents' (privacyportal.onetrust.com/webform/3d676ed2-16b1-4c48-97f8-a911923a3adf/e1a39f8c-9e04-4f85-8e6a-0dcd84642b13). Consumers no longer pick a relationship type; only healthcare professionals are told to. Rendered headless (nothing submitted): the only required fields are State of Residence and Email. 'Provide Additional Information' shows optional first name, last name, zip code and date of birth, and the form says email alone may not be enough to find your records. A visible reCAPTCHA (size=normal) is on the form, so captcha is now true. Whether a confirmation email follows wasn't seen, so verification is null. The toll-free line 1 (877) 807-3230 is still offered. last_verified left null."
---

1. Go to Veeva's "Do Not Sell or Share My Personal Information" page at [veeva.com/privacy/do-not-sell-share](https://www.veeva.com/privacy/do-not-sell-share/).
2. Under the consumer section, click the link to opt out of the sale of your personal information. It opens Veeva's "Opt-Out Requests for U.S. Residents" form, hosted on OneTrust. (The separate healthcare-professional link is for doctors and scientific experts, not consumers.)
3. Choose your state of residence and enter your email address.
4. Veeva says email alone may not be enough to find you. Click "Provide Additional Information" to add your first and last name, zip code and date of birth if you're comfortable sharing them.
5. Complete the reCAPTCHA and submit. Watch for a confirmation email and follow any link it contains.
6. Alternatively, call Veeva toll-free at 1 (877) 807-3230 to request the same opt-out by phone.
