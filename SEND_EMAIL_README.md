Serverless send-email function (SendPulse SMTP)

Overview
--------
This repository now includes a small serverless API endpoint that sends contact form messages using SendPulse SMTP (via nodemailer).

Files added
- `netlify/functions/send-email.js` — Netlify function (Node) that sends SMTP mail using environment variables.
- `api/send-email.ts` — Vercel-compatible API route (TypeScript) for the same purpose.
- The frontend contact form (`src/components/Contact.tsx`) now POSTs to `/api/send-email` and falls back to `/.netlify/functions/send-email`.

Required environment variables (set securely; do not commit)
- SENDPULSE_SMTP_HOST — SMTP host (e.g. smtp.sendpulse.com)
- SENDPULSE_SMTP_PORT — SMTP port (e.g. 587 or 465)
- SENDPULSE_SMTP_USER — SMTP username
- SENDPULSE_SMTP_PASS — SMTP password
- SENDPULSE_TO — target email that will receive contact form messages
- SENDPULSE_FROM — optional From address (default: SENDPULSE_SMTP_USER)

reCAPTCHA (recommended)
---------------------
To protect the contact form from bots and abuse we support Google reCAPTCHA v3.
- VITE_RECAPTCHA_SITE_KEY — set this for the client (Vite requires VITE_ prefix for envs that reach the browser).
- RECAPTCHA_SECRET — server-side secret used by the functions to validate tokens.

If `RECAPTCHA_SECRET` is set in the server or local .env, the send-email function will require a valid token and reject submissions that fail verification.

Local testing
---------------
1. Install dependencies
   npm ci

2. Create a local `.env` file (do not commit) in the project root and add values from `.env.example` or edit the provided `.env` placeholder file.

  File created for you: `./.env` (located at project root). Edit this file and add your SMTP secrets locally. This project also includes a `.gitignore` entry to prevent committing `.env` files.

3. Locally run a serverless dev environment depending on your platform:

   - Netlify
     npx netlify dev

   - Vercel
     npx vercel dev

If you're only running the Vite app locally, you can use a platform CLI above or run a small proxy. The frontend form will POST to `/api/send-email` and then `/.netlify/functions/send-email` as a fallback.

Security & production notes
--------------------------
- Never store credentials in client-side code. Use env vars and your hosting provider's secret store.
- Use rate limiting / CAPTCHA for public forms to avoid abuse. For production, gate this endpoint or restrict who can call it.
- Monitor sending errors and use proper logging. Avoid logging secrets.

If you'd like, I can: add a simple CAPTCHA step, add serverless functions for other platforms, or wire the function to a queue for improved reliability. Share your SMTP details privately when ready (do not paste credentials in this chat) and set them in your environment; I will help you test securely.
