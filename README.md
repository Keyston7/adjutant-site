# Adjutant LLC website

Static website for **Adjutant LLC** (holding and management company), served by GitHub Pages at **adjutant888.com**. The domain and its DNS are at Bluehost.

Plain HTML and CSS: no build step, no framework, no tracking.

## Pages

| File | Page |
|---|---|
| `index.html` | Home: positioning, the three pillars, industries, portfolio preview, approach |
| `what-we-do.html` | Investment, Consulting, Management Expertise in detail |
| `industries.html` | Industries: operating, in development, planned (each has an `#anchor`) |
| `portfolio.html` | Portfolio and affiliated companies (each has an `#anchor`) |
| `about.html` | Story, mission, values |
| `contact.html` | Contact details |
| `legal.html` | Disclosures (no securities offer, no advice) and privacy |
| `404.html` | Not-found page |
| `assets/style.css` | All styling. Colors are at the top (`--navy`, `--gold`) |
| `assets/site.js` | Mobile menu |

## How to edit

1. Open the file on github.com, click the pencil icon, edit, then **Commit changes**.
2. The live site updates in about a minute.

Common edits:
- **Add a portfolio company:** copy one `<div class="card" id="...">` block in `portfolio.html`, change the id, name, text and link. Add it to the matching industry's links in `industries.html`.
- **Move an industry from Planned to Operating:** in `industries.html` (and the home page card), change `<span class="tag planned">Planned</span>` to `<span class="tag active">Operating</span>` and move the block under "Where we operate today".
- **Header or footer change:** it appears in every page; use GitHub's search or edit each file.
- After adding a page, add it to `sitemap.xml`.

## Compliance notes

- Never describe a private fund's terms, returns or how to invest on this site. Block3Fund links to its own site; keep any offering material off public pages (a 506(b) fund cannot be generally solicited). Zion Ventures is listed without a link until its site is up.
- Keep cannabis businesses (e.g. Parkway Dispensary) off this site; they belong in the ventures portfolio.
- Keep the "no offer of securities" footer and `legal.html`.
- Keep family, trust and holding-structure details off this site.

## Domain setup (Bluehost DNS → GitHub Pages)

> As of 2026-11-26 the .com registry shows **adjutant888.com as not registered**. Register (or restore) it at Bluehost first.

1. In Bluehost, register or restore **adjutant888.com**, with domain privacy and auto-renew on.
2. **Domains → adjutant888.com → DNS**:
   - Four **A records** for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (remove any other `@` A record, such as a parking page)
   - **`www`**: CNAME → `keyston7.github.io`
   - Leave the MX, mail and TXT (SPF/DMARC) records alone if you set up email on the domain.
3. In GitHub: repo **Settings → Pages → Custom domain** = `adjutant888.com` → Save. When the certificate is ready, tick **Enforce HTTPS**.
4. Create the mailbox or forwarder **contact@adjutant888.com** (Bluehost Email or Google Workspace). The site's contact links use it.

DNS changes can take up to an hour.
