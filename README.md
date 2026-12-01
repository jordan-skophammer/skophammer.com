# Skōphammer Audio Engineering — Website

A single-page website for Skōphammer Audio Engineering (remote mixing &
mastering). All the HTML, CSS, and JS lives in one file, `index.html`, plus
a small `images/` folder for the hero and About photos — no build step, no
dependencies, ready to publish on GitHub Pages as-is.

## 1. Publish it on GitHub Pages

1. Create a new repository on GitHub (e.g. `skophammer-audio` or
   `<your-username>.github.io` if you want it at the root of your GitHub
   Pages domain).
2. Push these files to the repo:
   ```bash
   cd skophammer-website
   git init
   git add index.html README.md images robots.txt sitemap.xml
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`,
   branch `main`, folder `/ (root)`. Save.
5. GitHub will give you a live URL, usually
   `https://<your-username>.github.io/<your-repo>/` (or just
   `https://<your-username>.github.io/` if you named the repo
   `<your-username>.github.io`). It can take a minute or two to go live.

## 2. Things to customize before/after launch

All of these are marked in the code with comments or are easy to find by
searching the text below in `index.html`.

**Contact form**
The form posts to your [Formspree](https://formspree.io) endpoint, so it
works without a backend server. If you ever need to point it at a different
Formspree form, replace the endpoint in the `<form action="...">` tag in
`index.html`.

The form also has a honeypot spam trap: a `_gotcha` field, visually hidden
off-screen (search `hp-field` in `index.html`), that real visitors never see
or fill in. Formspree automatically discards any submission where it comes
back non-empty — no setup needed on your end, it just works. It won't stop
every bot, but it filters out most basic spam submissions for free.

**Audio samples**
The Work section plays your "Sound Refinery Productions Spotlight"
SoundCloud playlist through a custom player styled to match the site
(search for `scPlayer` in `index.html`). The real SoundCloud widget sits
hidden inside it (`#scFrame`) and the custom controls drive it through the
SoundCloud Widget API; if that API can't load, the normal SoundCloud player
is shown instead. To swap in a different playlist, get the new one's embed
code from SoundCloud (share → embed), replace the `src` URL on the
`#scFrame` iframe, and update the `href` on the "Listen on SoundCloud" link
(`#scpLink`). Track titles, artwork and durations load automatically.

**Artist / client list**
Search for `artist-list` in `index.html` to find the roster section, the
last section before Contact. It's a plain alphabetized `<ul>` that lays itself out
into 3 columns (2 on tablet, 1 on mobile) via CSS `columns`, so adding or
removing a name is just editing the `<li>` items — no grid math needed. Keep
the list alphabetized as you edit it.

**Photos**
The hero background (`images/hero-bg.jpg`) lives in the `images/` folder.
The About section shows a single static photo,
`images/gallery/gallery-drummer.jpg` (the `.about-photo` image in the About
section of `index.html`). To swap it, drop a new file in `images/gallery/`
and update that `<img>` tag's `src` and `alt`.

The drummer photo and the hero background were normalized to 1600px on
their longest edge. The drummer shot started out very small (829×553), so
it was run through an AI super-resolution model (FSRCNN) before resizing, which
sharpens it well beyond a simple stretch but can't invent detail that
wasn't in the original. A higher-resolution source photo will always beat
an upscaled one if you have the option to reshoot.

**Social links**
Search for `TODO: replace #` in the Contact section and point the
Instagram/TikTok/SoundCloud links at your real profiles.

**Note on the free / pay-what-you-want offer**
The site doesn't advertise this publicly — it's left as a conversation to
have directly with each artist once they reach out, rather than a blanket
banner. If you ever want to promote it site-wide again, it's easy to re-add
as a section between the hero and About.

## 3. Local preview

No build tools needed — just open `index.html` directly in a browser, or
run a tiny local server:
```bash
cd skophammer-website
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## 4. Custom domain

The repo's `CNAME` file already points this site at `skophammer.com`. If
that domain ever changes, update `CNAME` and the DNS records per
[GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## 5. SEO setup

The site includes the technical basics, all pointed at `https://skophammer.com/`:
- Page title and meta description written around "remote mixing & mastering"
- Open Graph + Twitter card tags with a dedicated 1200×630 share image
  (`images/og-image.jpg`, cropped from the hero photo)
- Structured data (JSON-LD in `index.html`): the business
  (`ProfessionalService`, with its mixing and mastering services), Jordan as
  its founder (`Person`), and the `WebSite`, with `sameAs` links to
  Instagram and SoundCloud
- The About, Work and Contact labels are real `<h2>` headings, styled as
  small labels
- `robots.txt` and `sitemap.xml` at the repo root; bump `<lastmod>` in the
  sitemap when the page changes meaningfully

If you ever swap the hero photo, regenerate `images/og-image.jpg` from it
(1200×630) so link previews match. Search for `og-image.jpg` in
`index.html` to find every spot it's referenced.

**After launch:**
- Submit the site in [Google Search Console](https://search.google.com/search-console)
  (add the property, then submit `sitemap.xml`) so it actually gets crawled
  and indexed — a site rarely gets found by search without this step.
- When you add your photo, give the `<img>` tag descriptive `alt` text
  (e.g. `alt="Jordan, audio engineer at Skōphammer Audio Engineering"`) —
  alt text is both an SEO and accessibility signal.
- Real content helps more than any meta tag: your growing SoundCloud catalog,
  and eventually a couple of blog-style posts (mixing tips, case studies),
  will do more for ranking over time than anything technical here.
- One thing worth considering later: the current `<h1>` is the full-bleed
  brand wordmark ("Skōphammer Audio Engineering") rather than a keyword-heavy
  phrase like "Remote Mixing & Mastering." That's a strong brand moment, but
  a keyword-first H1 tends to perform a little better in search. Not changed
  here since it's a brand/voice call, not a technical one — happy to update
  it if you want.
