# Frontend Slides — Claude Memory

This repository is a **Claude Code plugin** that generates zero-dependency, animation-rich HTML presentations. It runs as a skill (`frontend-slides`) invoked when users want to build slides or convert PowerPoint files.

## Core Principles

1. **Zero Dependencies** — Single HTML files, inline CSS/JS. No npm, no build tools.
2. **Show, Don't Tell** — Generate visual previews; people discover preferences by seeing options.
3. **Distinctive Design** — Avoid "AI slop" generics. Every deck must feel custom-crafted.
4. **Viewport Fitting (NON-NEGOTIABLE)** — Every slide: `height: 100vh; overflow: hidden`. Never scroll inside a slide.

## Repository Structure

```
frontend-slides/
├── .claude-plugin/marketplace.json   # Plugin manifest
├── plugins/frontend-slides/          # Plugin source
├── scripts/
│   ├── extract-pptx.py               # PowerPoint content extractor
│   ├── deploy.sh                     # Deploy to Vercel
│   └── export-pdf.sh                 # Export slides to PDF
├── SKILL.md                          # Full skill instructions (read this)
├── STYLE_PRESETS.md                  # 12 curated visual presets
├── viewport-base.css                 # Mandatory responsive CSS
├── html-template.md                  # HTML architecture & JS features
└── animation-patterns.md             # Animation snippets
```

## Workflow Phases

| Phase | Action |
|-------|--------|
| 0 | Detect mode: New / PPT Conversion / Enhancement |
| 1 | Content discovery — purpose, length, images |
| 2 | Style discovery — show 3 preview HTML files, user picks |
| 3 | Generate full presentation (include full `viewport-base.css`) |
| 4 | PPT conversion via `python scripts/extract-pptx.py` |
| 5 | Deliver — open in browser, summarize navigation |
| 6 | Optional share: deploy to Vercel or export to PDF |

## Viewport Rules (Always Apply)

- `.slide` must have `height: 100vh; height: 100dvh; overflow: hidden`
- All font sizes/spacing use `clamp(min, preferred, max)` — never fixed px/rem
- Content density limits per slide type (see SKILL.md for table)
- Read and embed full `viewport-base.css` in every generated presentation
- Never use `-clamp()` directly; use `calc(-1 * clamp(...))`

## Style Previews

Save 3 preview files to `.claude-design/slide-previews/` (style-a.html, style-b.html, style-c.html). Delete this directory in Phase 5 delivery. Presets defined in `STYLE_PRESETS.md`.

## Key Commands

```bash
# Extract PowerPoint content
python scripts/extract-pptx.py <input.pptx> <output_dir>

# Deploy to Vercel
bash scripts/deploy.sh <path-to-html-or-folder>

# Export to PDF
bash scripts/export-pdf.sh <path-to-html> [output.pdf]
bash scripts/export-pdf.sh <path-to-html> [output.pdf] --compact  # smaller file
```

## Supporting Files to Read Before Generating

- `SKILL.md` — Complete skill instructions
- `STYLE_PRESETS.md` — Before Phase 2 (style selection)
- `viewport-base.css` — Before Phase 3 (copy in full into output)
- `html-template.md` — Before Phase 3 (HTML structure & JS)
- `animation-patterns.md` — Before Phase 3 (animations)
