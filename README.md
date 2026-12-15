# CY Click-to-Edit PDF V3

Standalone web PDF editor for Combined Yachting and other PDFs. No Firebase/login required.

## What changed from V2
- **Click blank Notes / Recommendations cells** on source-format CY inspection reports, based on table row alignment.
- Add/change short notes and automatically fit text (with limited wrapping and font reduction) **inside each original row**.
- Existing click-to-edit values, search, navigation, undo/redo, and Save Revised PDF remain.
- For other PDFs without CY Notes table structure, existing text click-to-edit still works; blank cell detection may not.

## Usage
1. Open `index.html` in Chrome/Edge with internet access for PDF.js and pdf-lib CDN files.
2. Open an inspection PDF. Navigate to a page and click a blank cell under **NOTES / RECOMMENDATIONS**.
3. Type a short note in the right editor and click **Apply Change**.
4. Click **Save Revised PDF**. Reopen and verify the exported file before sharing.

## Limitations / safety
- This is a **visual overlay**, not true editing/removal of underlying PDF text and not secure redaction.
- The editor detects rows using numbered tables and the `NOTES / RECOMMENDATIONS` column. Different or scanned PDF layouts may not work.
- Long notes that cannot fit within the fixed original table row are **rejected**, not allowed to overlap other rows. Shorten the note or revise in the inspection authoring app.
- Rotated PDF pages are unsupported, and output fonts are approximated with Helvetica.
- The original PDF is not overwritten. No records are uploaded to a server.
- Browser integration / export has not been certified against every PDF type.

## GitHub Pages update
Replace the `index.html` in the existing `cy-simple-pdf-editor` repository and push. No Firebase changes needed.
