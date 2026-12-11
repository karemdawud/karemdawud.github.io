# karemdawud.github.io

My personal page. One HTML file, one CSS file. No frameworks, no build step,
nothing to install. Open the files in any text editor, change them, save, and the
page changes.

The live page: https://karemdawud.github.io/

## The files

| File | What it is |
| --- | --- |
| `index.html` | The words on the page: header, About, Skills, Projects, Contact, footer. |
| `style.css` | How the page looks: colours, spacing, fonts, and the phone layout. |
| `README.md` | This file. It is not part of the page. |

`index.html` is the page. `style.css` is connected to it by this one line near
the top of `index.html`:

```html
<link rel="stylesheet" href="style.css">
```

Leave that line alone, or the page loses all its styling.

## The page in order

1. **Header.** The blue circle with your initials and the menu: About, Skills,
   Projects, Contact. Each menu link jumps to the section with the same id.
2. **About.** Your name, the line under it, and two short paragraphs.
3. **Skills.** A row of pills, one per skill.
4. **Projects.** Two cards, each with a live link and a code link.
5. **Contact.** The link to your GitHub profile. There is no email address on
   the page on purpose.
6. **Footer.** One small line.

## How to change the text

Open `index.html`. Each piece of writing sits between a tag that opens and a tag
that closes, like `<h1>Karem Dawud</h1>`. Change only the words between `>` and
`<` and leave the tags where they are.

| What you see on the page | Where it lives in `index.html` |
| --- | --- |
| The initials in the circle | `<span class="monogram">KD</span>` |
| The name in the header | `<span class="brand-name">` |
| The menu items | the `<li>` items inside `<nav class="nav">` |
| Your name, big | `<h1>Karem Dawud</h1>` |
| The blue line under your name | `<p class="role">` |
| The two paragraphs about you | the two `<p class="lead">` blocks |
| The line under "Skills" | `<p class="section-lead">` |
| The skill pills | the `<li>` items inside `<ul class="skills">` |
| The line about frameworks | `<p class="note">` |
| Each project card | one `<article class="project">` block |
| The GitHub link | `<a class="big-link" href="https://github.com/karemdawud">` |
| The footer line | inside `<footer class="site-footer">` |

**Add a skill:** copy one line like `<li>CSS</li>` and change the word.

**Remove a skill:** delete that whole line.

**Add a third project:** copy a whole block, from `<article class="project">` to
`</article>`, and change the title, the description and the two links.

**Change a link:** the address is the part inside `href="..."`. Change only what
is inside the quotes.

## How to change the colours

Open `style.css`. The first block holds every colour:

```css
:root {
  --background: #f7f8fc;
  --surface: #ffffff;
  --ink: #14161c;
  --muted: #5b6273;
  --line: #e5e8f0;
  --accent: #3b5bdb;
}
```

- `--background` is the colour behind everything.
- `--surface` is the colour of the cards.
- `--ink` is the main writing.
- `--muted` is the smaller, greyer writing.
- `--line` is the thin borders.
- `--accent` is the blue used for links, the initials, the small headings and the
  hover states.

Change the six characters after `#` and save. Every place that uses that colour
changes at once, so this block is the only place you need to touch.

To try something quickly: `#111111` is near black, `#ffffff` is white,
`#0f9d76` is green, `#b42318` is red.

## How to change the font or the sizes

- `font-family` in the `body` rule sets the font. It uses fonts already on the
  device, so the page loads instantly.
- `font-size: 17px` in the same rule sets the normal text size.
- `h1` uses `clamp(2rem, 6vw, 2.9rem)`: the name grows with the screen but never
  gets smaller than 2rem or bigger than 2.9rem. Change those two numbers to taste.
- Section 8 at the bottom holds the layout for bigger screens. The page is
  written for phones first, so that block only makes it roomier on a laptop.
- Section 9 hides the name next to the circle on very small phones, so the menu
  still fits on one line.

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
