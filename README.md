# Clothes Recommender — Fullstack

Backend service for a clothes recommendation system, built with Express + TypeScript
and TensorFlow.js.

## Stack

- Node.js + Express 5 + TypeScript
- @tensorflow/tfjs

## Setup

```bash
cd backend
npm install
npm run dev
```

The API listens on `PORT` (default `5000`).

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/health` | Health check |

## Notes

- `backend/node_modules/` must not be committed — install dependencies with
  `npm install` instead. If it was previously tracked, untrack it locally with:

```bash
git rm -r --cached backend/node_modules
git commit -m "chore: stop tracking node_modules"
git push
```
