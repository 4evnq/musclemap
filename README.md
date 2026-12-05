# MuscleMap

**Interactive 3D muscle atlas and training assistant.** Live at **[musclemap.space](https://musclemap.space)**

![MuscleMap home screen](screenshots/home.png)

Spin a 3D model of the human body, click a muscle and get everything about it: what it does,
which exercises load it, how to do them right, and how to recover. The site also has a calorie
calculator, a food and workout diary and a training calendar. It works in English, Ukrainian and Russian.

> The source code is private. This repository is a public overview of the product.

## What's inside

- **3D anatomy** — male and female models, 34 muscle zones, hover to highlight, click to open.
- **102 exercises** with video and step-by-step technique, grouped by muscle and difficulty.
- **Muscle encyclopedia** — 34 muscles × 10 topics: anatomy, biomechanics, injuries, stretching, nutrition.
- **Calorie calculator** (Mifflin-St Jeor) plus food and workout diary and a calendar.
- **Training goal guides** — pages for common goals with the muscles and exercises that matter for each.
- **Privacy first** — user data stays in the browser; no account needed.

![Muscle page](screenshots/muscle.png)

## How it's built

| Layer | Technology |
|---|---|
| Frontend | Vanilla JavaScript (ES modules), Three.js, custom CSS with dark and light themes |
| Backend | Cloudflare Workers, D1 (SQLite), REST API with rate limiting |
| 3D pipeline | Blender + Python: muscle zone mapping based on Z-Anatomy, meshopt compression |
| SEO | Server-rendered pages per muscle, exercise and goal in 3 languages, sitemap, hreflang |
| Automation | n8n workflows for feedback and lead forms |
| Quality | Automated API tests, pre-release QA, security and SEO audits |

## How the project is run

- Work goes through a roadmap and a release checklist; features are split into small tasks with acceptance criteria.
- Every change lands through a pull request and runs the test suite before merge; `main` deploys to production automatically.
- Audits before each release: QA on desktop and mobile, security review, SEO check.

## Team

**Nazar Kutsenko** — founder, project lead and developer · [github.com/4evnq](https://github.com/4evnq)

Questions or feedback: [ceo@musclemap.space](mailto:ceo@musclemap.space)
