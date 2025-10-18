# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

Project overview
- PrimeTradesApp is an npm workspaces monorepo for a Deriv trading web/app with a backend using Deriv APIs.
- Key libraries (from README): deriv-api, deriv-smartcharts, binary-bot.

Architecture (big picture)
- Monorepo layout (workspaces): apps/* and packages/*.
  - apps/web — frontend (React + SmartCharts integration, OAuth with Deriv).
  - apps/server — backend (Node.js API gateway/WebSocket proxy to Deriv APIs).
  - packages/bots — adapters/curation for Free-Dbots used by the app.
  - packages/analysis — shared analysis utilities.
- Data flow (intended): Client (apps/web) ⇄ Server (apps/server) ⇄ Deriv WebSocket/API. Shared logic lives in packages/* and is consumed by apps/*.

Environment
- Copy .env.example to an appropriate .env and fill:
  - DERIV_APP_ID (e.g., 76014)
  - OAUTH_REDIRECT_URL (e.g., https://www.primetrades.app)

Commands and workflows
- Install all dependencies (bootstraps workspaces):
  - npm install
- Linting and typechecking (currently placeholders in root package.json):
  - npm run lint
  - npm run typecheck
- Workspace script patterns (once each workspace defines scripts like dev/build/test):
  - Run a script in one workspace: npm -w apps/web run dev
  - Run a script in all workspaces: npm -ws run build
- Dependency management across workspaces:
  - Add a dependency to a workspace: npm install <pkg> -w apps/web
  - Add a dev dependency: npm install -D <pkg> -w apps/server
- Tests
  - A test runner is not configured yet. Once added, run via npm -w <workspace> test. Single-test invocation depends on the chosen runner.

Workspace discovery
- Workspaces are defined in package.json:
  - workspaces: ["apps/*", "packages/*"]. Create packages/apps under these globs to participate.

Important README highlights
- App ID: 76014; OAuth redirect URL: https://www.primetrades.app
- References and inputs:
  - Free-Dbots: https://github.com/DerivBots/Free-Dbots
  - Analysis tool reference: https://www.mkoreanwwn.com/bot
  - Base repo: https://github.com/binary-com/binary-bot
  - Docs: https://developers.deriv.com | https://api.deriv.com
  - Reference sites: https://www.derivbtx.com, https://www.mkoreanwwn.com, https://titantraders.site, https://dollarmint.site
