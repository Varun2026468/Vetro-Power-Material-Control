# Vetro Power — Sales & Material Control

The web front end of the Vetro Power system: leads, calls, quotes, jobs, material issue / return and reconciliation.

* **App:** https://vetro-power.pages.dev (Cloudflare Pages, deployed from this repo's `main` branch)
* **Data & logic:** a Google Apps Script web app bound to the backend Google Sheet. `index.html` talks to it through the URL in `window.VP_API_URL`.
* The same page also runs inside Apps Script (the `/exec` link) — both stay in step.

Sign-in is by work email + 6-digit access code (managed by Admins in the app under **Team**).
