# karemdawud.github.io

My personal page. One HTML file, one CSS file, a folder of screenshots. No
frameworks, no build step, nothing to install. Open the files in any text editor,
change them, save, and the page changes.

The live page: https://karemdawud.github.io/

## The files

| File | What it is |
| --- | --- |
| `index.html` | The words on the page: header, hero, work, about, contact, footer. |
| `style.css` | How the page looks: colours, spacing, type, the phone layout, dark mode. |
| `assets/` | The four project screenshots and `og.svg`, the picture that shows up when the link is shared. |
| `README.md` | This file. It is not part of the page. |

`index.html` is connected to `style.css` by this one line in the `<head>`:

```html
<link rel="stylesheet" href="style.css">
```

Leave that line alone, or the page loses all its styling.

## The page in order

1. **Header.** The blue square with your initials and three links: Work, About, Contact.
2. **Hero.** Your name, one sentence about what you build, a short paragraph, two
   buttons, and the row of skills.
3. **Selected work.** Four cards. Each card has a screenshot, a title, one line
   about the project, the tags, and two links: Live page and Code.
4. **About.** Two paragraphs about you, and the list of facts on the right.
5. **Get in touch.** Your email address, with the GitHub link under it.
6. **Footer.** Two small lines.

## How to change the text

Open `index.html`. Each piece of writing sits between a tag that opens and a tag
that closes, like `<h1>Karem Dawud</h1>`. Change only the words between `>` and
`<` and leave the tags where they are.

| What you see on the page | Where it lives in `index.html` |
| --- | --- |
| The line above your name | `<p class="eyebrow">` |
| Your name, big | `<h1>` |
| The one sentence under it | `<p class="tagline">` |
| The paragraph under that | `<p class="lead">` |
| The buttons | the two `<a class="button">` links |
| The skill pills | the `<li>` items inside `<ul class="stack">` |
| Each project card | one `<article class="card">` block |
| The "Demo" label | `<span class="badge">Demo</span>` |
| The About paragraphs | the two `<p>` blocks inside `<div class="about-text">` |
| The facts list | the `<div>` rows inside `<dl class="facts">` |
| Your email address | the `href="mailto:..."` in the contact section |
| The GitHub links | any `href="https://github.com/karemdawud"` |
| The footer lines | the two `<p>` inside `<footer>` |

**Add a project:** copy a whole `<article class="card">` block, from `<article`
to `</article>`, then change the screenshot, the title, the line about it, the
tags and the two links.

**Add a skill:** copy one `<li>CSS</li>` line and change the word.

**Change your email address:** find `mailto:` in the contact section and change
the address in both places on that line, inside the quotes and between the tags.

## How to change a project screenshot

Each picture in `assets/` is an SVG file holding a screenshot inside it, 1200 by
750 pixels. To replace one, upload the new picture into the `assets` folder
(GitHub Desktop is the easiest way), then change the `src` in `index.html` to
point at the new file. Nothing else needs to change.

## How to change the colours

Open `style.css`. The first block holds every colour:

```css
:root {
  --bg: #fbfaf8;          /* the page behind everything */
  --surface: #ffffff;     /* cards */
  --ink: #16181d;         /* the main writing */
  --muted: #5c6069;       /* the smaller, greyer writing */
  --line: #e6e3dc;        /* thin borders */
  --accent: #3b5bdb;      /* links, buttons, small labels */
}
```

Change the six characters after `#` and save. Every place that uses that colour
changes at once.

There is a second colour block further down, inside `@media (prefers-color-scheme:
dark)`. Those are the colours for phones and laptops set to dark mode. Keep the
two blocks in step: the same six names, different values.

## How to change the font or the sizes

- `font-family` in the `body` rule sets the font. It uses fonts already on the
  device, so the page loads instantly.
- `font-size: 17px` in the same rule sets the normal text size.
- `h1` uses `clamp(2.6rem, 7vw, 4rem)`: your name grows with the screen but
  never gets smaller than 2.6rem or bigger than 4rem.
- Section 10 at the bottom holds the layout for bigger screens. The page is
  written for phones first, so that block only makes it roomier on a laptop.

## How the live page gets updated

GitHub Pages builds the site from this repository. When you save a change and
commit it, the live page updates by itself in about a minute. Nothing to run,
nothing to upload.

If a change does not appear, wait a minute and refresh. If it still does not
appear, open the **Actions** tab of this repository and look at the last
`pages build and deployment` run.

## Editing on GitHub, without installing anything

1. Open the file you want (`index.html` or `style.css`).
2. Click the pencil icon at the top right of the file.
3. Change the words.
4. Click **Commit changes**, then **Commit changes** again in the small window.
5. Wait about a minute and refresh the live page.

Nothing here is permanent: every commit is a saved version, so you can always
open the file's history and go back to how it looked before.

## The four projects

- To-do list: https://github.com/karemdawud/todo-list
- Study timer: https://github.com/karemdawud/study-timer
- Bakery landing page (practice demo): https://github.com/karemdawud/bakery-landing
- Cafe menu page (practice demo): https://github.com/karemdawud/cafe-menu

Each one has its own README that explains what it is, how to run it and what to
change first. The two page layouts use placeholder content and say so at the top
of the page.
