# Jobbed 🎀

**A private place to track the jobs you've applied for, with AI-drafted recruiter follow-ups.**

Jobbed keeps each application in one place: the role, the status, the resume you sent and the notes you'll want before an interview. When you haven't heard back, it can draft a follow-up email from your resume and the job description for you to review and send yourself.

I designed and built it on my own as a personal project.

<img width="943" height="469" alt="Home dashboard with application totals and a status chart" src="https://github.com/user-attachments/assets/6953faa8-2aa5-4c45-9b8e-3b945ba27800" />

*Screenshots use sample data.*

## ✨ Features

- **Dashboard:** application totals and a status chart covering applied, interview, offer, rejected and withdrawn
- **Applications table:** search, filter, edit and change an application's status in place
- **Resume and cover letter storage:** attach the exact files you sent, as PDF, DOC or DOCX
- **Recruiter drafts:** generate a short follow-up email, edit it, and keep a dated history of saved drafts
- **Profile:** name, major and a photo you can drag and zoom to crop

<img width="746" height="160" alt="Application details page with the recruiter message draft tool" src="https://github.com/user-attachments/assets/053146bb-19fc-4e80-b971-758e2ad3f2ce" />

## 🏗️ How it works

```mermaid
flowchart LR
    Browser["Browser<br/>vanilla JS, MVC"] -->|"sign-in, records, files"| Supabase["Supabase<br/>Auth, Postgres, Storage"]
    Browser -->|request a draft| Server["Local Node.js server"]
    Server -->|"check session, fetch resume"| Supabase
    Server -->|"extracted text and job details"| Groq["Groq LLM API"]
```

1. The browser talks to Supabase directly for sign-in, records and files. Row-level security decides what each user can see.
2. When you ask for a draft, the local server checks your session, downloads your resume from private storage and extracts its text.
3. The server sends the text and job details to Groq and returns a draft for you to edit. Nothing is sent to a recruiter automatically.

## 🔐 Security and privacy

- **Per-user data:** row-level security covers every table, and storage policies limit each user to their own folder.
- **Keys stay on the server:** the Groq key never reaches the browser, and the server rejects Supabase service-role and secret keys.
- **Prompt injection:** the prompt tells the model to treat resume and job text as untrusted material, not instructions, and not to invent qualifications.
- **Input limits:** the server validates file types, file ownership, text lengths and request sizes.
- **Safe rendering:** user-entered text is escaped before it is displayed.
- **Local only:** the server listens on `127.0.0.1`, so other devices can't reach it.

## 🛠️ Built with

| Area | Technologies |
| --- | --- |
| **Frontend** | Vanilla JavaScript (MVC), HTML, CSS |
| **Server** | Node.js built-in HTTP server, with no web framework |
| **Data** | Supabase Auth, Postgres with row-level security, private Storage |
| **AI** | Groq API |
| **Documents** | `pdfjs-dist`, `mammoth`, `word-extractor` |
| **Tests** | Node.js test runner |

## 🚀 Run it yourself

You need [Node.js](https://nodejs.org/) 22.3 or newer and a free [Supabase](https://supabase.com/) project.

1. Clone the repo and install the dependencies:

   ```bash
   git clone https://github.com/Anshi2208/Jobbed.git
   cd Jobbed
   npm install
   ```

2. In the Supabase SQL Editor, run [`database/supabase-schema.sql`](database/supabase-schema.sql). Use a new project, because the script removes any older table named `applied_jobs`.
3. Copy `.env.example` to `.env`, then add your Supabase project URL and publishable key. Never use a service-role or secret key.
4. Optional: add a [Groq](https://console.groq.com/) API key to turn on recruiter drafts.
5. Start the server, then open <http://127.0.0.1:3000>:

   ```bash
   node server/server.js
   ```

   On Windows, you can double-click `start-jobbed.bat` instead.

If email confirmation is on in Supabase, add `http://127.0.0.1:3000` to the allowed redirect URLs.

### Run the tests

```bash
npm test
```

The tests cover the recruiter draft service, including unreadable resumes and errors from Groq.

## 🗂️ Project layout

```text
database/          Schema, row-level security and storage policies
public/            Browser app
  js/controllers/
  js/models/
  js/views/
server/            Local server
  controllers/     API routes
  models/          Supabase configuration
  services/        Document reading and draft generation
tests/             Recruiter draft tests
```

## 📜 License

[MIT](LICENSE)
