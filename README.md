# itskhash.github.io

Personal blog of Khashayar Fathinejad. Plain HTML served by GitHub Pages, with no build step.

```
index.html            home page with the list of posts
about.html            about / contact page
style.css             shared look for every page
posts/labda.html      LABDA project overview and reports
posts/_template.html  copy this to start a new post
reports/              report PDFs go here
.nojekyll             tells GitHub Pages to serve the files as they are
```

Link for LABDA reports: https://itskhash.github.io/posts/labda.html

## Writing a new post

1. Copy `posts/_template.html` to a new name, e.g. `posts/circulation-penalty.html`.
2. Write the post in it.
3. Add a `<li>` for it at the top of the post list in `index.html`.

## Adding a LABDA report

Upload the PDF to `reports/`, then replace the placeholder under "Reports and outputs" in
`posts/labda.html` with a link (an example is in the comment there).
