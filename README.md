# Agro Tech Fertilizer Website

A responsive company website for Agro Tech Fertilizer, built with React, TypeScript, and Vite. It introduces the company and its sunflower-based fertilizer range, with separate pages for product information, production, benefits, usage guidance, sustainability, a gallery, blog topics, and contact details.

## Requirements

- Node.js with npm

## Getting started

Install the dependencies and start the development server:

```bash
npm install
npm run dev
```

Open the local address printed by Vite, usually `http://localhost:5173/`.

## Pages

The site uses hash-based navigation, so each page works without additional server routing configuration:

- Home: `/#/home`
- About Us: `/#/about`
- Our Products: `/#/products`
- Production Process: `/#/process`
- Benefits: `/#/benefits`
- How to Use: `/#/how-to-use`
- Sustainability: `/#/sustainability`
- Gallery: `/#/gallery`
- Blog: `/#/blog`
- Contact & Order: `/#/contact`

## Production build

Create an optimized build in `dist/`:

```bash
npm run build
```

Preview the build locally with:

```bash
npm run preview
```

## Project structure

- `src/App.tsx` — page content and navigation
- `src/styles.css` — site styling and responsive layouts
- `src/main.tsx` — React application entry point
- `public/agro-tech-logo.png` — company logo and browser icon

The site loads its display fonts from Google Fonts and its agricultural photography from Unsplash.

## Contact

- Phone / WhatsApp: +256 787 880970
- Email: info@agrotechfertilizer.com
