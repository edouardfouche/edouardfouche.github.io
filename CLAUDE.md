# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal website and blog of Edouard Fouché, served at https://edouardfouche.com (see `CNAME`). It is a
Jekyll static site with no tests, linter, or CI. The checks in `tools/` stand in for them (static
audit, link check, dead CSS, WebKit screenshots with a before/after comparison, axe-core); see
`tools/README.md`. Run them before and after a change that could affect rendering.

## Documenting work (always)

At the start of a session, read the index in `docs/README.md`: the newest records describe the current
state, open items and decisions that are waiting for the owner (the latest handover record lists them).

Record every piece of maintenance or development work in `docs/` as Markdown. This includes what you
observed, what you changed and why, and how you verified it.

- Name each file `docs/YYYY-MM-DD-<topic>.md`, using the date of the work and a short kebab-case topic.
  Do not add Jekyll front matter.
- Add each new file to the index table in `docs/README.md`, which also explains the conventions.
- Dated files are records. When something changes later, write a new dated file that links to the
  old one; do not rewrite history.
- The repository is public. Never put email addresses, tokens or local machine paths in `docs/`.
- `docs/` is excluded from the published site in `_config.yml`, and must stay excluded.

## Build and deploy

- Toolchain: rbenv (Homebrew) with the Ruby version pinned in `.ruby-version`, matching the Ruby that
  GitHub Pages uses. Non-interactive shells (such as Claude Code's Bash tool) may not load rbenv and fall
  back to the macOS system Ruby, so `bundle` fails: prefix commands with `eval "$(rbenv init - zsh)" &&`.
- Setup: `bundle install`. Preview: `bundle exec jekyll serve`, then open http://localhost:4000 (add
  `--drafts` to render `_drafts/`). Build only: `bundle exec jekyll build`, which writes to `_site/`.
  `_config.yml` is not reloaded by `serve`, so restart the server after you edit it.
- Deploy: GitHub Pages builds the site directly from the root of `master` (legacy Pages build, no
  workflow). **Pushing to `master` publishes the site.**
- The `Gemfile` uses the `github-pages` gem, which pins the same versions that GitHub Pages builds with
  (Jekyll 3.10, kramdown with GFM input, jekyll-feed, minima): see https://pages.github.com/versions/.
  A local build therefore renders the same HTML as production. Do not add plugins that are not on the
  GitHub Pages allowlist, or Jekyll 4-only features, because the production build ignores the
  `Gemfile` and would break or render them differently.
- Upgrading: when https://pages.github.com/versions/ lists a newer `github-pages` version, bump the
  constraint in the `Gemfile`, run `bundle update github-pages`, and commit `Gemfile.lock`.
- `_config.yml`'s `exclude` list keeps repo-only files (README, CLAUDE.md, docs/, tools/, Gemfile, ...) out of the
  published site. Jekyll copies every other file without front matter as-is, so add any new repo-only
  file to that list.

## Architecture

**The top-level `.md` pages are only stubs.** `about.md`, `cv.md`, `publications.md`, `services.md`,
`book-me.md`, `citation-policy.md`, `impressum.md` and `404.md` contain only front matter (layout,
title, description, permalink). Each page's real content is hand-written HTML in the matching
`_layouts/<name>.html`. To change what a page says, edit its layout.

**Most layouts are standalone documents.** Every layout except `post.html` (which extends
`default.html`) is a full `<!doctype html>` page that includes `head.html`, `navbar.html`,
`footer.html` and `script.html` itself. Change shared page chrome in `_includes/`. A new top-level page
needs its own layout, a stub `.md`, and a link in `_includes/navbar.html`.
The navbar shows the name as its brand and "Blog" as the first menu item. Below 992px it collapses behind
the menu button, on tablets too (the "TABLET NAVBAR" rules in `css/customstyle.css`), because the full
row needs about 870px. A longer menu can wrap at 992px and wider, so check the width of the row
after you add an item (see `docs/2026-12-22-navbar-name.md`).

**Page structure (accessibility):** the navbar is a `<nav>`, the footer a `<footer>`, and each layout
wraps its content (not the navbar or footer) in one `<main>`. Every page has exactly one `<h1>`: the page
title (on the blog index a visually hidden one, `.sr-only`, while post titles there are
`<h2 class="post-title">`). IDs must be unique per page; the navbar icons share the class
`.icon-container`. Write notes as Liquid comments (`{% comment %}…{% endcomment %}`), not HTML
comments, which are sent to every visitor; the only HTML comments left are Cloudflare's `email_off`
markers in the Impressum. Every content image needs a descriptive `alt`.

