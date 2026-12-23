# Prepwise

Prepwise is a full-stack interview preparation application that uses candidate information, a resume, and a target job description to generate role-specific interview reports. It supports account authentication, saved preparation history, technical and behavioral questions, skill-gap analysis, preparation roadmaps, and AI-generated optimized resumes.

## Features

- User registration and login with bcrypt password hashing
- JWT authentication stored in an HTTP-only cookie
- Session restoration after a page refresh
- Logout with server-side token blacklisting
- Protected frontend and backend routes
- Resume PDF upload and text extraction
- Google Gemini interview report generation
- Match score and role title
- Technical interview questions with suggested answers and interviewer intent
- Behavioral interview questions
- Skill-gap severity analysis
- Day-by-day preparation plan
- Saved preparation history
- Full report restoration by report ID
- Optimized ATS-friendly resume generation and PDF download

## Tech Stack

### Frontend

- React 19
- React Router
- Vite
- Axios
- Sass/CSS

### Backend

- Node.js
- Express 5
- MongoDB and Mongoose
- JSON Web Tokens
- bcryptjs
- Google Gemini SDK
- Zod
- Multer
- pdf-parse
- Puppeteer

## Repository Structure

```text
GENAI_JOB/
├── Backend/
│   ├── package.json
│   ├── puppeteer.config.cjs
│   └── src/
│       ├── app.js                 # Express middleware and route registration
│       ├── server.js              # Database connection and server startup
│       ├── config/db.js
│       ├── controllers/
│       ├── middlewares/
│       ├── models/
│       ├── routes/
│       └── services/
│           └── ai.service.js      # Gemini and Puppeteer resume/report generation
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── app.routes.jsx
│   │   ├── auth/
│   │   │   ├── auth.context.jsx
│   │   │   ├── useauth.js
│   │   │   ├── services/
│   │   │   └── pages/
│   │   ├── hooks/Protected.jsx
│   │   └── interview/pages/InterviewHome.jsx
│   └── package.json
└── readme.md
```

## How It Works

1. A user registers or logs in.
2. The backend validates credentials and sets a signed JWT in the `token` HTTP-only cookie.
3. `AuthProvider` restores the session from `/api/auth/get-me` after the frontend reloads.
4. The protected interview page accepts a PDF resume, job description, and self description.
5. The backend extracts text from the PDF and sends the candidate data to Gemini.
6. Gemini returns a structured report, validated by Zod and stored in MongoDB.
7. The frontend displays the report and saved preparation history.
8. When requested, the backend uses Gemini to create resume HTML and Puppeteer to convert it into a PDF.

## Prerequisites

- Node.js 20 or newer
- npm
- MongoDB Atlas or a local MongoDB instance
- A Google Gemini API key
- Chrome/Chromium support for Puppeteer

## Environment Variables

### Backend

Create `Backend/.env` for `npm start`, or `Backend/src/.env` when using the existing `npm run dev` script.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/prepwise
JWT_SECRET=replace-with-a-long-random-secret
GEMINI_API_KEY=replace-with-your-gemini-api-key
PORT=3000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

Environment variable reference:

| Variable | Required | Purpose |
|---|---:|---|
| `MONGO_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Signs and verifies authentication tokens |
| `GEMINI_API_KEY` | Yes | Authorizes Google Gemini API requests |
| `PORT` | No | Backend port; defaults to `3000` |
| `NODE_ENV` | No | Controls secure cookie settings |
| `FRONTEND_URL` | No | Adds a deployed frontend origin to CORS |

The backend also allows the local Vite origins `http://localhost:5173` and `http://localhost:5174`.

### Frontend

Create `frontend/.env.local`:

```dotenv
VITE_API_BASE_URL=http://localhost:3000
```

For a deployed frontend, set `VITE_API_BASE_URL` to the deployed backend URL and set the backend `FRONTEND_URL` to the deployed frontend origin.

## Installation and Running

### 1. Install backend dependencies

```powershell
cd Backend
npm install
```

### 2. Install frontend dependencies

Open another terminal:

