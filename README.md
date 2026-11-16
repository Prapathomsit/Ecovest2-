# ECOVEST+

A community website for learning about investing, built in 48 hours at the KMITL Game Jam Reality Show (Education category, onsite round, top 20 of 300+ applicants).

## Features

- Sign-up and login with user profiles
- Community feed for sharing investing tips
- Escape the Paycheck, a board game about building passive income
- A stock trading simulation game

## Tech

HTML, CSS and JavaScript with Firebase (Authentication, database and storage). When Firebase is unavailable, the site falls back to browser storage for local testing.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Firebase settings are in `scripts/firebase-config.js`.
