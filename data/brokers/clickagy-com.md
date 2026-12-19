---
id: clickagy-com
name: Clickagy (a ZoomInfo company)
domain: clickagy.com
category: advertising_adtech
people_search: false
tier: assisted
priority: standard
method: form
opt_out_url: "https://www.clickagy.com/privacy-center/"
opt_out_email: "privacy@clickagy.com"
phone: "8337371973"
captcha: false
id_required: false
phone_required: false
charges_fee: false
required_fields: []
readd_days: null
legal_basis: [ccpa, cpra]
last_verified: null
source: "dbw+tcp-research"
notes: "Clickagy is a third-party ad-tech/audience-data provider (now a ZoomInfo company) that builds behavioral/intent audience segments for marketers -- registered as a Texas data broker. WebSearch results (privacyhawk.com, joindeleteme.com, CA AG registration) consistently describe a Privacy Center page at clickagy.com/privacy-center/ (also reachable via clickagy.com/ccpa/) offering CCPA rights (know/access, correct, delete, opt-out), plus direct contact via privacy@clickagy.com or phone. One guide notes the opt-out must be repeated per browser/device since it is cookie-based, consistent with ad-tech opt-outs generally. No CAPTCHA or ID requirement reported. Direct WebFetch of these URLs was not attempted in this session (curl confirmed clickagy.com/privacy-center/ returns HTTP 200); content characterization relies on WebSearch summaries rather than a rendered page, so last_verified is left null. 2026-12-19 maintainer (page monitor #437): rendered https://www.clickagy.com/privacy-center/ headless (HTTP 200). The opt-out is not a name-and-email form. The Privacy Center has three buttons (Request data, Delete data, Do not sell or share) that act on the browser or device you use. The delete and do-not-sell pages (/privacy-center/delete/ and /privacy-center/no-resell/) ask only whether you are or represent a California resident (Yes/No), then Submit. The page says access requests must come before deletion or opt-out, because those remove the tracking cookie, and that Global Privacy Control counts as an opt-out. The monitor's flag itself was new wording on the access report (download it in the same browser after an email). required_fields set to [] for the web route; the email and phone routes are unchanged. Nothing was submitted; last_verified stays null."
---

1. Open https://www.clickagy.com/privacy-center/ in the browser you want covered. Requests apply only to the browser or device you make them from.
2. If you want to see what Clickagy holds first, click "Request data" before anything else. Deleting or opting out removes the tracking cookie, so a later access request can't find your data. Clickagy emails you when the report is ready, and you download it from the Privacy Center in that same browser.
3. To opt out, click "Do not sell or share", answer whether you are (or represent) a California resident, and click Submit. No name or email is asked for.
4. To delete, click "Delete data" and submit the same way. This also deletes the link between your browser and the behavioral data Clickagy collected.
5. Repeat on every browser and device you use. You can also turn on Global Privacy Control, which Clickagy treats as an opt-out.
6. To correct data, or if you'd rather not use the web page, email privacy@clickagy.com or call (833) 737-1973.
