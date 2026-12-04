# TechPulse DZ

A bilingual (English / Arabic) editorial journal for Algerian university technology, research, student clubs, seminars, and hackathons.

## Run locally in VS Code

1. Install **Node.js (LTS)** on your computer: https://nodejs.org/
2. Extract this project ZIP.
3. Open the extracted `techpulse-dz` folder in VS Code.
4. Open **Terminal → New Terminal**.
5. Run:

   ```bash
   npm install
   npm run dev
   ```

6. Open the local address printed by Vite (usually `http://localhost:5173`).

To create a production build:

```bash
npm run build
```

## Upload to GitHub

1. Create a new repository on GitHub, for example `techpulse-dz`.
2. In VS Code, open the project folder and open the terminal.
3. Run these commands (replace the URL with your own repository URL):

   ```bash
   git init
   git add .
   git commit -m "Initial TechPulse DZ website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/techpulse-dz.git
   git push -u origin main
   ```

You can also upload the extracted folder using GitHub's **Add file → Upload files** option.

## Design update

- Refined the visual identity with a deep navy / electric-blue editorial palette, restrained glow effects, glass-like surfaces, and more formal typography.
- Added atmospheric technology imagery to the homepage hero and lead story using remote Unsplash image URLs; an internet connection is needed for these images and Google Fonts.
- The site includes four main sections: Dispatches (home), AI & Compute, University Clubs, and Seminars & Hackathons.
- English is the default language; use the EN / عربي control to switch to Arabic.

## Notes

- This is a React + Vite project styled with Tailwind CSS.
- The current content is sample editorial content included in the supplied source.
- Publishing, comments, saved articles, and event registrations currently use in-memory React state. They reset when the page is refreshed; a backend/database is needed for permanent shared data.
