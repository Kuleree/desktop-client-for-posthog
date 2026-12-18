# Desktop client for PostHog

An unofficial Electron desktop wrapper for [PostHog EU Cloud](https://eu.posthog.com). Not affiliated with or endorsed by PostHog.

## Features

- Opens https://eu.posthog.com in its own window and keeps you logged in between launches
- PostHog pages and SSO logins (Google, GitHub, GitLab, Microsoft) stay in the app; other links open in your default browser
- Remembers window size and position; only one instance runs at a time
- Hidden menu bar (press **Alt**): reload, zoom, dev tools, back/forward (**Alt+←/→**), home (**Ctrl+Shift+H**)

## Build

Requires Node.js.

```sh
npm install
node node_modules/electron/install.js   # only needed if npm blocked Electron's install script
npm start                               # run in development
npm run dist                            # build Windows installer + portable exe into dist/
npm run dist:portable                   # portable exe only
```

The builds aren't code-signed, so Windows SmartScreen warns on first run ("More info" → "Run anyway").
