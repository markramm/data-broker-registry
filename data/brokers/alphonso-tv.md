---
id: alphonso-tv
name: Alphonso
domain: alphonso.tv
category: advertising_adtech
people_search: false
tier: assisted
priority: high
method: form
opt_out_url: "https://choice.alphonso.tv/donotsell"
opt_out_email: null
phone: null
captcha: false
id_required: false
phone_required: false
charges_fee: false
verification: other
required_fields: [email]
readd_days: null
legal_basis: [ccpa, cpra]
last_verified: null
source: "ca-registry+tcp-research"
notes: "Authored 2026-12-29 by the daily maintainer from California's data broker registry (Alphonso Inc., alphonso.tv, rights URL https://alphonso.tv/privacy/consumer). Alphonso collects smart-TV viewing data (which shows and ads a household watches) and uses and sells it for advertising. Fetched https://alphonso.tv/privacy/consumer/ (HTTP 200): it links 'Do Not Sell My Personal Information' to https://choice.alphonso.tv/donotsell and 'Other Requests' to https://choice.alphonso.tv/otherccparequests (redirects to /otherconsumerrequests). Rendered both in a headless browser. The Do Not Sell page says Alphonso keys its data to the household's IP address, not to names or emails, so it verifies a request by capturing the IP address the form is submitted from and matching it against its records (verification: other). It asks you to submit while connected to the same Wi-Fi or router as the smart TV, and asks for one email address only so it can reply; that is the only visible field. No CAPTCHA was seen on either page. The Other Requests page has the same IP-based check plus a free-text box (for access or deletion). https://alphonso.tv/privacy/user-opt-out/ says collection on the TV itself is switched off in the TV's settings menu, and points browser and mobile ad opt-outs to the DAA/NAI tools. info@alphonso.tv is listed for general questions only, so opt_out_email is null. Nothing was submitted; last_verified is null."
---

1. Connect your computer or phone to the same home Wi-Fi network (or router) your smart TV uses. Alphonso matches your request to its data by the IP address the form is sent from, so a request from mobile data, a VPN or another network will not match.
2. Go to https://choice.alphonso.tv/donotsell.
3. Enter one email address so Alphonso can confirm the opt-out, then click Submit. No name or address is asked for.
4. For access or deletion instead, use https://choice.alphonso.tv/otherconsumerrequests from the same network, describe your request in the text box, and give one email address.
5. To stop the TV from collecting viewing data in the first place, open your TV's settings menu and turn off viewing-information or content-recognition sharing (menu names vary by brand).
6. Repeat from each home network that has a TV, if you have more than one.
