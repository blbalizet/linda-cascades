# Linda Math Cascades (GitHub Pages)

This repo is a static HTML site meant to be deployed via GitHub Pages.

## What it does
- `index.html` is the Unit 1 hub / progress dashboard.
- Each `concept-*.html` page is an interactive cascade.
- Session results are written to Firebase Realtime Database:
  `students/linda/math/<concept-id>/<session-timestamp>/...`
- When a student completes a concept, EmailJS sends a notification to the configured destination.

## Deploy (GitHub Pages)
1. Create a GitHub repo (suggested): `linda-math-cascades`
2. Upload these files to the repo root.
3. In GitHub: Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / folder: `/ (root)`
4. Your site will be available at:
   `https://<username>.github.io/<repo>/`

## Notes
- Credentials are currently client-side (EmailJS + Firebase URL-only RTDB). Rotate keys when ready.
- If you want a different student/subject, edit the constants near the top of each concept page:
  `STUDENT`, `SUBJECT`, `CASCADE`
