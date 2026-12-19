# Job Offer Comparison Calculator — OfferLens

**Which job offer actually pays more?** Compare up to 3 offers side by side — Total Compensation, Effective Hourly Rate (commute included) and Net Value after commuting costs.

**▶ Live tool: https://94cube-sys.github.io/job-offer-comparison-calculator/**

A free, single-file, zero-dependency web tool. No signup, no cookies, no tracking, no server — it runs entirely in your browser and works offline.

![Job Offer Comparison Calculator preview](preview.png)

## What it does

Enter up to three offers (Offer A / B / C) and the tool calculates, live:

| Metric | Formula |
|---|---|
| **Total Compensation** | base + bonus (base × bonus %) + annual RSU/stock + signing bonus + 401(k) match (base × match %) |
| **Effective Hourly Rate** | Total Comp ÷ ((260 − PTO days) × 8 h + in-office days × 52 × 2 × one-way commute minutes ÷ 60) |
| **Net Value** | Total Comp − in-office days × 52 × round-trip commute cost per day |

Per-offer inputs:

- Base salary, bonus target (%), RSU / stock (annual $), signing bonus ($), 401(k) match (% of base)
- In-office days per week (0–5), one-way commute minutes, round-trip commute cost per day, PTO days per year

Outputs:

- **Winner badges** for the best Total Comp, Effective Hourly Rate and Net Value (ties supported)
- **Comparison bars** for every metric + a full breakdown table
- 2-offer / 3-offer toggle, reset, and a shareable link that encodes your inputs in the URL (`#s=…`)
- Dark / light / auto theme, mobile layout at 390px with no horizontal scroll, print-friendly
- Works offline — one HTML file, zero external requests, zero console errors

## Pro workbook

Running the whole job search? The **2027 Job Search & Offer Command Center** ($13, Excel + Google Sheets) has 5 formula-driven tabs: Dashboard, Application Pipeline, Interview & STAR Bank, Offer Comparison, Networking & Contacts.

→ **https://cube941.gumroad.com/l/2027-job-search-command-center/OFFER2027** — discount link (code `OFFER2027` applied automatically, 25% off → $9.75).

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire tool (HTML + CSS + JS, no dependencies) |
| `robots.txt` | Crawler rules + sitemap pointer |
| `sitemap.xml` | Single-URL sitemap |
| `preview.png` | 1440×900 social/preview image |
| `.nojekyll` | Serve files as-is on GitHub Pages |
| `README.md` | This file |

## Notes

Estimates only — not financial, tax or legal advice. Taxes are not modelled; compare all offers on the same pre-tax basis. Signing bonus is counted in year one.

© 2027 OfferLens
