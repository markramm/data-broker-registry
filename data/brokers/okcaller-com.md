---
id: okcaller-com
name: OkCaller.com
domain: okcaller.com
category: people_search
people_search: true
tier: guided
priority: crucial
method: form
opt_out_url: "https://www.okcaller.com/optout.php"
opt_out_email: "info@okcaller.com"
phone: null
captcha: true
id_required: false
phone_required: false
charges_fee: false
verification: none
required_fields: [phone]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "dbw+tcp-research"
notes: "Confirmed via WebFetch on okcaller.com homepage and okcaller.com/faq.php: OkCaller is a caller-ID/reverse-phone-lookup site publishing name-to-number listings ('Reliable, verifiable contact information', 300M+ Caller Name IDs given away) -- genuine people-search-adjacent broker, so priority crucial. The FAQ describes an SMS-based opt-out you trigger from the phone number being removed, plus CNAM blocking via your carrier as an alternative, and an escalation path (certified mail to their PO or emailing support@okcaller.com with subject 'OPTOUT FAILURE AFTER COMPLIANCE WITH TOS') if the SMS method fails. The exact SMS short code/keyword was not shown in the fetched content, so the process below is described at the level of detail confirmed; phone-verification-gated so tier guided, phone_required true. last_verified left null since no live render of the removal flow itself was captured. 2026-11-23 maintainer update (Fixes #259): the page monitor snapshot of okcaller.com/faq.php taken 2026-11-22 (now served from www.okcaller.com) shows a rewritten opt-out FAQ. You now open your number's listing, choose SMS or phone-call verification, request a PIN, and enter the PIN on the website to finish the opt-out. The certified-mail address and the 'OPTOUT FAILURE AFTER COMPLIANCE WITH TOS' email subject are gone. If verification fails, the FAQ now says to email info@okcaller.com with the listing address and a description of the error, and not to email the PIN. support@okcaller.com is still listed for general questions. Carrier CNAM settings are still mentioned, with a caveat that they may not remove every directory listing. opt_out_email moved to info@okcaller.com; verification stays sms_confirm (a PIN by text or call). A live re-fetch on 2026-11-23 got HTTP 429, so this rests on the monitor snapshot. The listing-page flow was not walked through; last_verified stays null. 2026-12-28 maintainer update (Fixes #493): the page monitor snapshot of www.okcaller.com/faq.php taken 2026-12-27 shows the SMS/phone-call PIN flow is gone; the FAQ now points to an opt-out form and says no account, text message or call is needed. A plain HTTP fetch of https://www.okcaller.com/optout.php on 2026-12-28 returned the 'Unlist my number' form: a phone number field, a six-digit image/audio CAPTCHA code (each code lasts 10 minutes, one attempt), and a required checkbox certifying you own the number. It says a successful removal shows 'Number unlisted' and the listing then shows 'Restricted'; removals are limited to 20 per IP address. You can no longer set a replacement name. opt_out_url moved to optout.php, captcha true, verification none, phone_required false (no call needed), required_fields just phone. info@okcaller.com stays the help address. The form was read only, not submitted; last_verified stays null."
---

1. Open https://www.okcaller.com/optout.php (or choose "Unlist this number" on your number's listing page).
2. Enter your 10-digit US or Canadian number, including the area code. Check every digit. Only do this for a number you own.
3. Type the six-digit code shown in the image (there is an audio option). Choose "Get a different code" if it is hard to read; each code lasts 10 minutes and works once.
4. Tick the box certifying that you own the number and want it unlisted, then select "Unlist my number". No account, text message or phone call is needed.
5. Look for "Number unlisted", then search for your number again: the listing should show "Restricted" instead of your name and details.
6. If the form errors or you hit the removal limit, email info@okcaller.com with the listing's URL and the error message. Never send a password.
7. To change the caller-ID name people see when you call, contact your phone carrier; OkCaller's form only unlists numbers.
