# Studio North — Business Website Portfolio

A responsive, conversion-focused portfolio for presenting website development services to small businesses.

## Run locally
No build step or dependencies are required. Open `index.html` in a modern browser, or serve the folder with any static web server.

## Configure before publishing
Open the script near the bottom of `index.html` and set:
- `CONTACT_EMAIL` to the real email address that should receive enquiries.
- `WHATSAPP_NUMBER` to a valid international-format number (digits only, including country code).

The enquiry form validates its fields and prepares an email in the visitor's email app. It does not claim to submit enquiries to a server. For direct submissions, replace this with a configured form backend or serverless endpoint and add spam protection.

## Live demo showcase

The portfolio now includes live preview thumbnails, a direct link to each deployed website, and a link to its source repository.

| Project | Live demo | Source repository |
|---|---|---|
| Northstar Learning | https://coachingedu.vercel.app/#approach | https://github.com/b123048-lgtm/coaching_edu |
| Clarity Clinic | https://medicodent.vercel.app/ | https://github.com/b123048-lgtm/medico_dent |
| Gul & Co. | https://restrosweets.vercel.app/#visit | https://github.com/b123048-lgtm/restro_sweets |
| IRONVAULT Fitness | https://gymnastro.vercel.app/ | https://github.com/b123048-lgtm/gymnastro |
| Maison Belle | https://sallonbeauty.vercel.app/ | https://github.com/b123048-lgtm/sallon_beauty |

Preview images are loaded from a screenshot-thumbnail service using the live deployment URLs. The live demo links above are the destinations visitors should use to explore each website.


## Pricing and scope
The introductory package is displayed as starting at ₹7,999. Confirm the actual inclusions, timeline, revision scope, domain and hosting costs with each prospective customer before accepting a project.

## Stack
Semantic HTML, custom CSS and vanilla JavaScript. Google Fonts are loaded remotely; system fallbacks are provided.
