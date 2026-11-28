# Website


This is the readme for my website. 

I am still in the process of updating content from the migration. 

# Migration 

* [ ] Spell Check It all 
* [ ] Insert Missing Links on Icons  
* [ ] Load In All PDFs Pubs to Host 
* [X] Migrate Old Materials 
* [ ] Clean Old Tags 
* [X] Find All Old Images 
* [ ] Launch on New Server

# Future Posts 

* [ ] Aural Skills Chapter
* [ ] Pre-Dominant Paper in Music Perception 
* [ ] GTD
* [ ] Oxford Chapter 

# How to write and publish a post

1. Open `minimal_website.Rproj` (this loads `.Rprofile` with the blogdown settings).
2. `blogdown::new_post("Post Title", tags = c("tag1", "tag2"))` creates
   `content/post/YYYY-MM-DD-post-title/index.md`. Put images in that same folder
   and reference them by file name.
3. `blogdown::serve_site()` to preview. Drafts are shown in the preview.
4. When it's ready, set `draft: false` in the front matter (use `true`/`false`, not `yes`/`no`).
5. `blogdown::check_site()`, then `blogdown::stop_server()`.
6. Commit, then `git push` yourself. Netlify rebuilds the site from GitHub.

# How to edit the main pages (About, Academic, Industry, ...)

Each menu item at the top of the site is a plain Markdown file in `content/`:

| Menu item | File | Notes |
|---|---|---|
| About | `content/about.md` | |
| Blog | `content/archives.md` | Auto-generated list of posts; no text to edit. |
| Academic | `content/academic.md` | |
| Industry | `content/industry.md` | |
| Teaching | `content/teaching.md` | |
| Service | `content/service.md` | |
| Tags | (none) | Built automatically from post `tags:`. |

1. Open the file and edit the text below the `---` front matter block. Use normal
   Markdown (`## Heading`, `**bold**`, `[link text](https://...)`).
2. To link a PDF (CV, resume, paper), put the file in `static/ref/` (or
   `static/academic/papers/`) and link it as `/ref/file-name.pdf`. When you replace
   a CV, update every link to it; `grep -rn "ref/" content/*.md` finds them.
3. Preview with `blogdown::serve_site()`; the page refreshes as you save.
4. Commit, then push yourself.

To add, remove, rename or reorder menu items, edit the `menu: main:` list in
`config.yaml` (`name` is the label, `url` the page, `weight` the order, lowest
first). A new page also needs a matching `content/<name>.md` with
`title:` and `type: section` in its front matter, like the existing ones.

The tagline under the site title ("Music, Theory, Sciences") is `params: description`
in `config.yaml`, and the social icons are the `params` URLs below it.

# How to check the site locally before pushing

Run these in R from the project (open `minimal_website.Rproj` first).
None of them write to `public/`.

1. **Preview while editing:** `blogdown::serve_site()` opens a live preview
   (rendered in memory). Click through the pages you changed, then run
   `blogdown::stop_server()`.
2. **Run the checks:** `blogdown::check_site()`. The 7 orgflow drafts and the 2
   unrendered "Hire Me" Rmd posts are known TODOs; anything else needs a look.
3. **Do a full production build into a temporary folder.** This matches what
   Netlify runs, except drafts are left out:

   ```r
   site_dir <- file.path(tempdir(), "site")
   system2(blogdown::find_hugo(), c("-d", site_dir, "--cleanDestinationDir"))
   ```

   The output should end with a page count and contain no `ERROR` or `WARN` lines.
4. **Look at the production build:** `servr::httd(site_dir)` serves it in the
   browser. Check that the new post shows up, isn't marked as a draft, and that its
   images load. Stop it with `servr::daemon_stop()`.
5. **Confirm `public/` is untouched:** `git status` should list only the files
   you meant to change. If `public/` shows changes, restore it with
   `git checkout -- public` before committing.
6. Commit, then push yourself.

PDFs and other files that should live at a fixed URL go in `static/`
(e.g. `static/ref/cv.pdf` is served at `/ref/cv.pdf`).
If Hugo is missing on a new machine, see AGENTS.md (Hugo install).
