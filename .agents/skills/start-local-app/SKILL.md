---
name: start-local-app
description: "Start this Astro portfolio locally for development. Use when the user asks to arrancar, iniciar, levantar or probar the app in local, run npm run dev, or preview the website in a browser."
argument-hint: "Optional host or port"
user-invocable: true
---

# Start Local App

Start the portfolio development server and leave it running while the session is active.

## Procedure

1. Work from the portfolio workspace root.
2. Verify that Node satisfies `package.json` (`node >=22.12.0`). If Node is missing or too old, report the mismatch and stop before changing runtime versions.
3. If `node_modules` is missing, run `npm install`.
4. Start the server in async mode using the local Astro executable so host and port arguments reach Astro:
   - Windows: `& .\node_modules\.bin\astro.cmd dev --host 0.0.0.0`
   - Unix-like: `./node_modules/.bin/astro dev --host 0.0.0.0`
5. Read the startup output and report the local URL. The default is `http://localhost:4321`; if Astro selects another port, use the reported URL.
6. Keep the process running until the user asks to stop it or the task ends.

## Optional Arguments

- A port argument may be forwarded to Astro, for example:
  - Windows: `& .\node_modules\.bin\astro.cmd dev --host 0.0.0.0 --port 4322`
  - Unix-like: `./node_modules/.bin/astro dev --host 0.0.0.0 --port 4322`
- If only a host is requested, use the host with the default port.

## Troubleshooting

- **Port already in use:** let Astro choose the next available port, or restart with an explicitly requested free port.
- **Dependencies missing:** run `npm install` before starting.
- **npm rejects `--host` or other arguments:** invoke the local Astro executable directly as shown above.
- **`npm install` reports up to date but package files are missing:** remove only the failing package directory from `node_modules`, then run `npm install`.
- **A native optional binding is invalid:** remove only its package directory from `node_modules`, then run `npm install --include=optional`.
- **TypeScript or build errors after startup:** run `npm run build` separately and report the exact error.
- **Server process exits:** inspect the startup output and correct the first reported root cause.

## Verification

Use the local URL from Astro output. Before reporting success, confirm the server output is ready and that the process remains active.
