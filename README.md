# Alaa Atef Elesily — Portfolio (EN / AR)

## Folder map (v11)
```
/
├─ index.html            Home (English)
├─ ar/index.html         Home (Arabic, RTL)
├─ links.html            Links page (19 official profiles, location, FAQ)
├─ tools.html            Tools hub
├─ tools/                Calculator, Translator, Timer, Color Picker, Tasbeeh
├─ 404.html              Not-found page
├─ about.html, contact.html   Redirect stubs to the home sections (keep: old URLs)
├─ assets/
│  ├─ css/               global.css (whole site) · links.css (links page only)
│  ├─ js/                global.js · fx.js · site.js · tools.js · links.js · lenis.min.js · lucide.min.js
│  ├─ fonts/             self-hosted .woff2 fonts
│  └─ img/               photos, og-v2.jpg (share card), icon-192/512, profile-hero.*
├─ robots.txt · sitemap.xml · llms.txt · site.webmanifest · favicon.ico   (must stay in the root)
└─ blog-*.png / blog-*.jpg   images used by the Blogger blog (kept in the root so the blog's URLs keep working)
```
Page URLs did not change, so nothing indexed by Google breaks.

## Links page (v11)
- All icons are inline SVG (brand icons from Simple Icons, CC0) — no CDN, nothing to fail to load.
- Add a platform: copy one `<li>…</li>` card in `links.html`, change href / icon / text, and add the URL to `sameAs` + `ItemList` in the JSON-LD at the top of the page.
- `lucide.min.js` is now vendored in `assets/js/` (was loaded from unpkg).

- `index.html` English, `ar/index.html` Arabic (RTL), linked with hreflang.
- `links.html`, `tools.html` shared pages. `about.html` / `contact.html` redirect to the home sections.
- SEO: canonical, Open Graph / Twitter cards, JSON-LD (Person, WebSite, ProfilePage), `sitemap.xml`, `robots.txt`.
- Deploy: upload everything to the root of the `alaaatefelesily.github.io` repo.
- After deploy: add the site in Google Search Console and submit `https://alaaatefelesily.github.io/sitemap.xml`.

## v3 changes
- Palette "Lapis & Sand", fonts: Bricolage Grotesque + Hanken Grotesk (EN), Cairo (AR). Default theme: dark.
- Hero: official introduction + social accounts (inline SVG icons, no external icon dependency for brands).
- Smooth inertial scrolling and smooth anchor navigation via `lenis.min.js` (Lenis 1.3.27, MIT, vendored). Sliding nav pill, scroll progress bar, cross-page fade (View Transitions).
- `img/` holds the optimized photos; the horizontal "Trip" gallery lives in the `#journey` section.
- Language switch button removed from all pages (the Arabic page still exists at `/ar/`).
- Lucide is pinned to 0.469.0 (newer major versions dropped brand icons).

## v6 changes — Mono + Lime
- Palette: black / white + lime (highlighted words) + periwinkle (4th colour). Variables at the top of the v6 block in `global.css` (`--hl`, `--hlbg`, `--c4`).
- Hero portrait: duotone arch with a colour "lens" that follows the cursor (auto-roams on touch), halftone, scan line, rotating text ring, floating chips.
- Icons are monochrome; colour appears on hover only.
- New `fx.js`: intro loader (once per session), split-text headings, custom cursor, magnetic buttons, scroll-velocity marquee, image parallax, film grain; theme toggle uses a circular wipe.

## v7 changes
- Logo: official emblem (monogram "A" drawn on load) + full name and role instead of the short `dev.alaa` handle. The loader shows the full name too.
- Hero portrait: tighter crop, curtain reveal, slow Ken-Burns, rotating light ring, cursor-driven 3D tilt + glare, periodic shine, soft glow and dotted depth layer. The old black "lens" was removed.
- Spacing: one system at the top of the v7 block in `global.css` (`--sec`, `--gap`) controls section, card, grid and footer spacing.
- Footer `dev.alaa` wordmark: only two colours (`--wA`, `--wB`), hard-edged wipe (no blending), letters rise on scroll, bob, lift near the cursor, plus a sliding two-colour bar.

## v7.1 changes
- Logo is text only (`dev.alaa`), no icon. Glow around the hero portrait removed.
- Fonts: Bricolage Grotesque (display) + Manrope (body) + JetBrains Mono; Cairo for Arabic. Variables at the top of the v7.1 block in `global.css`.
- Shorter hero introduction (EN/AR).
- Footer wordmark: jumping letters that flip between solid white and lime outline, plus a scrolling marquee. Colours: `--wA`, `--wB`.

