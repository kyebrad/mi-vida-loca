# Mi Vida Loca — Bar & Lounge

Static site. No build step, no dependencies to install. Everything in this folder
is what gets served.

```
deploy/
  index.html        the site
  support.js        runtime the page loads (must sit next to index.html)
  netlify.toml      caching + headers
  _ds/              design-system tokens + component bundle
  assets/
    logo.png        crest
    hero.mp4        hero film
```

Keep the folder structure as-is — `index.html` loads `support.js`, `_ds/` and
`assets/` by relative path.

## Put it on GitHub

```bash
cd deploy
git init
git add .
git commit -m "Mi Vida Loca site"
git branch -M main
git remote add origin https://github.com/<your-username>/mi-vida-loca.git
git push -u origin main
```

Create the empty repo at github.com/new first (no README, no .gitignore).

## Deploy to Netlify

1. app.netlify.com → **Add new site** → **Import an existing project** → **GitHub**
2. Pick `mi-vida-loca`
3. Build command: leave blank. Publish directory: `.`
4. Deploy.

Every push to `main` redeploys automatically.

Custom domain: Site configuration → Domain management → Add a domain.
Netlify provisions the SSL certificate for you.

## Before you go live

**Compress the hero film.** `assets/hero.mp4` is 11.9 MB. That is the single
biggest thing standing between a visitor and the page:

```bash
ffmpeg -i hero.mp4 -c:v libx264 -crf 26 -preset slow \
       -vf "scale=1600:-2" -an -movflags +faststart hero-web.mp4
```

`-an` strips audio (the hero is muted). `+faststart` puts the index at the front
so playback starts before the whole file lands. Target under 5 MB.

If you later swap in a Higgsfield-rendered sequence and want true frame-by-frame
scroll scrubbing instead of the looping film, re-encode with dense keyframes
(`-g 6 -keyint_min 6 -sc_threshold 0`) — sparse keyframes are what make seeking
feel sticky.

**Wire the two forms.** The private-bookings form and the newsletter signup
currently confirm in the UI without sending anything. On Netlify the fastest fix
is Netlify Forms — add `netlify` and a `form-name` to each `<form>` in
`index.html`:

```html
<form name="bookings" method="POST" data-netlify="true">
  <input type="hidden" name="form-name" value="bookings">
```

Submissions then show up under Site configuration → Forms.

**Still needed from you**
- Real photography for the eight gallery slots, the three merch shots, and the
  hero if you replace the film.
- A transparent-background PNG of the crest. The current file is a flat square,
  so it is masked to a circle wherever it appears.
- The weekly live-music lineup for the four event cards.
- Confirm the first draft beer — the top of the tap list was cut off in the menu
  photo and is currently set as "Angry Orchard".
- Merch prices.
- A phone number, if you want one on the site.
