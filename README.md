# Meridian PDF Mate

Offline PDF editor by Tango Juliet Dev. Fill, sign, stamp and mark up PDFs, then merge, reorder, rotate or delete pages. Installable PWA. Files are processed on the device and never uploaded.

## Interface (4.0)

- Five everyday groups (Fill, Sign, Stamp, Markup, Pages) and More for the rest. Tool options open in a panel beside the page, or in a pull-up sheet on phones.
- All colours, sizes, spacing and motion are CSS variables at the top of `index.html`. Themes: Light, Dark, Auto and Night Bridge (screen only, never in saved or printed files).
- To rename the app: change `APP_NAME` in `app.js`, then the name in `manifest.webmanifest` and the title and description in `index.html`.
- For each release: raise `VERSION` in `app.js`, `version.json`, the cache name in `sw.js`, and the `?v=` numbers of changed files.

## Features

- Open PDFs (password-protected too), photos as pages, or blank pages. Merge several files into one.
- Fill form fields directly on the page (text, checkboxes, dropdowns, radio buttons). Values are flattened into the saved file.
- Markup: text, whiteout, highlight, rectangle, line, arrow, freehand pen, tick, cross.
- Word-style text formatting: font (Arial/Helvetica, Times New Roman, Courier New), size, bold, italic, underline, strikethrough, font colour, text highlight, left/centre/right/justify, line spacing, character spacing, bullets and numbering, change case. Shortcuts Ctrl+B, I, U, Shift+X, E, L, R, J.
- Text boxes (B): drag to draw, text wraps to the box width. Quick styles, solid or custom fills, gradients, fill transparency, solid/dashed/dotted borders with colour and weight, square to pill corners, shadow, inner margin and vertical alignment. Saved as real vector text in the PDF.
- Signatures drawn on screen and imported stamp images (with white background removal), kept in a local library.
- Page sidebar: reorder by drag or buttons, rotate, delete, insert blank, multi-select, save selected pages only.
- Fast with heavy drawings: one page renders at a time (the one on screen first), zoom is instant and sharpens when you stop, rendered pages are cached for scrolling back, and at high zoom only the visible part is drawn at full resolution so large sheets stay crisp. Pages that take long to draw switch to fast view automatically.
- Save option to flatten heavy drawing pages to 220 dpi images so the file opens fast anywhere (markup stays vector; skipped if it would make the file bigger).
- Tools grouped like a desktop PDF editor: View, Comment, Edit, Fill & Sign, Pages and Tools in the top bar, with the chosen group's tools and labels in the row underneath (a category switcher in the bottom dock on phones). Tool shortcut keys jump to the right group.
- Measure distance and area to scale on drawings (calibrate once on a known dimension), revision clouds, highlight, underline and strikeout of selected text.
- Password protection with AES-256 (PDF 2.0 standard), with print, copy and edit permissions. Export to Word (.docx) as editable text or exact-look pages. Extract pages, reverse order, remove document info.
- Search text from the top bar (Ctrl+F): live match count, results list with page and context, previous and next, match case and whole words.
- Draw toolbar for handwriting: Ballpoint, Fountain pen, Fineliner, Pencil, Marker, Brush pen, Calligraphy and Highlighter, plus Eraser (ink only or all markup, four sizes, clear page) and Lasso (loop to select, then move, recolour or resize). The ink bar has six favourite pens (right-click to save), ink colours with recent and custom colours, five nib sizes per pen and a thickness slider, opacity, and Pen options for smoothing, stylus pressure, stylus only with finger scrolling, hold to snap shapes and calligraphy nib angle. Pressure and speed shape the fountain, brush and calligraphy lines, and saved PDFs keep the same look.
- Image editor (double-click an image, or Edit image): brightness, contrast, exposure, highlights, shadows, saturation, warmth, tint, sharpen, blur, vignette, auto fix, eleven filters including Clean scan and Black and white, crop with ratios, rotate, flip, straighten, background colour removal with picker, rounded corners, border, opacity, replace and save as PNG. Edits can be reopened and changed later. Images can also be arranged front or back, fitted to the page or reset to original proportions.
- New blank PDF (Pages, or the start screen): name, size (A3, A4, A5, Letter, Legal or custom), orientation, page count and paper style.
- Paper for blank pages (Pages, Paper): plain, three line spacings, 5 mm and 1 cm grid, mm graph paper, dots, Cornell notes, checklist, log sheet, meeting notes and music staves. Change any blank page at any time, apply to all blank pages, and set a default for every new blank page.
- Navigator (View): when zoomed in past the screen, a small map of the page shows where you are. Drag on it to move around large drawings.
- Shape snapping: draw with the Pen and hold still for a moment at the end. A rough circle, ellipse, rectangle, triangle, diamond, pentagon, hexagon, star, line or arrow snaps into a clean shape. One undo brings back the freehand stroke.
- Reading ruler (View): a band that highlights the line you are reading and dims the rest. Click a line or step with the Up and Down arrow keys; it follows onto the next page.
- Reading mode (View): the text as one clean column with sans or serif type, size, spacing and width controls. Page markers jump back to the page; scanned pages say so and point to Recognise text.
- Organise pages (Pages): a full screen grid with small, medium or large thumbnails. Click, Shift-click or Ctrl-click to select, drag to reorder, and rotate, duplicate, insert blank, extract or delete.
- Light and dark switch next to the printer. The i button opens Keyboard shortcuts, Quick tour and About.
- Bridge night mode: the moon button turns the whole app and the pages red on black, with five brightness levels, so you can read passage plans, checklists and manuals on the bridge at night without losing night vision.
- Split screen (View or Pages): a second document beside the one you are editing, with its own zoom, page counter and optional linked scrolling. Drag pages across in either direction to copy them; each side has its own undo. Click either side to edit it; the documents stay where they are.
- Print options: all, current page, selected pages or a range, odd or even only, reverse order, copies with collate, several pages per sheet (2, 4, 6, 9, 16) with optional borders, fold-and-staple booklets, fit to A4, A3, A5, Letter or Legal, one-sided, two-sided or manual two-sided, black and white, document only or markup only (for pre-printed forms), file name and date in the margin, a paper count and a preview.
- Shapes gallery like Word: one Shapes button opens 80+ shapes in groups (lines and arrows, rectangles, basic shapes, block arrows, flowchart, stars and banners, callouts). Drag to draw, tap for a standard size, Shift keeps proportions. Every shape can be filled, recoloured, resized, rotated and swapped for another with Change shape, and saves as real vector paths.
- Windows file icon: when Meridian PDF Mate is the default PDF app, PDF files show a Meridian PDF icon. For page thumbnails in File Explorer, turn on PDF thumbnails in Microsoft PowerToys, File Explorer add-ons.
- Frosted glass interface: the document scrolls under translucent top bars and side panel, with one clear glass material (Mac style blur and a fine edge) on every menu, sheet and floating bar. Follows the system Reduce transparency setting.
- Undo and redo, keyboard shortcuts, light and dark appearance.
- Print with page range, one-sided, two-sided (long or short edge binding, preset in the print dialog) or manual two-sided for printers without duplex.
- Save by download or share sheet (email, WhatsApp) on phones.

- Edit PDF contents (O): select the original text, lines, shapes, curves and images inside a PDF and move, resize, rotate (handle or 90° steps), flip, duplicate (Ctrl+D or Alt-drag), copy and paste on the page, recolour text, lines and fills, change line weight or delete. Box select, Select all, All text, All images and Select similar for drawings, Tab to reach objects underneath, Reset or Restore page to undo. Changes are written into the page content itself.
- Free rotation for your own markup: text, text boxes, notes, stamps, images, signatures, shapes, lines and drawings, with a rotate handle (Shift snaps to 15°) and 90° buttons.
- Zoom from 7.5% to 3600%, anchored where you scroll or pinch, with a sharp detail layer for large drawings and a zoom presets menu.

Original text lines, horizontal, vertical or at any angle, can be replaced with Edit text (D); for anything else cover it with Whiteout and type over it.

## Structure

- `index.html` markup and styles
- `app.js` application (ES module)
- `vendor/` pdf.js 6.2 legacy build (Apache 2.0) with cmaps, standard fonts and wasm decoders, pdf-lib 1.17.1 (MIT)
- `sw.js` offline cache, `manifest.webmanifest`, `icons/`
