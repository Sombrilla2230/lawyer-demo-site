# Marlowe & Finch Lawyers: law firm lead-gen demo

A plain HTML demo website for a fictional Sydney law firm, plus a `/pitch/` page that sells the website + Meta ads + online booking system to law firms. Built by Sombrilla Digital.

- `public/index.html`: the firm site. Styles in `public/assets/site.css` (Newsreader + Manrope, stone/black palette, green accent).
- `public/pitch/index.html`: the sales page (noindexed). Buttons email or call Jenny.
- Hosted on Netlify (see `netlify.toml`, no build step). Push to `main` and Netlify redeploys.
- The enquiry form uses Netlify Forms (`data-netlify="true"`); submissions appear under the Netlify project's Forms tab.
- Netlify project: lawyer-demo-site-vpxg (form detection enabled 3 Dec 2026).

## Rebrand it for a real firm

1. Replace name, phone, email, offices, principals, practice areas and FAQs in `public/index.html` (also the JSON-LD block in the `<head>`).
2. Replace photos in `public/img/` (same names, 480/960/1440 px WebP). Use real photos of the firm's lawyers, not AI images.
3. Booking: replace the demo `<dialog id="book">` and its script with the firm's Cal.com (or Calendly) inline/popup embed, and point every `data-book` button at it.
4. Remove the demo strip and `noindex`, and change `robots.txt` to allow crawling.
5. Footer: add the firm's legal entity name and, only if the firm belongs to one, the Professional Standards Scheme "Liability limited..." line.
6. Analytics: add GA4 + Meta pixel. The page already pushes `book_call_open`, `book_call_confirm`, `call_click` and `enquiry_submit` to `dataLayer`.

## Advertising checklist (NSW, Australian Solicitors' Conduct Rules r36)

Nothing false or misleading; no success rates or outcome promises; "specialist" only for Law Society accredited specialists; no "no win no fee"; testimonials only about service, never results; costs claims must match the costs disclosure. Meta: no ad text that implies the viewer has a criminal record or financial trouble ("Been charged?", "In debt?"). Do not take per-referral fees for personal injury work (Claim Farming Practices Prohibition Act 2025). The firm's principal approves every page and ad.
