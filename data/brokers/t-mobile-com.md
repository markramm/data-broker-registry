---
id: t-mobile-com
name: "T-Mobile USA (T-Mobile Advertising Solutions)"
domain: t-mobile.com
category: advertising_adtech
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://www.t-mobile.com/privacy-hub/privacy-center/advertising-solutions/opt-out"
opt_out_email: null
phone: "1-800-937-8997"
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: none
required_fields: [other]
readd_days: null
legal_basis: [ccpa]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-11-11 by the daily maintainer from the California data broker registry row for T-Mobile USA, Inc. (rights URL https://www.t-mobile.com/advertising-solutions). Rendered these pages headless, all HTTP 200: (1) https://www.t-mobile.com/advertising-solutions/opt-out ('Mobile Advertising ID Opt Out'). It says T-Mobile Advertising Solutions builds interest- and behavior-based audience segments and sells them keyed to resettable advertising IDs, not names or emails. The opt-out form asks for device type (Android/iOS) and the advertising ID. No CAPTCHA was seen. The page warns that IDs already in active segments are removed with a lag. (2) https://www.t-mobile.com/privacy-center/do-not-sell: logged-out visitors set Do Not Sell or Share with a per-browser cookie toggle, customers log in to each brand (T-Mobile, Metro, Assurance Wireless), and a separate link points back to the advertising-ID opt-out to stop third-party data use on the Magenta Advertising Platform. (3) https://www.t-mobile.com/privacy-center/education/about-personal-data-requests: deletion and access requests go through a request flow that verifies identity. Non-customers may need a government ID and a face photo. Responses come within 45 days. The 1-800 number is the customer-care line from the privacy notice. The ad-ID form has no CAPTCHA or ID gate -> assisted. It's a consumer-facing seller of audience data with a working opt-out -> high. Note that resetting your advertising ID creates a new one that isn't opted out. Nothing was submitted. Update 2026-12-18 (daily maintainer, #431): the old URLs /advertising-solutions/opt-out and /privacy-center/do-not-sell now redirect to /privacy-hub/privacy-center/advertising-solutions/opt-out and /privacy-hub/privacy-center/do-not-sell. Rendered both headless (HTTP 200). The ad-ID form is unchanged (device type plus advertising ID). The Do Not Sell page now also links a non-customer opt-out form (rendered, not submitted): phone number, first and last name required; middle initial, primary/alternate email and address optional; the page loads reCAPTCHA scripts, but no visible challenge was seen headless. Added that as step 4. The dashboard and personal-data-request URLs did not redirect. last_verified left null."
---

1. Find your phone's advertising ID. On Android: Settings -> Google -> Ads (or Settings -> Privacy -> Ads) shows it at the bottom. On iOS the ID isn't shown in Settings, so iPhone users can instead turn off "Allow Apps to Request to Track" under Settings -> Privacy & Security -> Tracking.
2. Go to https://www.t-mobile.com/privacy-hub/privacy-center/advertising-solutions/opt-out, choose Android or iOS, paste the advertising ID and select "Opt out." Do this for each phone you use.
3. On each browser you use, open https://www.t-mobile.com/privacy-hub/privacy-center/do-not-sell and switch the "Do Not Sell or Share" toggle off. Logged out, this is saved in a cookie, so it's lost if you clear cookies. Turning on Global Privacy Control in your browser has the same effect.
4. If you're not a T-Mobile customer, also use the non-customer opt-out form linked from that page (https://www.t-mobile.com/privacy-hub/privacy-center/non-customer-optout-form). It asks for your phone number, first and last name, and optionally email and postal address, and T-Mobile says it processes these within 15 days. On the same page, the "Third-party data use on T-Mobile's advertising platform" opt-out leads back to the advertising-ID form from step 2.
5. If you're a T-Mobile, Metro or Assurance Wireless customer, log in to each brand's account and set "Do Not Sell or Share" in the Privacy Dashboard (https://www.t-mobile.com/privacy-center/dashboard). If you opted in to Personalized Ads and Offers, turn that off too.
6. To have your data deleted, start a personal data request from https://www.t-mobile.com/privacy-center/education/about-personal-data-requests and pick the category that fits you. T-Mobile verifies your identity, which can include a government ID, and answers within 45 days.
7. If you reset your advertising ID later, the new ID isn't opted out, so repeat step 2.
