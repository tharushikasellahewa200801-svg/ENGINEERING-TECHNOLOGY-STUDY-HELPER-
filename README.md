# ET Study Space — A/L Engineering Technology

A React + Vite starter application for a Sinhala-first Sri Lankan A/L Engineering Technology study helper.

## Requirements
- Node.js 18+ (prefer current LTS)
- npm

## Run locally
1. Extract the ZIP.
2. Open a terminal in the extracted `al_et_study_helper` folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Build for deployment

```bash
npm run build
npm run preview
```

The production files are generated in `dist/`. Deploy that folder to a static hosting provider.

## Included working features
- Sinhala-first responsive interface with pastel pink theme
- Light/dark mode
- Grade filter and lesson search
- Sample lesson library with lesson detail view
- Lesson completion tracking
- Bookmarks
- MCQ practice with instant feedback and explanations
- Personal notes (create/delete)
- Study task planner (create/complete/delete)
- Formula reference section
- Sinhala-English technical dictionary
- Local JSON data backup
- Local persistence using browser LocalStorage

## Important educational/content limitations
This is a functional starter application, not a complete or officially verified A/L ET syllabus resource. The included lessons, questions, and formulas are sample starter content. Verify all topics, formulas, answers, past papers, and marking schemes against current official Sri Lankan NIE and Department of Examinations materials before using them for exam preparation.

The Past Papers page is intentionally a source-ready placeholder; no fabricated official papers or marking schemes are included.

## Where to edit content
- `src/data.js`: add/edit lessons, MCQs, and technical dictionary terms.
- `src/App.jsx`: page logic and features.
- `src/styles.css`: visual design and responsive styling.

## Storage
Personal notes, study tasks, lesson progress, bookmarks, and quiz attempts are stored in the current browser on the current device. Clearing browser site data may erase them. Use **දත්ත Backup කරගන්න** regularly to download a JSON backup.

## AI tutor / accounts / cloud sync
These are not connected in this starter build. A real AI tutor requires a secure backend and an AI API integration; never place secret API keys in frontend code. Student accounts, cloud synchronization, admin roles, PDF generation, and offline PWA support are further development stages.
