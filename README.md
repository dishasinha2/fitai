# FitAI

**A full-stack workout tracker for gym and home sessions.** Set a goal, log exercises and reps, and use your history to see progress and get workout suggestions.

## What it does

- Records sessions, sets, reps, duration, and weights.
- Recommends exercises using goals, equipment, and workout history, with video guidance when available.
- Shows progress charts, consistency streaks, and rewards.
- Offers nutrition estimates for general wellness, not medical advice.

## Architecture

| Layer | Implementation |
| --- | --- |
| Web app | React, Vite, Tailwind CSS, React Router, Chart.js |
| API and data | Node.js, Express, SQLite |
| Exercise ranking | Rules-based scoring with optional trained model scoring |

The Express backend can load an exported JSON model and falls back to rules when it is unavailable. The optional [training code](./backend/ml) uses Python, NumPy, and scikit-learn’s MLPClassifier.

## Run locally

Copy [the backend](./backend/.env.example) and [frontend](./frontend/.env.example) examples to `.env` in their respective folders. Set a unique local `JWT_SECRET` and keep secrets out of Git. With default ports, the frontend API URL is `http://localhost:5001/api`.

**Backend**

```bash
cd backend
npm install
npm run seed
npm run dev
```

**Frontend** (second terminal)

```bash
cd frontend
npm install
npm run dev
```

Open [localhost:5174](http://localhost:5174). The backend runs on port 5001 and uses a local SQLite database.

## Developer notes

- **Checks:** `npm test` in the backend; `npm run lint` and `npm run build` in the frontend.
- **API:** See [route definitions](./backend/routes) for auth, workouts, diet, progress, and rewards.
- **Optional model training:** See `ml:dataset`, `ml:train`, and `ml:build` in [backend/package.json](./backend/package.json). Normal app startup doesn’t require Python training.

[Previous detailed README](https://github.com/dishasinha2/fitai/blob/dd0b264d89a57ecfee0970bb472a9bf9f34c3829/README.md)
