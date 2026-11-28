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

PDFs and other files that should live at a fixed URL go in `static/`
(e.g. `static/ref/cv.pdf` is served at `/ref/cv.pdf`).
If Hugo is missing on a new machine, see AGENTS.md (Hugo install).
