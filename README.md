# University Student Hub

One place for campus life: classroom chat, a shared textbook library, exam practice from past papers, calendars, and an AI study tutor that answers from the actual textbook.

**Built by:** a student team. My part ([Solomon Awoke](https://soulluos.netlify.app)) was **Liqu AI**, the study tutor.

<!-- Screenshots: add images to docs/screenshots/ and link them here.
     Suggested: Liqu AI answering with a page citation, a classroom chat, the library, exam practice. -->

## Why we built it

It came from a problem we all had. Announcements got lost in Telegram, past papers got forwarded around randomly, and textbooks sat forgotten in someone's Drive. We started from a classmate's base and grew it into one app for all of that.

## Liqu AI, the study tutor (my part)

I didn't want a generic chatbot. When you're cramming, you need answers you can check. So Liqu AI only answers from the book you're studying, and tells you where the answer came from.

How it works:

1. **Read the book.** When a PDF is uploaded, the backend pulls out the text page by page. Scanned pages with no real text are read with Gemini instead.
2. **Clean and split it.** Repeated headers and footers are removed, then the text is split into chunks that remember their chapter, section and page numbers.
3. **Embed it.** Each chunk gets a Gemini text embedding and is stored in MongoDB.
4. **Search two ways.** A question is matched by meaning (vector search, using MongoDB Atlas Vector Search when available, or a built-in cosine similarity fallback) and by exact keywords (MongoDB text search). The two scores are blended, then re-ranked so the top results don't all say the same thing.
5. **Answer with sources.** The best chunks go to Gemini with strict rules to stay inside the book. The answer cites the chapter and page.

Other details:

- **Study modes:** quick answer, study notes, summary, exam prep with practice questions, and a simpler beginner explanation.
- **Your own key:** students can add their own Gemini API key in their profile. It's stored encrypted with AES-256-GCM. If they don't add one, the server key is used.

The code lives mostly in `backend/src/services/bookRagService.js`, `backend/src/utils/bookRagChunker.js`, `backend/src/services/embeddingService.js` and `backend/src/constants/studyBuddyPrompts.js`.

## Features

- **Accounts:** email and password with email verification, Google sign-in, password reset by email
- **Classrooms:** create or join with a code, real-time chat with typing indicators, read receipts and online status, announcements, shared resources and assignments
- **Library:** upload and share books (stored on AWS S3), automatic cover thumbnails from the first PDF page, reviews, comments and reading lists
- **Exams:** upload past papers and Gemini pulls out the questions, then practice them and track your attempts. You can also build a private question bank and publish it
- **Calendar and events:** a personal calendar plus campus events with comments and reviews
- **Notifications and reports:** in-app notifications, and a way to report content
- **Admin console:** manage users, students, instructors, departments and the library, review reports, and view logs and analytics

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, Vite, React Router, Tailwind CSS, DaisyUI, FullCalendar, Framer Motion |
| Backend | Node.js, Express 5, Socket.IO |
| Auth | Passport.js (local and Google OAuth), express-session, bcrypt |
| Database | MongoDB with Mongoose, Atlas Vector Search |
| AI | Google Gemini (answers, OCR, embeddings, exam extraction) |
| Files | AWS S3, pdf.js, officeparser |
| Email | Nodemailer (Gmail SMTP) |

## Run it locally

You need Node.js 20 or newer and a MongoDB database. To use uploads and Liqu AI you also need an S3 bucket and a Gemini API key.

```bash
git clone https://github.com/Solomon-Awoke/Student-Hub.git
cd Student-Hub

npm install --prefix backend
npm install --prefix frontend

cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Fill in `backend/.env` (see below), then start both servers in two terminals:

```bash
npm run dev:backend   # API and sockets on http://localhost:3000
npm run dev           # React app on http://localhost:5173
```

Or run `npm install` in the root once, then `npm run dev:full` to start both together.

### Environment variables

All values go in `backend/.env`. The full list with comments is in [`backend/.env.example`](backend/.env.example).

| Name | Needed for |
| --- | --- |
| `PORT`, `NODE_ENV` | Server |
| `SESSION_SECRET` | Sessions, and encrypting students' Gemini keys |
| `MONGODB_URL` | Database |
| `FRONTEND_URL` | CORS and links in emails |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` | Google sign-in (optional) |
| `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM` | Verification and reset emails |
| `AWS_REGION`, `AWS_BUCKET_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | File uploads |
| `GEMINI_API_KEY`, `GEMINI_MODEL_ID`, `GEMINI_EMBED_MODEL_ID` | Liqu AI and exam extraction |
| `RAG_VECTOR_INDEX_NAME` | Atlas vector index name for Liqu AI |
| `ADMIN_EMAILS`, `ADMIN_REGISTRATION_SECRET` | Making the first admins |

`frontend/.env` only has `VITE_API_TARGET`, the backend address the dev server forwards API calls to.

## Production build

```bash
npm run build   # installs both apps and builds the frontend
npm start       # starts the backend, which also serves frontend/dist
```

The `Procfile` and `heroku-postbuild` script let it deploy to Heroku as is.

## Project structure

```
backend/src/
  config/        env, database, passport, S3
  controllers/   request handlers
  models/        Mongoose schemas
  routes/        API routes
  services/      business logic, including Liqu AI (bookRagService.js)
  socket/        Socket.IO handlers
  utils/         helpers, including the RAG chunker and key encryption
frontend/src/
  pages/         app screens, including LiquAI.jsx and StudyBuddy.jsx
  pages/admin/   admin console
  components/    shared UI
```

## What I learned

A cool demo and something people trust while studying are two very different things. Citations and staying inside the book mattered more than clever answers. And working in a big shared codebase taught me to respect other people's code.

## License

ISC
