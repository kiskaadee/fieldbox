# Fieldbox Architecture

## Guiding Principles

1. **Zero C# Maintenance:** Reuse `@pkhex-everywhere/engine` (.NET WebAssembly) as an off-the-shelf, self-hosted client-side binary rather than rewriting `PKHeX.Core` or maintaining a custom `.NET` backend.
2. **Modular Monolith (Single Responsibility per Domain):** The Python (FastAPI) backend is structured into strictly isolated domain modules. Each module owns its own database tables, schemas, and storage, communicating with other domains only through explicit service interfaces and DTOs—enabling future piecemeal migration of any domain (e.g., to Rust via `PyO3` or a standalone service) without a big-bang rewrite.
3. **Infrastructure Independence (Ports & Adapters):** Never promote infrastructure to a hard dependency. Authentication, relational storage, `.sav` blob storage, and asset caching sit behind explicit interfaces (`Protocol` ports) configured via environment variables.

---

## High-Level System Split: Git-Like Hybrid

Fieldbox separates interactive save editing from authoritative persistence into two planes:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        Browser (Drafting Plane)                         │
│                                                                         │
│  Fieldbox Web UI (React + TypeScript)                                   │
│    └── @pkhex-everywhere/engine (.NET WASM, self-hosted via Vite)       │
│        • Parses .sav files locally (Gen 3+ & supported ROM hacks)       │
│        • Instant IV/EV/move/item/encounter editing & legality checks    │
│        • Cross-game transfer preview & binary export                    │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ HTTPS (Standard OIDC/OAuth2 Session)
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│             Python / FastAPI Modular Monolith (Commit Plane)            │
│                                                                         │
│  ┌────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌─────────┐  ┌────────┐
│  │  auth  │  │ players  │  │  vault   │  │  diff  │  │ pokedex │  │ assets │
│  │        │  │          │  │          │  │        │  │         │  │        │
│  │ OIDC / │  │ Profiles │  │ Games,   │  │ Pure   │  │ Unified │  │PokéAPI │
│  │ OAuth2 │  │ & Avatar │  │ Revisions│  │ snap-  │  │ cross-  │  │+ ROM   │
│  │ port   │  │ unlocks  │  │ & atomic │  │ shot   │  │ game    │  │hack    │
│  │        │  │          │  │ transfers│  │ diffing│  │ index   │  │overlay │
│  └────────┘  └────┬─────┘  └────┬─────┘  └────────┘  └────┬────┘  └────────┘
│                   └─────────────┴──────────────┬──────────┘             │
│                                                ▼                        │
│              SQLite / PostgreSQL  +  Content-Addressed Blob Store       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Backend Domain Modules

| Module | Single Responsibility | Owned Storage |
| :--- | :--- | :--- |
| `auth` | Resolves external OIDC/OAuth2 identity `(issuer, subject)` into an internal `PlayerId`. | Ephemeral session state only |
| `players` | Manages player profiles, display names, active avatar, and unlockable trainer avatars (default: Gen 1 Red). | `players`, `player_unlocked_avatars` |
| `vault` | Manages `Game` records (up to 3 slots per game/format), immutable `SaveRevision` history, canonical hash dedupe, optimistic locking, rollback, and atomic cross-game transfers. | `games`, `save_revisions`, `BlobStore` |
| `diff` | Pure, stateless structural diffing between two revision snapshots (badges, playtime, party/box changes, newly registered species). | None (pure functions) |
| `pokedex` | Materialized cross-game Pokédex index updated on every committed revision; serves regional/national completion queries. | `pokedex_entries` |
| `assets` | Deterministic species/sprite resolver: local ROM-hack override -> ID remap -> bundled/cached PokéAPI v2 -> graceful unknown-species fallback. | Static asset bundle / cache |

---

## Infrastructure Ports & Swappable Adapters

| Concern | Domain Port | Supported Adapters (Config-Driven) |
| :--- | :--- | :--- |
| **Authentication** | `IdentityProvider` (Standard OIDC/OAuth2) | Any OIDC provider (Authelia, Google, Authentik, Keycloak, Pocket ID) + `DevAuthAdapter` for local offline dev. |
| **Relational DB** | Domain Repository Protocols (`PlayerRepo`, `VaultRepo`, `PokedexRepo`) | SQLite (single-container / local) or PostgreSQL via `DATABASE_URL`. |
| **Immutable `.sav` Blobs** | `BlobStore` (`put`, `get`, `exists`) | Local filesystem volume or any S3-compatible object store (Cloudflare R2, AWS S3, Backblaze B2, MinIO). |
| **Species Assets** | `AssetResolver` | Bundled static PokéAPI JSON/sprites + local ROM-hack overlays, or external CDN/object bucket. |

---

## Core Data Model (Conceptual)

- **`players`**: `id (UUID)`, `auth_issuer`, `auth_subject`, `display_name`, `active_avatar_id`, `created_at`
- **`games`**: `id (UUID)`, `player_id`, `label`, `game_version`, `save_format`, `slot_index (1..3)`, `last_tid`, `last_sid`, `trainer_name`, `trainer_gender`, `head_revision_id`, `created_at`
  - *Invariant:* `games.id` is an immutable server-assigned UUID (never inferred from `TID/SID`, which can collide or be edited in PKHeX).
- **`save_revisions`**: `id (UUID)`, `game_id`, `parent_revision_id`, `origin ('upload' | 'edit' | 'transfer' | 'rollback')`, `canonical_sha256`, `blob_key`, `snapshot_json`, `commit_message`, `created_at`
  - *Invariants:* `(game_id, canonical_sha256)` is unique for fast-fail duplicate detection; writes require `expected_head_revision_id` for optimistic locking; rollbacks append a new revision pointing to the historical immutable blob.
- **`pokedex_entries`**: `(player_id, species_key, form_id)` tracking first seen/caught timestamp, shiny status, and contributing `game_id`s.
  - *Note:* Powered by the union of Party + Box snapshots across all committed revisions (Historical Collection Dex). Per-species in-game Pokédex bitmask support can be layered in later if exposed upstream by `@pkhex-everywhere/engine`.
