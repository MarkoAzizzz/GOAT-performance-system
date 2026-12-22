# GOAT Performance System

A performance-tracking platform for a boxing and kickboxing gym, GOAT Martial Arts in Cairo. Coaches record assessments, and athletes follow their progress online instead of on paper score sheets.

## Features

- Separate admin and student portals with JWT login
- Assessments with +/- scoring and an open-ended rating
- Leaderboard with rank changes, progress history and analytics
- Session packages, check-ins and low-balance alerts
- Google Sheets import

## Built with

Django REST Framework, PostgreSQL, React, TypeScript, Vite and Tailwind CSS. Set up to deploy on Render and Vercel.

## Run locally

**Backend:** set the environment variables listed in `render.yaml`, then:

```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

## Team

Mark Raouf Aziz and Ahmed Ossama. Developed with Claude Code.
