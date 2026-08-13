# Washington Dental — Website Redesign

A redesigned homepage concept for **Washington Dental**, the Houston dental practice of Dr. Mauricio Tovar, D.D.S. — located at 2515 Washington Avenue and serving the community since 1998.

The original site at [washdentdds.com](https://www.washdentdds.com) is a 2011-era splash page. This is a single long-scroll homepage mockup demonstrating what a modern editorial redesign could look like.

## Live preview

This repo is set up to deploy to Cloudflare Pages — once connected, the live URL will be served at `washdent-redesign.pages.dev`.

## Design direction

**Warm editorial.** Healthcare websites work best when they feel reassuring and professional rather than flashy:

- Cream paper background, Fraunces serif for display type, Inter for body text
- Sage green and copper accents — calm, trustworthy, with a hint of warmth
- Generous whitespace and refined typography
- Real photography from the web (Pexels, etc.) rather than abstract AI art

## What's in the page

- Sticky navigation with click-to-call CTA
- Editorial hero introducing the 27-year practice
- Mission statement (sourced from the live site) with three care pillars
- 12-service grid covering preventative, cosmetic, restorative, and specialty work
- Full bio of Dr. Tovar (Bogotá → Houston → Baylor → Washington Avenue) with affiliations
- "What to expect on your first visit" — 6 steps, written warmly
- Why patients stay — bilingual care, modern tech, painless philosophy, honest scheduling
- Three testimonials (one in Spanish to reflect the bilingual practice)
- Insurance & payment options
- **Appointment-request form concept** with name, phone, preferred date, service dropdown, and language preference; it is explicitly non-transmitting in this static mockup
- Visit Us section with address, hours, click-to-call phone, and embedded Google Map
- Final CTA and footer

## Stack

Plain HTML, CSS, and a small bit of vanilla JavaScript for nav-scroll behavior and form handling. No build step, no dependencies — everything is in `index.html`.

Fonts are loaded from Google Fonts. Images hot-link from external sources (Pexels, Decorilla, Dentec). The three current image URLs were verified reachable during the audit. If self-hosted assets are needed later, they should be committed into an `/images` folder with confirmed licenses.

> **Prototype boundary:** The appointment form is intentionally presentational and does not send, store, or schedule any request. The patient-resource, portal, email, privacy, HIPAA, and accessibility destinations are visibly marked unavailable until Washington Dental supplies approved URLs and a compliant appointment workflow is implemented. Do not collect protected health information in a static form.

## Deploying to Cloudflare Pages

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages**
2. Click **Create** → **Pages** → **Connect to Git**
3. Select this repository (`rulloa1/washdent-redesign`)
4. Leave the build settings empty — this is a static site with no build command
5. Set the **build output directory** to `/` (root)
6. Click **Save and Deploy**

Cloudflare will deploy to `washdent-redesign.pages.dev` within ~30 seconds, and auto-redeploy on every push to `main`.

## License

This is a design concept created as an unsolicited redesign mockup. All practice information (name, address, doctor biography, services) belongs to Washington Dental and Dr. Mauricio Tovar.
