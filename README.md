# NutriPlan UZ

Nutrition and meal-planning platform: a Django REST backend with a food database
seeded from Open Food Facts and AI analysis of meal photos, plus a React client.

[![Django](https://img.shields.io/badge/Django-REST-092E20?logo=django&logoColor=white)](backend/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](src/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](tsconfig.json)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Backend apps

| App | Responsibility |
|---|---|
| `users` | Custom user model; `calculators.py` derives BMR, TDEE and macro targets |
| `food` | Food items and categories, imported via `openfoodfacts.py` |
| `meals` | Meal and water logging; `ai_analysis.py` estimates contents from a photo |
| `nutrition` | Derived nutrition figures |
| `analytics` | Aggregates and reporting |

Settings split into `base` / `development` / `production`.

## Run

```bash
# backend
cd backend
cp .env.example .env
pip install -r requirements/development.txt
python manage.py migrate
python manage.py seed_foods
python manage.py create_demo
python manage.py runserver

# frontend
cp .env.example .env            # VITE_API_BASE_URL
npm ci && npm run dev
```

## Deploy

The front-end is configured for Netlify (`netlify.toml`): build `npm run build`,
publish `dist`. The backend ships with a `Dockerfile` plus `build.sh` / `start.sh`.

## License

MIT — see [LICENSE](LICENSE).
