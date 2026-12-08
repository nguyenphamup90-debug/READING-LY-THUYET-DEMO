# IELTS Reading Lesson Kit

Static site, no build step.

- `/` landing page
- `/lesson` interactive sample lesson (B1, True/False/Not Given)
- `/topics` topic bank (180 main topics, 900 sub-topics) and the full lesson prompt
- `/files/*` prompt, topic list, JSON and brand CSS for download

## Deploy on Vercel
Option A (CLI): `npx vercel --prod` inside this folder.
Option B (Git): push this folder to a GitHub repo, then on vercel.com choose Add New → Project → Import the repo. Framework preset: Other. No build command, output directory: `./`.
