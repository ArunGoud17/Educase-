# Vercel Deployment TODO (Frontend + Backend)

This project has two folders:
- `frontend/` (Vite + React)
- `backend/` (Express + MongoDB)

## 1) Frontend (Vercel)

### 1.1 Build settings (Vercel)
- **Build Command:**
  - `npm run build`
- **Install Command:**
  - `npm install`
- **Output Directory:**
  - `dist`

### 1.2 Environment variables (Vercel)
Vite requires variables prefixed with `VITE_` at build time.
- **Key:** `VITE_API_URL`
  - **Value:** `https://YOUR_BACKEND_DOMAIN`

> Where it is used:
- `frontend/src/Pages/login.jsx`
- `frontend/src/Pages/signUp.jsx`

### 1.3 Local build check
From `frontend/`:
- `npm install`
- `npm run build`

## 2) Backend (Vercel)

### 2.1 Build settings (Vercel)
The backend is an Express server using Node ES Modules.
- **Build Command:**
  - `npm run build`

> IMPORTANT: Added a `build` script to `backend/package.json` so Vercel can run `npm run build` without failing.
> If Vercel requires a build step, either:
> - set **Build Command** to `npm run start` (not recommended for Vercel Node runtime), OR
> - add a `build` script in `backend/package.json` (recommended), e.g. mapping to no-op or proper build.

- **Install Command:**
  - `npm install`
- **Output Directory:**
  - `N/A` (server runtime)

### 2.2 Environment variables (Vercel)
Your code reads Mongo + JWT secrets from `process.env`:
- `MONGO_URI`
- `JWT_SECRET`
- `ACCESS_TOKEN_SECRET`
- `REFRESH_TOKEN_SECRET`

Add these in Vercel:

- **Key:** `MONGO_URI`
  - **Value:** `Amma@12`

- **Key:** `JWT_SECRET`
  - **Value:** `<set a strong secret>`

- **Key:** `ACCESS_TOKEN_SECRET`
  - **Value:** `<set a strong secret>`

- **Key:** `REFRESH_TOKEN_SECRET`
  - **Value:** `<set a strong secret>`

> Where they are used:
- `backend/database/db.js` uses `process.env.MONGO_URI`
- `backend/Controller/userController.js` uses `JWT_SECRET`, `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`
- `backend/Middleware/isAuthenticated.js` uses `JWT_SECRET`

### 2.3 CORS setting
Backend currently allows only:
- `http://localhost:5173`

For production, you must update backend `cors` origin to include your frontend domain(s), or use a permissive config.

### 2.4 Local run check
From `backend/`:
- `npm install`
- create `.env` with required values
- `npm start`

## 3) Required `.env` keys (Backend)
Create `backend/.env` (for local testing):

- `MONGO_URI=Amma@12`
- `JWT_SECRET=<...>`
- `ACCESS_TOKEN_SECRET=<...>`
- `REFRESH_TOKEN_SECRET=<...>`
- `PORT=3000` (optional, if you want default)

## 4) Deployment order
1. Deploy **backend** (get backend URL/domain).
2. Set frontend `VITE_API_URL` to backend URL.
3. Deploy **frontend**.

## 5) Notes / fixes before first deploy
1. Backend `cors` needs production origin(s).
2. Backend `package.json` may need a `build` script depending on Vercel settings.

