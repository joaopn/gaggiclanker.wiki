How the repository is built, run without a machine, and checked. The commands themselves are in `docs/development.md` and `scripts/README.md`; this page is how the pieces fit and why.

## Three ways to have a machine

```mermaid
flowchart LR
  APP["gaggiclanker<br/>(same client code)"] --> FAKE["Fake machine<br/>device/fake.py"]
  APP --> SIM["Firmware simulator<br/>real display firmware,<br/>compiled natively"]
  APP --> REAL["A real GaggiMate"]
  FAKE --- F1["Offline suite, every run,<br/>UI work with real shots"]
  SIM --- S1["-m simulator suite,<br/>scripts/sim.sh test"]
```

| | The fake machine | The simulator | Exports |
|---|---|---|---|
| **What it is** | A real HTTP + WebSocket server in the package, loaded from `tests/fixtures`, reproducing the firmware's quirks (2 Hz telemetry, shot-saved events, half-written `.slog` files, the SPA served where binary was asked for, the three-client limit, the 1.10 refusals) | The firmware cloned to a scratch tree, its simulator shim patched, built natively; pinned to firmware 1.10 | `shot-<id>.json` and `profile-<id>.json` from the machine's web UI |
| **Used for** | The whole offline suite, and a UI full of real shots: point `gaggimateHost` at it and press Sync | Checking the client against the actual parser and brew code: every profile fixture saved and read back, one profile synced, brewed and removed | Seeding an archive with no machine at all (`gaggiclanker import`) |
| **Catches** | Everything the firmware's documented and reproduced behaviour can show | What only the real firmware does (it caught the identity frame being rejected on every real machine) | — |

The reference checkouts under `external/` (the firmware, its docs, related tools) are read, never modified.

## The test shape

A real app, a real SQLite file, a temporary `DATA_DIR` per test, `httpx.ASGITransport` in process. No in-memory database and no mocked repositories, because WAL, foreign keys and `VACUUM INTO` only exist on a real file. The suite runs in parallel, one worker per core.

Several tests guard **decisions** rather than features, so a later change cannot undo one by accident:

| Test guards | Decision |
|---|---|
| The device client's public surface | Ten reads and seven gated writes, nothing else ([Machine safety](Machine-safety)) |
| Every route answers 401 with sign-in on | A router added later is covered the day it is mounted |
| No tool reaches an accept, approve or delete | Only a person decides ([Chat and proposals](Chat-and-proposals)) |
| Outbound isolation | No credential is taken from the environment ([Language models](Language-models)) |
| Profile temperature in every query | One rule, repeated in SQL, pinned to the Python one |
| One test file per upgrade level | Each frozen step still carries a database forward ([Configuration and data](Configuration-and-data)) |
| No retired words | Nothing a model is handed mentions the retired execution score or threshold bands: a number carries no grade |

## What a change owes: `scripts/gates.sh`

It reads what the branch changed since `origin/dev`, committed or not, and runs only the gates that change owes.

| Changed | Gates |
|---|---|
| Back end, tests, `pyproject.toml`, `uv.lock` | ruff check and format, mypy, pytest, then `npm run gen:api`, which must leave the generated API types unchanged |
| `web/` | `npm run check` (Biome, TypeScript, Vitest), `npm run build` |
| `device/`, `sync/`, `drafts/`, the simulator | `scripts/sim.sh test`, reported as owed, run with `--sim` |

**Bugs get a reproduction before a fix.** A `scripts/repro_<bug>.py` exits non-zero while the bug exists and zero once it is fixed, verified on the base branch and the fix branch. The fix lands with a gated test that fails the same way, and the script goes with it; the ones still in `scripts/` cover what no gate can (building the image, running the simulator).

## The front end

`web/` is Vite + React 18 + TypeScript, Tailwind v4 with shadcn/ui, TanStack Query, React Router, react-hook-form with zod, Chart.js, Biome and Vitest. Its API types are generated from the back end's OpenAPI document, which is why `gen:api` is a back-end gate. The build goes to `web/dist`, which the app serves from `/` with a fallback for client-side routes; in development the Vite server proxies `/api` to the back end on 8042.

## Shipping

One image (`Dockerfile`) with the built UI and a pinned Claude Code CLI; `compose.yml` runs it with host networking by default (so `.local` names and a long-lived WebSocket work without NAT) and a `./data` bind mount. The entrypoint starts as root only to hand `./data` to the app user, then drops privileges before any application code runs. `CHANGELOG.md` records what each release changed, including every breaking change and what it does to existing data.
