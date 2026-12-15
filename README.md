## TelBlack

> High-throughput, modern and asynchronous Telegram MTProto API framework in Python — combining the strongest transfer, crypto, and reliability engineering from **PyroBlack**, **wzgram**, and **Kurigram** (LGPL-3.0-or-later).

### What TelBlack Merges

- **From `wzgram`**:
  - `warpcrypto` native backend (`460.8 MiB/s` fused `pack_message`, `665.4 MiB/s` `ige256_encrypt`) with 4-worker crypto executor.
  - Multi-worker-per-session TCP pipelining (`12×3 = 36` upload workers across 12 persistent sessions).
  - Direct positional `os.pwrite` (`write_at`) disk writes for parallel file downloads, eliminating head-of-line RAM buffering.
- **From `PyroBlack 3.1.0`**:
  - `AdaptiveBucket` AIMD rate pacer (`44 → 110` parts/s for bots) and reactive `AdaptiveBucket` download protection.
  - `RequestGate` FloodWait coalescing, `ByteBudget` / `ReadAhead` (`128` slots) bounded memory, and `aux_sources` multi-bot download sharding.
  - Typed transfer telemetry (`client.upload_stats`, `client.download_stats`) and `UpdateStateMachine` gap recovery.
  - DC-migration persistence fix in `sign_in_bot.py` (`server_address` / `port` updated on `UserMigrate`).
- **From `Kurigram`**:
  - Lightweight sliding-window `deque` fast-path for small downloads (`<= 10 MiB`) and single-session small uploads (`<= 4 MiB`).
  - `kuricrypt` compatibility fallback (`warpcrypto → tgcrypto → kuricrypt → pyaes`).
  - Periodic `STORAGE_SAVE_INTERVAL = 20` background SQLite commit task.
- **Transport & I/O Optimizations**:
  - Zero-copy `TCPAbridged.send_parts` (`writer.writelines`) avoiding `512 KiB` header+payload concatenations.
  - C-level `StreamReader.readexactly` in `TCP.recv` with `1 MiB` reader buffer limits.
  - `12×1` dedicated download sockets (zero intra-socket head-of-line blocking) with `15s` `GetFile` timeout + sibling-lane retry.

### Installing

```bash
pip install "git+https://github.com/MrSpidy32/TelBlack.git#egg=TelBlack[fast]"
```

### Quick Start

```python
import asyncio
import uvloop
from pyrogram import Client

uvloop.install()

async def main():
    async with Client("my_bot", api_id=12345, api_hash="...", bot_token="...") as app:
        await app.send_document("me", "payload.bin")

asyncio.run(main())
```

### Observed 1.9 GiB Benchmark (Bot Account, DC 1, Linux x86_64)

| Build | Upload (`1.9 GiB`) | Download (`1.9 GiB`) | FloodWaits / Disconnects | Integrity |
| :--- | :---: | :---: | :---: | :---: |
| **TelBlack (optimal hybrid)** | **`17.07–17.42 MiB/s`** (`~112–114s`) | **`13.18 MiB/s`** (`147.6s`) | **`0` / `0`** | Exact SHA-256 |
| PyroBlack `3.1.0` baseline | `10.70 MiB/s` (`181.8s`) | `14.55 MiB/s` (`133.7s`) | `0` / `0` | Exact SHA-256 |
| `wzgram 3.1.7` baseline | `17.30 MiB/s` (`112.4s`) | `18.03 MiB/s` (`107.9s`) | `230` / `134` | Exact SHA-256 |
| `Kurigram 2.2.28` baseline | `6.91 MiB/s` (`281.5s`) | `13.55 MiB/s` (`143.6s`) | `0` / `0` | Exact SHA-256 |

### Credits & License

Built upon **Pyrogram** (Dan), **PyroBlack** (eyMarv / irisXDR), **wzgram** (rjriajul / SilentDemonSD), and **Kurigram** (KurimuzonAkuma / Danipulok). Licensed under **LGPL-3.0-or-later** — see [COPYING](COPYING) and [COPYING.lesser](COPYING.lesser).
