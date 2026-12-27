# The local business website launch checklist

**52 checks we run on every website and landing page before it goes live, and keep running while it is live.**

Most small business websites look fine and still lose customers: the phone number is wrong on one page, the WhatsApp button is not counted, the page takes six seconds to load on a phone, or Google never indexed it. None of that shows up when you look at the homepage on a laptop. This list is how we catch it.

- **42 launch checks** (sections A to I): a site goes live only at 42 of 42.
- **10 live checks** (section J): they keep watching the site after launch, because things break later too.
- About 28 checks run automatically, about 8 are automatic with a person confirming, and the rest need a person.

Every check is measured, not eyeballed, on the live pages, on every page in the sitemap. Each one is reported as **Pass**, **Fail** (with the fix) or **Could not check** (with the reason).

Use it freely for your own site. If you want it run for you, see the profile page.

## A. Found on Google (1 to 12)

1. **Server-rendered content** [auto]: the page's main text and links are in the raw HTML, readable without JavaScript.
2. **robots.txt** [auto]: returns 200, allows crawling of live pages, names the sitemap. Staging blocks everything; live never does.
3. **sitemap.xml** [auto]: lists every live page once, on the canonical host, with real dates; no redirects, 404s or noindex pages inside it.
4. **Titles** [auto]: unique on every page, 60 characters or fewer rendered, the page's keyword first.
5. **Meta descriptions** [auto]: unique on every page, under about 120 rendered characters, proof inside the first 120. Not a ranking factor: it wins the click.
6. **Headings** [auto]: exactly one H1 per page, no skipped levels (H1 then H3 is a fault), H1/H2/H3 carry that page's keyword cluster.
7. **Canonical tag** [auto]: every page has one, pointing to itself on the canonical host (or deliberately to the original).
8. **One address** [auto]: http to https and www to non-www (or the reverse) each 301 in one hop; old URLs 301 to their new home, never a chain or a 302.
9. **Custom 404** [auto]: a missing URL returns a real 404 status (not 200) with a branded page, a way home and the main action.
10. **Internal links** [auto]: every page is reachable in 3 clicks from home, and every internal link returns 200 (or one 301).
11. **Breadcrumbs** [auto]: visible on inner pages and marked up as `BreadcrumbList` matching what is shown. Not on the homepage.
12. **Search Console** [manual]: property verified, sitemap submitted, every URL inspected; "Discovered, currently not indexed" or "Crawled, not indexed" is a Fail until fixed. Request indexing for new and changed pages, re-check after a week.

## B. Schema and sharing (13 to 17)

13. **Structured data is valid** [auto + manual]: all JSON-LD parses; key pages pass the Rich Results Test and Schema Markup Validator.
14. **Business schema** [auto]: `Organization` plus the most specific type (`TattooParlor`, `Store`, `ProfessionalService`...) with name, address, phone, hours, logo, `sameAs`; one `@id` per entity, the same type everywhere.
15. **FAQ schema matches the visible FAQ word for word** [auto], on every page that has one.
16. **Sharing tags** [auto + manual]: Open Graph and Twitter title, description and a 1200x630 image (with alt) on every page; preview checked by pasting the URL into WhatsApp.
17. **Icons** [auto]: favicon (ICO + 32 PNG + SVG where possible), apple-touch-icon, web manifest, `theme-color`.

## C. Content and trust (18 to 22)

18. **No leftovers** [auto]: no placeholder or template text (`lorem`, `TODO`, `XXX`, `GTM-XXXX`, `G-XXXX`, `example.com`, `your-email`, sample copy), no em dashes in visible copy, schema or meta.
19. **Facts agree everywhere** [manual]: business name and spelling, address and PIN, phones, email (and that its domain receives mail), hours, review count, prices and promises match across every page, schema, Google Business Profile and Instagram. One source file feeds the site.
20. **Claims are provable** [manual] under the market's rules (organic, natural, certified, number one, award-winning; India CCPA and ASCI, UK ASA, US FTC).
21. **Legal and seller pages** [auto + manual]: privacy policy, terms, refund and cancellation, shipping (if selling), contact page with a physical address; for Indian e-commerce the seller's legal name, address and grievance officer. Each linked from the footer and specific to the business, not a template.
22. **Consent** [auto]: cookie box with a privacy-preserving default (Consent Mode v2 denied until chosen); a consent line on every form (DPDP Act 2023).

## D. Images and links out (23 to 28)

23. **Every image works** [auto]: every `src` and every `srcset` URL returns 200. Responsive variants are where broken images hide.
24. **Alt text** [auto]: every meaningful image has descriptive alt; decorative images have `alt=""`.
25. **No layout jump** [auto]: every image has width and height (or an aspect-ratio box).
26. **Modern, right-sized images** [auto]: WebP or AVIF, `srcset` widths, nothing sent far larger than shown; hero under about 200 KB.
27. **Lazy loading done right** [auto]: images below the first screen use `loading="lazy"`; the hero (LCP) image is never lazy and has `fetchpriority="high"`.
28. **Links out land right** [manual]: short links resolve to the intended page, every QR decodes to the right URL, map coordinates route to the real door, WhatsApp and call links open with the right number.

## E. Code health (29 to 31)

