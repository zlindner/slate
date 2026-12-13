# Slate

A MapleStory v83 server emulator written in Rust.

Slate implements the game's binary network protocol from scratch, including its custom packet encryption, and splits the server into independently deployable login and channel services backed by MySQL. Game data is read directly from the client's NX asset files.

> **Status:** work in progress. Login, character management, and entering the game world work end to end. In-game systems are being built out incrementally.

## Architecture

```mermaid
flowchart LR
    C[Game client] -- "TCP :8484" --> L[slate-login]
    C -- "TCP :10000+" --> CH1[slate-channel<br/>World 1, Ch 1]
    C -- "TCP :10001+" --> CH2[slate-channel<br/>World 1, Ch 2]
    L --> DB[(MySQL)]
    CH1 --> DB
    CH2 --> DB
    CH1 -. reads .-> NX[NX game data]
    CH2 -. reads .-> NX
```

A player connects to the **login server** to authenticate, pick a world, and manage characters. Selecting a character hands the client off to a **channel server**, where actual gameplay happens.

Each `slate-channel` process is a separate instance. At startup it claims an offline channel from the database, binds to a port derived from its world and channel ID, and marks itself online. Running more channels means starting more processes, and each one releases its channel on graceful shutdown.

## Crates

| Crate | Purpose |
| --- | --- |
| `slate-net` | Async TCP transport built on Tokio. Implements the client handshake, MapleStory's AES-based IV scheme, and Shanda encryption as a `tokio-util` codec. |
| `slate-login` | Login server: authentication (Argon2 password hashing), PIN/PIC, world and channel listing, and character creation, selection, and deletion. |
| `slate-channel` | Channel server: session handoff from login, character movement, and quest actions, with graceful shutdown of active connections. |
| `slate-data` | Shared data layer: SQL models for accounts, characters, items, equipment, skills, keymaps, and quests, plus NX game-data lookups (maps, portals, quests, equipment). |
| `slate-tools` | Admin CLI for creating accounts and initializing channels from config. |

## Protocol

The v83 client speaks a custom binary protocol over TCP:

1. On connect, the server sends an unencrypted handshake containing the protocol version and randomly generated send and receive IVs.
2. Every packet after that has a 4-byte header that encodes the payload length and is validated against the current IV and protocol version.
3. Payloads are encrypted with Shanda, a custom byte-shuffling cipher, and then with a keystream produced by AES-256 over the IV.
4. Both IVs are advanced after every packet using the game's shuffle table, so the two sides must stay in lockstep.

All of this lives in `slate-net`, so the servers deal only in decrypted `Packet` values and dispatch on opcode.

## Getting started

### Prerequisites

- Rust (stable)
- MySQL
- [`sqlx-cli`](https://crates.io/crates/sqlx-cli) for running migrations
- MapleStory v83 NX files: `Base.nx`, `Character.nx`, `Map.nx`, `Quest.nx`, and the rest listed in `slate-data/src/nx/mod.rs`. These are not distributed with this repo.

### Setup

```bash
git clone --recurse-submodules https://github.com/zlindner/slate
cd slate

# Configure addresses and database
cp .env.example .env
# Edit .env: LOGIN_ADDR, CHANNEL_IP, CHANNEL_BASE_PORT, DATABASE_URL

# Create the schema
sqlx database create
sqlx migrate run

# Place NX files in slate-data/nx/

# Create channel rows from config/config.toml, then a test account
cargo run -p slate-tools -- init-channels
cargo run -p slate-tools -- create-account <name> <password>
```

### Running

Start the login server, then one process per channel you want online:

```bash
cargo run -p slate-login
cargo run -p slate-channel   # repeat in new terminals for more channels
```

Channel ports follow `CHANNEL_BASE_PORT + world_id * 1000 + channel_id`, so with the default base port, World 1 Channel 1 listens on 10000 and World 2 Channel 2 on 11001.

### Configuration

`config/config.toml` defines worlds, channel counts, rates, and login options such as PIN and PIC requirements. Run `init-channels` again after changing the world layout.

## Related projects

- [**cedar-client**](https://github.com/zlindner/cedar-client) (included as a submodule): a game client written from scratch with `wgpu` and `winit`, featuring a custom rendering pipeline, map rendering, player movement, physics, and UI.
- [**nx-pkg4**](https://github.com/zlindner/nx-pkg4): a zero-copy reader for the NX/PKG4 asset format, used by the client. It memory-maps files and serves nodes and bitmaps directly from the mapped bytes.

## Disclaimer

This is an educational project for learning network protocols, async Rust, and game server architecture. It is not affiliated with or endorsed by Nexon. No game assets are included.
