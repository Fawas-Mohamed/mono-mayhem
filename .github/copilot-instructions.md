# GitHub Copilot Workspace Instructions for Mona Mayhem

## Project Overview
Mona Mayhem is a retro arcade-themed web app built with [Astro](https://astro.build/) v5. It compares GitHub contribution graphs of two users in a "battle arena" style. The project is designed for a workshop to teach GitHub Copilot features in VS Code and CLI.

## Build & Development Commands
- **Install dependencies:**
  ```sh
  npm install
  ```
- **Start development server:**
  ```sh
  npm run dev
  ```
- **Build for production:**
  ```sh
  npm run build
  ```
- **Preview production build:**
  ```sh
  npm run preview
  ```

## Astro Best Practices
- Use [Astro Islands](https://docs.astro.build/en/core-concepts/islands/) for interactive UI components.
- Keep API routes in `src/pages/api/` and page routes in `src/pages/`.
- Use TypeScript for type safety (see `tsconfig.json`).
- Store static assets in `public/`.
- Configure project-wide settings in `astro.config.mjs`.
- Prefer [Astro integrations](https://docs.astro.build/en/guides/integrations-guide/) for adapters and enhancements.
- Use environment variables for secrets (never commit them).

## Key Files & Structure
- `src/pages/` — Astro pages and API endpoints
- `public/` — Static assets (e.g., favicon, images)
- `astro.config.mjs` — Astro configuration
- `tsconfig.json` — TypeScript configuration
- `package.json` — Scripts and dependencies

## Troubleshooting
- If you see errors on startup, ensure Node.js and dependencies are up to date.
- For Astro-specific issues, consult the [Astro docs](https://docs.astro.build/).

## Links
- [Astro Documentation](https://docs.astro.build/)
- [GitHub Copilot Documentation](https://docs.github.com/copilot)
- [Workshop Guide](../workshop/00-overview.md)

---

**Tip:** For workshop steps, follow the `workshop/` markdown files. These instructions focus on project setup and best practices, not the workshop content itself.
