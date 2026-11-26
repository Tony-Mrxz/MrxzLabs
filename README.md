# Mrxz Labs

> We handle the build. You handle the vision.

The official website of **Mrxz Labs** — an adaptive digital creative engineering studio. High-performance marketing site with cinematic WebGL visuals, a client showcase portfolio, and per-project case-study pages.

![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=flat-square&logo=typescript)
![React](https://img.shields.io/badge/React-18-61dafb?style=flat-square&logo=react)
![WebGL](https://img.shields.io/badge/WebGL-ogl-99cc33?style=flat-square)

## Features

- **Cinematic hero** — animated WebGL grain gradient background (custom `Grainient` shader component built with [ogl](https://github.com/oframe/ogl)), flying brand logo, and staged reveal animations
- **Trusted-by bar** — client logo grid with grayscale-to-color hover reveals and glassmorphic tooltips
- **Services & Process** — interactive 6-step "How We Work" timeline with hover-driven progressive fill animations
- **Our Work portfolio** — client showcase cards linking to dedicated case-study pages
- **Static client pages** — each project renders its own page at `/our-work/[client]` via `generateStaticParams`
- **Contact page** — lead form that formats and opens a WhatsApp message
- **Fully responsive** — dedicated breakpoints for tablet and mobile

## Tech Stack

| Layer     | Choice                          |
| --------- | ------------------------------- |
| Framework | Next.js 14 (App Router)         |
| Language  | TypeScript                       |
| Styling   | CSS Modules + custom properties |
| Graphics  | ogl (WebGL)                      |

## Getting Started

```bash
# clone the repo
git clone https://github.com/Tony-Mrxz/MrxzLabs.git
cd MrxzLabs

# install dependencies
npm install

# start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

| Command         | Description                |
| --------------- | -------------------------- |
| `npm run dev`   | Start the dev server       |
| `npm run build` | Production build           |
| `npm start`     | Serve the production build |
| `npm run lint`  | Run ESLint                 |

## Project Structure

```
src/
├── app/
│   ├── page.tsx              # Landing page (hero, services, process, work, about)
│   ├── layout.tsx            # Root layout, fonts, metadata
│   ├── globals.css           # Global styles and design tokens
│   ├── contact/              # Contact page
│   └── our-work/[client]/    # Static client showcase pages
├── components/
│   ├── Grainient.tsx         # WebGL grain gradient background
│   └── Grainient.css
public/
└── logos/                    # Client brand logos
```

## Adding a Client

1. Drop the logo into `public/logos/`
2. Add an entry to the `trustedBy` grid and the `Our Work` array in `src/app/page.tsx`
3. Register the client in `CLIENTS_DATA` and `generateStaticParams` in `src/app/our-work/[client]/page.tsx`

## Clients

HyperVerse Studio · VMun · Indian Red Cross Society · Innerhue · Namaha Academy · JK Atelier

## Deploy

```bash
npm run build
npm start
```

Or push to Vercel for zero-config deployment.

---

© 2026 Mrxz Labs. All rights reserved.
