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
