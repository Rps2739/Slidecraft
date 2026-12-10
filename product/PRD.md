# SlideCraft: Product Requirements Document

| | |
|---|---|
| **Product** | SlideCraft, a converter from any slide format to editable PowerPoint |
| **Status** | v2 built and verified locally; web demo deployed (cloud mode) |
| **Primary users** | Case-competition teams, consultants, students using AI slide tools |

---

## 1. Problem

AI slide generators and HTML-based decks look polished but export as flat images or broken text. Teams still have to deliver and edit in PowerPoint, so they rebuild slides by hand, often hours before a deadline.

## 2. Users and needs

| User | Need | Pain today |
|---|---|---|
| **Case-competition team member** | Turn an AI-drafted deck into an editable `.pptx` quickly | Manual rebuilding the night before submission |
| **Deck owner merging sections** | Consistent, editable slides from teammates using different tools | Mixed formats that can't be edited together |
| **Privacy-conscious user** | Convert confidential decks without uploading them | Online converters need an upload |

## 3. Goals and success metrics

| Goal | Metric | Result or target |
|---|---|---|
| Editability | % of text that comes out as real, editable text | **100%** on the 61-slide test set |
| Fidelity | Slides converted without needing review | **59 of 61** on the test set |
| Visual accuracy | Pixel difference vs the source | ≤ 6% for HTML, ≤ 2% for PDF and images |
| Privacy | Network calls during conversion | **0** in local mode |
| Speed to value | Time from file drop to download | Minutes, not hours of rebuilding |

## 4. Requirements

| ID | Requirement | Priority |
|---|---|---|
| R1 | Accept HTML files, pasted HTML and multi-slide `.txt`, with automatic slide splitting | P0 |
| R2 | Turn text, shapes and tables into native PowerPoint objects | P0 |
| R3 | Never cut content off: scale overflowing slides to fit | P0 |
| R4 | Check each slide after conversion; flag drift as NEEDS REVIEW | P0 |
| R5 | Accept PDF, image and image-only PPTX, and split them into editable parts | P1 |
| R6 | Capture charts from common JavaScript chart libraries | P1 |
| R7 | Automatically fix slides over the drift threshold (exact image plus an editable text layer) | P1 |
| R8 | Per-slide report: status, diff %, clipped or overlapping elements | P1 |
| R9 | Hosted web demo that hides features the host can't support | P2 |
| R10 | Export to PDF as well as PPTX | P2 |

**Non-functional:** fully offline in local mode; a failing slide must not fail the whole deck; logs pruned after 14 days.

## 5. Out of scope

Generating slide content, design templates, collaborative editing.

## 6. Risks and constraints

| Risk | Mitigation |
|---|---|
| Browsers and PowerPoint render fonts differently | Separate diff thresholds by input type; fonts bundled offline |
| PowerPoint is needed for verification (Windows only) | Quick mode skips it; cloud mode turns it off automatically |
| Free cloud hosting has ~512 MB RAM and sleeps when idle | Position the web version as a demo; the local app is the full product |

## 7. Roadmap

1. Short demo video and a sample before/after deck in the repo
2. Lighter cloud build, or a host with more memory, for dense decks
3. Brand-theme mapping (apply a team's colours and fonts during conversion)
