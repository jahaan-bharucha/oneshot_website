# OneShot Athlete Website

Source code for [oneshotathlete.com](https://oneshotathlete.com) — a React + Vite application originally built with Hostinger Horizons.

## Structure

- `apps/web/` — Main Vite + React frontend
  - `src/pages/HomePage.jsx` — Main landing page (new UI)
  - `src/pages/LegalPage.jsx` — Privacy & Terms pages
  - `src/components/WaitlistModal.jsx` — Waitlist modal
  - `src/App.jsx` — Routing

## Important notes about Hostinger Horizons

- This repository contains an **export** of the Horizons project.
- You **cannot** re-import this code back into the Horizons editor.
- To update the live Horizons site you must either:
  1. Manually paste changes into the Code tab inside Horizons, or
  2. Deploy a built static version outside Horizons (new website type).

## Local development

```bash
cd apps/web
npm install
npm run dev
```

## Production build

```bash
cd apps/web
npm run build
# Output is in ../../dist/apps/web
```

## License

Private — OneShot Athlete
