---
id: arrests-org
name: Arrests.org
domain: arrests.org
category: mugshot
people_search: true
tier: guided
priority: crucial
method: form
opt_out_url: "https://arrests.org/remove/"
opt_out_email: "<verify: removal contact email is Cloudflare-email-protected on third-party guides, literal address not independently confirmed>"
phone: null
captcha: false
id_required: true
phone_required: false
charges_fee: false
required_fields: [listing_url, full_name, address, phone, dob, gov_id]
readd_days: null
legal_basis: [none]
last_verified: null
source: "dbw+tcp-research"
notes: "WebFetch of arrests.org returned HTTP 403 (site live, actively bot-blocking). Multiple independent 2025-2026 removal guides (Incogni, Onerep, PurePrivacy, idstrong, EXPOSE, mugshotremovalservice) converge on the same mechanism: a mugshot/arrest-record aggregator organized by state; removal via a per-listing form at arrests.org/remove/?id=<RecordID> (Record ID taken from your listing's URL), where you select a removal reason (charges dropped/not adjudicated guilty, sealed/expunged, or 'remove my date of birth and address') and upload a redacted government photo ID (name/DOB/photo visible, other fields blacked out) plus supporting court documentation if applicable. An alternate email-based route is described by multiple guides but the literal address is Cloudflare-email-protected in every source found and could not be confirmed -- left as a <verify:> placeholder rather than guessed. Guides consistently state removal itself is free ('Arrests.org doesn't charge for it, but it does require photo ID verification'), but also consistently warn that paid 'expedited removal' resellers have historically marked up what should be a free process -- charges_fee left false per the site's own stated policy, with a strong do-not-pay warning in the instructions below. Processing 5-30 days. gov_id + guided tier reflect the photo-ID upload requirement; legal_basis left [none] since no CCPA/GDPR opt-out-of-sale framing was found -- this is a direct takedown-request process, not a statutory data-sale opt-out. last_verified left null. Updated 2026-12-20 by the daily maintainer from first-hand checks by GitHub user Stationarios on page-monitor issue #358 (no personal data entered, nothing submitted): on 2026-12-16 arrests.org loaded again after a DNS outage (2026-12-10, no A record), but https://arrests.org/remove/ returned HTTP 200 with only the word 'Error'; on 2026-12-18 a listing showed no remove/removal link anywhere; and on 2026-12-19 the per-listing pattern arrests.org/remove/?id=<record number from the listing URL> returned 404 Not Found. So the removal form described below appears to be broken or withdrawn. The steps are kept because the site may restore the form, with a warning at the top. Our fetcher still gets a Cloudflare block on arrests.org, so this could not be re-checked automatically. No replacement removal route or contact address has been found."
---

**Warning (December 2026):** the removal form may not be working. A volunteer tester found no removal link on listings, the bare removal page showing only "Error", and the per-listing removal address returning "404 Not Found". Try the steps below, but if the form doesn't load, there is currently no known alternative. Don't pay a third-party "removal service" to work around this.

1. Find your listing on arrests.org and copy the Record ID from its URL.
2. Go to the removal form, following the pattern https://arrests.org/remove/?id=<your Record ID> (replace with the ID from step 1).
3. Select the removal reason that applies to you: charges were dropped/not adjudicated guilty, the arrest was sealed or expunged, or you're only requesting removal of your date of birth and address from the listing.
4. Upload a redacted copy of a government-issued photo ID -- black out everything except your name, date of birth, and photo -- plus any supporting court documents (expungement order, disposition record) relevant to your selected reason.
5. Submit the form and allow 5-30 days for a decision; Arrests.org does not always grant removal requests and may not remove all associated data even when it does.
6. Do not pay anyone for "expedited" removal -- legitimate removal through Arrests.org's own process is free, and paid resellers offering faster removal have been reported as a markup scheme, not an official service.
7. Removing the listing here is a privacy/visibility fix only -- the underlying arrest record remains in official court and police databases until you separately expunge or seal it through the court system.

**Sensitive-data note:** this process requires uploading a (redacted) government photo ID. Only proceed if you're comfortable sharing that; there's no lower-friction alternative documented.
