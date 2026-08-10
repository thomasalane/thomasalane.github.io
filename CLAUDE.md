# thomasalane.github.io

Personal site and blog. Jekyll with a hand-written dark theme — no theme gem.
GitHub Pages builds it on every push to `main`; there is no CI step and no local
build (see "Previewing" below).

## Layout

```
_config.yml            site settings
_data/projects.yml     project list — edit this to add a project
_layouts/              default, page, post
_includes/             head, header, footer
assets/css/main.css    the entire theme
assets/js/main.js      canvas node network, scroll reveal, cursor glow, terminal typing
assets/img/og.png      social preview, 1200x630
index.html             home
projects.html          renders _data/projects.yml
blog.html              post index
_posts/                posts, Markdown
```

## Adding a post

`_posts/YYYY-MM-DD-title-in-kebab-case.md`:

```markdown
---
layout: post
title: "Your title here"
date: 2026-08-06
description: >-
  One or two sentences. Used by jekyll-seo-tag for link previews.
---

Body in Markdown.
```

Do not open with an `# H1` or an `## Introduction` heading:

- `_layouts/post.html` already renders `page.title` as the `h1`, so an `# H1` duplicates it.
- Jekyll's excerpt is the first block. A leading heading makes the blog card read
  "Introduction" instead of the opening paragraph.

Kramdown converts straight quotes and apostrophes to typographic ones in prose but
leaves code spans alone. Anything where the exact character matters — a derivation
path, a shell flag — belongs in backticks or written out in words.

## Adding a project

Append to `_data/projects.yml`; the projects page and home pick it up automatically.

```yaml
- name: Project Name
  repo: repo-name
  url: https://github.com/thomasalane/repo-name
  summary: >-
    One or two sentences about what it does.
  stack: [Python, Whatever]
  featured: true
```

## Design language

Neon noir, not terminal green. The palette is cyan `#22d3ee` paired with magenta
`#ff2e88`; green `#4ade80` is reserved for status ("system nominal") and should not
be promoted back to an accent.

Type is three roles: **Chakra Petch** for display (hero, page/post/card titles,
prose `h2`/`h3`), **Inter** for body, **JetBrains Mono** for utility and data.
Inter for body is deliberate — posts run long and need to be readable. Design
linters flag "Inter for everything" as an AI tell; that critique does not apply to
body copy here.

The signature is chromatic aberration on display headings, driven by a registered
`@property --ab` so the hero can pull focus on load (9px → 1.1px). Keep it at
roughly 1px at rest; more reads as broken rather than as a lens.

Radius is 3px throughout — sharp, HUD-like. Cards and buttons get corner brackets
drawn as background slices on one pseudo-element.

## Previewing

There is no Ruby on the development machine, so the site cannot be built locally.
To check a CSS or JS change before pushing: fetch the HTML GitHub Pages already
serves, repoint its `/assets/` URLs at the working copy, and render that with a
headless browser. The markup matches what the next build emits, so only the edited
stylesheet or script differs.

Two traps when doing this:

- A headless screenshot with `--virtual-time-budget` fast-forwards JS timers but
  leaves **CSS animations near t=0**. Entrance animations get captured at their
  opening frame, which looks like a design bug that is not there. To read a resting
  state, drive a real browser over CDP and wait real seconds.
- `IntersectionObserver` thresholds are a fraction of the **element's** area, not
  the viewport's. Anything taller than the screen — a long post's `.prose` — can
  never reach a threshold like `0.08`. Keep reveal thresholds at `0` and let
  `rootMargin` decide, or the article body silently stays invisible on phones.

## Mobile

The nav is a `<label>` driving a checkbox. That checkbox must **never** be
`display: none`: WebKit refuses to let a label activate a control that is
`display: none`, so the burger renders on iOS and does nothing. Hide it visually
instead.

The background canvas has no `width`/`height` attributes, so it is intrinsically
300x150. Measure it with a viewport fallback and a `ResizeObserver` — a deferred
script can run before layout settles on iOS and bake in the default size.

## Conventions

Everything public is in English: this file, the site copy, and repo READMEs. Code,
notebooks and `analise.md` stay in Portuguese on purpose, each flagged with a note.
Repo names are lowercase-kebab-case. Client and company names stay out of public
copy.
