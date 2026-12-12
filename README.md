# The City Chronicles

*Every street has a past.*

The website for an independent urban history and heritage initiative, starting with Bengaluru and Delhi. It's a static React site built with Vite. It has no database, logins or payments. Stories, walks and cities are plain Markdown files.

---

## Quick start

You need Node.js 20 or newer.

```bash
npm install
npm run dev        # local preview at http://localhost:5173
npm run build      # production build in /dist (also regenerates sitemap.xml + robots.txt)
npm run preview    # serve the production build locally
```

## Where things live

```
content/
  cities/        bengaluru.md, delhi.md         ← city pages (periods, sites, neighbourhoods)
  field-notes/   one .md file per story         ← /field-notes/<slug>/
  walks/         one .md file per walk          ← /walks/<slug>/
public/          images, favicon, robots.txt, sitemap.xml (generated)
src/
  site.config.js ← social links, email, form endpoints, analytics (edit this one)
  pages/         page templates
  components/    shared components (cards, badges, timelines, forms…)
  styles/        tokens.css (colours, type, spacing), base, components, pages
```

Adding a Markdown file is enough to publish it. You never need to edit a template or another page.

---

## Add a story (Field Note)

1. Copy an existing file in `content/field-notes/`, e.g. `making-of-kempegowdas-bengaluru.md`.
2. Rename it to your slug, e.g. `the-petes-of-bengaluru.md`. The slug becomes the URL.
3. Edit the frontmatter (the block between `---` lines):

```yaml
title: "The Petes of Bengaluru"
slug: the-petes-of-bengaluru
number: 7                         # catalogue number → "Field Note No. 07"
dek: "One-sentence standfirst."
city: bengaluru                   # bengaluru | delhi | both
categories: [streets-neighbourhoods, food-culture]
period: "16th century onwards"
author: founder                   # "founder" uses the name in site.config.js
date: 2027-01-20                  # publish date (leave empty → "Forthcoming")
readTime: 8                       # minutes (leave empty → "Read time TBC")
coverImage: /images/petes-cover.jpg   # leave empty for a labelled placeholder
coverMotif: street                # placeholder art if there's no image
coverCaption: "Chickpet at midday"
coverCredit: "Photograph: [your name]"
featured: true                    # show on the home page
status: published                 # draft | research-pending | published
relatedWalks: [the-pete]
atAGlance:                        # optional box; any keys you like
  Period: "…"
  Location: "…"
  How to visit: "…"
timeline:                         # optional mini timeline
  - label: "…"
    span: "…"
sources:                          # required; shown as a numbered bibliography
  - title: "Title of the book or article"
    author: "Surname, A."
    year: 1990
    publisher: "Publisher"
    url: https://…                # optional
```

**Category slugs:** `monuments-architecture`, `archaeology`, `streets-neighbourhoods`, `people-dynasties`, `food-culture`, `bengaluru-vs-delhi`.

`status: draft` hides a story from the site. `research-pending` shows it with an "In research" marker.

### Writing the body

Below the frontmatter, write normal Markdown (`##` headings, lists, links, `> pull quotes`). The article template also supports:

| You write | You get |
|---|---|
| `[^1]` | A superscript footnote that links to source no. 1 |
| `![Alt](/images/x.jpg "Title \| Period \| Credit")` on its own line | An image with a museum-label caption |
| `![Alt](placeholder:fort "Title \| … \| …")` | A labelled line-art placeholder (motifs: street, fort, arches, dome, tower, temple, market, colonnade, grid) |
| `:::pending Label` … `:::` | A dashed "[RESEARCH PENDING]" archival note |
| `:::thennow` + two image lines + `:::` | A "Then & Now" pair (the alt text becomes the tag) |
| `:::pair` + two image lines + `:::` | Side-by-side images |
| `:::fullbleed` + one image line + `:::` | A full-width image break |

## Add a walk

Copy a file in `content/walks/` and edit it:

```yaml
title: "The Pete"
slug: the-pete
number: 1                         # → "Walk No. 01"
city: bengaluru
theme: "Kempegowda's Bengaluru, traditional markets and historic streets"
period: "16th century onwards"
summary: "One line for the card."
status: proposed                  # proposed | scheduled | completed
date:                             # e.g. 2027-02-14 (needed for scheduled)
duration: "TBC"                   # any field can say TBC
distance: "TBC"
startPoint: "TBC"
difficulty: "Easy"
groupSize: "Up to 15"
image: /images/pete.jpg           # or leave empty + set imageMotif
imageMotif: street
imageCaption: "…"
imageCredit: "…"
registrationUrl:                  # Google Form link (needed for scheduled)
featured: true
relatedNotes: [making-of-kempegowdas-bengaluru]
landmarks:
  - { name: "KR Market", note: "…", image: market }
discover: ["…", "…"]
practical: ["…", "…"]
recap:                            # for completed walks
photos:                           # for completed walks
  - { src: /images/walk1-a.jpg, caption: "…", credit: "…" }
```

