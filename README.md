# SlideCraft: turn AI-made slides into fully editable PowerPoint

AI tools and HTML templates produce beautiful slides, but you can't edit them in PowerPoint. SlideCraft converts HTML, PDF, image and flattened-PPTX slides into **native PowerPoint**: real text boxes, shapes and tables, never screenshots.

> **Demo video:** _add link here_

---

## The problem

Case-competition teams increasingly draft decks with AI tools and HTML. Competitions and teammates need an **editable `.pptx`**, though: to fix a number at 2 AM, restyle a chart or merge five people's sections.

Existing options fall short:

| Option | What goes wrong |
|---|---|
| Export AI decks to PPTX | Each slide is often one flat image; nothing is editable |
| PDF → PPTX converters | Text breaks into fragments, layouts shift and charts get lost |
| Rebuild by hand | Hours per deck, the night before submission |

## Who it's for

MBA case-competition teams, consultants and students who draft slides with AI.

## What it does

- **Drop in anything:** HTML files, pasted HTML, a `.txt` holding many slides, PDFs, images or image-only PPTX. Several slides are detected automatically.
- **Get native PowerPoint:** text, cards, tables and framework shapes become real PowerPoint objects. Charts made with common chart libraries are captured too.
- **Images become decks:** a PDF page or screenshot is split into editable parts. Background, boxes and charts become movable pieces, and text becomes real editable text.
- **Nothing gets cut off:** overflowing slides are scaled to fit, not clipped.
- **Checked before you get it:** each slide is rendered in PowerPoint and compared pixel by pixel with the source. Slides that drift are fixed automatically or flagged for review.
- **Private by default:** runs 100% offline on your machine, and nothing is uploaded.

**Result on real decks:** tested on 61 real case-competition slides, 59 converted cleanly, 2 were flagged for review, and 100% of the text came out editable.

## Key product decisions

| Decision | Why |
|---|---|
| **Editable first, images only as a last resort** | Being editable is the whole point; each element uses the most editable form available |
| **A quality check, not fixed templates** | Every deck is bespoke. Checking the output keeps design freedom while catching broken slides. |
| **Pixel-diff verification against PowerPoint** | "Looks right in the browser" isn't enough; the real test is how PowerPoint renders it |
| **Offline by default** | Competition decks are confidential before submission |
| **Cloud mode switches features off honestly** | The hosted version can't run PowerPoint, so it hides those features instead of failing |

## Docs

| Document | What's in it |
|---|---|
| [`product/PRD.md`](product/PRD.md) | Problem, users, goals and metrics, requirements, roadmap |
| [`product/ARCHITECTURE.md`](product/ARCHITECTURE.md) | Conversion pipeline, quality gates, local vs cloud |

## Tech stack

Node.js · headless Chromium (Puppeteer) · pptxgenjs · Python (PyMuPDF, OpenCV, Pillow, NumPy) · OCR · Docker

## About this repository

This repository is a project showcase. The source code is private and is not published here. No licence is granted to use, copy, modify or distribute any part of this project. © Pranav. All rights reserved.

A live walkthrough or demo is available on request.
