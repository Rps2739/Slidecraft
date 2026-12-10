# SlideCraft: Architecture

## Conversion pipeline (`src/`)

```
inputs ─► normalize ─► render ─► extract ─► map ─► emit ─► validate ─► verify ─► deck.pptx + report
```

| Stage | What it does |
|---|---|
| **normalize** | Accepts folders, files or concatenated `.txt` and produces one HTML document per slide, in order |
| **render** | Loads each slide in a headless browser cut off from the network, at its real canvas size |
| **extract** | Reads each element's final position and style from the rendered page; drops hidden or covered elements; measures real text size |
| **map** | Picks the most editable PowerPoint form for each element: native text → shape → table → chart → close native approximation → image as a last resort |
| **emit** | Writes native PowerPoint objects (pptxgenjs), scaled to a 16:9 deck |
| **validate** | Checks for overlap, content off the slide, overflow and missing content |
| **verify** | Renders the `.pptx` in PowerPoint and compares it pixel by pixel with the source; flags or fixes drifted slides |

## PDF, image and PPTX inputs

Raster slides are split into parts like a hand-made deck: the background becomes the slide fill, detected boxes and bars become native rectangles, charts and photos become separate movable pictures, and text becomes editable text from OCR. Low-confidence OCR text stays invisible so it never spoils the slide.

## Quality gates

| Layer | Check | On failure |
|---|---|---|
| 1. During conversion | Overlap, off-slide content, overflow, completeness | Auto-fit or flag |
| 2. Visual check | PowerPoint render vs source, pixel diff | Flag as NEEDS REVIEW |
| 3. Auto-fix | Re-generate the slide as an exact image plus an editable text layer | Re-verify (about 0% diff) |

## Local vs cloud

| Capability | Local (Windows) | Cloud (Docker on Render) |
|---|---|---|
| HTML / PDF / image → PPTX | ✅ | ✅ |
| PowerPoint pixel-diff check | ✅ | ❌ (quick mode only) |
| PPTX input, PDF export | ✅ | ❌ (these need PowerPoint) |

The app asks the server what it can do (`/api/capabilities`) and hides unavailable options instead of letting them fail.

## Design choices

- **Read what the browser actually rendered, not the HTML source.** This handles inline styles, flexbox, grid and Tailwind alike.
- **Fonts, icons and chart libraries are bundled.** The tool works offline and renders the same way every time.
- **One bad slide never fails the deck.** It's logged, marked and skipped.
