# Unused images deleted, owner decisions, and what is still open

Follow-up to the [handover](2026-11-22-handover.md) and to the
[Dependabot record](2026-12-22-dependabot-addressable.md) of the same day. The owner decided several of
the open items, and the rest were checked on the live site.

## Decided by the owner

- **Impressum and privacy policy:** reviewed against the checklist in
  [Impressum and privacy policy](2026-11-21-impressum-privacy.md#what-the-owner-should-check) and found
  fine. Nothing to change.
- **Unused images:** delete them (see below).
- **Stale Dependabot branches:** delete them. When checked, GitHub already had only `master` and
  `proposal/home-intro`. The six `dependabot/bundler/*` branches (addressable 2.8.0, kramdown 2.3.1,
  rexml 3.2.5/3.2.7/3.3.3, webrick 1.8.2) existed only as stale remote-tracking refs on this machine, and
  `git fetch --prune` removed those. Nothing had to be deleted on GitHub.
- **Cloudflare:** the owner changed the settings. Checked from outside on 2026-12-22:
  - HSTS is on: `strict-transport-security: max-age=2592000` (30 days).
  - TLS 1.1 is refused and TLS 1.2 works, so the minimum TLS version is 1.2.
  - **SSL/TLS mode is still not Full.** `https://edouardfouche.com/about` returns a 301 to
    `http://edouardfouche.com/about/`, uncached (`cf-cache-status: DYNAMIC`, with an
    `x-github-request-id`), so Cloudflare still reaches GitHub Pages over plain HTTP. This is the
    Flexible behaviour described in [SEO follow-up](2026-11-20-seo-follow-up.md#3-how-to-fix-the-redirect-chains-in-cloudflare).
    Cloudflare's "Automatic SSL/TLS" setting can also choose Flexible. Set the mode explicitly to
    **Full** (not Full (strict), which fails with error 526), then check again that this redirect goes
    to `https://`.

## Unused images deleted

The [full audit](2026-11-21-full-audit.md#c4-unused-files-on-the-live-site) found many images in `img/`
that nothing refers to. The junk among them (thumbnail caches, Photoshop and GIMP sources,
`img/test.png`) had already been removed. This time every tracked image outside `docs/` and `tools/`
(152 files) was searched for by file name in every tracked source file (HTML, Markdown, YAML, CSS, JS,
XML, JSON, text), including `_drafts/`. 87 images had no match.

The 8 photos in `img/press-package-edouard-fouche/` were kept, as the audit advised: they are probably
meant as downloads. (The same folder also holds the site's share image, which `_config.yml` refers to.)

The other **79 files (9.7 MB)** were deleted:

- old profile pictures: `img/profilpic*.jpg/png` (five files);
- the old gallery: `img/gallery/` (30 files);
- logo originals and unused logos: `img/tengu_logo.PNG`, `img/tengu_logo_transparent.png`,
  `img/tengu_daishoin_miyajima.jpg`, the 5001×5001 `img/Instagram_icon.png` (1.3 MB), old employer and
  school logos (`esiee`, `gdfsuez`, `ibm`, `kit`, `nd`, `upem`, `softwarecampus`, `quantic`), old
  social icons (`facebook`, `twitter`, `xing`, `eyebeem`);
- leftovers of the old HTML CV: the `skills_*` bars, `award.png`, `diplome.png`, `xp.png`;
- PayPal donate buttons (`btn_donate_LG*`, four files) and unused favicon variants (`favicon_2.png`,
  `favicon_old.png`, `favicon_large.*`); the favicon in use, `img/favicon.png`, stays;
- images left over from posts, which the posts do not show: `img/knight/featured.png`,
  `knight_heart_big.jpg`, `simulation.jpg`, `img/color-wheel/subjective_chord_O.png` and `_s.png`,
  `img/build-logs/weight_rack.png`, `img/memes/meme_feelbadforyou_strugglingscientist.jpg`.

Their URLs on edouardfouche.com now return 404. If a file turns out to be linked from somewhere else
(for example an old profile picture used as an avatar on another site), restore it from git history:
`git checkout <commit>^ -- <path>`.

**Verification:** the site was built before and after the deletion and compared with `diff -r`. The
only differences are the deleted files under `img/` and the build time in `feed.xml`. No page,
stylesheet, script or feed in the new build contains the name of a deleted file.

After the deploy of `66434ad`, `/img/gallery/picture_1.png` and `/img/profilpic.jpg` return 404 on the
live site, while `/img/favicon.png`, a press-package photo and the home page return 200.

## The home page proposal

Rendered from `proposal/home-intro` (`b9c9b5a`) with `tools/render.swift` at 1280 and 375 px, next to
`master`, and shown to the owner. Still not merged: it waits for the owner's decision on the wording.
The branch was made before the commits of 2026-11-22 and later, so rebase it or apply its three files'
changes on current `master` before merging.

## Still open

**Watch for `github-pages` 233.** It was released on rubygems.org on 2026-11-03, but
https://pages.github.com/versions/ still lists 232 (checked 2026-12-22). As soon as that page lists 233:

1. In `Gemfile`, change `gem "github-pages", "~> 232"` to `"~> 233"`.
2. Run `bundle update github-pages` and commit `Gemfile.lock`.
3. Check that the lockfile now has `jekyll-remote-theme` 0.6.2 and rubyzip ≥ 3.4.0. That fixes the
   rubyzip alert, which the owner dismissed on 2026-12-22 as "vulnerable code is not actually used".
4. 233 also updates `jekyll-seo-tag` (2.8.0 → 2.9.1) and `jekyll-redirect-from` (0.16.0 → 0.17.0),
   which can change the generated HTML. Build before and after, compare with `diff -r`, and run the
   checks in `tools/` if anything besides timestamps differs.

Do not update earlier: local builds would then stop matching what GitHub Pages serves
([open item 6](2026-11-20-open-items.md#6-dependabot-and-the-github-pages-gem)).

**For the owner:**

- Cloudflare SSL/TLS mode → Full (see above).
- Home page wording, then merge `proposal/home-intro`.
- One public contact address everywhere, and whether the phone number stays in the public CV.
- Google Search Console and Bing: submit the sitemap.
- Which date is right for the five posts whose filename and front matter dates differ
  ([C7](2026-11-21-full-audit.md#c7-post-files)); the `google: notranslate` meta tag; `noindex` for the
  Impressum.

The technical items of the handover that need no decision are unchanged.
