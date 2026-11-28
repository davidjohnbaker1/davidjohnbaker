# Load the user's own ~/.Rprofile first, if any
if (file.exists("~/.Rprofile")) {
  base::sys.source("~/.Rprofile", envir = environment())
}

options(
  # Keep in sync with HUGO_VERSION in netlify.toml
  blogdown.hugo.version = "0.170.1",
  blogdown.author = "David John Baker",
  blogdown.ext = ".md",
  blogdown.subdir = "post",
  blogdown.new_bundle = TRUE,
  blogdown.serve_site.startup = FALSE,
  blogdown.knit.on_save = TRUE,
  # Never re-knit the old .Rmd posts; their .html output is committed
  blogdown.method = "html"
)
