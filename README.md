# PDF Editor

A PDF editor that runs entirely in your web browser. Open a PDF, change any of its text, add new text, highlight or erase parts of it, then download the edited copy.

Your files never leave your computer. Nothing is uploaded to a server, and the PDF is read and rewritten in the browser.

## Features

- **Edit existing text:** click any word or line and type over it. The editor detects the original font style (serif, sans-serif or monospace, bold, italic), the text colour and the background colour, so the edit blends in.
- **Change fonts:** set the font, size, colour, bold or italic of any text. Built-in fonts are Helvetica/Arial, Times New Roman and Courier. Click **+ Font** to load your own `.ttf` or `.otf` font, for an exact match or for non-Latin alphabets.
- **Add new text:** click anywhere on a page to type, and drag the text to move it.
- **Highlight:** drag a box over anything, in one of five colours.
- **Erase:** drag a box to white out an area. Any text underneath is deleted from the file too.
- **The old text is really deleted:** when you save, the original letters are removed from the PDF itself, not just covered. Nobody can copy, search or select the old wording in the downloaded file.
- Undo and redo, delete, zoom, drag-and-drop to open a file.

## How to use

1. Open `index.html` in a browser (Chrome, Safari, Firefox or Edge).
2. Drop a PDF onto the page, or click **Open PDF**.
3. Pick a tool and edit.
4. Click **Download PDF**. The edited copy is saved as `yourfile-edited.pdf`.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `E` | Edit text tool |
| `T` | Add text tool |
| `H` | Highlight tool |
| `W` | Erase tool |
| `⌘Z` / `Ctrl+Z` | Undo |
| `⇧⌘Z` / `Ctrl+Shift+Z` | Redo |
| `Delete` | Delete the selected item |
| `⌘S` / `Ctrl+S` | Download the edited PDF |
| `Enter` / `Esc` | Finish editing a line |

## How it works

Everything is in a single file, `index.html`: the page (HTML), the styling (CSS) and the logic (JavaScript). There is no server and nothing to install, and Python is not needed.

It uses three open-source libraries, loaded from the jsDelivr CDN:

- [PDF.js](https://github.com/mozilla/pdf.js) (Mozilla) draws the pages and finds the text on them.
- [pdf-lib](https://github.com/Hopding/pdf-lib) writes the edited PDF.
- [fontkit](https://github.com/Hopding/fontkit) embeds fonts you upload.

When you save, the editor reads each page's drawing instructions, works out where every letter lands, and removes the letters under your edits and erase boxes. It leaves an equal-width gap so the rest of the line doesn't move. Then it draws your new text, highlights and erase boxes on top.

An internet connection is needed when the page opens, to load the libraries.

## Limitations

- **Scanned PDFs** (photos of paper) have no real text to click. Use **Erase**, then **Add text**.
- **Characters outside the built-in fonts** (other alphabets, emoji) turn into `?` unless you upload a font with **+ Font**. The editor warns you when this happens.
- **Edited text uses a standard font** close to the original, not the exact original font, unless you upload the matching font.
- **Text the editor can't delete:** in a few cases (text inside embedded graphics, or Type 3 fonts) it covers the old line instead. A message after saving tells you how many lines were covered.
- **Rotated pages and rotated text** can't be edited, but highlight, erase and add text still work.
- **Password-protected PDFs** must be unlocked first.

## Publishing

This is a static site, so any static host works, such as Netlify, GitHub Pages, Vercel or Cloudflare Pages. Point the host at this folder. There is no build step.
