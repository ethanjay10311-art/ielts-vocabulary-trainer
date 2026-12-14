# IELTS Vocabulary Trainer

A lightweight, static IELTS vocabulary study app.

## Current features
- Day-by-day vocabulary sets (40 words per study day)
- Flashcard reveal and self-rating (Known / Review)
- Multiple-choice recall quiz
- Progress saved in the browser with localStorage
- Export progress as JSON or CSV
- Responsive layout for desktop and mobile

## Run locally
Open `index.html` in a browser, or serve this folder with any static web server.

## Project structure
- `index.html` — app interface and client-side logic
- `styles.css` — responsive styling
- `app.js` — study, quiz, progress, and export logic
- `words/day-01.json` — first 40-word set

## Notes
Progress is stored locally in the browser. JSON export is the portable backup. No account or backend is required in this first version.
