# AGENTS.md: davidjohnbaker.rbind.io

Personal website for David John Baker. R blogdown + Hugo, hosted on Netlify
(the site responds with `server: Netlify`) and built from GitHub
`davidjohnbaker1/davidjohnbaker`, branch `master`.

## Hard rules

- **Never `git push`** (or push tags or branches). David pushes himself. Local commits are fine.
- Never build into `public/` locally. For test builds use `hugo -d <tmpdir>`.
  `blogdown::serve_site()` is safe because it passes `--renderToMemory`. A bare
  `hugo server` is not: Hugo 0.170 writes to `public/` by default, so add `--renderToMemory`.
- Don't re-knit the old `.Rmd` posts. Their `.html` output is committed and
  they need old packages and data (data.table, randomForest, ...).

## Stack and versions

| Piece | Version / location |
|---|---|
| Hugo | 0.170.1, **standard** (non-extended) build. Pinned in `netlify.toml` (`HUGO_VERSION`) and `.Rprofile` (`blogdown.hugo.version`); keep the two in sync. |
| blogdown | 1.24 |
| Theme | `themes/noteworthy`, **vendored** (plain files, not a submodule), from kimcc/hugo-theme-noteworthy commit 5dcc67d (Jul 2021, upstream inactive) |
| Config | `config.yaml` |

Hugo install on macOS: `blogdown::install_hugo()` can't unpack the macOS `.pkg`
(and there is no macOS extended build for 0.170). Manual install:
download `hugo_<ver>_darwin-universal.pkg` from the GitHub releases page, then run
`pkgutil --expand-full <pkg> <dir>` and copy `<dir>/Payload/hugo` to
`~/Library/Application Support/Hugo/<ver>/hugo`.

## Layout

- `content/post/<date-slug>/index.md`: posts (newer ones are plain Markdown bundles).
- `content/post/.../*.Rmd` + `.html`: old blogdown posts (2017–2021), pre-rendered.
- `content/*.md`: about, academic, industry, teaching, service, archives pages.
- `static/`: files served at fixed URLs. `static/img/` and `static/post/*_files/` hold
  images that old posts reference by absolute path. `static/ref/` and `static/academic/`
  hold CV, resume and paper PDFs.
- `public/`: built site, **still tracked in git** (see Open items).
- `index.Rmd`, `minimal_website.Rproj`: blogdown project markers; keep them.

## Local patches to the vendored theme

- `assets/css/main.css` is **precompiled** from `main.scss`, because standard Hugo has no
  Sass compiler. `head.html` loads `main.css`. After editing any `.scss`, recompile it:
  `sass::sass(sass::sass_file("themes/noteworthy/assets/css/main.scss"), output = "themes/noteworthy/assets/css/main.css", options = sass::sass_options(output_style = "expanded"))`
- `partials/head.html`: Google Analytics template and `.Site.IsServer` removed.
- `partials/nav.html`: `.Site.RSSLink` replaced with `.Site.Home.OutputFormats.Get "rss"`.
- `_default/single.html`: Disqus template removed.
- `_default/baseof.html`: `.Site.LanguageCode` changed to `.Site.Language.Locale`.
- **Favicon**: the 🎧 emoji, rendered to PNG with `ragg` (Apple Color Emoji font) and saved in
  root `static/` under the theme's file names (`favicon-*.png`, `favicon.ico`,
  `apple-touch-icon.png`, `android-chrome-*.png`, `mstile-*.png`), which override the
  theme's copies. The `mask-icon` (Safari pinned tab) link was removed from `head.html`.
- **Solarized Light colors**: the palette is set in the `// COLORS` block at the top of
  `main.scss`. The original variable names (`$teal`, `$gray-*`) are kept but now hold Solarized
  values, and there's a new `$background`. Links use orange `#CB4B16` (`$teal`), with red
  `#DC322F` on hover (`$teal-darker`). This covers in-text links, the nav menu and the paginator;
  the site title, post titles, tags and footer stay gray. Hard-coded colors were also changed to match:
  the SVG `fill` in `layouts/index.html` (paginator arrows, orange) and `partials/social.html` (icons),
  and the `theme-color` meta in `head.html`. `config.yaml` sets
  `markup.highlight.style: solarized-light` for future fenced code blocks; old posts' code
  blocks just use the `pre` background.

## Config gotchas (Hugo 0.170)

- YAML is 1.2: `yes`/`no` are **strings**, not booleans. Use `true`/`false`, both in
  `config.yaml` and in front matter. (`draft: yes` would publish the post.)
- `security.allowContent` must allow `text/html`, otherwise the old `.html` posts fail to build.
- `ignoreFiles` excludes `.Rmd` so raw sources aren't copied into the site.
- The Bluesky URL is stored in the `twitter` param (the theme only has a Twitter icon).

## Writing conventions

- `:wq` at the end of a page or post is David's sign-off (a Vim joke). It's intentional:
  don't remove it or flag it as a stray Vim command.

## Post workflow

See README.md: `new_post()` → `serve_site()` → `draft: false` → `check_site()` →
commit → David pushes.

## Cleanup history (2026-11-28 session)

- Snapshot before cleanup: tag `archive/pre-cleanup-2026-11-28` and branch
  `backup/pre-cleanup-2026-11-28` (local only, not pushed).
