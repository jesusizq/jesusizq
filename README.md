# Jesús Izquierdo

**Senior Software Engineer · Backend · Software Architecture · Product Development**

I'm a software engineer based in Madrid with over a decade of experience building software products, from commercial applications and distributed backend systems to independent SaaS platforms.

My technical background is in C++ and Python, although I work across the stack depending on what the product needs.

I currently lead a software engineering team at BSH Home Appliances via Scalian, where I also design and implement application features. I've worked remotely with teams in Europe and the US since 2022.

I've designed and built products independently, including a real-time 3D therapy platform and a tool for managing parallel AI coding sessions.

**Available from February 2027 · Full-time employment or B2B contracts**

[Portfolio](https://jesusizquierdo.dev) · [LinkedIn](https://linkedin.com/in/jesus-izquierdo-cubas) · [Email](mailto:hello@jesusizquierdo.dev)

## Open-source projects

### [Agent Desk](https://github.com/jesusizq/agent-desk)

I built Agent Desk because I kept losing track of which coding session needed a decision. One local dashboard brings together questions and approval requests from parallel sessions. I can reply from my computer or phone and the answer goes back to the right terminal.

- Designed a file and CLI protocol so each coding tool can connect through its own adapter. The Claude Code adapter uses hooks to report activity.
- Linked sub-agent activity to Git branches and worktrees to show blocked tasks and changes ready for review.
- Built interactive before-and-after comparisons and live previews so I can review results and send feedback directly to the session that produced them.

TypeScript · Node.js (no runtime dependencies) · Git · VS Code extension · Tailscale

### [Polygon Triangulation](https://github.com/jesusizq/2DPolygonTriangulator) · [Live demo](https://triangulator.jesusizquierdo.dev)

Draw a polygon and see how it breaks down into triangles. The same C++ code runs on the server behind a REST API or directly in the browser through WebAssembly.

C++ · WebAssembly · WebGL · CMake · Docker

### [Event Integrator](https://github.com/jesusizq/event-integrator)

A Python service that collects event listings from external XML feeds and serves them through a REST API. Background workers refresh the data independently, so the API can keep serving stored events when a provider goes offline.

Python · Flask · Celery · Redis · PostgreSQL · Docker

## Products I've built

### MiniaturZ · [Try the demo](https://miniaturz.com/playroom?demo)

I independently designed and developed a platform where therapists and patients could meet over video and move objects together in a shared 3D space. I built the synchronization protocol, optimized 3D asset loading and integrated subscription billing.

TypeScript · Three.js · Socket.IO · WebRTC · Stripe

### Derivio

I designed and built a platform to help psychology practices find external psychologists whose therapeutic approach fits a referral. I combined scoring rules, language models and semantic embeddings and tested the matching logic against 44 clinical scenarios.

TypeScript · Next.js · MySQL · Claude API · Google Embeddings API · Stripe

## Work with me

Open to remote work, hybrid roles in Madrid or relocation.

Madrid, Spain · EU citizen · [hello@jesusizquierdo.dev](mailto:hello@jesusizquierdo.dev)