```powershell
cd frontend
npm install
```

### 3. Start MongoDB

Start a local MongoDB server or configure `MONGO_URI` with MongoDB Atlas.

### 4. Start the backend

For development, from `Backend/src`:

```powershell
cd Backend\src
npx nodemon server.js
```

This location is important because the repository currently keeps `src/.env` in `Backend/src`. Alternative development command from `Backend`:

```powershell
cd Backend
npm run dev
```

The existing `dev` script also changes directory to `Backend/src` before starting Nodemon.

For production-style startup:

```powershell
cd Backend
npm start
```

Place `Backend/.env` when using this command, or export the environment variables in the shell.

The API listens on `http://localhost:3000` by default.

### 5. Start the frontend

```powershell
cd frontend
npm run dev
```

Open the Vite URL shown in the terminal, usually `http://localhost:5173`.

## API Overview

All protected routes require the HTTP-only `token` cookie.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Create an account |
| `POST` | `/api/auth/login` | Authenticate and set the cookie |
| `GET` | `/api/auth/logout` | Blacklist the token and clear the cookie |
| `GET` | `/api/auth/get-me` | Return the authenticated user |

### Interviews

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/interview` | Create a report from a PDF resume and text |
| `GET` | `/api/interview` | List saved reports for the authenticated user |
| `GET` | `/api/interview/:interviewId` | Fetch one complete report |
| `POST` | `/api/interview/resume/pdf/:interviewId` | Generate and download an optimized resume PDF |

Example report creation fields:

```text
resume           PDF file, multipart/form-data
jobDescription   Target job description
selfDescription  Candidate experience and strengths
```

The backend currently limits uploaded resume files to 3 MB.

## Frontend Application

The application uses three context layers:

- `AuthProvider` restores and maintains the current user.
- `InterviewProvider` maintains the active report and report history.
- `Protected` prevents unauthenticated users from opening the interview workspace.

The browser stores the latest interview ID in `localStorage` (`prepwise-interview-id`) so the provider can reopen the report after a reload.

## Database Models

- `User` — username, unique email, and bcrypt password hash
- `Blacklist` — invalidated JWT tokens with automatic TTL expiration
- `InterviewReport` — role details, resume text, match score, questions, skill gaps, preparation plan, and owner user ID

## Available Scripts

### Backend

| Command | Purpose |
|---|---|
| `npm run dev` | Start the backend through Nodemon |
| `npm start` | Start the backend with Node.js |
| `npm test` | Placeholder; no automated test suite is configured |

### Frontend

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `frontend/dist` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Security and Deployment Notes

- Never commit real MongoDB credentials, JWT secrets, or Gemini API keys.
- Use strong, unique values for `JWT_SECRET` and rotate secrets when credentials are exposed.
- For cross-origin production cookies, configure `NODE_ENV=production`, `FRONTEND_URL`, HTTPS, and the backend/frontend domains consistently.
- The cookie uses `SameSite=None` and `Secure=true` in production.
- The authentication middleware rejects missing, expired, invalid, or server-blacklisted JWTs.
- Validate the PDF size and generated AI output before accepting untrusted production traffic.

## Troubleshooting

### `401 Authentication token is required`

- Confirm login succeeded.
- Confirm Axios is using `withCredentials: true`.
- Confirm the frontend origin is allowed by backend CORS.
- Inspect whether the browser received the `token` cookie.

### MongoDB connection failure

- Verify `MONGO_URI`.
- Confirm network access for MongoDB Atlas.
- Confirm the database service is running for local MongoDB.

### Gemini request failure

- Verify `GEMINI_API_KEY`.
- Confirm the key has access to the configured Gemini model.
- Check API quota and provider status.

### Puppeteer or PDF generation failure

- Run the backend where Chromium dependencies are available.
- For container or server deployments, install the required system libraries or use Puppeteer with an appropriate browser configuration.

### Frontend cannot reach the backend

- Confirm `VITE_API_BASE_URL`.
- Restart Vite after changing `frontend/.env.local`.
- Confirm the backend is listening on the configured port.