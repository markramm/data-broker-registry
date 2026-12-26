---
id: quadrant-io
name: "Quadrant"
domain: quadrant.io
category: location_data_broker
people_search: false
tier: guided
priority: high
method: email
opt_out_url: "https://www.quadrant.io/privacy-policy"
opt_out_email: "privacy@quadrant.io"
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: null
required_fields: [email, other]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-07 by the daily maintainer from California's data broker registry (Quadrant Global Pte. Ltd.; registry rights URLs https://www.quadrant.io/manage-my-data, /do-not-sell and /limit-data-privacy-request). Quadrant, an Appen company, sells mobile location data and point-of-interest data. Its privacy policy says it receives location signals from mobile apps, SDK integrations and commercial partners, including device latitude/longitude and mobile ad IDs (IDFA / Android advertising ID), so priority is high. Fetching /manage-my-data with curl followed a redirect to https://www.quadrant.io/privacy-policy (HTTP 200), and a WebFetch of /do-not-sell returned that same policy text. That page lists the privacy rights, opt-out included, and says to use them by emailing privacy@quadrant.io or via a 'submit a request here' link. That link points back to /manage-my-data, which redirects to the same policy, so no web form could be reached and the route is email. The policy's request metrics list 'no valid device ID provided after follow-up' as a reason for denying a request, and its California DROP table counts opted-out MAIDs, so requests are matched on your phone's advertising ID. That is why required_fields includes other and the tier is guided: the user has to look up their device's ad ID first. Nothing was sent; last_verified null."
---

1. Find your phone's advertising ID. On Android, open Settings > Google > Ads (or Settings > Privacy > Ads) to see your advertising ID. On iPhone, iOS does not show the IDFA in Settings, so you need an IDFA viewer app (the NAI publishes one).
2. Email privacy@quadrant.io with a subject like "Opt-out of sale/sharing and deletion request".
3. In the email, say you are opting out of the sale and sharing of your personal information and asking Quadrant to delete the location data linked to your device. Include the advertising ID of each phone you use.
4. Quadrant says it confirms requesters' identity before acting, and it may deny a request if no valid device ID is provided. Answer any follow-up email.
5. If you reset your advertising ID later, data collected under the new ID is not covered. Send a new request, or turn off ad tracking in your phone's settings.
6. If Quadrant declines, you can appeal by emailing privacy@quadrant.io with the subject line "Privacy Request Appeal".
