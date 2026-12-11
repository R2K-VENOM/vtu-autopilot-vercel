# VTU Autopilot — Vercel frontend

This repository contains the VTU Autopilot web UI, configured for deployment on Vercel.

## Deployment architecture

- **Vercel** serves the static frontend from `index.html`.
- **Backend** remains the existing Express automation service at `https://vtu-course-automation.onrender.com`.
- Requests under `/api/*` are forwarded to that backend by `vercel.json`.

The automation worker is deliberately not run inside Vercel Functions. It performs multi-minute work and uses a persistent queue and Server-Sent Events; Vercel's serverless request lifecycle is not a suitable replacement for that worker without a separate durable job runner.

## Deploy

1. Import `R2K-VENOM/vtu-autopilot-vercel` into Vercel.
2. Keep the project root at the repository root.
3. Deploy with the default static-site settings (no build command required).
4. Confirm the backend URL in `vercel.json` is reachable and allows requests from the deployed frontend.

## Backend

The backend source files are included in this repository for reference and self-hosting:
- `server.js`
- `automation.js`
- `lib/redis.js`
- `index.js`

To run the backend yourself, configure the variables in `.env.example`, install dependencies with `npm install`, and run `npm run serve` (add the original Express project's dependencies and scripts if self-hosting).

## Important

This is a Vercel-hosted frontend with an external backend, **not a fully serverless Vercel conversion**. The original queue, SSE progress stream, and long-running automation remain on the backend host. Never enter VTU credentials on a deployment whose backend you do not trust.