**Styling:** Bootstrap 3.1.1 CSS (`css/bootstrap.css`, `css/bootstrap-theme.css`) plus
`css/customstyle.css`, `css/style.css` and `css/syntax.css` (code highlighting), all loaded from
`_includes/head.html`. `css/bootstrap.css` is a locally modified copy: link colour #005e86, dark code
blocks (`pre` background #272822, which `syntax.css` relies on) and the padding of the phone menu items.
Move these into `customstyle.css` before replacing or upgrading the file. All CSS files are served as they
are, without compilation, so write plain CSS: no Sass variables, `@include` or `//` comments (browsers
drop such rules; `style.css` was rewritten for this reason). `theme: minima` is set in `_config.yml`
and `_sass/` exists, but the custom layouts do not reference either. Removing the theme line breaks the
build, and GitHub Pages would then fall back to its default theme, so leave it. Upgrading the Bootstrap
CSS can change the design, so leave it unless that is the goal. Links in running text are underlined
(accessibility), and code colours meet 4.5:1 contrast; keep it that way.

**Font:** the stack `Cambria, Caladea, Georgia, serif` is set once, on `body` in `css/style.css`;
everything inherits it, so do not set `font-family` elsewhere. Cambria comes only with Windows and
Microsoft Office. Caladea, a free metric-compatible substitute (same widths, so text wraps the same),
is self-hosted in `fonts/caladea/` (WOFF2, with its SIL Open Font License in `OFL.txt`, which must stay
next to the files) and declared with `@font-face` at the top of `style.css`. Browsers download it only
where Cambria is missing.

**Global scripts in `head.html`:** MathJax 2.7.9 from cdnjs, only on pages whose front matter sets
`math: true` (today the concept-drift and knight's-tour posts). A post with LaTeX needs that line, or its
formulas show as raw TeX. MathJax is loaded `async` so that it does not block rendering, so do not
add inline scripts that call `MathJax` directly. It carries an `integrity` hash: if you change its
version, update the hash, or the browser refuses to run it. Then jQuery 3.7.1
(`js/jquery-3.7.1.min.js`, self-hosted so that pages do not contact Google) and Bootstrap JS 3.4.1
(`js/bootstrap.min.js`), both with `defer`, which keeps their order. Their only job is Bootstrap's
collapse plugin, which drives the mobile navbar toggle, so do not add inline scripts that need jQuery
before the page has loaded. Analytics is Simple Analytics in `_includes/script.html`. Google Analytics
and Disqus were removed over GDPR concerns, so do not add tracking or third-party embeds that collect
personal data. The Book Me page links the Google Form instead of embedding it for the same reason.

**Impressum and privacy policy:** `_layouts/impressum.html` holds both (the privacy policy is at
`/impressum/#datenschutz`, linked from the footer). The privacy policy lists every service that
receives visitors' data (GitHub Pages, Cloudflare, Simple Analytics, giscus, the Google Form, MathJax
from cdnjs). When you add, remove or embed a third-party service, update it in the same change. The
license statement is CC BY-SA 4.0 for texts and images by the owner, excluding Chérie Birkner's photos,
the publications and third-party content; the footer, the Impressum, the Citation Policy and the
`copyright` meta tag say the same.

**Edge rewrites:** the site is served through Cloudflare, which rewrites some HTML (`http://` links to
`https://`, email obfuscation). The live HTML can therefore differ slightly from `_site/`.
Cloudflare is also the DNS provider. Its SSL/TLS mode should be **Full**: GitHub Pages has no
certificate for the domain (it presents `*.github.io`), so **Full (strict)** fails with error 526,
and **Flexible** makes GitHub's own redirects (`www`, trailing slash) point to `http://`. Do not turn
on "Enforce HTTPS" in the GitHub Pages settings, because Cloudflare already enforces HTTPS. See
`docs/2026-11-20-seo-follow-up.md`.
Cloudflare caches static files (CSS, JS, images) for up to 4 hours (`max-age=14400`), but not HTML.
After a deploy that changes such a file, the live site can serve the new HTML with the old file
until the cached copy expires. Check `cf-cache-status` on the changed file, and purge its URL in
Cloudflare if the mix matters. See `docs/2026-11-21-publications-scholar-sync.md`.

**SEO:** `{% seo %}` (jekyll-seo-tag) in `head.html` writes the `<title>`, meta description, canonical
URL, Open Graph and Twitter card tags, and JSON-LD structured data, so do not add those tags by hand.
Its settings are in `_config.yml`: `title`, `tagline` (the home page is titled "Edouard Fouché | Blog",
every other page "<page title> | Edouard Fouché"), `description` (the fallback meta description, also
used by the RSS feed), `author`, `social.links` (the profiles listed as `sameAs`), and a front matter
default `image` (the share image). Each top-level stub sets its own `description:`, and `about.md` sets
`seo: type: Person`. `robots: noindex` in front matter keeps a page out of search results (used by
`404.md`). jekyll-sitemap generates `/sitemap.xml` (pages, posts and every PDF) and a `/robots.txt`
that points to it. If you add a `robots.txt` file, it replaces the generated one, so keep the
`Sitemap:` line in it. (Cloudflare used to prepend its managed comment block to the served
`robots.txt`; as of 2026-11-21 it serves the generated file unchanged.) See `docs/2026-11-20-seo.md`.

## Blog posts

- Posts are files in `_posts/` named `YYYY-MM-DD-Title-With-Dashes.markdown`. Their front matter is
  `layout: post`, `title`, `date`, `comments: true` and `categories`, plus `math: true` if the post
  contains LaTeX (see the global scripts above). Dates are rendered in the
  `timezone: Europe/Berlin` set in `_config.yml`. Without that setting, GitHub's UTC build would show a
  midnight `+0100` post on the previous day.
- `permalink: /:title/` builds each post's URL from the **filename** slug, not from the `title` field.
  Renaming a post file changes its public URL and detaches its giscus comments, which are mapped by
  pathname to GitHub Discussions (`_includes/giscus.html`).
- The blog index (`_layouts/index.html`) and every post (`_layouts/default.html`) put their content in
  `.blog-column` (`css/customstyle.css`): a centered column with 720px of text and the same margins on
  both, so the text does not move when you open a post. Keep blog markup inside it, and do not wrap it
  in a Bootstrap `.row`, whose negative margin shifts the text. See `docs/2026-11-21-blog-margins.md`.
- `<!--more-->` separates the excerpt. The blog index (`_layouts/index.html`) shows the excerpt, and it
  is also the post's meta description unless the front matter sets `description:`. A post can set
  `image:` (a path like `/img/posts/...`) to use its own share image instead of the default portrait.
  `feed.xml` is a hand-written RSS feed of the last 10 posts with their full content. It takes the place
  of the feed that jekyll-feed would generate, and makes site-relative `src="/…"` and `href="/…"`
  absolute, because RSS has no base URL.
- Images: recent posts use `/img/posts/YYYY-MM-DD-<name>.jpg`, and older posts use
  `/img/<post-slug>/`. The usual pattern is kramdown attribute lists, with the image's pixel size:
  ```
  <br>
  ![Describe the image](/img/posts/2026-04-21-taste.jpg){:class="img-responsive" width="1440" height="871"}
  {:style="max-width: 600px; margin: auto"}
  <br>
  ```
  `width`/`height` let browsers reserve the space before the image loads (`.entry img { height: auto }`
  keeps the proportions), and `_layouts/post.html` adds `loading="lazy"` to every image that has them,
  except the first image of the post.
  Posts are at most 720px wide, so export images at most 1440px wide (2x for high-density screens):
  JPEG for photos and illustrations, PNG only for graphics with flat colours or transparency
  (`sips -Z 1440 -s format jpeg -s formatOptions 82 in.png --out out.jpg` resizes on macOS). Remove
  the metadata before committing, because phone photos carry the GPS position: `exiftool -all= out.jpg`,
  or Preview → Tools → Show Inspector → GPS → Remove Location Info. Write a real alt text instead of
  "img".

## Publications and CV

- `_layouts/publications.html` holds the publication list as hand-maintained HTML, grouped by year
  under `<h2><b> YEAR </b></h2>` headings, newest first. Each entry is a
  `<div class="information-line"><p>…</p></div>` that contains bold authors, a linked title, the venue,
  and then `<b> Supplementary Material:</b>` links. Copy an existing entry when you add one. The
  entries' font weight and line height, and the spacing below each heading, come from the
  `body.publications` rules in `css/customstyle.css`. They reproduce the look the page had while its
  headings were left unclosed (see `docs/2026-11-21-publications-scholar-sync.md`).
- Paper PDFs, slides and posters go in `publications/` and are linked by absolute URL
  (`https://edouardfouche.com/publications/<file>`). Name the files `SLIDES_<NAME>_<VENUE><YY>.pdf` and
  `POSTER_<NAME>_<VENUE><YY>.pdf`, for example `POSTER_SARAF_KDD26.pdf`.
- The CV page is hand-written HTML in `_layouts/cv.html`. The downloadable CV is `Resume_CV_FOUCHE.pdf`
  at the repo root.
