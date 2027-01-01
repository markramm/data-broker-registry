---
id: comscore-com
name: Comscore, Inc.
domain: comscore.com
category: advertising_adtech
people_search: false
tier: guided
priority: high
method: form
opt_out_url: "https://www.comscore.com/data-subject-rights"
opt_out_email: null
phone: null
captcha: false
id_required: true
phone_required: false
charges_fee: false
verification: id_upload
required_fields: [full_name, email, address]
readd_days: null
legal_basis: [ccpa, gdpr]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch on comscore.com/About/Privacy confirmed comscore is a large audience-measurement/analytics data broker collecting web-tagging (ScorecardResearch/VoiceFive), panel, and survey data. Their Data Subject Rights hub at the URL above routes to separate forms depending on data type: a Tagging Data form, a combined Panel/Other Data form, and a Workday portal for job applicants; DSR@comscore.com and privacy@comscore.com are general contact emails, plus a postal address (11950 Democracy Drive, Reston, VA 20190). The page explicitly states they require completing forms 'to allow us to verify your identity before processing your request' -- id_required set true on that basis, though the exact document type was not specified. Multi-form routing + identity verification -> guided tier. Large, well-known ad-measurement broker -> priority high. Updated 2026-12-08 by the daily maintainer after page-monitor #346: the old /About/Privacy/Data-Subject-Rights URL now lands on https://www.comscore.com/data-subject-rights, so opt_out_url points there. A WebFetch of that page on 2026-12-08 linked the Tagging Data form at /data-subject-rights-tagging and the Panel and Other Data form at /data-subject-rights-combined. It has a new 'Notice of Right to Opt Out of Sale and Sharing/Processing for Targeted Advertising', which sends opt-outs to those same two pages and says 'You may need to provide your device identifier'. The VoiceFive brand is no longer mentioned, and DSR@comscore.com is now listed for appeals. The forms themselves were not loaded. Nothing was submitted; last_verified null."
---

1. Go to https://www.comscore.com/data-subject-rights (or click "Do not sell my personal information" in the comscore.com footer).
2. Choose the form matching your situation: the Tagging Data form (https://www.comscore.com/data-subject-rights-tagging) if you were tracked by ScorecardResearch web tags, or the Panel and Other Data form (https://www.comscore.com/data-subject-rights-combined) if you were a survey or panel participant. The same two pages handle opting out of sale and sharing for targeted advertising. For tagging data you may need your device identifier, so have it ready.
3. Complete the form with your full name, email, and mailing address, and select the request type (opt-out of sale, deletion, access, etc.).
4. Be prepared for an identity-verification step -- Comscore states it verifies identity before processing requests.
5. If Comscore turns down your request, you can appeal by emailing DSR@comscore.com. For other questions, email privacy@comscore.com or write to Comscore, Inc., ATTN: Privacy, 11950 Democracy Drive, Reston, VA 20190.
6. Comscore reports a median 33-day response time for substantive replies; follow up if you haven't heard back within 45 days.
