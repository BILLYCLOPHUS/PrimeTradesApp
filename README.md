# PrimeTradesApp

A Deriv trading web/app with a fully operational backend using Deriv APIs.

- App ID: 76014
- OAuth redirect URL: https://www.primetrades.app

## Key Libraries
- deriv-api (JS WebSocket client)
- deriv-smartcharts (chart rendering)
- binary-bot (open-source Dbot)

## Inputs and References
1. 5 recently updated built-in bots: https://github.com/DerivBots/Free-Dbots
2. Analysis tool reference: https://www.mkoreanwwn.com/bot
3. Base repo to build full app: https://github.com/binary-com/binary-bot
4. Guides: https://developers.deriv.com | https://api.deriv.com
5. Reference sites:
   - https://www.derivbtx.com
   - https://www.mkoreanwwn.com
   - https://titantraders.site
   - https://dollarmint.site

## Monorepo Structure
- apps/web — frontend (React/SmartCharts integration)
- apps/server — backend (Node.js API gateway/WebSocket proxy)
- packages/bots — curated/adapter layer for 5 Free-Dbots
- packages/analysis — analysis utilities/tools integration

## Next Steps
- Initialize workspaces (npm) and scaffold apps/server.
- Add deriv-api, deriv-smartcharts, and binary-bot integration points.
- Implement OAuth flow with App ID and redirect URL.
- Add linting, formatting, and CI workflows.
