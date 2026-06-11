# HTML to PDF

A browser-based web application that converts any web page or raw HTML into a downloadable PDF — no backend, no install, runs entirely on GitHub Pages.

## Synopsis

This project was conceived as a fully client-side HTML-to-PDF converter built in seven progressive phases.

**Phase 1 — Basic Foundation** establishes the project on GitHub Pages with a minimal UI: a URL input field, a "Convert to PDF" button, and a CDN-loaded library (`html2pdf.js` or `jsPDF`) to convert a hardcoded HTML snippet and download the result.

**Phase 2 — URL Input & CORS Workaround** extends the tool to accept real URLs. Since browsers block cross-origin fetches, a public CORS proxy (e.g. `allorigins.win`) is used to retrieve remote HTML, which is then rendered in a hidden `<iframe>` or `<div>` before being converted to PDF.

**Phase 3 — UI/UX Polish** improves the user experience with a loading spinner, user-friendly error messages for invalid URLs or blocked pages, a custom filename input, and a page size selector (A4, Letter, etc.).

**Phase 4 — Advanced PDF Options** adds fine-grained control over the output: configurable margins (top, bottom, left, right), portrait/landscape orientation toggle, an option to include or exclude images, and a live preview pane showing the rendered HTML before conversion.

**Phase 5 — Direct HTML Input** introduces a second tab allowing users to paste raw HTML directly instead of supplying a URL. It also supports uploading an HTML file via a file picker, with syntax highlighting in the paste area powered by CodeMirror (CDN).

**Phase 6 — Quality & Reliability** replaces the client-side rendering engine with a free serverless screenshot API (such as `htmlcsstoimage.com` or `screenshotone.com`) for pixel-perfect output. This phase also addresses multi-page long documents and ensures web fonts, CSS variables, and external stylesheets are faithfully preserved.

**Phase 7 — GitHub-Specific Polish** focuses on presentation and discoverability: a clean README with usage instructions and screenshots, a favicon, Open Graph meta tags for link previews, an optional custom domain, and a "Share this tool" button.

## Features (planned / in progress)

- Convert any public URL to PDF via CORS proxy
- Paste or upload raw HTML for conversion
- Custom filename, page size, margins, and orientation
- Live HTML preview before export
- Syntax-highlighted HTML editor (CodeMirror)
- Pixel-perfect rendering via serverless API
- Runs 100% in the browser — no server required

## Usage

Open the app in your browser, enter a URL or paste HTML into the editor, configure your PDF options, and click **Convert to PDF** to download the result.

## Tech Stack

- Vanilla HTML / CSS / JavaScript
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) or [jsPDF](https://github.com/parallax/jsPDF) via CDN
- [CodeMirror](https://codemirror.net/) via CDN (syntax highlighting)
- CORS proxy: [allorigins.win](https://allorigins.win/)
- Hosted on GitHub Pages

## License

See [LICENSE](LICENSE).