## v7.2 – v7.4 changes
- New hero portrait (`assets/img/hero.webp`), favicon / `profile-hero.*`, share card `og.jpg` and PWA icons (`assets/img/icon-192.png`, `icon-512.png`) built from the new photo; `site.webmanifest` added.
- Animations no longer switch off when the OS asks for "reduced motion" (that was why they only ran on phones). Heavy desktop effects (backdrop blur on cards, parallax reads) were lightened.
- Custom cursor circle removed.
- Mobile: scroll-blur on the hero text removed, hero portrait smaller, new dropdown menu (closes on outside tap, scroll, Esc).
- Robustness: `localStorage` is wrapped in try/catch (private mode no longer breaks the menu/theme); mobile address-bar resize no longer re-lays out the Trip gallery.
- Added `404.html`, a "Skip to content" link, `theme-color` + manifest on every page.

## v8 changes — SEO + scroll
- Native browser scrollbar hidden everywhere; the site draws its own (draggable, lime, auto-hides) in `global.js` / `global.css`. The top progress bar is a single colour (`--hlbg`).
- SEO on every page: title, description, keywords, robots (max-snippet / max-image-preview), canonical, hreflang, full Open Graph + Twitter cards (image size and alt), geo, icons (`favicon.ico`, 192/512 PNG), `rel="me"` for every profile, JSON-LD graph (Person, WebSite, WebPage / ProfilePage / CollectionPage, BreadcrumbList, ItemList, ImageObject, FAQPage, WebApplication).
- New crawlable pages: `tools/calculator.html`, `translator.html`, `timer.html`, `color-picker.html`, `tasbeeh.html` (each opens its tool automatically; `tools.html?tool=timer` also works).
- `links.html`: 16 profiles (added Codeforces + Linktree), real count instead of "35+", empty filters removed, `aria-label` / `rel="me"` on every card, plain-text directory + FAQ.
- `sitemap.xml`: every page, hreflang alternates and every image on the site (`image:image`). `robots.txt`, `llms.txt`, richer `site.webmanifest`.
- Footer on every page links to all pages and tools (internal linking).
- After deploy: submit `https://alaaatefelesily.github.io/sitemap.xml` in Google Search Console and Bing Webmaster Tools, then request indexing for the new `tools/*.html` pages.

## v12 changes — audit fixes (Dec 2026)
- Footer on `links.html`, `tools.html` and every `tools/*.html`: "Home" was an empty `href=""`, and "About Me"/"Contact" pointed at `#about`/`#contact`, which do not exist on those pages. They now point at `/` (or `../index.html`) and at `/index.html#about` / `/index.html#contact`.
- `tools.html` + tool pages: the "Frequently Used Tools" cards were built by JavaScript after the scroll-reveal observer had already run, so they stayed at `opacity:0` and the section looked empty on a first visit. The cards now render visible, and each one keeps its real icon.
- Home page (EN + AR): `og:image` / `twitter:image` pointed at `hero.webp` while declaring `image/jpeg` 960x1280. Both now use `assets/img/og.jpg` (1200x630, `image/jpeg`), the same share card the other pages already use.
- Contact form: the button opens the visitor's mail app. Under it there is now a plain line with the email address for anyone whose browser has no mail app set up.
- Projects (EN + AR): each card now links to the real thing it describes (site source, GitHub repos, blog, tools).
- `sitemap.xml`: `lastmod` bumped for every page.
- Deleted the stale duplicate copies at the repo root (`global.css`, `global.js`, `fx.js`, `site.js`, `tools.js`, `links.js`, `lenis.min.js`, `img/`, `fonts/`, `og.jpg`, `profile*.jpg/webp`). Two of them had already drifted from the live files in `assets/`. `blog-*` files stay at the root because the Blogger blog hotlinks them.

## v13 changes — share card + translator (Dec 2026)
- Share card redrawn: `assets/img/og-v2.jpg` says "Computer Science Student" instead of "Software Engineering Student". Same photo, colours, font and layout; the filename is new so social scrapers and browsers do not keep serving the cached old image. Every `og:image` / `twitter:image` / JSON-LD / sitemap reference now points at it, and `sitemap.xml` image title + caption for the portrait read "Computer Science Student".
- Translator (`assets/js/tools.js`): "Detect Language" sent an empty source language to MyMemory, which rejects it (`INVALID LANGUAGE PAIR`), so Auto always failed. Auto now sends `autodetect` and the result line reports the language MyMemory detected. The same call also dropped single-word glossary noise: for `Hello → Arabic` MyMemory's top match was the placeholder `[ترجمة المصطلح: Hello]`, which was shown as a successful translation; the code now skips bracket/error/echo entries and uses the next real translation. Swapping languages while "Detect Language" is selected no longer puts an empty value in the target select, and translating into the same language says so instead of failing. `translator.html` loads `tools.js?v=2` so the fix is not hidden by the cached script.
