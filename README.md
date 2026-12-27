# EstateBloom frontend prototype

React + Vite property portal starter. All six listings are **fictional examples**, not real offers. No backend, authentication, payment processing, or functional enquiry service is included. The contact menu deliberately shows a setup notice rather than sending email.

## Run locally
Install Node.js 20.19+ or 22.12+ and npm.

```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
```
Output: `dist/`.

## Cloudflare Pages deployment
Create a GitHub repository with this project, connect it under Cloudflare Workers & Pages, select React (Vite), build command `npm run build`, output `dist`. After deployment, add `estatebloom.in` under Custom domains and follow Cloudflare's instructions for changing the BigRock nameservers. Do not change nameservers before adding the domain in Cloudflare.

## Before public launch
Replace demo listings with verified property data and licensed photos. Configure genuine business contact details, privacy policy, terms, moderation, authentication, image storage, and backend. Review applicable Indian real estate compliance requirements.

The hero photo is loaded remotely from Unsplash and the fonts from Google Fonts; replace these with assets you have permission to use for production.
