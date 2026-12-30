# 006 · Featured Projects Section

**Status:** done

## What it does

Replaces the current Projects navigation link's external GitHub redirect with an
in-page Projects section. The section presents three featured projects as cards:
Portfolio, Finca La Carla, and RusVoice. Each card includes a short description,
the main technologies, and two links: one to the deployed Render application and
one to the GitHub repository.

## Why

The Projects navigation item should help recruiters and developers inspect the
work immediately instead of sending them to a general GitHub profile. A curated
section gives each project enough context to understand its purpose and stack,
while retaining direct access to the live application and source code.

## Featured projects

### Portfolio

Personal portfolio built with Astro and Spec Driven Development. It presents the
CV, translated content, a retro-terminal visual identity, and links to featured
work.

- Live: https://portfolio-uynb.onrender.com
- Live (Vercel): https://portfolio-smoky-alpha-g6p04lx3wn.vercel.app/
- Source: https://github.com/fjjt3/portfolio/tree/main
- Main technologies: Astro, TypeScript, Tailwind CSS, Markdown

### Finca La Carla

Full-stack reservation system for a small hotel in Antequera, Málaga. It manages
reservations through a Spring Boot REST API and an Angular web interface, with
business rules for dates, room availability, and cancellations.

- Live: https://finca-la-carla-frontend.onrender.com
- Source: https://github.com/fjjt3/FincaLaCarlaHotel/tree/main
- Main technologies: Java 21, Spring Boot 3.2, JPA, H2, Angular 19, Bootstrap 5

### RusVoice

Russian-language learning app that converts textbook excerpts into native-sounding
Russian speech. It uses a FastAPI backend and Microsoft neural voices through
`edge-tts`, with stateless, in-memory MP3 streaming.

- Live: https://rusvoice.onrender.com
- Source: https://github.com/fjjt3/rusvoice/tree/master
- Main technologies: Python, FastAPI, edge-tts, Docker

## Acceptance Criteria

- [x] Clicking the Projects navigation item scrolls to an in-page Projects section
  instead of opening the GitHub profile.
- [x] The Projects section shows exactly three cards in this order: Portfolio,
  Finca La Carla, and RusVoice.
- [x] Each card includes its project name, short description, main technologies,
  live application link, and GitHub source link.
- [x] Each live and source link opens in a new tab with safe external-link behavior.
- [x] The section uses the existing ink-black, zinc, and indigo visual system,
  including the terminal/monospace cues established by the current design.
- [x] Cards remain readable and usable at mobile and desktop widths without
  horizontal overflow.
- [x] Projects content is available in every supported locale, with English as the
  fallback for missing content.
- [x] Keyboard focus remains visible, and card links have clear accessible names.
- [x] The existing CV, language selector, navbar behavior, and social links remain
  intact.
- [x] `npm run build` succeeds.

## Out of Scope

- Fetching project data from a runtime service.
- Adding project filtering, search, sorting, pagination, or project detail pages.
- Changing the deployed applications or repository contents.
- Adding a project image or screenshot asset.
- Replacing the existing GitHub and LinkedIn links elsewhere on the page.
