# Jet's Wiki

Served with GitHub Pages at https://jetpaine.github.io/jets-wiki. GitHub Pages builds it with Jekyll automatically; there's no build step to run.

- `index.html`: the wiki home page.
- `style.css`: the site's styles.
- `404.html`: the "page not found" page.

To preview locally: `gem install jekyll kramdown-parser-gfm`, then `jekyll serve` and open http://localhost:4000/jets-wiki/.

## World Wiki (`world/`)

The `world/` sub-wiki is a copy of an Obsidian vault, made by `export_site.py` in the vault's project (`python3 export_site.py <path to this checkout>`). Don't edit these files by hand: the next export replaces `world/`, `_layouts/world.html`, `_includes/world_nav.html`, `_data/world.yml` and `assets/world.css`.
