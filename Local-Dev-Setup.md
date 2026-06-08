# Local Dev Setup

## Prerequisites

- Node.js 20 LTS or later
- npm 10+
- Git

## Install

```bash
git clone https://github.com/ehdgus4173/WP_Final-Project_FE.git
cd WP_Final-Project_FE
npm install
```

## Environment variables

Copy and fill in:

```bash
cp .env.example .env
```

`.env`:
```
VITE_API_URL=https://wp-final-projcet-be.onrender.com/api
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key
```

| Variable | Purpose | Required for |
|----------|---------|--------------|
| `VITE_API_URL` | Backend REST base URL | All API calls |
| `VITE_SUPABASE_URL` | Supabase project URL | Google / GitHub OAuth |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) key | Google / GitHub OAuth |

Without Supabase vars, the page loads but the OAuth buttons fail. Email/password login still works.

For local backend development, point `VITE_API_URL` to your local Express server:
```
VITE_API_URL=http://localhost:3000/api
```

## Run

| Command | Purpose | URL |
|---------|---------|-----|
| `npm run dev` | Dev server with HMR | http://localhost:5173 |
| `npm run build` | Production build | outputs to `dist/` |
| `npm run preview` | Preview production build | http://localhost:4173 |

After changing `.env`, **restart the dev server** — Vite reads `.env` at startup, not on file change.

## Common issues

### CORS error on `localhost:5174`

```
Access to fetch at 'https://...' from origin 'http://localhost:5174' has been blocked by CORS policy
```

Vite picks `5174` when `5173` is occupied. The backend CORS whitelist may only include `5173`. Free port 5173 instead of asking the backend:

```powershell
# Find process on 5173
netstat -ano | findstr :5173

# Kill it (replace PID)
taskkill /PID 12904 /F

# Restart dev server
npm run dev
```

### `Supabase URL is invalid`

```
Uncaught Error: Invalid supabaseUrl: Must be a valid HTTP or HTTPS URL.
```

`VITE_SUPABASE_URL` or `VITE_SUPABASE_ANON_KEY` is empty. Either set them in `.env` or accept that OAuth won't work locally. Restart the dev server after editing `.env`.

### 401 on every request

JWT in `localStorage` expired or backend was redeployed. Clear it:
```javascript
localStorage.clear();
location.reload();
```

### CORS allowed but request fails on first load

Backend is asleep (Render free tier sleeps after ~50s). First request after idle takes up to a minute to wake. Open `https://wp-final-projcet-be.onrender.com/api/home` directly in a browser tab to wake it, then retry.

### Browser shows old behavior after fix

Hard refresh: **Ctrl+Shift+R** (or DevTools open → right-click refresh → "Empty Cache and Hard Reload").

### `.env` change not picked up

Vite reads `.env` at server start only. Restart:
```
Ctrl+C
npm run dev
```

## Working with the deployed backend

The default `VITE_API_URL` points to the Render-deployed backend, so you can do frontend work without running a local backend.

You still need:
- Backend awake (open the API URL once to wake it)
- Backend CORS allows your local origin (currently `localhost:5173` is whitelisted)

## Git workflow

Both `main` and `develop` are branch-protected. Direct push is rejected:

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: Changes must be made through a pull request.
```

Workflow:
```bash
# Start from develop
git checkout develop
git pull

# Feature branch
git checkout -b feature/<short-name>

# Work, commit, push
git add .
git commit -m "feat: ..."
git push -u origin feature/<short-name>

# Open PR on GitHub with base = develop
# After merge:
git checkout develop
git pull
git branch -d feature/<short-name>
```

Periodically `develop` → `main` PR for the final-delivery snapshot.

## Project structure

```
WP_Final-Project_FE/
├── *.html              # 8 entry pages at the root
├── css/
│   └── style.css       # Single stylesheet, design tokens
├── js/
│   ├── api.js          # API client (apiFetch + 17 endpoints)
│   ├── shared.js       # Auth, escapeHTML, renderNav, renderFooter, handleVote
│   ├── supabaseClient.js  # OAuth client init (Supabase)
│   ├── index.js
│   ├── board.js
│   ├── post.js
│   ├── admin.js
│   ├── login.js
│   ├── register.js
│   ├── write.js
│   └── callback.js
├── vite.config.js
├── package.json
├── package-lock.json
├── .env                # gitignored
├── .env.example
├── .gitignore
└── README.md
```