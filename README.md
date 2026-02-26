# nota

A markdown notes app that runs entirely in the browser. No accounts, no server, no build step — open the file and start writing.

**[Live Demo](https://jackchristianlund.github.io/NOTA-Hjemmeprosjekt/)**

Built this because I wanted something fast and offline-capable with a clean dark UI. Notes persist in `localStorage` so nothing ever gets sent anywhere.

![nota screenshot](screenshot.png)

## features

- markdown editor with live preview
- syntax highlighted code blocks
- search across titles, content, and tags
- pin notes to the top
- dark/light theme toggle
- export notes as dark-mode PDFs
- auto-saves as you type

## usage

Open the live version at **[jackchristianlund.github.io/NOTA-Hjemmeprosjekt](https://jackchristianlund.github.io/NOTA-Hjemmeprosjekt/)** — works on any device, no setup needed.

Or run it locally:

```bash
git clone https://github.com/Jackchristianlund/NOTA-Hjemmeprosjekt.git
cd NOTA-Hjemmeprosjekt
open index.html
```

No npm install, no build step, nothing to configure.

## keyboard shortcuts

| shortcut | action |
| --- | --- |
| `ctrl+n` | new note |
| `ctrl+b` | bold |
| `ctrl+i` | italic |
| `ctrl+k` | insert link |
| `ctrl+p` | toggle preview |
| `ctrl+f` | search |

Right-click any note in the sidebar for more options (pin, duplicate, delete).

## stack

Vanilla JS. Uses [marked.js](https://marked.js.org/) for markdown, [highlight.js](https://highlightjs.org/) for code highlighting, and [html2pdf.js](https://ekoopmans.github.io/html2pdf.js/) for PDF export. Everything else is hand-rolled.

## license

MIT
