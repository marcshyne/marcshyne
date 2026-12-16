<p align="center">
  <img src="./assets/trap-banner-4l-enamel.webp" width="100%" alt="Marc Shyne 4L: a white double cup overflowing with blue soda and ice beside a diamond chain" />
</p>

<p align="center">
  <strong>I build multiplayer games, Telegram apps and tools for AI coding agents.</strong>
</p>

<p align="center">
  <a href="https://t.me/marcshyne"><img src="https://img.shields.io/badge/TELEGRAM-@marcshyne-00AEEF?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <img src="https://komarev.com/ghpvc/?username=marcshyne&label=PROFILE+VIEWS&color=155EEF&style=flat-square" alt="Profile views" />
</p>

## Selected projects

### Slam Caps · Telegram game

Swipe down to slam a stack of caps against the floor. You keep the ones that land face up. Taller stacks need a harder throw, and hitting at an angle costs you flips.

I wrote the physics model that both the server and the 3D client use to resolve each throw. Players can trade duplicates, enter weekend tournaments and collect **135 caps across 15 series**.

`TypeScript` `Next.js` `Three.js` `PostgreSQL` `Prisma`

### [Orbit](https://github.com/kpizzy812/orbit-agent-orchestrator) · Open source

Orbit lets developers run coding agents from Telegram. Two of my merged fixes cover what happens after a restart. The bot [protects saved state if it can't read it](https://github.com/kpizzy812/orbit-agent-orchestrator/pull/1) and [keeps updates in order](https://github.com/kpizzy812/orbit-agent-orchestrator/pull/2) when delivery resumes.

[View my contributions](https://github.com/kpizzy812/orbit-agent-orchestrator/pulls?q=is%3Apr+author%3Amarcshyne)

### Investment Core · Game development platform

I built a shared backend for three local game prototypes covering life simulation, role-playing and squad combat. They reuse the same quest, shop and reward systems. Each game keeps its players and economy in a separate database.

The admin console copies a game's settings into a clean sandbox for balance tests. In CI, I test database restores and check that retrying a request after a lost response doesn't grant a reward twice.

`TypeScript` `NestJS` `Next.js` `PostgreSQL` `Docker`

## More work

- **Browser MMORPG** — I contributed quests, equipment effects and creature animations in Babylon.js. I also prototyped a co-op escort event and tested reward sharing with multiple WebSocket clients.
- **Fortune City** — I built server-side Blackjack and Rocket for a Telegram Mini App. The server records each Blackjack move so players can resume an interrupted round.
- **GOJO** — My private Telegram assistant tracks coding tasks and prepares channel posts. I can preview exactly what will go out before approving publication.
- **[GMM Store](https://gmmstore.com)** — I built a merch storefront with interactive 3D product views, music videos, checkout and order tracking.
- **Lead management** — I added profile editing and bounded retries for background jobs in a Telegram CRM.
- **HashGrid** — I built a Solana game where players manage a virtual GPU fleet, upgrade hardware and earn rewards.

## Working set

I work in **TypeScript, Python and Rust**. I use Playwright for browser tests, scripted WebSocket clients for multiplayer sessions and GitHub Actions for integration tests and builds.

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,python,rust,react,nextjs,fastapi,postgres,redis,docker,git&theme=dark&perline=10" alt="TypeScript, Python, Rust, React, Next.js, FastAPI, PostgreSQL, Redis, Docker and Git" />
</p>

## Contribution game

<p align="center">
  <img src="./assets/contribution-game.svg" width="100%" alt="A chrome-headed blue snake collects diamonds for 250 points each, grows to 218 cells, hits its tail and restarts." />
</p>

<p align="center">
  <a href="https://t.me/marcshyne"><strong>MAKE SOMETHING MOVE →</strong></a>
</p>
