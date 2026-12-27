# Portfolio

Personal portfolio site built with **Spec Driven Development (SDD)**: write the spec, plan, and tasks first; then implement in code.

## Structure

```
portfolio/
├── constitution/            ← stable rules (mission, tech stack, roadmap)
├── features/                ← one folder per feature (spec, plan, tasks)
├── src/                     ← Astro app (components, layouts, pages)
├── public/                  ← static assets
├── astro.config.mjs
└── package.json
```

## Quick start

```sh
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321).

| Command | Action |
|---------|--------|
| `npm run dev` | Start local dev server |
| `npm run build` | Build for production → `./dist/` |
| `npm run preview` | Preview production build locally |

## Troubleshooting dependency files

If `npm install` says everything is up to date but a build fails because a package file is missing or a native binding is invalid:

1. Remove only the failing package directory from `node_modules`.
2. Reinstall dependencies:
   - For missing package files such as `shiki/dist/index.mjs`: `npm install`.
   - For a missing or invalid optional native package such as `@rolldown/binding-win32-x64-msvc`: `npm install --include=optional`.
3. Run `npm run build` again.

## Deployment

The Astro adapter is selected for the deployment platform automatically:

- **Vercel:** Uses `@astrojs/vercel` when Vercel sets the `VERCEL` environment variable.
- **Render:** Uses the standalone Node adapter configured in `render.yaml`.

On Vercel, use the Astro framework preset, `npm run build` as the build command, and `dist` as the output directory.

## Flow for a new feature

1. Create `features/NNN-feature-name/` with the next number from `constitution/roadmap.md`.
2. Write `spec.md` — what it does and acceptance criteria.
3. Write `plan.md` — technical approach (respect `constitution/tech-stack.md`).
4. Break down work in `tasks.md`.
5. Implement in `src/` and validate against the spec.
6. Move the feature to "Done" in `constitution/roadmap.md`.

> If a feature clashes with `constitution/mission.md` or `tech-stack.md`, reconsider the feature — not the constitution.
