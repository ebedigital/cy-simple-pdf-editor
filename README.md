# CY Click-to-Edit PDF Editor V2

Standalone web page for simple, click-to-edit text changes on *text-based* PDFs.

## Use
1. Open `index.html` in Chrome or host on GitHub Pages.
2. Open a PDF, use Find for a label such as `Generator Operating Hours`.
3. Click the **existing value** (e.g., the dash) on the PDF page itself.
4. Type a replacement, review font size, then **Apply Change**.
5. **Save Revised PDF** and inspect the exported copy before sharing.

Supports multiple pages, zoom, Undo/Redo, and more than one changed text segment. Original PDF unchanged. No cloud backend.

## Important limitations
- Works on PDFs that contain selectable text. Scanned PDFs need OCR and are not handled in V2.
- The edited text is a visually matched replacement (Helvetica / Helvetica Bold); exact embedded/proprietary fonts cannot be guaranteed.
- Existing PDF text remains recoverable under the visual cover: **not secure redaction**.
- Replacement text can overlap neighboring columns if too long. Check the final PDF at 100% zoom before sending.
- Rotated PDF pages are not supported.
- Requires internet access for PDF.js and pdf-lib libraries loaded from cdnjs; does not upload user PDF to any backend.
- This version is for minor text corrections, not extensive layout reflow or regulatory redaction.
