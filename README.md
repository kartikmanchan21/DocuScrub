# DocuScrub 🛡️

**Local-First PDF & Image Metadata Scrubber and Permanent Redaction Vault**

DocuScrub is a zero-backend, client-side web utility that strips hidden metadata and permanently destroys sensitive text or regions in PDFs and images directly inside your browser. Files never leave your device.

---

## Why DocuScrub?

Standard PDF editing tools often hide text by placing a black rectangle over it—leaving the underlying characters selectable, searchable, and recoverable in the PDF's content stream. Similarly, photos and exported documents quietly leak GPS coordinates, camera serial numbers, software versions, and edit timestamps.

DocuScrub eliminates both risks through a **Render-Mask-Flatten** pipeline:
1. **Inspects** document info dictionaries, XMP streams, and image EXIF headers.
2. **Masks** selected regions via solid black redaction or pixelation using normalized `[0..1]` page coordinates.
3. **Rasterizes & Rebuilds** pages onto an HTML5 `<canvas>` at high DPI (up to 3.0x) and packs them into a clean, metadata-wiped container—making forensic text recovery impossible.

---

## Key Features

- **Zero-Backend Airgap Architecture:** Runs 100% in browser memory; works offline once loaded and hosts seamlessly on GitHub Pages.
- **Auto-PII Detection Radar:** Automatically scans PDF text layers for emails, phone numbers, card numbers, and 12-digit ID numbers (SSN / Aadhaar patterns) and maps their exact bounding boxes.
- **Custom Phrase Redaction:** Type any name, address, or keyword to automatically highlight and redact every occurrence across all pages.
- **Manual Redaction Canvas:** Click and drag directly over any document page or image with support for **Solid Black** or **Pixelate** masks.
- **Metadata Leak Inspector & Wiper:** View existing author, creator, producer, timestamp, and EXIF tags before wiping them and resetting creation dates to the Unix epoch (`1970-01-01`).
- **Built-In Sample Generator:** Test the redaction and metadata-stripping workflow immediately using a built-in synthetic sensitive PDF generator.

---

## Tech Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **PDF Parsing & Rendering:** [`pdf.js`](https://mozilla.github.io/pdf.js/) (`pdfjs-dist`)
- **PDF Reconstruction:** [`pdf-lib`](https://pdf-lib.js.org/)
- **Pixel Flattening & EXIF Stripping:** Native HTML5 `<canvas>` API

---

## Getting Started

### Run Locally
1. Clone or download this repository:
   ```bash
   git clone [https://github.com/kartikmanchan21/DocuScrub.git](https://github.com/kartikmanchan21/DocuScrub.git)
   ```
2. Open `index.html` in any modern desktop or mobile browser (no build step or Node.js server required).

### Deploy on GitHub Pages
1. Push `index.html` and `README.md` to the `main` branch of your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch` and select `main` / `/ (root)`.
4. Save and open your live URL at `https://<username>.github.io/DocuScrub/`.

---

## Privacy & Security Model

- **No Network Uploads:** All `ArrayBuffer` file reads, regex scans, canvas renders, and `Blob` exports occur exclusively in local browser RAM.
- **Trade-Off Notice:** Because pages are flattened into raster images to guarantee permanent redaction, exported PDFs will no longer contain selectable vector text and may have a slightly larger file size depending on the chosen export DPI.

---

## License

MIT License — free to use, modify, and distribute.
