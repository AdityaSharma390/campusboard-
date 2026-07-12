# CampusBoard

A React + Vite + Supabase based Campus Notice Board application.

This project demonstrates:

- User Authentication
- Profile Management
- Notice Board CRUD Operations
- Realtime Notice Updates
- Notifications
- Supabase Database Integration
- Supabase Storage

---

# Prerequisites

Before running this project, make sure you have:

- Node.js (v18 or later recommended)
- npm
- Git
- A Supabase Account

---

# Installation

## Clone the Repository

```bash
git clone https://github.com/AdityaSharma390/campusboard-.git
cd campusboard-
```

## Install Dependencies

```bash
npm install
```

---

# Supabase Setup

## Step 1 - Create a Supabase Project

1. Go to https://supabase.com
2. Sign in.
3. Click **New Project**.
4. Choose your organization.
5. Enter a project name.
6. Set a database password.
7. Choose a region.
8. Wait for the project to finish provisioning.

---

## Step 2 - Get API Credentials

Open your Supabase project.

Copy:

- Project URL
- Publishable Key

> **Note:** Older tutorials may call this the **Anon Key**. In the current Supabase UI, use the **Publishable Key**.

---

## Step 3 - Create the Environment File

Create a file named:

```
.env
```

inside the project root (same folder as `package.json`).

Add:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_publishable_key
```

Example:

```env
VITE_SUPABASE_URL=https://xxxxxxxxxxxxxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=sb_publishable_xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Restart the development server after creating the `.env` file.

---

# Database Setup

1. Open Supabase.
2. Go to **SQL Editor**.
3. Click **New Query**.
4. Paste the SQL schema provided with this project.
5. Click **Run**.

After running successfully, the following tables should exist:

- profiles
- notices
- notifications

---

# Storage Setup (Optional)

If avatar uploads are enabled:

1. Open **Storage**.
2. Create a bucket named:

```
avatars
```

3. Make it **Public**.
4. Apply the appropriate Storage Policies.

---

# Run the Project

```bash
npm run dev
```

Visit:

```
http://localhost:5173
```

---

# Features

- User Registration & Login
- Secure Authentication
- Create & Delete Notices
- User Profile Management
- Avatar Upload
- Realtime Notice Updates
- Notification System

---

# Project Structure

```
src
│
├── components
│   ├── AvatarUpload.jsx
│   ├── Navbar.jsx
│   ├── NoticeCard.jsx
│   ├── NoticeForm.jsx
│   └── NotificationBell.jsx
│
├── context
│   └── AuthContext.jsx
│
├── hooks
│   ├── useNotices.js
│   ├── useNotifications.js
│   └── useRealtimeNotices.js
│
├── pages
│   ├── Dashboard.jsx
│   ├── Login.jsx
│   ├── Profile.jsx
│   └── Signup.jsx
│
├── utils
│
├── supabaseClient.js
│
└── App.jsx
```

---

# Troubleshooting

## White Screen

If you see:

```
supabaseUrl is required
```

Verify that:

- `.env` exists in the project root.
- `VITE_SUPABASE_URL` is correct.
- `VITE_SUPABASE_ANON_KEY` contains your Publishable Key.

Restart the development server afterward.

---

## npm ERR! Could not read package.json

Make sure you're inside the project directory:

```bash
cd campusboard-
npm install
```

---

## 404 Error When Posting Notices

This usually means the database tables haven't been created.

Run the SQL script in the Supabase SQL Editor and ensure the following tables exist:

- profiles
- notices
- notifications

---

## Notices Not Appearing

Open Developer Tools (**F12 → Network**) and inspect requests to:

```
/rest/v1/notices
```

If the response is:

```
201 Created
```

then the notice was inserted successfully.

If notices still don't appear, verify:

- Database tables exist.
- SQL script executed successfully.
- Realtime is enabled (if used).
- No browser console errors.

---

## Authentication Issues

Verify that:

- Your `.env` file contains the correct Project URL.
- The Publishable Key is correct.
- Supabase Authentication is enabled.
- You restarted the development server after editing `.env`.

---

# Technologies Used

- React
- Vite
- Supabase
- JavaScript
- CSS

---

# Repository

GitHub Repository:

https://github.com/AdityaSharma390/campusboard-

---

# Important

This repository **does not include** the `.env` file.

Each developer should:

- Create their own Supabase project.
- Use their own Project URL.
- Use their own Publishable Key.
- Never commit the `.env` file to GitHub.

---

# License

This project is intended for educational purposes.


Deployed link 
https://campusboard-29i0fgbjh-aditya-sharmas-projects-db708021.vercel.app/login
