# NexusBot

A full-stack AI chatbot with an animated 3D interface. Users can register, log in, chat with an LLM, review their history, and see a personal dashboard.

## Features

- Register / login with hashed passwords and JWT sessions
- AI chat with persisted conversation history
- Dashboard with per-user stats
- Voice input button
- Animated UI: floating orb, particle field, 3D elements
- PostgreSQL persistence

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React (Create React App), Tailwind CSS, Framer Motion, React Three Fiber / Drei |
| Backend | Java 11+, Spark Java (embedded HTTP), Gson, Apache HttpClient, jBCrypt |
| Database | PostgreSQL |
| LLM | Groq API (`llama-3.3-70b-versatile`) via the OpenAI-compatible endpoint |

## Project structure

```
backend/
  src/main/java/com/chatbot/
    Main.java                 Spark routes: /register, /login, /api/chat, /api/history, /api/dashboard
    GeminiService.java        Groq LLM client (legacy name)
    config/ConfigLoader.java  Reads environment variables
    config/DatabaseConfig.java
    services/AuthService.java, ChatService.java
    models/User.java
frontend/
  src/
    App.js
    components/               ChatView, DashboardView, LoginScreen, ChatSidebar, VoiceButton, 3D visuals
    lib/api.ts / api.js       Backend calls
start-local.sh                Runs backend + frontend together
```

## Getting started

### Prerequisites
- Java 17+ and Maven
- Node.js 18+
- PostgreSQL

### Backend

Create `backend/.env`:

| Variable | Purpose |
|---|---|
| `DB_URL` | PostgreSQL JDBC URL |
| `DB_USER` | Database user |
| `DB_PASSWORD` | Database password |
| `GROQ_API_KEY` | Groq API key |
| `JWT_SECRET` | Secret for signing tokens |
| `SUPABASE_URL` / `SUPABASE_ANON_KEY` | Optional Supabase integration |

```bash
cd backend
mvn package
java -jar target/*.jar        # http://localhost:8080
```

### Frontend

```bash
cd frontend
npm install
npm start                    # http://localhost:3000
```

The backend URL is configured in `frontend/src/lib/api.ts` (`http://localhost:8080` by default), or `REACT_APP_BACKEND_URL` when using `api.js`.

### Everything at once

```bash
./start-local.sh
```

## Deployment

- Frontend: `frontend/vercel.json` is included for Vercel.
- Backend: `backend/Dockerfile` and `backend/Procfile` are included.

## Notes

- `GeminiService` actually calls Groq; the class name is historical.
- Keep `.env` files out of version control and rotate any key that has been exposed.

## License

Private project. All rights reserved.
