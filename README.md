# for-manya-garden 🌸

A small interactive birthday page — a digital bouquet of lilies and orchids, where each flower opens to reveal a note.

> *"Mai bouquet making ki vedios dekh rha tha they made one with dark blue orchids and white lilies."*
> — and so this exists.

## What it is

A single-page, dependency-free HTML experience. Twelve flowers — six white lilies, six dark-blue orchids — hand-drawn in inline SVG. Tap a flower, a note opens. Open all twelve and a final message reveals itself.

No frameworks, no build step, no analytics. Opens instantly on mobile, works offline once loaded.

## Stack

- Plain HTML, CSS, and a small bit of vanilla JavaScript
- Inline SVG flowers (no image assets)
- Google Fonts: *Cormorant Garamond* and *Caveat*
- Aesthetic: ivory paper, sepia ink, gold accents, film grain

## Run locally

```bash
# clone
git clone https://github.com/talhathecoder/for-manya-garden.git
cd for-manya-garden

# open
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under *Source*, pick branch `main` and folder `/ (root)`.
4. Save. After ~1 minute, the page is live at:
   `https://talhathecoder.github.io/for-manya-garden/`

## Customise

All the notes live in the `notes` array inside `index.html`. Twelve entries, each with `type` (`'lily'` or `'orchid'`), a `title`, and a `body` string that supports inline `<em>` tags for emphasis.

To change the opening or finale text, edit the `<section class="opening">` and `<section class="finale">` blocks directly.

## Made with

Time, attention, and a long WhatsApp history.

— Talha, *April 26, 2026*
