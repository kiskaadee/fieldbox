# Fieldbox

*Every save. Every region. Always yours.*

**Fieldbox** is a self-hostable, version-controlled Pokémon save vault, full-featured save editor, and unified cross-game Pokédex inspired by classic dual-screen Pokédex hardware.

Built on top of [`@pkhex-everywhere/engine`](https://github.com/arleypadua/PKHeX.Everywhere) (WebAssembly) and an infrastructure-agnostic Python modular monolith, Fieldbox gives players multi-game ownership, Git-like save history, and a sovereign cross-game collection spanning **Gen 3+ mainline games and compatible ROM hacks**.

## Core Capabilities

- **Classic Pokédex-Inspired UI:** Dual-screen field-terminal design combining tactile PC box storage with cross-game Pokédex discovery.
- **Provider-Agnostic Identity & Profiles:** Standard OIDC/OAuth2 login with unlockable playable-character avatars earned by registering games (starting with Gen 1 Red).
- **Version-Controlled Save Vault:** Up to 3 save slots per game/format, canonical hash deduplication (fast-fail on duplicate commits), progress diff previews, and non-destructive rollback.
- **Full Editing & Atomic Cross-Game Transfers:** Full PKHeX editing (IVs, EVs, moves, legality, items, encounters), bulk cleanup/filtering, and atomic transfers between saves in your library.
- **Unified Cross-Game Pokédex:** Persistent, paginated cross-game collection progress spanning official games and compatible ROM hacks, with PokéAPI v2 + ROM-hack asset overlays.

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the full high-level architecture, domain boundaries, and Ports & Adapters design.

## License

Fieldbox is licensed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)** — see [LICENSE](./LICENSE). This aligns with `PKHeX.Core` and `@pkhex-everywhere/engine`, which power the client-side save engine.
