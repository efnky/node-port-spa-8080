# node-port-spa-8080

A minimal **Vite** static SPA — `vite build` emits `dist/`, served as static
files. There is **no port signal anywhere**: no `app.listen`, no `EXPOSE`, no
`docker-compose.yml`, no `.env`.

## Expected on deploy
**Port inference → `port=8080` via the static-serve default.** Detected as a
static SPA (Vite), the platform serves `dist/` (serve / `next start`-style) and
the default serve port (8080) is used. Should deploy and serve on 8080.

## Run
```bash
npm install
npm run build      # -> dist/
npm run preview
```
