# frills CMS

**No-frills, all-power CMS** — A minimalist, offline-first PWA for building and exporting static HTML websites.

![License: Unlicense](https://img.shields.io/badge/License-Unlicense-blue.svg)

## Description

frills CMS is a single-file, browser-based content management system with absolutely no frills. No plugins. No extensions. No build steps. No server required. Everything runs locally in your browser using IndexedDB for persistence, and the entire application is contained in one HTML document. It was deliberately designed to be self-contained and free of external dependencies beyond the core libraries it uses for Markdown parsing. There is no plugin architecture, no theming engine beyond the built-in controls, and no way to extend it with third-party code. What you see is what you get, and that is the entire point.

The name is ironic: despite being called "frills," the application has none. No bells, no whistles, no distractions. Just a clean interface for building static HTML pages with a visual block editor and a live code panel.

## Installation

No installation is required to use frills CMS. Simply download the HTML file and open it in any modern browser. All data is stored locally in your browser's IndexedDB and persists across sessions.

To download and serve the file locally:

```bash
curl -fsSL "https://github.com/powerusers40k/frills/raw/main/index.html" > index.html
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

Alternatively, you can host the file on any static file server, upload it to a CDN, or simply double-click it to open directly from your filesystem. Because it uses IndexedDB, the file path must be consistent for your data to persist. Using a local HTTP server is recommended for the most reliable experience.

## Core Architecture

The entire CMS is built into a single HTML document with inline styles and JavaScript. It uses IndexedDB as its sole persistence layer. There is no backend API, no cloud sync, no user accounts, and no external configuration files. All project data—every page, every block, every setting—lives inside your browser's local storage.

The application functions as a Progressive Web App (PWA) and can be installed to your device's home screen or desktop. A service worker provides basic offline caching, and the manifest enables standalone display mode. Installation is optional but recommended for frequent use.

## Block Types

The CMS provides seventeen distinct block types, each with its own editing interface and HTML output. Blocks are the fundamental building unit of every page.

### Content Blocks

| Block | Description | Configurable Properties |
|---|---|---|
| Heading | H1 through H4 heading elements | Level (1-4), text content |
| Text | Paragraph element with inline editing | Text content |
| Markdown | Full Markdown support with live preview | Source text (rendered via marked.js) |
| Quote | Blockquote with attribution | Quote text, author name |
| List | Ordered or unordered list | List type, items (one per line) |
| Divider | Horizontal rule | Style (solid, dashed, dotted) |
| Spacer | Vertical whitespace | Height in pixels (8-300) |

### Media Blocks

| Block | Description | Configurable Properties |
|---|---|---|
| Image | Single image with compression options | Source URL or upload, alt text, rounded corners toggle, full-width toggle |
| Video | Embedded video via iframe | Embed code (YouTube, Vimeo, etc.) |
| Gallery | Multi-image gallery grid | Multiple image uploads, compression |

### Layout Blocks

| Block | Description | Configurable Properties |
|---|---|---|
| Columns | Multi-column text layout | Column count (2-4), content per column |
| Grid | CSS Grid with explicit row/column control | Columns, rows, gap, column sizes (fr/px), row sizes, cell spans |
| Masonry | Masonry layout using CSS columns | Column count (1-6), gap, cell content |
| Bento | Bento-style grid with variable cell spans | 4-column base grid, per-cell span (1-4), cell content |
| Card | Styled card component | Title, content |
| Button | Call-to-action button | Text, URL, style (solid, outline, ghost) |

### Advanced Blocks

| Block | Description | Configurable Properties |
|---|---|---|
| HTML | Raw HTML injection | Arbitrary HTML code |
| Repeater | Repeatable list of text items | Item list with add/remove controls |

### Grid Configuration in Detail

The Grid block offers the most advanced layout controls in the system. You can specify:

- Number of columns (1-12)
- Number of rows (1-12)
- Gap between cells in pixels
- Custom column sizing using CSS Grid syntax (e.g., `1fr 2fr 1fr` or `200px 1fr 1fr`)
- Custom row sizing (e.g., `auto 200px auto`)
- Individual cell spanning using grid-column and grid-row syntax (e.g., `1/3` for spanning columns 1 through 3)

The Bento block provides a simplified approach to the same concept, with a fixed 4-column grid and per-cell span controls that automatically position cells in flow order.

## Markdown Support

The Markdown block uses marked.js (loaded on demand) and provides a split-pane interface with source editing on the left and live preview on the right. The preview updates as you type. All standard Markdown syntax is supported, including:

- Headings (H1-H6)
- Emphasis (bold, italic, strikethrough)
- Lists (ordered, unordered, nested)
- Links and images
- Code blocks (fenced and indented)
- Blockquotes
- Tables
- Horizontal rules

The Markdown renderer is only included in exported HTML if at least one Markdown block exists on the page, keeping the output lean.

## Image Processing Pipeline

The CMS includes a client-side image optimization system that processes uploaded images before storing them as data URLs. This happens entirely in the browser using the Canvas API. The processing pipeline includes:

1. **Resizing:** Images larger than the configured maximum width (default 1200px) are proportionally scaled down.
2. **Compression:** JPEG/WebP quality is reduced according to the quality setting (default 82%).
3. **Format conversion:** Optional WebP conversion for smaller file sizes.
4. **Size reporting:** Original and compressed sizes are displayed alongside each image.

All processed images are stored as base64 data URLs within the block configuration. This means exported HTML files are completely self-contained with no external image dependencies. The trade-off is larger HTML file sizes, which can be mitigated with the minify option.

## Page Settings and Configuration

### Design Panel

The Design panel controls global visual styling:

| Setting | Options | Description |
|---|---|---|
| Primary color | Color picker | Accent color for buttons, borders, highlights |
| Background | Color picker | Page background color |
| Font family | DM Sans, Georgia, System UI, DM Mono, Playfair Display, IBM Plex Serif | Body font stack |
| Max width | 720px, 900px, 1100px, 1400px, 100% | Container width constraint |

### CDN Integration

Optional third-party libraries can be included in exported HTML:

| Library | Purpose |
|---|---|
| Alpine.js | Lightweight reactive framework (x-data, x-on attributes) |
| htmx | AJAX extensions for HTML |
| Tailwind CSS | Utility-first CSS framework (CDN version) |
| Animate.css | CSS animation library |
| Chart.js | Canvas-based charting library |
| GSAP | Professional animation library |

When enabled, the appropriate `<script>` or `<link>` tags are added to the document head. Libraries are loaded from standard CDN sources.

### Performance Settings

| Setting | Default | Description |
|---|---|---|
| Lazy load images | Enabled | Adds `loading="lazy"` to all image tags |
| Auto convert to WebP | Enabled | Converts uploaded images to WebP format |
| Compress images | Enabled | Applies quality compression to uploaded images |
| Max image width | 1200px | Resizes images exceeding this width |

### Security Settings

| Setting | Default | Description |
|---|---|---|
| Enable CSP meta tag | Enabled | Adds a Content-Security-Policy meta tag to exported HTML |

The CSP policy allows `'self'`, `'unsafe-inline'`, `'unsafe-eval'`, `data:`, and `https:` sources, which accommodates inline styles and scripts generated by the CMS while providing a baseline security declaration.

## SEO Panel

Per-page SEO metadata fields:

| Field | Description |
|---|---|
| Page title | `<title>` element content |
| Meta description | `<meta name="description">` content |
| OG image URL | `og:image` meta tag for social sharing |
| Canonical URL | `rel="canonical"` link tag |

## Header and Footer Configuration

The CMS includes four pre-built header layouts that can be configured from the Blocks panel:

| Layout | Structure |
|---|---|
| Simple centered | Single centered heading |
| Logo + Nav | Logo left, navigation links right |
| Hero with CTA | Large centered heading with description and CTA button |
| Minimal bar | Logo left, CTA button right |

Each layout accepts configuration for:

- Site name / logo text
- Navigation items (comma-separated list)
- CTA button text

The footer is a simple text field that appears at the bottom of every page with a border-top separator.

## File Management

The CMS includes a multi-file project system stored in IndexedDB:

- **File list panel:** Shows all files in the current project
- **New file:** Creates a blank file with default settings
- **Duplicate:** Copies the current file with `_copy` suffix
- **Rename:** Change file name (`.html` extension enforced)
- **Delete:** Remove file (`index.html` is protected from deletion)

The default `index.html` file contains a demo layout with heading, text, and a sample grid block to demonstrate functionality. Files are persisted automatically on every change.

## Export Options

### Standard Download

The Download button exports the current page as a complete, standalone HTML file. The exported file includes:

- All block content rendered to semantic HTML
- Configured header and footer
- Inline styles based on Design panel settings
- Selected CDN library links
- Embedded images as base64 data URLs
- SEO meta tags
- CSP meta tag (if enabled)

### Minify

The Minify button produces a compressed version of the HTML output by:

- Removing HTML comments
- Collapsing whitespace
- Removing unnecessary spacing between tags

The minified file size is displayed in a toast notification.

### Export Project

The Export Project button generates a single HTML file containing every page in the current project, separated by comment headers indicating each filename. This is useful for backup or for viewing the entire project structure in one document.

### Preview

The Preview button opens the generated HTML in a new browser tab, allowing you to test the exported page before downloading.

## Code Panel

The bottom panel displays the live-generated HTML source for the current page. Features include:

- **Real-time synchronization:** Updates as you edit blocks and settings
- **Manual editing:** The Apply Edits button attempts to parse modified HTML (visual blocks remain unchanged; this is primarily a preview tool)
- **Toggle visibility:** Hide the panel to reclaim screen space

The code panel is read-only for the purpose of updating the visual editor; manual edits do not flow back to the block structure. It serves as a preview of the final output.

## Block Manipulation

### Adding Blocks

Blocks can be added in three ways:

1. Click any block chip in the Blocks panel
2. Drag a block chip from the sidebar and drop it onto the canvas
3. Drag and drop between existing blocks to reorder (see below)

### Reordering Blocks

- Use the Up/Down buttons in each block's toolbar to move one position
- Drag any block by its drag handle (⠿ icon, appears on hover) and drop onto another block to reposition

### Duplicating and Deleting

- The Duplicate button creates an exact copy of the block immediately below it
- The Delete button removes the block after confirmation
- The Clear button in the toolbar removes all blocks (with confirmation)

### Inline Editing

Certain blocks support direct content editing by clicking the text:

- **Heading:** Click heading text to edit
- **Text:** Click paragraph text to edit
- **Button:** Click button text to edit the label
- **Card:** Click title or content to edit
- **Quote:** Click quote text or author to edit

For blocks that support inline editing, changes are saved automatically when the element loses focus.

### Drag and Drop Reordering

The CMS implements a custom drag-and-drop system for block reordering:

- **Drag source:** Grab any block by its drag handle (⠿ icon)
- **Drop target:** Drag over another block and release to insert the source block at that position
- **Visual feedback:** Drop targets highlight with a border on hover

Blocks can also be dragged from the sidebar chips directly onto the canvas to add new blocks at the end of the page.

## Offline Capability

The application functions fully offline after the initial page load:

- **IndexedDB:** All file data is stored locally
- **Service Worker:** Caches the application shell and core assets
- **Status indicator:** Green dot indicates online/offline status

The service worker is registered inline using a data URL, meaning no separate service worker file is required. It implements a cache-first strategy for GET requests.

## Data Persistence

All changes are saved automatically to IndexedDB. The save triggers occur on:

- Any block modification (content, configuration, reordering, addition, deletion)
- Any setting change in the Design or SEO panels
- File operations (rename, create, delete, duplicate)

The database status indicator in the bottom-left corner of the file panel shows the current connection state. Data persists indefinitely until the browser clears storage or the user manually deletes files.

## Technical Limitations

By design, the CMS imposes several constraints:

- **No external asset hosting:** Images are stored as base64 data URLs, which increases HTML file size. This is intentional for portability.
- **No custom CSS input:** Styling is limited to the exposed Design panel controls. There is no custom CSS field.
- **No plugin system:** The codebase is monolithic by design. There is no extension API.
- **Single user:** IndexedDB is local to the browser profile. There is no multi-user collaboration.
- **Browser-only:** The application requires a modern browser with IndexedDB, Canvas, and ES6 support.

## Browser Compatibility

The CMS requires the following browser features:

- IndexedDB (for file storage)
- Canvas API (for image compression)
- ES6 JavaScript (arrow functions, async/await, destructuring)
- CSS Grid and Flexbox (for layouts)
- Service Worker API (optional, for offline caching)

Tested and functional in:

- Chromium 90+
- Firefox 88+
- Safari 15+
- Edge 90+

## License

This project is released under the [Unlicense](http://unlicense.org/), meaning it is dedicated to the public domain. You are free to use, modify, distribute, and incorporate this software into any project without attribution or restriction.

## Repository

The canonical source is hosted at:

https://github.com/powerusers40k/frills

To download the latest version directly:

```bash
curl -fsSL "https://github.com/powerusers40k/frills/raw/main/index.html" > index.html
```