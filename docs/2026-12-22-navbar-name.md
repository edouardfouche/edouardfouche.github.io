# Name in the navbar, phone menu on tablets; the home page introduction kept as an idea

Follow-up to [the open items of the same day](2026-12-22-images-and-open-items.md). The owner looked at
the home page proposal (branch `proposal/home-intro`, commit `b9c9b5a`, see
[Semantic HTML and polish](2026-11-22-semantic-html-and-polish.md#the-home-page-proposal-not-merged))
and decided to publish only its navbar part.

## What changed

- **Navbar** ([`_includes/navbar.html`](../_includes/navbar.html)): the brand on the left reads
  "Edouard Fouché" instead of "Blog", and "Blog" is the first menu item. This item carries the
  `class="home"` that highlights it on the blog index, so the highlighting works as before.
- **No introduction on the home page.** The blog index keeps its visually hidden `<h1>`
  (`_layouts/index.html` is unchanged).
- **Phone menu on tablets** ([`css/customstyle.css`](../css/customstyle.css), "TABLET NAVBAR"): with
  the longer brand and the extra item, the navbar no longer fits on one row in windows 768–991 px wide.
  It needs about 870 px there, while the old one needed 713 px of the 720 px available. The profile icons
  wrapped onto a second row, the navbar became 98 px tall instead of 51 px, and it pushed against the
  first heading. The owner chose to collapse the navbar behind the menu button below 992 px, as on
  phones, rather than hiding the icons at those widths or keeping the second row. The rules undo
  Bootstrap's `min-width: 768px` navbar rules inside `(min-width: 768px) and (max-width: 991px)`. The
  navbar keeps its tablet look (detached, rounded corners). Two details inside that range:
  - the navbar's inner `.container` gets `width: auto`. Bootstrap makes it 750 px inside a 720 px
    navbar, which put the open menu's top line and the menu button 15–30 px outside the rounded box.
    This also removes, at these widths, the known 4–6 px overflow listed in the
    [handover](2026-11-22-handover.md);
  - `.navbar-nav` has no negative side margins, so menu items and icons line up with the name.
- **Open menu height** (below 992 px, so on phones too): Bootstrap caps `.navbar-collapse` at 340 px and
  scrolls the rest inside it. With six items instead of five the profile icons fell below the cap and
  could only be reached by scrolling inside the menu. The navbar is not fixed (it scrolls with the
  page), so the cap is lifted (`max-height: none`).

At 992 px and wider the navbar stays on one row with about 85 px to spare (measured at a 992 px wide
viewport). A longer menu item or another icon can make it wrap there too: measure again after such a
change. `CLAUDE.md` says so now.

## The introduction, kept as an idea

Not published, kept for later. Branch `proposal/home-intro` (commit `b9c9b5a`) stays on GitHub with the
full version: in `_layouts/index.html`, the hidden `<h1>` becomes a visible header

```html
<header class="intro">
  <h1 class="intro-name">Edouard Fouché</h1>
  <p class="intro-text">AI engineer and data scientist. I write about how AI is changing software engineering and knowledge work, and why it makes human judgment more important, not less. <a href="/about/">More about me</a></p>
</header>
```

plus the `.intro`, `.intro-name` and `.intro-text` rules in `css/customstyle.css` (a thin rule below the
introduction, a grey 19 px text, an underlined link). The owner liked the new home page but not this
introduction. If it comes back, it probably needs different wording. Take only `_layouts/index.html` and
the `.intro` CSS from the branch, because its navbar change is now on `master`.

## Tools

- `tools/render.swift` now runs the menu test at every width below 992 px (screenshot
  `<name>-<width>-menu.png`), not only at 375 px.
- The open-menu screenshots showed a closed menu on this machine, before and after the change. The
  rendering window is off screen, so WebKit does not advance CSS transitions, and Bootstrap's collapse
  animation stayed at height 0 (`getAnimations()` showed a running height transition at time 0; after
  `finish()` the menu had its full height). The menu test now finishes running animations before it
  checks and photographs the menu. The menu itself was never broken: the class check (`opens`) passed
  throughout.
- `tools/compare_shots.py` reports a page whose screenshot is missing (`NOSHOT`) instead of stopping
  with a `KeyError`.

## Cloudflare SSL mode

The owner set SSL/TLS to Full. Checked from outside afterwards: `https://edouardfouche.com/about` still
redirects to `http://edouardfouche.com/about/`. Asked directly (bypassing Cloudflare), GitHub Pages
answers an HTTPS request with `https://edouardfouche.com/about/` and an HTTP request with
`http://edouardfouche.com/about/`. So Cloudflare still fetches over HTTP. The domain's nameservers and
A records are Cloudflare's, so the registrar (Namecheap) is not involved. Likely causes are in
Cloudflare: "Automatic SSL/TLS" still active instead of the custom mode, or a Configuration Rule or legacy
Page Rule that sets SSL to Flexible for this hostname.

## Verification

All 27 pages were built and rendered with `tools/render.swift` and axe-core 4.14.1 (hash checked against
cdnjs) at 1280, 1010, 900, 785 and 375 px windows. These are viewports of 1263, 993, 883, 768 and
358 px, because the scrollbar takes 17 px.

- The navbar is 51 px tall on every page at every width: one row at 1010 and 1280, collapsed at 900, 785
  and 375. Before the tablet rules, at 800 and 992 px windows, it was 98 px.
- The menu opens on every page at 900, 785 and 375. The open-menu screenshots show all six items and the
  profile icons inside the rounded box (tablet) or the bar (phone).
- At the boundary, measured in the page: a 991 px viewport shows the menu button, and a 993 px viewport
  shows the full row.
- axe-core: no violations on any of the 135 page-width combinations.
- Against the build without the change (1280 and 375 px): every page differs only in the navbar
  (bounding boxes `(91, 37, 706, 55)` at 1280 and `(15, 17, 144, 35)` at 375). The one exception is the
  knight's-tour post at 375, whose animated GIF shows another frame, as expected.
- Overflow: at 785 px no page is wider than the window any more (before: 774 px in a 768 px viewport). At
  1010 px the known nested-container overflow of the handover is unchanged.

After the deploy of `633b909`: the live home page has the new navbar brand, and Cloudflare served the
new `css/customstyle.css` (with the "TABLET NAVBAR" rules) at the location tested
(`cf-cache-status: EXPIRED`, so it fetched a fresh copy). Other Cloudflare locations can serve the old
copy for up to 4 hours. Until then, tablets there get the new HTML with the old CSS, which means the
two-row navbar. Purging that URL in Cloudflare removes the risk.
