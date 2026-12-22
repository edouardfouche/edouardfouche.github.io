# Dependabot alerts of December 2026: addressable fixed, rubyzip still blocked

GitHub's weekly security digest (week of 15–22 December 2026) reported known vulnerabilities in two gems
of [`Gemfile.lock`](../Gemfile.lock): **rubyzip** (one high-severity advisory) and **addressable** (five
advisories listed, "9 more" behind a link).

## What the alerts are

The digest does not list every advisory, so the lockfile was checked against GitHub's public advisory
database (`GET https://api.github.com/advisories?ecosystem=rubygems&affects=<gem>@<version>,...`, all
100 gems of the lockfile in one request). It returned 15 advisories, which matches the digest:

| Gem | Locked | Advisories | Fixed in |
| --- | --- | --- | --- |
| addressable | 2.9.2 | 14 (CVE-2026-141524 to CVE-2026-141532 and CVE-2026-141535 to CVE-2026-141539): 8 low and 6 medium; ReDoS in URI templates, IDNA and userinfo handling | 2.10.0 (released 2026-11-23) |
| rubyzip | 2.4.1 | 1 high (CVE-2026-85396, path traversal) | 3.4.0 |

No other gem in the lockfile has a known advisory.

## addressable: updated

addressable is not pinned by the `github-pages` gem. It comes in through `jekyll` (`~> 2.4`),
`github-pages-health-check` (`~> 2.3`), `jekyll-remote-theme` (`~> 2.0`) and `sawyer` (`>= 2.3.5`, via
octokit and `jekyll-github-metadata`), and all four constraints allow 2.10.0. Its own dependency
(`public_suffix >= 2.0.2, < 8.0`) is the same as in 2.9.2.

```sh
bundle update addressable --conservative
```

This changes one line of `Gemfile.lock` (`addressable (2.9.2)` → `addressable (2.10.0)`) and nothing else.
`github-pages` stays at 232, the version that https://pages.github.com/versions/ lists today. (Version
233 is on rubygems.org since 2026-11-03, but GitHub Pages does not build with it yet, so per
[open item 6](2026-11-20-open-items.md#6-dependabot-and-the-github-pages-gem) it is not adopted.)

## rubyzip: still blocked, as recorded before

Unchanged since [the SEO record](2026-11-20-seo.md) and
[T3 of the full audit](2026-11-21-full-audit.md#t3-the-dependabot-alert-is-still-open): rubyzip comes from
`jekyll-remote-theme` 0.4.3, which `github-pages` 232 pins and which requires `rubyzip < 3.0`. Bundler
cannot override that constraint, so the patched rubyzip 3.4.0 cannot be installed without leaving the
GitHub Pages gem set.

The vulnerable code is never executed. rubyzip is used in only one place in `jekyll-remote-theme`
(`lib/jekyll-remote-theme/downloader.rb`, which unpacks a downloaded theme), and that runs only when
`_config.yml` sets `remote_theme`. It does not (the site uses `theme: minima`). The production build on
GitHub Pages ignores `Gemfile.lock` anyway.

The fix will come by itself: `github-pages` 233 pins `jekyll-remote-theme` 0.6.2, which allows
`rubyzip < 4.0`. Once https://pages.github.com/versions/ lists 233, bump the `Gemfile` constraint, run
`bundle update github-pages`, and check that the lockfile then has rubyzip ≥ 3.4.0.

**For the owner:** dismiss the rubyzip alert in GitHub (Security → Dependabot → the rubyzip alert →
Dismiss → "Vulnerable code is not actually used"), as the [handover](2026-11-22-handover.md) already
suggested. GitHub closes the addressable alerts by itself once the new `Gemfile.lock` is on `master`.

## Verification

- Toolchain set up on this machine as in [the toolchain setup](2026-11-20-toolchain-setup.md) (Homebrew
  rbenv, Ruby 3.3.14 from `.ruby-version`, `bundle install`).
- Built the site before and after the update and compared the two builds with `diff -r`. The only
  difference is the build time in `feed.xml` (`pubDate`, `lastBuildDate`), so the published HTML does
  not change.
- Ran the advisory query again on the new lockfile: only the rubyzip advisory remains.
