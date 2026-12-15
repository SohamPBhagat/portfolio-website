# Soham Bhagat - Portfolio Website

Personal portfolio website for Soham Prashant Bhagat, a B.Sc. Data Science student at Savitribai Phule Pune University (SPPU).

**Live site:** https://portfolio-website-zen-tech6.vercel.app

## About

This is the frontend for my personal portfolio. It includes an animated intro and hero, an about section, skills, projects, services, and a video showcase. Portfolio content is driven by `src/data/portfolioData.ts`, so the text and project links can be updated without touching the layout components.

## Tech stack

- Next.js 16 (App Router) and React 19
- TypeScript
- Tailwind CSS 4
- Framer Motion for animation
- Lucide icons and canvas-confetti

## Run locally

```bash
npm install
npm run dev
```

The development server runs on port 3030, so open http://localhost:3030 after starting it.

## Build

```bash
npm run build
npm run start
```

## Project structure

- `src/app/` - App Router pages, layout, and global styles
- `src/components/` - Hero, about, skills, projects, services, and showcase sections
- `src/data/portfolioData.ts` - Portfolio content data
- `public/` - Static assets

## License

MIT
