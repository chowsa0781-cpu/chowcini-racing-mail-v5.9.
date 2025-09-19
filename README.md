# Chowcini Racing Mail — v5.9

Full working prototype (Express + SQLite) including PayPal sandbox stubs and SendGrid stub.

**Suggested GitHub repo name:** `chowcini-racing-mail-v5.9`

## Quick start (local)
```bash
git clone <repo-url>
cd chowcini-racing-mail-v5.9
cp .env.example .env      # edit values (PAYPAL, SENDGRID) as required
npm install
npm run migrate
npm run seed
npm start
# open http://localhost:3000
```

## Deploy to Render
- Create new Web Service on Render, connect your GitHub repo.
- Build Command: `bash .render-build.sh`
- Start Command: `npm start`
- Set environment variables in Render as per `.env.example` (replace placeholders).

Notes:
- Node engine is locked to 18.x to avoid native build issues.
- PayPal and SendGrid stubs use dummy values in `.env.example`. Replace with real credentials for production workflows.
