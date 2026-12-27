# Dastoor — Constitution Study Hub

A responsive, open-access learning app for Pakistan Constitution exam preparation. No account, authentication, backend database, or personal progress profile is required.

## Features in this starter build
- Responsive desktop sidebar and mobile bottom navigation
- Articles 1–40 library with search, topic filters, keywords and exam examples
- Browser-local bookmarks
- Amendments 1–27 timeline, with lapsed proposals clearly labelled
- Scenario lab with likely articles, model analysis and answer outlines
- Interactive multiple-choice practice quiz
- 7-step long-answer builder and submission checklist
- Keyword-based Article Finder
- Light/dark theme toggle

## Run locally
Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Deploy
Import this folder into a new GitHub repository, then import that repository into Vercel. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.

## Notes
- Bookmarks and theme preference are stored only in the current browser via localStorage; they do not sync between devices.
- Article Finder is a local keyword-matching study aid, not an AI legal adviser.
- The legal summaries are educational notes. Before an examination, cross-check exact wording and current amendments against the latest official Constitution of Pakistan and your instructor's material.
- Amendment bills 9, 11 and 15 are marked as not enacted.
