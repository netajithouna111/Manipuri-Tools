# ManipurTools — Phase 1

Premium, responsive, static website starter for ManipurTools.

## Included
- Responsive homepage and six tool categories
- Search across the tool catalogue
- English, Manipuri Roman and Meitei Mayek UI language switch (initial UI strings)
- Dark mode preference
- Working Percentage, Age, EMI and GST calculators
- PWA manifest and basic service worker cache
- Privacy and disclaimer starter pages
- No build step, framework, API key, database or login required

## Run locally
Open `index.html` in a browser. For service-worker/PWA testing, serve the folder over localhost (for example, VS Code Live Server).

## Deploy to Cloudflare Pages with GitHub
1. Create a GitHub repository, for example `manipurtools`.
2. Upload the **contents** of this folder to the repository root. `index.html` must be at the root.
3. In Cloudflare Dashboard, open **Workers & Pages → Create application → Pages → Connect to Git**.
4. Choose the GitHub repository and configure:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: `exit 0` (or leave blank for a plain static site)
   - Build output directory: `.` (repository root)
5. Save and deploy. Future pushes to `main` trigger deployments.

Official guide: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/

## Phase 1 scope
This is the foundation and catalogue. Category tools marked as planned are roadmap entries, not yet implemented. Working calculators are Percentage, Age, EMI and GST. Gold and land conversion tools will be added only after local units, formulas and trusted rate sources are verified.

## Before public launch
- Replace `hello@manipurtools.in` with a monitored contact email you control.
- Verify local units, Meitei Mayek wording and Roman Manipuri translations with fluent local reviewers.
- Add a real domain only after checking availability and ownership.
- Add analytics/ads only after updating the privacy policy and consent/legal requirements.
