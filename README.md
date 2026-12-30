# Tint

A small Hugo theme for personal sites. No JavaScript, no outside requests, and no classes: one short stylesheet that targets plain HTML elements.

- **One color.** Set a primary color and the rest of the palette is worked out from it, for light and dark mode.
- **Breadcrumb navigation.** `example.com / blog`, and no menus to configure.
- **A handwritten home page.** It's just Markdown, so you decide what to link to.
- **Full posts in RSS**, and link previews for social sites.
- **Images shrink themselves** when they're stored beside a post.

In use at [dimwell.net](https://dimwell.net).

## Install

Requires Hugo 0.158.0 or later.

```bash
git submodule add https://github.com/dimwell/hugo-theme-tint.git themes/tint
```

Then put this in your site's `hugo.toml`:

```toml
baseURL = "https://example.com/"
title = "example.com"
locale = "en-us"
theme = "tint"

# This theme has no tag or category pages
disableKinds = ["taxonomy", "term"]

# Read dates from `published` and `updated`
[frontmatter]
  date = ["published"]
  lastmod = ["updated", "published"]

# Optional: skip the home page's feed, since each section has its own
[outputs]
  home = ["html"]
```

## Tags and categories

The theme doesn't support them. Keep the `disableKinds` line above, or Hugo will warn about missing layouts when it builds.

## Content

```
content/
├── _index.md                 the home page
├── about.md                  a page, at /about/
└── blog/
    ├── _index.md             the blog index, at /blog/
    ├── a-post.md             a post, at /blog/a-post/
    └── a-post-with-images/
        ├── index.md
        └── photo.jpg
```

- **Pages** sit at the top level. They show when they were last updated.
- **Posts** are pages inside any folder. They show when they were published, plus when they were updated if that was on a later day, and link back to their index.
- **Folders** list their posts by date, newest first, and have an RSS feed. They can be nested. A folder called `blog` also has its feed announced on every page, so feed readers can find it.

Nothing is added to the home page for you. Link to your pages from `_index.md`.

## Front matter

Everything except `title` is optional.

| Field | What it does |
|---|---|
| `title` | The page's title |
| `published` | Publish date, such as `2026-01-31`. Sets the order of posts |
| `updated` | Date of the last update |
| `draft` | `true` leaves the page out of the built site |
| `description` | Text for search results and link previews. Defaults to the start of the page |
| `image` | Picture for link previews: a file beside the page, or a path in `static/` such as `/share.png` |
| `color` | Primary color for this page |
| `color-scheme` | `light`, `dark` or `system` (the default, which follows the reader's device) |
| `font-face` | Font for this page: any CSS font, or a list of them |
| `subtitle` | Home page only: the site's default description. Not shown on the page |

## Color

Set the color for the whole site in `content/_index.md`:

```yaml
---
title: "Home"
subtitle: "A few words about the site"
cascade:
  params:
    color: "#4b0082"
---
```

Any page can override it with its own `color`. Any CSS color works, but **put quotes around hex colors**, because YAML treats `#` as the start of a comment.

Only the hue and colorfulness of your color are used. The theme sets the lightness itself, so that text stays readable in both light and dark mode. Links use the primary, visited links a faded version of it, and hovered links its complement.

## Color scheme and font

`color-scheme` and `font-face` work like `color`: set them under `cascade` for the whole site, or on any page to override it.

```yaml
color-scheme: dark
font-face: Georgia, serif
```

Use `color-scheme: system` on a page to undo a site-wide `light` or `dark`.

Fonts have to be installed on the reader's device; the theme doesn't load any. If yours is missing, the theme's default sans-serif fonts are used, so end the list with `serif` or `monospace` if you want that instead. If a font name has quotes in it, **put quotes around the whole value**: `font-face: '"Courier New", monospace'`.

## Icons

Put any of these in your site's `static/` folder and they'll be linked for you:

- `favicon.svg`
- `favicon.png`
- `apple-touch-icon.png`

## Good to know

- Images wider than 1200px are shrunk if they're stored beside a post. Images in `static/` are left alone.
- The theme never adds a heading for you, so start your text with a `# Heading`. The breadcrumb ends with the page's title, except on posts, where it stops at the folder.
- Code blocks are plain, with no syntax highlighting.
- The colors need a browser from about mid-2024 or later. Older ones fall back to their default colors.

## Credits

The layout is inspired by [tinyapps.org](https://tinyapps.org).

## License

[MIT](LICENSE)
