# raabay

Repository for **raabay**.

## Main directories

- `client` — frontend.
- `server` — backend.
- `next-app` — Next.js app.
- `python` — Python tools.

## Scripts

- `npm run build`: `npm --prefix server install && npm --prefix client install --include=dev && npm --prefix client run build`
- `npm run start`: `npm --prefix server start`
- `npm run dev`: `npm-run-all --parallel dev:server dev:client`
- `npm run dev:server`: `cd server && npm run dev`
- `npm run dev:client`: `cd client && npm run dev`