29. **No server errors** [auto]: no `Fatal error`, `Warning`, raw `<?php`, template tags or stack traces in any page.
30. **Clean CSS and console** [auto]: inline style braces balance (an unclosed `@media` silently turns rules phone-only); no JavaScript errors on any page.
31. **Shared parts match** [auto]: header, footer, buttons and contact block look identical on every page (computed styles compared with the homepage).

## F. Phones, tablets and access (32 to 36)

32. **Every screen size** [auto]: at 360, 390, 430, 768, 820, 1024, 1366 and 1440 no sideways scroll, nothing overlapping the logo or menu, layouts switching at the same breakpoints. Tested in Safari (WebKit) and Chrome.
33. **Tap targets** [auto]: 24 px minimum, 44 px for primary actions, small controls and dots included.
34. **Contrast** [auto]: body text 4.5:1, large text and UI 3:1, measured after compositing transparent colours.
35. **Accessibility scan** [auto]: Axe on every page type, 0 serious or critical issues; keyboard focus visible; `lang` set.
36. **Interactive parts work** [manual]: menus, accordions, lightboxes, scrollers, sticky bars and chat used by hand on a phone and a laptop.

## G. Speed (37)

37. **PageSpeed** [auto]: median of 3 runs. Custom builds: phone 95+ and laptop 100; hosted builders and shops: phone 90+, laptop 95+. Main image (LCP) under 2.5 s on phone, layout shift under 0.1, blocking time low. Tags deferred so they never cost the first paint; re-test with `?notp=1` to separate tag cost.

## H. Tracking and conversion (38 to 40)

38. **Analytics loads** [auto]: GA4 (through GTM) on every page, waiting for consent, no duplicate tags.
39. **Every action is counted** [auto + manual]: WhatsApp, call, form, directions, email and main buttons each fire a named event with `cta_source` and page; the conversions are marked as key events in GA4 and imported to Google Ads; seen in GA4 DebugView or Realtime.
40. **WhatsApp tells us the source** [auto]: every WhatsApp link carries that page's own pre-filled message so the CRM can tag the source. An "unknown" source is a bug.

## I. Forms and security (41 to 42)

41. **Forms work and are protected** [manual]: a test submission reaches the inbox and the CRM, the visitor sees a clear success message and helpful errors, empty and wrong fields are caught, a honeypot and time gate stop bots, a rate limit triggers, and a backup log keeps the enquiry if email fails.
42. **Security basics** [auto]: HTTPS everywhere with a valid certificate; HSTS, `X-Content-Type-Options`, `X-Frame-Options` (or CSP frame-ancestors) and `Referrer-Policy` headers; config files, logs and private folders return 403 or 404.

## J. Watching the live site (43 to 52)

43. **Up, certificate and domain** [auto, watch]: every page answers 200 checked at least hourly; alert if down; alert 21 days before the SSL certificate or the domain expires.
44. **Change alerts on key pages** [auto, watch]: daily compare of the home, service, price, near-me and ad landing pages against the last good copy: alert on a new `noindex`, a robots.txt change, a changed phone or WhatsApp number, a lost H1 or title, or a missing tracking tag. Caught the same day, not at the next sweep.
45. **No accidental noindex on live pages** [auto]: no live page carries a `noindex` meta tag or an `X-Robots-Tag: noindex` header unless it is meant to (item 3 only checks pages inside the sitemap).
46. **Ad landing pages healthy** [auto]: every final URL in Google and Meta ads returns 200 in one hop, keeps `gclid`, `fbclid` and UTM through any redirect, and is not swapped by final URL expansion to a weaker page; Google's landing-page rating and mobile speed score per ad group read from the Ads data, nothing below average left unexplained.
47. **Message match** [auto + manual]: each ad's main promise, offer and keyword appears on its landing page above the fold; an offer in an ad that is not on the page is a fail (Google's "unavailable offers" rule).
48. **Real-visitor speed** [auto]: field Core Web Vitals from CrUX where there is enough traffic: LCP under 2.5 s, INP under 200 ms, CLS under 0.1 on phones (item 37 is lab data only).
49. **No mixed content** [auto]: no `http://` images, scripts, fonts or iframes on any `https` page.
50. **No duplicate pages** [auto + manual]: no two pages with the same or nearly the same text, title or H1 (area and near-me pages most at risk); each page owns its own keyword cluster.
51. **No hacked or malware warning** [manual, monthly]: Search Console Security issues and Manual actions both clear (no API: a monthly look, plus Google's emails go to a watched inbox).
52. **No stale offers or dates** [auto + manual]: no expired festival offer, past date, old price or "this month" text left live on any page or in any ad; every offer on the site has an end date in the facts file.

## Checker traps (these have produced false passes before)

- A finding list capped at N lets known items crowd out real ones. Filter known items instead of capping.
- `display: contents` parents report a background they do not paint.
- A hidden browser pane pauses animation frames and image decoding: verify images by HTTP status, not `naturalWidth`.
- Content inside PHP includes is invisible to a grep of the page file.
- A contrast script that does not composite `rgba()` returns nonsense.
- A redirect checker that follows redirects reports the final page, not the hop; test hops with redirects turned off.
- Sitemap entries on the wrong host look like duplicates of the right ones.
