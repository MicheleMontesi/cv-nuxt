# cv-nuxt

Personal curriculum site for Michele Montesi, built with **Nuxt 3** and **Vue 3**.  
It renders a single-page résumé (skills, experience, education) with Bootstrap styling, Font Awesome icons, and AOS-powered animations. The contact form section was intentionally removed to keep the profile static.

## Tech Stack

- Nuxt 3 (Vue 3 + Vite)
- TypeScript single-file components (`app/app.vue`)
- Bootstrap 5 utilities with custom CSS (`public/css/main.css`, `public/css/print.css`)
- Animate On Scroll (AOS) for timeline/skill animations

## Getting Started

Install dependencies and launch the dev server:

```bash
npm install
npm run dev
```

Visit http://localhost:3000 to view the CV. AOS animations are initialized on mount, so make sure JavaScript is enabled when testing.

## Building for Production

```bash
npm run build
npm run preview  # optional: serve the production bundle locally
```

The static assets (CSS, fonts, images, resume PDF) are under `public/`. Deploy the `.output/public` directory to any static host or run with a Node adapter as needed.

## Structure Highlights

- `app/app.vue` – Entire layout, profile data, skill/experience lists, and `<useHead>` SEO metadata.
- `public/css/main.css` – Theme variables, timeline styles, responsive tweaks.
- `public/images/` – Avatar plus any additional imagery referenced in the template.
- `nuxt.config.ts` – Standard Nuxt configuration; adjust here for modules or runtime tweaks.

## Customizing

Edit the `profile`, `skillCategories`, `experiences`, and `education` objects in `app/app.vue` to update content. Assets referenced (resume PDF, avatar, favicon) live in `public/` so you can replace them without code changes. Add more sections by extending the template and reusing Bootstrap rows/columns.
