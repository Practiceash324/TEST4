# Ashish Mishra — Personal Brand Website

A clean, modular, static React + Vite + TypeScript + Tailwind CSS personal brand website designed for **GitHub → Cloudflare Pages** deployment.

## Local Development (VS Code)

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

Type-check:

```bash
npm run lint
```

## Cloudflare Pages Deployment Settings

- **Framework preset:** Vite
- **Build command:** `npm run build`
- **Build output directory:** `dist`
- **SPA routing fallback:** `public/_redirects` is preconfigured (`/* /index.html 200`).

No database, CMS, or backend server is required.

## Editing Content Without Touching Layout Components

All copy, links, media paths, and editable placeholders live in `src/data/`:

- `src/data/site.ts` — Contact email, `mailtoAddress`, social URLs, portrait image path, and brand metadata.
- `src/data/navigation.ts` — Header navigation, Services dropdown, and Footer links.
- `src/data/home.ts` — Homepage sections and Featured Work placeholders.
- `src/data/about.ts` — About Me narrative, NDMIT role, curriculum, practical expertise vs. ongoing learning.
- `src/data/services.ts` — Performance Marketing, Advanced Tracking & Measurement, and Marketing Consultation content.
- `src/data/seminars.ts` — Agra seminar entries (`published`, `title`, `institution`, `media`).
- `src/data/testimonials.ts` — Student experiences (`published`, `showIdentity`, written/screenshot/video slots).
- `src/data/blogs.ts` — Upcoming article drafts and published posts.

## Optional Environment Variables

Copy `.env.example` to `.env` locally (or configure in Cloudflare Pages environment settings):

- `VITE_CONTACT_FORM_ENDPOINT` — Endpoint for live form submissions (e.g., Formspree, Web3Forms, or a Cloudflare Pages Function). When empty, the Contact page validates input honestly and prepares a draft instead of claiming a backend delivered it.
- `VITE_SITE_URL` — Set once your custom domain is connected (e.g., `https://yourdomain.com`). Also update `public/sitemap.xml` and `public/robots.txt` at launch.
