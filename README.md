<div align="center">

# 🌐 CollabSphere

**An all-in-one learning platform: courses, live video classes and real-time collaboration in one app.**

CollabSphere combines a full Learning Management System with live video conferencing.
Instructors teach live classes with chat, polls, a shared whiteboard and breakout rooms,
then run tests, answer doubts and issue certificates. Students learn, attend and track everything in one place.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Socket.io](https://img.shields.io/badge/Realtime-Socket.io-010101?logo=socketdotio&logoColor=white)
![Stream](https://img.shields.io/badge/Video-GetStream-005FFF)
![Gemini](https://img.shields.io/badge/AI-Gemini-8E75B2?logo=googlegemini&logoColor=white)

</div>

---

## 📑 Table of contents

- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [Environment variables](#-environment-variables)
- [Creating instructor accounts](#-creating-instructor-accounts)
- [API overview](#-api-overview)
- [Real-time events](#-real-time-events)

---

## ✨ Features

### 📚 Learning management
- **Courses and lectures**: instructors create courses with video lectures, thumbnails, pricing and free previews
- **Stripe payments** for paid courses, with automatic enrolment after payment
- **Course player** with lecture-by-lecture progress tracking
- **Certificates**: students generate a certificate when they finish a course, and anyone can verify it through a public link

### 🎥 Live classes
- **HD video classes** powered by the GetStream Video SDK, with screen sharing and recording
- **Waiting room**: students knock to join, and the host admits or rejects them one by one or all at once
- **Live chat** saved to the database; the host can delete messages or turn chat off for students
- **Live polls** that the host creates, students vote on, and results update instantly
- **Collaborative whiteboard** with live drawing, pointer sharing, late-join sync, and host control over who can draw
- **Breakout rooms**: create rooms, assign students manually or automatically, move people between rooms, rename rooms and broadcast messages to every room
- **"Class is live" alerts** sent to students the moment a class starts

### 📊 Attendance and AI summaries
- **Automatic attendance**: join and leave times and minutes attended are recorded for every participant
- **AI class summaries**: class transcripts are summarised with Google Gemini and saved as downloadable PDFs

### 📝 Assessments
- **Question bank** where instructors build reusable questions
- **Tests**: create, publish and unpublish tests per course
- **Online test attempts** with instant results for students
- **Test analytics** for instructors

### 💬 Student support and productivity
- **Doubts**: students ask questions and instructors reply and mark them as resolved
- **AI study assistant**: a chatbot with separate study (student) and teaching (instructor) modes, powered by OpenRouter
- **To-do list** that automatically adds your upcoming classes as tasks
- **Real-time notifications** with a notification bell

### 🔐 Accounts and security
- **JWT authentication** in HTTP-only cookies, with bcrypt-hashed passwords
- **Email verification** and **password reset** by email
- **Invite-only instructor sign-up** using one-time invite links
- **Role-based access**: separate student and instructor areas
- **Light and dark theme**

---

## 🛠 Tech stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 18, Vite, React Router, Tailwind CSS, Lucide icons, React Hot Toast, date-fns |
| **Video** | GetStream Video React SDK (client) and Stream Node SDK (server) |
| **Real-time** | Socket.io |
| **Backend** | Node.js, Express |
| **Database** | MongoDB with Mongoose |
| **Auth** | JSON Web Tokens, bcryptjs |
| **AI** | Google Gemini (class summaries), OpenRouter (chatbot) |
| **Files and PDFs** | Cloudinary, Multer, pdf-lib |
| **Email** | Nodemailer (SMTP) |
| **Payments** | Stripe |

---

## 🏗 Architecture

```mermaid
flowchart LR
    U[Students and instructors] --> C[React client]
    C -->|REST API + JWT cookie| A[Express API]
    C <-->|Socket.io: chat, polls, whiteboard, notifications| A
    C <-->|video and audio| GS[GetStream Video]
    A -->|Stream user token| GS
    A --> DB[(MongoDB)]
    A --> CL[Cloudinary]
    A --> ST[Stripe]
    A --> GM[Gemini: class summaries]
    A --> OR[OpenRouter: AI assistant]
    A --> EM[SMTP email]
```

- **One login for everything.** A user's JWT session also unlocks video: the API creates a GetStream
  token for the logged-in user, so nobody needs a second account to join a class.
- **Socket.io rooms** keep each class separate. There are rooms for the host, each student, chat,
  polls, the whiteboard and every breakout room.
- **Graceful AI fallback.** Without a Gemini key, summaries are still created from the transcript, just in a simpler form.

---

## 📁 Project structure

```
CollabSphere/
├── client/                    # React frontend (Vite)
│   └── src/
│       ├── context/           # AuthContext, ThemeContext
│       ├── components/        # Layout, chat, polls, whiteboard, breakout rooms, notifications
│       └── pages/             # Dashboard, courses, meetings, meeting room, tests, doubts,
│                              # chatbot, attendance, summaries, certificates, to-do, profile
├── server/                    # Express backend
│   ├── controllers/           # Business logic for every feature
│   ├── models/                # Mongoose models (users, courses, meetings, tests, polls, ...)
│   ├── routes/                # REST API routes
│   ├── middlewares/           # JWT authentication
│   ├── utils/                 # Cloudinary, email, PDF, notifications, tokens
│   └── index.js               # Express + Socket.io server
├── public/summaries/          # Generated summary PDFs
└── package.json               # Helper scripts for running both apps
```

---

## 🚀 Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- A MongoDB database, for example [MongoDB Atlas](https://www.mongodb.com/atlas)
- A [GetStream](https://getstream.io/) account (for video)
- A [Cloudinary](https://cloudinary.com/) account
- Optional: [Stripe](https://stripe.com/), a [Gemini API key](https://aistudio.google.com/),
  an [OpenRouter](https://openrouter.ai/) key and SMTP email credentials

### 1. Clone and install

```bash
git clone https://github.com/roshinireddy454/CollabSphere.git
cd CollabSphere
npm run install:all
```

### 2. Configure the backend

Create `server/.env`. See [Environment variables](#-environment-variables) for the full list.

### 3. Run the app

Start the API and the frontend in two terminals:

```bash
npm run dev:server     # API on http://localhost:8080
```

```bash
npm run dev:client     # App on http://localhost:5173
```

Open **http://localhost:5173**. The Vite dev server forwards `/api` and `/summaries` requests to the backend.

---

## 🔐 Environment variables

Create `server/.env`:

```env
PORT=8080
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=a_long_random_string_for_jwt
FRONTEND_URL=http://localhost:5173

# GetStream (video)
STREAM_API_KEY=your_stream_api_key
STREAM_SECRET_KEY=your_stream_secret_key

# Cloudinary
CLOUD_NAME=your_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret

# Email (verification and password reset)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=you@example.com
EMAIL_PASS=your_app_password

# Instructor invites
ADMIN_SECRET=a_long_random_admin_secret

# AI (optional)
GEMINI_API_KEY=
OPENROUTER_API_KEY=

# Stripe (optional)
STRIPE_SECRET_KEY=sk_test_...
WEBHOOK_ENDPOINT_SECRET=whsec_...
```

| Variable | Used for | Required |
| --- | --- | --- |
| `MONGO_URI` | Database connection | ✅ |
| `SECRET_KEY` | Signing JWTs | ✅ |
| `FRONTEND_URL` | CORS, Socket.io and links in emails | ✅ |
| `STREAM_API_KEY`, `STREAM_SECRET_KEY` | Live video classes | ✅ |
| `CLOUD_NAME`, `API_KEY`, `API_SECRET` | Image and video uploads | ✅ |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS` | Verification and password-reset emails | ✅ |
| `ADMIN_SECRET` | Creating instructor invite links | ✅ |
| `GEMINI_API_KEY` | Detailed AI class summaries | Optional |
| `OPENROUTER_API_KEY` | AI study assistant | Optional |
| `STRIPE_SECRET_KEY`, `WEBHOOK_ENDPOINT_SECRET` | Paid courses | Optional |
| `PORT` | API port (default `8080`) | Optional |

> ⚠️ Never commit your `.env` file.

---

## 👩‍🏫 Creating instructor accounts

Anyone can sign up as a student. Instructors join through an invite link:

1. Open **`/admin/invites`** in the app, or call the API with your `ADMIN_SECRET`:

   ```bash
   curl -X POST http://localhost:8080/api/v1/user/admin/invite \
     -H "Content-Type: application/json" \
     -H "x-admin-secret: YOUR_ADMIN_SECRET" \
     -d '{"label":"New teacher","expiryDays":7}'
   ```

2. Send the generated link to the instructor. They sign up on the **`/teacher-signup`** page.

---

## 📡 API overview

All routes are prefixed with `/api/v1` and, except sign-up, login and certificate verification,
require a logged-in user.

| Area | Base path | What it covers |
| --- | --- | --- |
| Users | `/user` | Register, login, logout, email verification, password reset, profile, instructor invites |
| Courses | `/course` | Courses and lectures |
| Progress | `/progress` | Lecture progress and course completion |
| Purchases | `/purchase` | Stripe checkout and webhook |
| Media | `/media` | Video uploads |
| Meetings | `/meeting` | Stream tokens, scheduling, live, upcoming and past classes, recordings, waiting room, attendance |
| Summaries | `/summary` | Generate and list AI class summaries |
| Chat | `/chat` | Chat history, sending and deleting messages, turning chat on or off |
| Polls | `/poll` | Create polls, vote, close polls |
| Whiteboard | `/whiteboard` | Save and load boards, drawing permissions |
| Breakout rooms | `/breakout` | Create, assign, move, start, close and broadcast |
| Question bank | `/question` | Instructor question library |
| Tests | `/test` | Create, publish, attempt, submit, results and analytics |
| Doubts | `/doubt` | Ask, reply and resolve |
| Certificates | `/certificate` | Generate, list and publicly verify |
| Tasks | `/tasks` | To-do list and course task sync |
| Notifications | `/notifications` | In-app notifications |
| Chatbot | `/chatbot` | AI study assistant |

Health check: `GET /health`

---

## ⚡ Real-time events

| Feature | Socket.io events |
| --- | --- |
| Notifications | `join-user-room` |
| Waiting room | `join-host-room`, `join-student-room`, `leave-meeting-rooms` |
| Live class alerts | `class-live`, `class-ended` → `class-live-update` |
| Chat | `join-chat-room`, `chat-send` → `chat-message` |
| Polls | `join-poll-room`, `leave-poll-room` |
| Whiteboard | `wb-join`, `wb-open`, `wb-close`, `wb-draw`, `wb-sync`, `wb-clear`, `wb-pointer`, `wb-permission` |
| Breakout rooms | `join-breakout-room`, `leave-breakout-room`, `breakout-msg` → `breakout-broadcast` |
| Participants | `join-meeting-room`, `leave-meeting-room` → `participant-joined`, `participant-left` |

---

<div align="center">

Made with ❤️ by [@roshinireddy454](https://github.com/roshinireddy454)

</div>