- Removed `retired_academic_theme/` (old Academic/Wowchemy site and the even older site),
  `reference/`, empty `R/build*.R`, `resources/_gen/`, a Hugo demo post
  (`math-typesetting.mmark`), and stray `.DS_Store`, `.gitignore~` and `.hugo_build.lock` files.
  All of it is recoverable from the tag.
- Before deleting, copied old post images into `static/`, and copied PDFs that existed only
  in `public/` into `static/`. Fixed `content/post/2023-12-05-orgflow-system-and-tools/ headings.png`
  (leading space in the file name).
- Replaced the submodule with a vendored theme; upgraded Hugo from 0.82 to 0.170.1.
- `config.yaml`: pagination syntax, booleans, `locale`, social URLs given `https://`,
  author set; dead UA Google Analytics and empty Disqus removed.
- Fixed `.gitignore`: inline comments had broken its patterns.
- Moved a stray Vim-encrypted root file named `\` to `~/Documents/website_vimcrypt_note`.
- A git stash ("hugo server output accidentally written to public/") holds a local server
  render that was cleaned out of `public/`. It's safe to drop: `git stash drop`.
- Spell check of all `content/` `.md`/`.Rmd`/`.html` (hunspell, en_US + en_GB), with about 117 typos
  fixed. For old Rmd posts, fixes were applied to both `.Rmd` and the committed `.html` by
  exact replacement, without re-knitting. "aalllll" (thank-you-toynbee) is intentional.
- Theme colors changed to Solarized Light; favicon changed to the 🎧 emoji (see theme patches above).
- README gained sections on writing posts, editing the main pages and menu, and checking locally.
- David pushed the session's work to `origin/master` (through `fa730c4`). Push with
  `git push origin master`, not `--tags`/`--all`, so the backup tag and branch stay local.
  After the first deploy on Hugo 0.170.1, check the Netlify deploy log and the live site.

## Pre-push deploy check (how it was verified)

1. `git clone` the local repo into a temp dir, so only committed files are used.
2. Run `HUGO_ENV=production hugo` there, the same command Netlify runs. This writes into the
   clone's committed `public/`, just like Netlify.
3. Fetch the live `https://davidjohnbaker.rbind.io/sitemap.xml` and confirm every URL exists in
   the clone's `public/`. Also spot-check the PDFs under `/ref/` and `/academic/papers/`, the old
   `/posts/...` URLs, `/index.xml` and `/favicon.ico`.
4. Check internal `href`/`src` targets in freshly generated pages (build into a separate empty
   dir with `hugo -d <tmp>`), then compare any failures with the live site, to tell new
   breakage from old breakage.

Result on 2026-11-28: clean build. The only live URL dropped was `/post/math-typesetting/`
(the deleted demo post). All remaining broken links already 404 live (see Open items).

## Local environment notes

- A second, older Hugo exists at `/usr/local/bin/hugo`. blogdown uses
  `~/Library/Application Support/Hugo/0.170.1/hugo`; in a terminal, call that path explicitly.
- `layouts/shortcodes/blogdown/postref.html` (untracked) is auto-created by blogdown when it
  tries to knit an Rmd. It isn't needed and can be ignored or deleted.
- `serve_site()` tries to knit the two never-rendered "Hire Me" part I/II `.Rmd` posts and
  fails (their beer data is missing). The preview still works.

## Open items

1. **`public/` is load-bearing.** (Partly addressed: `static/_redirects` force-redirects (`301!`)
   all 118 old `/posts/...` URLs, plus stale `/page/20-21/` and two dead tag pages, to current
   pages. Some stale `/posts/` copies loaded CSS from `localhost:4321` after a 2024 local
   `hugo server` run wrote into `public/`.) Netlify runs `hugo` into the committed `public/` without
   cleaning it, so stale files there are still served. In particular, old `/posts/<slug>/`
   URLs (pre-2021 slugs) exist only in `public/`, and posts link to some of them
   (e.g. the Huron post links to `/posts/2023-05-21-...`). Before untracking `public/`,
   add Netlify redirects from `/posts/...` to the current `/post/...` URLs, or fix the links.
   The PDFs have already been moved to `static/`.
2. Two posts never rendered and 404 live: `2018-01-14-hire-me-as-a-data-scientist-part-i`
   and `part-ii` (`index.Rmd` only).
3. Seven orgflow posts are `draft: true`.
4. The `back-to-musicology` summary uses a relative image (`trompa1.png`) that breaks on list/tag pages.
5. The repo is about 324 MB packed, mostly history. Shrinking it requires a history rewrite
   and a force push, so only with David.
6. Old Academic-theme front matter keys (`featured`, `highlight`, per-post `math`) are unused by this theme.
7. Broken links that already exist live (not caused by the cleanup):
   - Old-style internal links like `/post/blog-on-blogs/`, `/post/begin-the-fugue-part-ii/` and
     `/post/thank-you-toynbee/`, which should point to the current URLs.
   - Bare web links without `https://` (`www.flatironschool.com`, `medium.com`,
     `www.github.com`, `www.researchgate.com`, `www.sliethepie.com`).
   - A dead `sci-hub.tw` link.
8. About and Academic link to different CV and resume versions in `static/ref/`; pick the
   current ones.
9. README "Migration" checklist: "Spell Check It all" could be ticked. "Insert Missing Links on
   Icons" and "Load In All PDFs Pubs to Host" are partly done. "Clean Old Tags" and
   "Launch on New Server" are not started.
