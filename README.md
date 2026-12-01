# Student OS

**One Student. One Dashboard. Everything Organized.**

A responsive academic productivity dashboard built with React, Vite and Firebase.

## Features
- Student dashboard with attendance, assignments and today's schedule
- Subject-wise attendance tracker with percentage calculation
- Assignment creation and completion tracking
- Weekly timetable view
- Firebase Authentication (email/password)
- Cloud Firestore data scoped to each signed-in user
- Responsive layout for desktop and mobile

## Run locally
1. Install Node.js (LTS).
2. Open this folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and add your Firebase web-app configuration.
5. In Firebase Console, enable **Authentication → Email/Password** and create a **Cloud Firestore** database.
6. Deploy the rules in `firestore.rules` using Firebase Console or Firebase CLI.
7. Run `npm run dev` and open the local URL printed by Vite.

## Firebase setup
Create a Firebase project and register a Web App. Copy its config values into `.env`.
Never commit a real service-account key or private credential. The `.env` file is ignored by Git.

## Deploy to Vercel
Import this GitHub repository into Vercel. Use:
- Build command: `npm run build`
- Output directory: `dist`

Add the same `VITE_FIREBASE_*` values in Vercel → Project Settings → Environment Variables, then redeploy.

## Firestore data layout
`users/{uid}/subjects`, `users/{uid}/attendance`, `users/{uid}/assignments`, and `users/{uid}/timetable`.

## Developer
Rishiraj Kumar · B.Tech CSE (AI & ML)
