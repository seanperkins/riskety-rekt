---
schemaVersion: 1
slug: riskety-rekt
title: "Riskety Rekt"
tagline: "A daily Risk-like conquest game fueled by workouts and prediction-market bets."
why: "A few friends and I wanted a slow-burn strategy game that fit into real life instead of demanding live sessions. Resolving one deterministic tick every midnight — and tying extra reinforcements to workout photos in Slack and Kalshi prediction-market wagers — turned daily habits into fuel for the map."
kind: game
tags: ["strategy", "multiplayer", "daily"]
launched: 2026-08-10
links:
  repo: https://github.com/seanperkins/riskety-rekt
facts:
  platform: ["web", "Slack"]
  tech: ["TypeScript", "Slack", "Kalshi API"]
  builtWith: "TypeScript, written with Claude Code"
---

- Played one tick per day by a private group of friends: submit standing orders in a web app, and at midnight everyone's orders resolve at once.
- Combat is fully deterministic. There are no dice.
- Extra reinforcements come from workout photos posted in Slack and from wagers on real Kalshi prediction markets.
- The rules engine has 1,034 tests, none of which touch the network.
