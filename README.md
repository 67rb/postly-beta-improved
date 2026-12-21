# Postly

Postly is a beta social publishing workspace for drafting, organizing, scheduling, and reviewing content. It is an independent project inspired by Buffer and is not affiliated with Buffer.

The workspace includes drafts, a publishing queue and calendar, community views, templates, feeds, insights, ideas, and settings. It keeps workspace data in the browser and includes server-side OAuth and publishing adapters for Instagram, TikTok, and YouTube. The local workspace is usable without social provider credentials; live account actions need the provider setup described below.

## Run locally

Requirements: Node.js 22 and npm.

```sh
git clone https://github.com/67rb/postly-beta-improved.git
cd postly-beta-improved
npm install
npm run dev
```

Open <http://localhost:4174>. The development command starts the Vite app on port 4174 and the OAuth/API server on port 4175. You do not need to create `.env.local` just to explore the workspace. To connect a social account, copy `.env.example` to `.env.local`, add credentials for the provider you intend to use, restart Postly, and register the exact callback URL shown in Postly with that provider. See [SOCIAL-CONNECTIONS.md](SOCIAL-CONNECTIONS.md) for app setup, scopes, publishing behavior, and platform limits. Never commit `.env.local` or `.postly-data/`.

To run the standalone Node server, build the client first:

```sh
npm run build
npm start
```

The standalone server serves the app and API on port 4174 by default. Local servers bind to loopback; do not expose one directly to the public internet.

## Publishing and deployment

Provider actions require valid app credentials, requested scopes, eligible accounts, and any reviews or audits required by the platform. Instagram Stories are not supported. Instagram media and TikTok photo posts require a publicly reachable HTTPS media URL; TikTok also requires a verified media domain for photo posts, and unaudited apps can publish only private direct posts. YouTube uploads default to Private. The provider setup guide covers these details and the remaining constraints.

Hosted publishing needs the Node API and its scheduled-delivery worker running continuously with persistent storage. The Sites worker serves the frontend only. The included deployment path is for one owner and must be protected by Basic Auth or a trusted authenticating proxy; do not expose the single-owner app as a multi-user service. See [DEPLOYMENT.md](DEPLOYMENT.md) and [MEDIA-HOSTING.md](MEDIA-HOSTING.md) for production requirements, secrets, and public media routing.

## Contributing

- `src/` contains the React workspace and browser-side data handling.
- `server/` contains the API, OAuth and publishing adapters, temporary media handling, and scheduled delivery.
- `worker/` contains the frontend-only Sites worker.
- `qa/` contains focused checks for publishing, scheduling, authentication, and workspace flows.

After a change, run the build and the relevant checks. The publishing and scheduler checks use mocked provider responses; they do not publish to real social accounts.

```sh
npm run build
npm run test:sites
npm run test:deployment-auth
npm run test:publishing
npm run test:scheduler
```

Other focused checks are listed in the `scripts` section of [package.json](package.json). Keep account and encryption secrets out of source control.

## License

This repository does not currently include a `LICENSE` file, so its reuse terms are not specified.
