# The STAR experiment website

This static Jekyll-based site if replacing the legacy PHP site at www.star.bnl.gov. Features:
 * Bootstrap 5
 * Fixed left sidebar
 * Links to the Drupal site (`drupal.star.bnl.gov`) are kept as external links.
 * Phonebook: the sidebar links to https://phonebook.sdcc.bnl.gov/star/client/ and `/collaboration/phonebook/` redirects there.

_Please note that we aim to keep an absolute minimum of content in this repository, for
scaling and easte of maintenance reasons._ If you need to add documents, parge graphics etc
please keep these on external resources and link here.


## Harvesting the content

If the deployment scheme relies on the site build done on GitHub (in the GitHub Pages context),
this method allows to harvest the site and plant it elswhere e.g. on a production web server:

bash```wget -r -p -k -E -np -nH --cut-dirs=1 -P star-copy  https://buddhasystem.github.io/star.github.io/
```

"star-copy" is just an ad hoc name of the local folder to keep the content, which is currently only 5MB.
So this can be the thing on the target node in OpenShift to sync with. For testing on Windows, one might add
"--restrict-file-names=windows" but for Linux that's immaterial.


## For experts


### Organisation of the site

| Path | Purpose |
|---|---|
| `_config.yml` | Site title, `url`/`baseurl`, plugins. |
| `_data/navigation.yml` | **The** navigation: drives the sidebar and the Sitemap page. One entry per page. |
| `_data/events.yml` | Meetings on the home page (upcoming/past decided at build time). |
| `_data/related_sites.yml` | BNL/RHIC/DOE links at the bottom of the sidebar. |
| `_posts/` | News items, `YYYY-MM-DD-title.md`. |
| `_layouts/default.html`, `_includes/` | Page template, sidebar, `stub.html` marker. |
| `assets/themes/<theme>/custom.css` | Colors (variables `--star-accent`, `--star-accent-dark`) and content styles. The theme is chosen by `css_theme` in `_config.yml` (`default` = red, `alt` = BNL cerulean/teal). |
| `<section>/<page>/index.md` | One Markdown page per URL. |



### Migrating a page

1. Find the stub: `grep -rl "include stub.html" --include=*.md .` lists everything still to do.
2. Replace the `{% include stub.html ... %}` line with the real content (Markdown or HTML). Copy images to `assets/images/` and link with `{{ '/assets/images/x.png' | relative_url }}`.
3. Keep the `redirect_from:` lines in the front matter. They make the old `www.star.bnl.gov/central/...` address redirect to the new page.
4. Pages with formulas need `math: true` in the front matter.
5. Check it in the local server, then commit.

New page = new folder with `index.md` + one line in `_data/navigation.yml`.
