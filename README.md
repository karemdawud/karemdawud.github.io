# karemdawud.github.io

My personal page. It is one HTML file and one CSS file: no frameworks, no build
step, nothing to install. Open the files in any text editor, change them, save,
and the page changes.

The live page: https://karemdawud.github.io/

## The files

| File | What it is |
| --- | --- |
| `index.html` | The words on the page: name, intro, the list, the link. |
| `style.css` | How the page looks: colours, spacing, fonts, and the phone layout. |
| `README.md` | This file. It is not part of the page. |

`index.html` is the page. `style.css` is connected to it by this one line near
the top of `index.html`:

```html
<link rel="stylesheet" href="style.css">
```

Leave that line alone, or the page will lose all its styling.

## How to change the text

Open `index.html`. Each piece of writing sits between a tag that opens and a tag
that closes, like this: `<h1>Karem Dawud</h1>`. Change only the words between
`>` and `<`, and leave the tags where they are.

| What you see on the page | Where it lives in `index.html` |
| --- | --- |
| Your initials in the circle | `<div class="monogram">KD</div>` |
| Your name | `<h1>Karem Dawud</h1>` |
| The blue line under your name | `<p class="role">` |
| The paragraph about you | `<p class="bio">` |
| The heading of the list | `<h2>What I am learning</h2>` |
| The link at the bottom | `<a class="link" href="https://github.com/karemdawud">` |

The list of subjects is inside `<ul class="learning">`. Every subject is one
`<li>...</li>` block with two parts: the subject in `<span class="subject">` and
the small line under it in `<span class="detail">`. To add a subject, copy a
whole `<li>` block and change its words. To remove one, delete the whole block,
from `<li>` to `</li>`.

## How to change the colours

Open `style.css`. The first block, at the very top, holds the three colours:

```css
:root {
  --background: #f4f6fb;
  --text: #1b1e27;
  --accent: #4361ee;
}
```

- `--background` is the colour behind the card.
- `--text` is the colour of the writing.
- `--accent` is the blue used for the initials in the circle, the line under your name, the small heading above the list, the list lines and the link.

Change the six characters after `#` and save. Every place that uses that colour
changes at once, so these three lines are the only place you need to touch.

To try something quickly: `#111111` is near black, `#ffffff` is white,
`#e63946` is red, `#2a9d8f` is green.

The card itself is white. If you want to change it, look for
`background-color: #ffffff;` inside the `.page` rule.

## How to change the font or the text size

- `font-family` in the `body` rule sets the font. It uses fonts already on the
  device, so the page loads instantly.
- `font-size: 17px` in the same rule sets the normal text size.
- Section 6 at the bottom of `style.css` holds the changes for bigger screens.
  The page is written for phones first, so that block only makes it roomier on a
  laptop. That is also why it looks right on a phone.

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
