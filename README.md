# Resume Builder

A resume builder that runs entirely in the browser. Fill in the form on the left, watch the resume build on the right, download a PDF. No account, no server, no build step.

## The problem

Tailoring a resume for each application usually means fighting a word processor and re-doing the layout every time. This page fixes the layout and leaves you editing only the content.

## What it does

- Live preview of the resume while you type
- Two layouts, Classic and Modern
- Light and dark mode
- Work in progress autosaves to `localStorage`, so a refresh does not wipe the form
- "Download PDF" exports the preview through html2pdf.js
- Repeatable experience and education blocks, added and removed in the form

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Tailwind and html2pdf.js load from CDNs, so the first page load needs an internet connection.

## What it does not do

- No backend, no accounts, no cloud sync. The data lives in that one browser's localStorage and is gone if you clear site data.
- The PDF comes from html2pdf.js. For the cleanest output, print the preview with the browser's own print dialog and "Save as PDF".
- Nothing is submitted anywhere. There is no job-board integration.

## Files

- `index.html` - the form, the preview containers and both resume templates
- `script.js` - form handling, live preview, localStorage persistence and PDF export
- `style.css` - the few styles Tailwind does not cover
