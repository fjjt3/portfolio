# 006 · Featured Projects Section — Plan

## Approach

Add a static, curated Projects section to the existing Astro page. Keep project
data in the repository and reuse the current typed locale structure so the section
can be translated in the same way as the CV. Use the existing visual tokens and
component patterns rather than introducing a component library or runtime API.

The Projects navigation item will become an in-page anchor to the new section.
Each project will be represented by a lightweight card with a live link and a
source link. The implementation should remain server-rendered and fast.

## Implementation

1. Define the Projects section content in the typed locale data for English,
   Spanish, German, French, and Russian.
2. Add a reusable Astro project-card component with project name, description,
   technologies, live link, and source link.
3. Add the Projects section to the main page in the intended reading order.
4. Change the Projects navbar item from the external GitHub URL to the section
   anchor, while preserving the existing external GitHub link in the CV actions.
5. Apply the current ink-black, zinc, indigo, terminal typography, borders,
   spacing, and focus styles to the section and cards.
6. Add accessible link names and `target="_blank"` / `rel="noopener noreferrer"`
   behavior for live and source links.
7. Verify all five locales, mobile and desktop layouts, keyboard navigation,
   anchor scrolling, external links, and the production build.

## Data and Content Decisions

- **Static project data** — The three projects are curated and stable, so a local
  typed data source is simpler and faster than a runtime request.
- **Three cards in a fixed order** — Portfolio, Finca La Carla, and RusVoice match
  the requested sequence and make the section predictable.
- **Two explicit actions per card** — A live link demonstrates the deployed result;
  a source link lets visitors inspect the implementation.
- **English fallback** — Follow the existing locale behavior so incomplete
  translations never produce blank project content.

## Design Decisions

- **Reuse the current visual system** — Keep the same ink-black canvas, zinc
  neutrals, indigo signal, Newsreader/Inter/IBM Plex Mono hierarchy, squared
  controls, hairline borders, and restrained terminal cues.
- **Cards, not a new page** — The Projects section should be immediately visible
  from the navbar and remain within the single-page portfolio.
- **Information-first cards** — Project name and description lead; technologies
  and actions remain compact and easy to scan.
- **No decorative screenshots** — The project descriptions and links are sufficient
  for this feature, and adding images would increase scope and asset maintenance.

## Risks

- **The Projects link may conflict with existing navbar state** — Verify that the
  anchor is handled consistently with the current active-link behavior.
- **Long translated descriptions can alter card height** — Use a responsive grid
  and natural wrapping; verify all five locales at mobile and desktop widths.
- **External Render applications may be asleep or unavailable** — The links should
  still be present and valid; availability is not controlled by this portfolio.
