# EduPath 🎓

> **Your gateway to global opportunities** — A platform empowering Uzbek high school students to find extracurricular activities, internships, mentors, and AI-powered guidance for international university applications.

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

**[→ Live demo](https://edupath-two.vercel.app)**

## Contents

- [Why EduPath](#why-edupath)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [User Roles](#user-roles)
- [Getting Started](#getting-started)
- [Scripts](#scripts)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [AI System Prompt](#ai-system-prompt)
- [Business Logic](#business-logic)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Why EduPath

Students applying from Uzbekistan to universities abroad face three recurring problems:

1. **Extracurriculars are hard to find.** Volunteer programs and internships exist, but they are scattered across Telegram channels and word of mouth, with no way to tell which are real.
2. **There is almost no application guidance.** Essays, recommendation letters, and F-1 interviews are unfamiliar territory, and private consultants are out of reach for most families.
3. **Nobody who has done it is reachable.** Students who already got in are the best source of advice, and there is no structured way to reach them.

EduPath puts verified opportunities, affordable mentorship, and AI-assisted application guidance in one place — in Uzbek and English.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 (App Router) + TypeScript |
| UI | shadcn/ui + Tailwind CSS + Radix UI |
| Database | Supabase (PostgreSQL + Auth + Storage) |
| AI | Anthropic Claude API (`claude-sonnet-4-6`) |
| Email | Resend |
| Forms | React Hook Form + Zod |
| Animations | Framer Motion |
| File Uploads | react-dropzone → Supabase Storage |

## Features

- 🤝 **Volunteer Opportunities** — Browse and apply to verified volunteer programs
- 💼 **Internship Programs** — Connect with companies for high school internships
- 👨‍🏫 **Mentor Marketplace** — Book 1-on-1 sessions with university students/alumni
- 🤖 **AI College Advisor** — Streaming AI chat powered by Claude for application guidance
- 🎓 **Scholarship Database** — Curated scholarships for Uzbek students
- 📚 **Video Library** — Lessons on academics, visa, leadership, and more
- 🔔 **Notifications** — Real-time notifications for application updates and bookings
- 🌙 **Dark Mode** — Full theme support

## User Roles

| Role | Capabilities |
|------|-------------|
| `student` | Browse/apply to opportunities, book mentors, use AI assistant |
| `organizer` | Post volunteer opportunities, review applications |
| `company` | Post internship programs, review applications |
| `mentor` | Set availability, accept/decline booking requests |
| `admin` | Review & verify all listings, manage users |

## Getting Started

### Prerequisites

- **Node.js 18.18 or newer** (20 LTS recommended) — required by Next.js 15 and React 19.
  Download from [nodejs.org](https://nodejs.org), or use a version manager:
  [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux), [fnm](https://github.com/Schniz/fnm), or [nvm-windows](https://github.com/coreybutler/nvm-windows).
- A [Supabase](https://supabase.com) project
- An [Anthropic](https://console.anthropic.com) API key
- A [Resend](https://resend.com) account (for emails)

Check your version with `node --version` before starting.

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Variables

Copy `.env.example` to `.env.local` and fill in your credentials:

```bash
cp .env.example .env.local
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
ANTHROPIC_API_KEY=sk-ant-api03-...
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=noreply@edupath.uz
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

| Variable | Where to find it | Notes |
|----------|------------------|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → Project Settings → API | Safe to expose to the browser |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase → Project Settings → API | Safe to expose; RLS policies enforce access |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase → Project Settings → API | **Secret.** Bypasses RLS — server-side only, never prefix with `NEXT_PUBLIC_` |
| `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) → API Keys | **Secret.** Used by the AI advisor route |
| `RESEND_API_KEY` | [resend.com](https://resend.com) → API Keys | **Secret.** Used for application and booking emails |
| `RESEND_FROM_EMAIL` | Your verified Resend domain | Must be a domain verified in Resend, or sends will fail |
| `NEXT_PUBLIC_APP_URL` | — | Used to build links in emails and OAuth callbacks; set to the deployed URL in production |

> `.env.local` is gitignored. Never commit real keys — rotate immediately if one is pushed.

### 3. Database Setup

Run the migration in your Supabase SQL Editor:

```bash
# Copy the contents of supabase/migrations/001_initial.sql
# and run it in your Supabase project → SQL Editor
```

Or use the Supabase CLI:

```bash
npx supabase db push
```

### 4. Supabase Storage

Create a storage bucket named `resumes` with public access for resume uploads.

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) 🚀

## Scripts

| Command | What it does |
|---------|--------------|
| `npm run dev` | Start the dev server with hot reload on port 3000 |
| `npm run build` | Production build — run this before deploying to catch type errors |
| `npm start` | Serve the production build (requires `npm run build` first) |
| `npm run lint` | Run ESLint with the Next.js config |

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── (public)/           # Landing, about
│   ├── auth/               # Login, register, callback
│   ├── dashboard/          # Role-based dashboards
│   ├── volunteer/          # Browse + detail pages
│   ├── internships/        # Browse + detail pages
│   ├── mentors/            # Browse + detail + booking
│   ├── resources/          # Videos + scholarships
│   ├── ai-assistant/       # AI chat page
│   ├── admin/              # Admin panel
│   ├── profile/            # User profile editing
│   └── api/                # API routes (ai, applications, upload)
├── components/
│   ├── ui/                 # shadcn/ui base components
│   ├── shared/             # Custom reusable components
│   │   ├── AIChat          # Streaming AI chat component
│   │   ├── OpportunityCard # Volunteer/internship cards
│   │   ├── MentorCard      # Mentor profile cards
│   │   ├── VideoCard       # Video lesson cards
│   │   ├── ResumeUploader  # Drag & drop PDF upload
│   │   ├── DeadlineCountdown
│   │   ├── ProfileCompletionBar
│   │   ├── ApplicationStatusBadge
│   │   └── VerifiedBadge
│   └── layout/             # Navbar, Footer
├── lib/
│   ├── supabase/           # Browser + server Supabase clients
│   ├── claude.ts           # Anthropic client + system prompt
│   ├── resend.ts           # Email notification helpers
│   └── utils.ts            # Utility functions
├── hooks/
│   └── use-toast.ts        # Toast notification hook
├── types/
│   └── index.ts            # TypeScript interfaces
└── middleware.ts            # Auth session refresh + route protection
```

## Database Schema

Defined in `supabase/migrations/001_initial.sql`:

| Table | Purpose |
|-------|---------|
| `users` | Account record and role (`student`, `organizer`, `company`, `mentor`, `admin`) |
| `student_profiles` | Extended student details: school, grade, interests, resume |
| `volunteer_listings` | Volunteer opportunities posted by organizers |
| `internship_listings` | Internship programs posted by companies |
| `applications` | Student applications to either listing type, with status history |
| `mentor_profiles` | Mentor bio, expertise, rate, and weekly availability |
| `mentor_bookings` | Session requests between students and mentors |
| `video_lessons` | Curated video library entries |
| `scholarships` | Scholarship database entries |
| `notifications` | In-app notifications for application and booking events |

Access is enforced with Supabase Row Level Security, so the anon key is safe
in the browser — add or change policies in the same migration file.

## AI System Prompt

The EduPath AI advisor responds in Uzbek or English based on the student's language:

```
You are EduPath AI — a friendly and knowledgeable advisor for Uzbek high school students 
who want to study abroad or gain extracurricular experience. You help with resume feedback, 
motivation letter writing, university application guidance, skill development advice, and 
matching students to opportunities. Always be encouraging, specific, and practical.
```

## Business Logic

### Application Flow
1. Student applies to listing → organizer notified
2. Organizer reviews (changes status to `under_review`) → student notified by email
3. Organizer approves or rejects → student notified by email

### Verification Flow
1. Organizer/company registers → listings default to `pending` status
2. Admin reviews listing in `/admin` → approves (sets `active + verified`) or rejects
3. Verified listings get a blue checkmark badge

### Mentor Booking Flow
1. Mentor sets weekly availability in their profile
2. Student picks a date/time and submits booking request
3. Booking created with `pending` status → mentor notified
4. Mentor confirms (optionally adds meeting link) → student notified by email

## Deployment

### Vercel (Recommended)

```bash
# Push to GitHub, then deploy via Vercel dashboard
# Set all environment variables in Vercel project settings
```

### Build Locally

```bash
npm run build
npm start
```

## Troubleshooting

**Auth redirects to the wrong URL after login**
`NEXT_PUBLIC_APP_URL` is used to build the OAuth callback. Set it to your
deployed origin in production, and add that origin to Supabase →
Authentication → URL Configuration → Redirect URLs.

**Resume upload fails with a storage error**
The `resumes` bucket does not exist yet, or is private. Create it in
Supabase → Storage and confirm the upload policy allows authenticated users.

**Emails never arrive**
`RESEND_FROM_EMAIL` must use a domain verified in Resend. Unverified domains
are rejected at send time — check the Resend dashboard logs for the reason.

**AI chat returns a 500**
Usually a missing or expired `ANTHROPIC_API_KEY`, or no credit on the
Anthropic account. Check the server logs for the API error body.

**Rows come back empty even though data exists**
Row Level Security is blocking the query. Confirm the signed-in user's role
matches what the policy expects in `supabase/migrations/001_initial.sql`.

## Contributing

Pull requests are welcome. For anything beyond a small fix, open an issue
first so we can agree on the approach before you write code.

1. Fork the repo and branch from `main` — `git checkout -b fix/mentor-booking-timezone`
2. Make your change, then run `npm run lint` and `npm run build`; both must pass
3. Write commit messages in the form `type: summary` — `feat:`, `fix:`, `docs:`,
   `refactor:`, `chore:`
4. Open a pull request describing what changed and how you tested it

Two things to keep in mind:

- **Never commit secrets.** Keys belong in `.env.local`, which is gitignored.
- **Database changes go in a migration**, not applied by hand in the Supabase
  dashboard, so other contributors can reproduce your schema.

Bug reports and feature ideas are just as useful as code — open an issue.

## License

No license file has been added yet, so the default applies: the author retains
all rights, and the code is not licensed for reuse despite the repository being
public. If you would like others to build on EduPath, add a `LICENSE` file —
[choosealicense.com](https://choosealicense.com) is a good starting point.

---

Built with ❤️ for Uzbek students worldwide.
