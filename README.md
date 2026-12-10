# LCPE Quest — Revision & Arcade Hub

Playable Leaving Certificate Physical Education (LCPE) revision and arcade hub built with React, TypeScript, Tailwind CSS, and Vite. All study notes, flashcards, mnemonics, exam Q&As, and in-game questions run fully client-side with progress saved in `localStorage`.

## Hosting on GitHub Pages

1. Create a new repository on GitHub and push this project to the `main` (or `master`) branch.
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The included workflow (`.github/workflows/deploy.yml`) will automatically type-check, build `dist/`, and publish your site to `https://<your-username>.github.io/<repo-name>/`.

## Local Development

```bash
npm install
npm run dev
```

To create a production static build locally:

```bash
npm run lint
npm run build
npm run preview
```
