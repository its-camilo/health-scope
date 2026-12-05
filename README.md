# Health Scope

Progressive web app (React + TypeScript) where a signed-in user uploads a face photo and medical PDFs, runs an AI analysis through a backend, and sees the result: a general health score, a text summary and an alopecia risk prediction. The UI text is in Spanish. It started as a Google AI Studio app.

## Features (from the code)

- Sign in and registration against a Strapi backend (`/api/auth/local` and `/api/auth/local/register`). The JWT and user are kept in `localStorage`.
- Upload, list and delete files of type `photo` or `pdf` (`services/apiService.ts`, endpoint `/api/user-files`).
- Run an analysis (`/api/analysis/run`), fetch stored results and delete all results.
- Dashboard (`components/Dashboard.tsx`) with:
  - general health summary text
  - health score gauge (`HealthScoreGauge`)
  - alopecia risk chart for 1, 3 and 5 years (`AlopeciaRiskChart`, built with Recharts)
  - a shareable result card exported as an image with `html2canvas`
- Light/dark theme toggle.
- PWA files: `manifest.json`, `service-worker.js` (caches the core files and serves from cache first) and icons in `icons/`.
- Static pages `public/eliminar-cuenta.html` and `public/eliminar-cuenta-ecommerce.html` (account deletion pages; their content was not reviewed).

The analysis itself runs in the backend. `services/geminiService.ts` is an empty file, and the Gemini key is only injected into the client build by `vite.config.ts`. How the backend produces the score is not documented in this repo. This is not a medical product.

## Stack

- React 19, TypeScript 5.8, Vite 6
- Recharts, html2canvas
- `@google/genai` (declared in `package.json`)
- Strapi as backend (not part of this repo)
- GitHub Actions deploy to GitHub Pages (`.github/workflows/deploy.yml`, Node 20)

## Run

Requires Node.js.

```bash
npm install
npm run dev       # development server
npm run build     # production build to dist/
npm run preview   # preview the build
```

Optional: `vite.config.ts` reads `GEMINI_API_KEY` from the environment or `.env.local`. Use your own key as a placeholder value and never commit it.

## Backend configuration

`backend-urls.config.ts` selects the backend by setting `ACTIVE_ENVIRONMENT` to `local`, `codespaces` or `strapi-cloud`. The local option expects a Strapi server at `http://localhost:1337`. Edit the URLs to point to your own backend.

## Structure

```
App.tsx, index.tsx, index.html   app entry and main flow
components/                      Login, Dashboard, HealthScoreGauge, AlopeciaRiskChart,
                                 ShareableResultCard, AnalysisLoader, ThemeToggle
services/                        apiService.ts (backend calls), geminiService.ts (empty)
types.ts                         User, UserFile, AnalysisResult types
backend-urls.config.ts           backend URL per environment
manifest.json, service-worker.js PWA
icons/, generate_icons.py        app icons and the script that generates them
public/                          static HTML pages
```

## License

No LICENSE file is present.
