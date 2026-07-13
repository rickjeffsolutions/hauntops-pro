# HauntOps Pro
> Operations management for seasonal haunted attractions — scheduling, safety logs, and storage, all in one place

HauntOps Pro is an early-stage prototype of a management platform designed for haunted attraction operators. It covers the operational side of running a seasonal haunt: actor scheduling, compliance logging, incident tracking, and off-season storage. The target user is the person backstage holding a clipboard and a walkie-talkie, not the one doing the marketing.

## Features
- **Actor scheduling** with blackout availability so you never put someone on a shift they blocked out
- **Prop and pyrotechnic inspection logs** to document safety checks and keep records the fire marshal can actually review
- **Per-room scare incident reporting** for tracking what happened, where, and when during a live event
- **End-of-season storage manifests** to record what goes back in the warehouse and where it lives until next October
- **Seasonal operating mode** — the platform is scoped to the haunt season and designed to be idle in the off-months

## Integrations
None yet.

## Architecture
The project is a single-application prototype organized around the core operational domains: scheduling, inspection logging, incident reporting, and inventory. Data is managed locally within the app without an external database or API layer wired up at this stage. The structure is intentionally flat and straightforward — this is a concept build, not a distributed system.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT