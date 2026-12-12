# Feynman Evaluator

A web app that helps students check how well they really understand a concept, using the **Feynman Technique**: explain it in your own words, and an AI tutor grades the explanation, points out the mistakes, and re-explains it simply.

I built it as a personal project to learn backend engineering end to end: an API, a relational database, authentication, and an LLM integration with conversational memory.

## What it does

1. The student names a chat, picks a subject and lesson, then explains the concept in their own words.
2. The AI returns a structured evaluation in Arabic:
   - **Score** out of 100 for accuracy
   - **Summary** of how well the student understood the concept
   - **Mistakes**: the scientific errors in the explanation, if any
   - **Fix**: a short, very simple re-explanation of the lesson
3. The student can keep refining their explanation in the same chat. The full conversation is sent back to the model each turn, so feedback builds on what came before.

## Features

- **Accounts:** registration and login with session cookies; passwords hashed with **bcrypt** (with a SHA-256 pre-hash to stay within bcrypt's 72-byte limit).
- **Multiple chats:** each user can open independent chats and come back to their full history.
- **Conversational memory:** chat history is stored in the database and replayed to the model for continuous feedback.
- **Structured prompting:** a fixed output template keeps every evaluation consistent and easy to read.

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| Database | SQLModel (SQLAlchemy) with PostgreSQL in production, SQLite locally |
| AI | Upstage Solar model through the OpenRouter API (OpenAI-compatible client) |
| Auth | Starlette session middleware, bcrypt |
| Frontend | Jinja2 templates, vanilla HTML, CSS and JavaScript |
| Hosting | Render (web service and managed PostgreSQL) |

## Project structure

```
main.py         # FastAPI routes: auth, chats, pages
models.py       # SQLModel tables (User, Conversation, Message) and the AI client
security.py     # password hashing and verification
templates/      # Jinja2 pages (login, register, chat, terms, privacy)
static/         # static assets
```

## Run it locally

1. Clone the repository:

   ```bash
   git clone https://github.com/abdullahmnu/feynman-evaluator.git
   cd feynman-evaluator
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file:

   ```env
   API_KEY=your_openrouter_api_key
   SECRET_KEY=any_long_random_string
   # Optional. Without it the app uses a local SQLite file (database.db).
   DATABASE_URL=postgresql://user:password@host:5432/dbname
   ```

4. Start the server and open http://127.0.0.1:8000:

   ```bash
   uvicorn main:app --reload
   ```

## Author

Built by [Abdullah Mohamad](https://github.com/abdullahmnu), Information Systems student at King Saud University.

## License

MIT. See [LICENSE](LICENSE).
