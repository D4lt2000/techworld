# Deploying my-project to Vercel

Overview
- my-project contains a Python/Flask app and templates.
- To run backend logic on Vercel you must convert endpoints to serverless functions or provide a wrapper function.
- SQLite is not suitable for serverless. Migrate to an external DB.

Quick test steps
1. Ensure you have the Vercel CLI installed: `npm i -g vercel`
2. Login: `vercel login`
3. In your local clone, run: `vercel dev` to test locally
4. Deploy a preview: `vercel` (or production: `vercel --prod`)

Notes
- Add DB connection strings and secrets using the Vercel Dashboard > Settings > Environment Variables or `vercel env add`.
- This branch adds a simple test function at `/api/hello` to verify deployment.

Next steps
- Decide if you want to host the Flask backend elsewhere (recommended short-term) or refactor for serverless on Vercel.
- If hosting elsewhere, configure your frontend to call the external API and set CORS accordingly.
