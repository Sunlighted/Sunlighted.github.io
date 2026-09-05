# Chenyang Cao — Academic Homepage

Source for [sunlighted.github.io](https://sunlighted.github.io/), built with Jekyll and served by GitHub Pages.

## Where the content lives

| What | File |
| --- | --- |
| Bio, positions, education, experience, awards, service, footer | `_data/profile.yml` |
| Co-author names → profile links | `_data/authors.yml` |
| Homepage section toggles, number of news items | `_data/display.yml` |
| News items (one file each) | `_news/YYYY-newsN.md` |
| Publications (one file each, grouped by year) | `_publications/YYYY/*.md` |
| Cover images, CV, portrait | `assets/` |

Adding a publication means dropping a new Markdown file into `_publications/<year>/` with the
same front matter as its neighbours (`title`, `date`, `pub`, `pub_date`, `abstract`, `cover`,
`authors`, `links`). Two things to watch for:

- **Quote any title containing a colon** (`title: "AM-FMT: ..."`), otherwise the YAML front matter fails to parse.
- Author names must match the keys in `_data/authors.yml` exactly for the link to render; a
  trailing `†` marks the corresponding author and is stripped before the lookup.

The homepage lists every publication with `selected: true`; `publications.html` lists all of them,
grouped by the year in `date`.

## Running locally

```bash
bundle install
bundle exec jekyll serve
```

## Credits

Built from [luost26/academic-homepage](https://github.com/luost26/academic-homepage).