The text below the frontmatter is the walk description (2–4 paragraphs).

## Change a walk's status

Edit three lines in the walk's file:

- **Proposed → Scheduled:** set `status: scheduled`, add `date: 2027-02-14` and `registrationUrl: https://forms.gle/…`. The walk then appears under "Upcoming" on /walks/, shows its date on every card, gets a filled accent badge and a **Register** button, and adds Event structured data for search engines.
- **Scheduled → Completed:** set `status: completed`, then optionally add `recap:` and `photos:`.

## Update images

1. Put photos in `public/images/` (e.g. `public/images/pete-cover.jpg`). Export them about 2000px wide, as WebP or AVIF where you can, and under 400 KB.
2. Reference them as `/images/pete-cover.jpg` in `coverImage`, `image` or a Markdown image line.
3. Always fill in the caption and credit. For Wikimedia Commons images, give the author and licence, e.g. `Photo: A. Name, CC BY-SA 4.0, via Wikimedia Commons`.
4. For a historic or archival cover photo, add `coverArchival: true` to give it a subtle sepia treatment. Modern photos stay in natural colour.

Until a real image is added, the site shows a neutral line-art placeholder labelled "Image to be added".

City hero images: set `heroImage: /images/…` in `content/cities/<city>.md`.

## Edit social links, email and forms

Everything is in **`src/site.config.js`**:

```js
email: 'hello@yourdomain.in',
social: { instagram: 'https://instagram.com/…', x: '', linkedin: '', youtube: '' },
forms: {
  provider: 'formspree',                         // or 'netlify'
  signupEndpoint: 'https://formspree.io/f/xxxx', // signup form on /about
  storyTipUrl: 'https://forms.gle/…',            // "Share a story" button
  walkInterestUrl: 'https://forms.gle/…',        // "Register interest" on walks
},
url: 'https://yourdomain.in',                    // canonical URLs + sitemap
```

Empty social handles show as faded "coming soon" icons.

**Signup form.** Create a free form at formspree.io and paste its endpoint into `signupEndpoint`. If you deploy on Netlify you can use `provider: 'netlify'` instead; the form is already registered in `index.html`. Until one is set, the form validates input but tells visitors it isn't connected yet.

**Analytics.** Set `analytics.provider` to `'plausible'`, `'umami'` or `'ga4'` and fill in the matching ID. Leave it as `null` to turn analytics off. Analytics never load during `npm run dev`.

## Deploy to a custom domain

The site builds to static files in `dist/`. Every route falls back to `index.html`. That is already configured for Netlify (`public/_redirects`, `netlify.toml`) and Vercel (`vercel.json`).

**Netlify**
1. Push this folder to a GitHub repository.
2. In Netlify, go to Add new site → Import from Git. Build command `npm run build`, publish directory `dist` (both are read from `netlify.toml`).
3. Go to Domain management → Add a domain. Point your DNS at Netlify as instructed. HTTPS is issued automatically.

**Vercel**
1. Import the repository. The framework preset is Vite.
2. Go to Settings → Domains → Add, then follow the DNS instructions.

**Cloudflare Pages**
1. Connect the repository. Build command `npm run build`, output `dist`.
2. Go to Custom domains → Set up a domain. `public/_redirects` handles the SPA fallback.

After you connect a domain, set `url` in `site.config.js` and redeploy so canonical URLs and the sitemap use it.

## Design system

Visit **/design-system/** on the running site for colour and type tokens, the spacing scale and every component in each of its states. Tokens live in `src/styles/tokens.css`.

## Content rules (from the brief)

- Don't invent facts, dates, quotes, sources, statistics, testimonials, partners or past events. Use `:::pending` notes until the research is done.
- City periods have `verified: false` until checked. They then show an "Unverified" marker.
- Every walk is `proposed` until it has a real date and registration link. Delhi walks stay concepts until they can be hosted in person.
- Every image needs a caption and a credit.

## Notes and possible next steps

- This is a client-rendered React app. Titles, descriptions, Open Graph tags and JSON-LD are set per page in the browser, which Google indexes. Some social-media link previews don't run JavaScript. If those previews matter, add pre-rendering (e.g. `vite-plugin-prerender`) or move to Astro later. The content files would carry over unchanged.
- A git-based CMS (Decap CMS or Pages CMS) can be pointed at `content/` so stories and walks can be edited through a web form.
