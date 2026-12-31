# TOGAF Resources

Reference material and interactive tools for the TOGAF Architecture Development Method (ADM).

> **Notice:** Personal study material for the TOGAF® Enterprise Architecture Foundation exam — for my own studies only, not intended for redistribution. Content is based on The Open Group's TOGAF Standard and the TOGAF EA Foundation Study Guide; TOGAF® is a registered trademark of The Open Group and all rights remain with their respective owners.

**Live site:** https://enniotorre.github.io/togaf/

| Resource | Link |
|----------|------|
| Interactive ADM Cycle Visualizer | https://enniotorre.github.io/togaf/adm/ |
| ADM Cycle Summary | [docs/togaf-adm-cycle-summary.md](docs/togaf-adm-cycle-summary.md) |
| EA Foundation Practice Quiz 1 | [docs/quizzes/quiz-1.md](docs/quizzes/quiz-1.md) · [answers](docs/quizzes/quiz-1-answers.md) |
| EA Foundation Practice Quiz 2 | [docs/quizzes/quiz-2.md](docs/quizzes/quiz-2.md) · [answers](docs/quizzes/quiz-2-answers.md) |
| EA Foundation Practice Quiz 3 | [docs/quizzes/quiz-3.md](docs/quizzes/quiz-3.md) · [answers](docs/quizzes/quiz-3-answers.md) |

## Repository layout

```text
.
├── .github/workflows/deploy-pages.yml   # Builds and deploys site/ to GitHub Pages
├── docs/                                # Repository documentation (rendered on GitHub, not published)
│   ├── togaf-adm-cycle-summary.md
│   └── quizzes/                         # Foundation practice quizzes (40 Qs each) + answer keys
└── site/                                # Published web root (served as-is)
    ├── index.html                       # Landing page  -> /togaf/
    └── adm/
        └── index.html                   # ADM visualizer -> /togaf/adm/
```

## Deployment

Every push to `master` that touches `site/**` triggers the
[Deploy to GitHub Pages](.github/workflows/deploy-pages.yml) workflow, which uploads
`site/` as-is (no Jekyll processing) and publishes it.

One-time repository setting: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Adding a page

1. Create a folder under `site/`, e.g. `site/business-architecture/`.
2. Put the page in it as `index.html` so it is reachable at `/togaf/business-architecture/`.
3. Link it from `site/index.html`.
4. Use relative links only (`adm/`, not `/adm/`), because the site is served from the `/togaf/` sub-path.

## Local preview

```bash
python3 -m http.server --directory site 8000
# open http://localhost:8000/
```
