# Signal to Strategy

*From the plant floor to the boardroom.*

A learning-in-public hub: IT/OT architecture, cloud & DevOps, data & streaming, AI, and leadership & career.

**Website:** https://ranjangupta-bigdata.github.io/itot-architect-journey/

| Folder | What it holds |
| --- | --- |
| `docs/` | All site pages (Markdown) |
| `docs/itot/` | IT/OT Architecture: roadmap, syllabus, lessons, labs, projects, ADRs |
| `docs/blog/posts/` | Blog posts |
| `labs/` | Lab code (Docker Compose, scripts) |

## Run locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000

Built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Every push to `main` deploys to GitHub Pages.

## Rule for this repo

All content is generic learning material with simulated data. No employer or client information is stored here.
