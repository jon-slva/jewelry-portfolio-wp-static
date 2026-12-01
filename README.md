# Jewelry by Jonathan Silva

Portfolio site for Jonathan Silva – CAD/CAM director, designer and 3D sculptor.

A fully static React site (no database, no server) hosted on GitHub Pages at
[jewelrybyjs.com](https://jewelrybyjs.com). Content lives in plain
files under `src/content/`. A local admin for editing it is planned (see [docs/PLAN.md](docs/PLAN.md)).

> 🚧 Work in progress – the site is being rebuilt from the old WordPress version. Progress is tracked
> in [docs/PLAN.md](docs/PLAN.md).

## Requirements

- [Node.js](https://nodejs.org/) 24 (the version is pinned in `.nvmrc`)
- npm (comes with Node)

If you use [nvm](https://github.com/nvm-sh/nvm), run `nvm use` in the project folder to switch to
the right Node version.

## Getting started

```bash
npm install     # first time only, or after pulling new dependencies
npm run dev     # start the local site at http://localhost:5173
```

The dev server reloads automatically when you save a file. Before starting, it builds the web
versions of the images (see [Images](#images)). The very first time that takes about 15 seconds.

## Scripts

| Command                | What it does                                                                   |
| ---------------------- | ------------------------------------------------------------------------------ |
| `npm run dev`          | Run the site locally with live reload                                          |
| `npm run build`        | Check the content, then build the static site into `build/client/`             |
| `npm run preview`      | Serve the last build at http://localhost:4173, the way GitHub Pages will       |
| `npm run deploy`       | Build the site and publish it to jewelrybyjs.com (see [Deploying](#deploying)) |
| `npm run images`       | Build web-sized copies of the content images (runs before dev and build)       |
| `npm run gif-to-video` | Turn an animated GIF into a much smaller looping video (see [Images](#images)) |
| `npm run validate`     | Check the content files for mistakes (see [Content](#content))                 |
| `npm run import:wp`    | One-off import from the old WordPress site (see below)                         |
| `npm run typecheck`    | Check TypeScript types                                                         |
| `npm run lint`         | Check code for common mistakes (ESLint)                                        |
| `npm run format`       | Auto-format code (Prettier)                                                    |
| `npm test`             | Run the unit tests once (`npm run test:watch` to keep watching)                |

## Deploying

The site is hosted by GitHub Pages at **https://jewelrybyjs.com**. GitHub publishes whatever is on
the `gh-pages` branch, which `npm run deploy` writes.

To check a build locally first, exactly as it will be published:

```bash
npm run build
npm run preview   # http://localhost:4173/
```

Then publish it:

```bash
npm run deploy
```

That runs, and stops at the first problem:

1. the unit tests
2. the content check (`npm run validate`) and the image build
3. the site build
4. a final step that arranges the files for GitHub Pages (`scripts/postbuild/`): the 404 page,
   `robots.txt`, `sitemap.xml`, the `CNAME` file, old-URL redirects
5. publishing `build/client/` to the `gh-pages` branch

The site updates a minute or two later.

- **The `CNAME` file** holds the custom domain. GitHub keeps the domain setting in that file on the
  `gh-pages` branch, and each deploy replaces the branch, so every build writes it. Without it, a
  deploy would switch the domain off.
- **If publishing stops with `HTTP 408`** (a timeout while uploading), run it again with git set to
  HTTP/1.1 for that one run:

  ```bash
  GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.version GIT_CONFIG_VALUE_0=HTTP/1.1 npm run deploy
  ```

### Going live: pointing jewelrybyjs.com at GitHub (one time)

The domain's DNS is managed at Cloudflare. Its mail (`MX`) records point to GoDaddy email and must
stay as they are: only the website records change.

1. **Custom domain in GitHub**: repo Settings → Pages → Custom domain is `jewelrybyjs.com` (done).
   From then on, the github.io address forwards to the domain.
2. **Deploy** with `npm run deploy`. Nobody sees it yet: the domain still points at WordPress.
3. **Before changing DNS**:
   - save a copy of the current records (Cloudflare → DNS → Records → Import and Export → Export,
     or a screenshot)
   - download anything you still want from WordPress. Once the domain moves, its admin is hard to
     reach.
4. **In Cloudflare → DNS → Records**, for the website only:
   - delete the existing `A` and `AAAA` records for `jewelrybyjs.com` (Name shows the domain or
     `@`) and the `www` record
   - add these, all set to **DNS only** (grey cloud):

     | Type  | Name  | Content               |
     | ----- | ----- | --------------------- |
     | A     | `@`   | `185.199.108.153`     |
     | A     | `@`   | `185.199.109.153`     |
     | A     | `@`   | `185.199.110.153`     |
     | A     | `@`   | `185.199.111.153`     |
     | AAAA  | `@`   | `2606:50c0:8000::153` |
     | AAAA  | `@`   | `2606:50c0:8001::153` |
     | AAAA  | `@`   | `2606:50c0:8002::153` |
     | AAAA  | `@`   | `2606:50c0:8003::153` |
     | CNAME | `www` | `jon-slva.github.io`  |

   - leave every other record alone, especially `MX` and anything mail-related (`mail`, `email`,
     `autodiscover`, `TXT` records)

   "DNS only" matters: with Cloudflare's proxy on (orange cloud), the domain points at Cloudflare
   instead of GitHub, so GitHub can't confirm the domain or get its HTTPS certificate. Cloudflare's
   free certificate only works through that proxy, so it stops being used. GitHub provides the
   site's certificate instead (free, renewed automatically). Cloudflare's SSL/TLS settings don't
   need changing.

5. **Wait for GitHub**: repo Settings → Pages shows "DNS check successful" (usually minutes,
   sometimes a few hours), then gets an HTTPS certificate (up to about an hour). Then tick
   **Enforce HTTPS**. Until the certificate is ready, `https://jewelrybyjs.com` shows a browser
   certificate warning (`http://` works), so make the switch at a quiet time.
6. **Recommended: verify the domain** for your GitHub account (your profile Settings → Pages → Add a
   domain). It asks for one `TXT` record in Cloudflare, and stops anyone else from using
   jewelrybyjs.com on their own GitHub Pages site.

Some visitors may still see WordPress for a while after the change, until their DNS cache expires.

### After the switch

- [ ] https://jewelrybyjs.com and https://www.jewelrybyjs.com open the new site, with the padlock
- [ ] `http://` addresses forward to `https://` (Enforce HTTPS is ticked)
- [ ] Click through: home, filters, a few items, resume, contact (send yourself a test message), an
      unknown address (404 page), an old item address (forwards to the new one)
- [ ] Email to your @jewelrybyjs.com address still arrives, if you keep email at this domain
- [ ] [Google Search Console](https://search.google.com/search-console): add the domain, then
      submit `https://jewelrybyjs.com/sitemap.xml`
- [ ] Share a page link (e.g. in a LinkedIn draft) and check the preview card

### Shutting down WordPress

The new site doesn't use anything from WordPress, but the WordPress hosting still holds things that
aren't in this repo: the database, attachments the site never used, and possibly larger originals of
the images. Deleting it can't be undone, so:

- [ ] **Back it up first.** The WordPress admin can't be reached through jewelrybyjs.com anymore
      (the domain now goes to GitHub), so use GoDaddy's hosting dashboard instead: its backup tool
      or cPanel. Download a full backup (files and database), or at least `wp-content/uploads`.
- [ ] **Cancel only the hosting, never the domain.** jewelrybyjs.com is registered at GoDaddy and
      renews on 1 February each year. Keep auto-renew on there, or move the domain to Cloudflare
      Registrar. If it lapses, the site goes offline. The DNS stays at Cloudflare either way.
- [ ] **Check email first.** If you keep @jewelrybyjs.com email, make sure it isn't part of the
      hosting plan you're cancelling. If you don't, delete the `MX` and `email` records in
      Cloudflare, and consider adding the "this domain sends no email" records (`TXT @` →
      `v=spf1 -all`, `TXT _dmarc` → `v=DMARC1; p=reject;`) so nobody can send mail pretending to be
      it.
- [ ] **Optionally wait** until the hosting's billing period ends. While it exists, going back only
      means pointing the DNS at it again.

<!-- TODO(phase 2): admin instructions. -->

## Project layout

```
src/
  root.tsx           HTML shell, fonts, error page
  routes.ts          URL → page mapping (keeps the old WordPress URLs)
  pages/             one folder per page
  components/        shared building blocks (site layout, 404, …)
  styles/            global styles and design variables (_variables.scss)
  content/           all site content: text, settings and images (see Content below)
scripts/
  import-wp/         one-off WordPress import
  validate/          content checks (npm run validate)
  images/            web image and video build (npm run images)
  gif-to-video/      GIF → MP4 conversion (npm run gif-to-video)
config/              build settings shared by Vite and React Router
docs/                plan, migration report, concepts, reference screenshots of the old site
legacy/wp-export/    old WordPress static export, used for the content import (removed after launch)
```

For how the less obvious pieces work (pre-rendering, hydration, generated route types, the base
path and so on), see [docs/concepts.md](docs/concepts.md).

## Content

Everything the site shows lives in `src/content/` as plain JSON files and images:

```
src/content/
  site.json            title, tagline, logo, social links, contact form key, resume PDF
  grid.json            front-page order of the items, plus tiles per row and spacing
  categories.json      categories, in filter-bar order
  tags.json            tags
  redirects.json       old item URLs that forward to the current one
  items/<slug>.json    one file per portfolio item (its URL is /portfolio-item/<slug>/)
  media/<slug>/        that item's original images
  media/site/          logo, resume PDF and other shared files
  schema.ts            the rules every file above must follow
```

Until the admin exists, edit these files directly. A few things to know:

- **New item**: add `items/<slug>.json` (copy an existing one), put its images in `media/<slug>/`,
  and add the slug to `items` in `grid.json` where it should appear.
- **Draft**: set `"draft": true` to hide an item from the site without deleting it.
- **Layout**: `"layout"` is `{ "type": "masonry", "columns": 2 }` (2–3 columns),
  `{ "type": "gallery", "columns": 3 }` (2–4) or `{ "type": "stacked" }`. In masonry, an image with
  `"size": "large"` takes up two cells.
- **File names** must be lowercase (`hero-shot.jpg`, not `Hero-Shot.JPG`).

Run `npm run validate` after editing. It lists any mistakes: a misspelled field, a missing image, an
unknown category or tag, an item missing from `grid.json`. The build runs the same check and stops
if anything is wrong.

### Contact form

The Contact page form is delivered by [Web3Forms](https://web3forms.com), which emails each message
to you. To switch it on, get a free access key there (enter your email; the key arrives by email)
and paste it into `contactFormKey` in `src/content/site.json`. While it's empty, the page shows a
note instead of the form and `npm run validate` reminds you. The key is safe to publish: it can
only send to your address.

### Importing from WordPress

The content was imported once from the old WordPress site with `npm run import:wp`. It needs the
WordPress export file in `_source/` (kept out of git) and the static export in `legacy/wp-export/`.
It writes the content files, copies the images and writes
[docs/migration-report.md](docs/migration-report.md), which lists everything changed or left
behind. Running it again would overwrite later edits, so it refuses unless you add `-- --force`.

## Images

Keep only the **original, full-size** images in `src/content/media/`. `npm run images` turns each
image the content uses into WebP files at several widths plus a JPEG fallback, in `public/img/`.
Pages then serve the smallest file that looks sharp on each screen, and only load images as they
scroll into view.

- It runs automatically before `npm run dev` and `npm run build`. Run it yourself after adding or
  replacing an image while the dev server is running.
- Unchanged images are skipped, so only new or edited ones take time.
- `public/img/` and `src/generated/` are generated and git-ignored. Delete them to force a full
  rebuild.

### Animated GIFs → video

GIFs are huge (the two turnarounds were 13 and 15 MB). A short silent MP4 that loops looks the same
at a fraction of the size (0.75 and 2.5 MB). To convert one (needs [ffmpeg](https://ffmpeg.org/):
`brew install ffmpeg`):

```bash
npm run gif-to-video -- media/<slug>/<name>.gif               # full size, for an item page
npm run gif-to-video -- media/<slug>/<name>.gif --width 400   # smaller, for a grid tile
```

It writes `<name>.mp4` and a still `<name>-poster.jpg` next to the GIF and prints the entry to use in
the item file:

```json
{
  "type": "video",
  "file": "media/<slug>/<name>.mp4",
  "poster": "media/<slug>/<name>-poster.jpg",
  "alt": "…",
  "size": "normal"
}
```

For a grid tile, set the item's `"coverVideo"` to the video and `"cover"` to the poster. Then delete
the GIF. On the site, videos play muted and looping like a GIF, only download when scrolled into
view, and show the poster with play controls to visitors who have reduced motion turned on.

## Styling

Each component has its own `*.module.scss` file next to it. Colors, fonts, spacing and breakpoints
are defined once in `src/styles/_variables.scss` – change them there to restyle the whole site.
