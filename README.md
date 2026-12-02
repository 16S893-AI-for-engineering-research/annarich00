# Anna Ford-Richards Portfolio Site

Static Astro site for the **Agents in a Rendezvous** research project.

## Actual project stored in separate github portfolio below

https://github.com/annarich00/trajectory-copilot.git

Refer to this project site for the operational AI framework and the final project I worked towards throughout the semester. This github has a helpful site that walks through 4 different demos of how the agentic framework flows in creating an operational response for a space operator presented with a rendezvous situation.

## Live URL
https://16s893-ai-for-engineering-research.github.io/annarich00/

## Walkthrough URL

Use the following URLs to see the walkthrough outcomes from a project assignment.
- https://16S893-AI-for-engineering-research.github.io/annarich00/walkthrough-tjc-16/
- https://16S893-AI-for-engineering-research.github.io/annarich00/walkthrough-tjc-16-pi-demo/

## Local development
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the dev server:
   ```bash
   npm run dev
   ```
3. Build for production:
   ```bash
   npm run build
   ```

## Editing content
- Update page content in `src/pages/`
- Shared layout and navigation live in `src/layouts/` and `src/components/`
- Base-path handling for GitHub Pages lives in `src/lib/paths.ts`
- Source-of-truth content notes live in `docs/content-reference.md`

## Photos
Place personal photos in `public/images/` and reference them with `/annarich00/images/<file>` in production or use `resolvePath()` for internal assets.

## Deployment
Push to `main` and GitHub Actions will build and deploy to GitHub Pages.
