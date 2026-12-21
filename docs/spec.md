# ledger-py-rust spec (delta)

Status: **draft, for review**. Once merged, it is the source for `[rust]` implementation tickets.

ledger-py-rust is **ledger-py with a Rust replay engine**, and nothing else. Everything not listed here is specified by [`ledger-py/docs/spec.md`](https://github.com/lrbengozi/ledger-py/blob/main/docs/spec.md) and runs unchanged, because it *is* ledger-py: the same package at the same tag (ADR 0004). Shared contracts, the glossary and the ADRs are in [ledger-bench](https://github.com/lrbengozi/ledger-bench).

Sources: the wayfinder map ([ledger-bench#1](https://github.com/lrbengozi/ledger-bench/issues/1)), mainly:
- [#11](https://github.com/lrbengozi/ledger-bench/issues/11): code sharing;
- [#12](https://github.com/lrbengozi/ledger-bench/issues/12): the PyO3 boundary;
- [#23](https://github.com/lrbengozi/ledger-bench/issues/23) and [#24](https://github.com/lrbengozi/ledger-bench/issues/24): compose and CI;
- [#27](https://github.com/lrbengozi/ledger-bench/issues/27): observability;
- ADRs 0002–0006.

Points the map left open are marked _(decided in spec)_ and listed in [§7](#7-decided-in-spec).

## 1. What differs from ledger-py

| Concern | ledger-py | ledger-py-rust |
|---|---|---|
| Request path, handlers, risk check, idempotency, event store, live projectors, simulator, API, worker process | ledger-py | **identical: the same ledger-py tag installed** |
| Replay engine used by rebuilds (job and `ledger-py rebuild`) | Python (`python`) | **Rust (`rust`)** |
| `LEDGER_REPLAY_ENGINE` | `python` | `rust` |
| `LEDGER_BACKEND_NAME` → `GET /info.backend` | `ledger-py` | `ledger-py-rust` |
| Live projectors | Python reducers | **still the Python reducers**: only rebuilds use Rust |
| OTel | ledger-py's | the same; the Rust engine emits none |

The inline daily-limit check and the whole request path run in Python in both backends, so the request-path bench is expected to show no difference. That result is part of the deliverable (map).

## 2. Repo contents

```
Cargo.toml · pyproject.toml (maturin)   crate + wheel ledger_replay_rust
src/                                     the engine (§4)
python/ledger_replay_rust/__init__.py    the ReplayEngine object and ReplayError (§3)
tests/                                   cargo tests + pytest for the Python surface
Dockerfile                               ledger-py @ ledger-py.tag + this wheel (§5)
ledger-py.tag                            exact ledger-py tag, e.g. v0.3.1
ledger-bench.ref                         pinned ledger-bench commit (contracts + goldens)
.github/workflows/                       CI (§6)
docs/spec.md
```

**No app code** lives here: no handlers, routes, migrations or live-projection code (ADR 0004).

## 3. Plug-in contract

- The wheel is `ledger_replay_rust`, built with maturin and PyO3, abi3 for CPython ≥ 3.12 _(decided in spec)_.
- It registers an entry point named `rust` in the `ledger_py.replay_engines` group. The entry point is an object implementing ledger-py's `ReplayEngine` Protocol (ledger-py spec §11.5):

```python
rebuild(dsn: str, projections: Sequence[str], up_to_position: int) -> dict
# returns {"wall_ns": int, "events": int, "phases_ns": {"read": int, "decode": int, "reduce": int, "write": int}}
```

- Python passes **only a DSN and a range, never event data** (#12). Python computes `up_to_position` (the ADR 0003 guard), **creates the empty `<projection>__rebuild` tables**, and **owns the swap**. The engine never creates tables, chooses the range or swaps.
- **Errors** _(decided in spec)_: any failure raises `ledger_replay_rust.ReplayError` (a `RuntimeError` subclass) with a message naming the phase and the `global_position` if one is known. The engine leaves shadow tables as they are; ledger-py drops them and marks the job `failed`.
- ledger-py adds `getrusage` user/sys (which includes rayon threads) and peak RSS to form `RebuildMetrics`, and records `ledger.rebuild.duration` with `engine=rust`.

## 4. The engine (#12)

Pipeline, per rebuild:

1. **Read.** `tokio-postgres` streams `COPY (SELECT global_position, stream_id, type, schema_version, occurred_at, data FROM events WHERE global_position <= $1 ORDER BY global_position) TO STDOUT (FORMAT binary)`. This is the same column list as the Python engine. `data` arrives as binary `jsonb` (a version byte `1`, then UTF-8 JSON text), and the engine checks the version byte _(decided in spec)_.
2. **Decode.** `data` is decoded with `serde_json` into typed structs per `(type, schema_version)`, matching `ledger-bench/contracts/events/<Type>.v<N>.schema.json`. An unknown type or version is a `ReplayError`.
3. **Upcast.** Older schema versions are upcast to the current one before reducing. None exist at v1. Each future upcaster is tested against `contracts/events/upcast-fixtures/<Type>/v<N>-to-v<N+1>.json`, the same fixtures as the Python upcasters.
4. **Reduce.** In memory, a Rust port of ledger-py's reducers, one per projection table: `customers`, `accounts`, `internal_balances`, `holds`, `daily_usage`, `transfers`, `transfer_status_history` (ledger-py spec §11.1).
   - Projections may run in parallel on rayon. That is safe because dumps are sorted by primary key.
   - Reducers read only events: no clock, randomness, id generation, time zone, calendar or fees (ADR 0002).
   - Card beneficiaries are copied as stored (`card_last4`, `card_fingerprint`, `card_fingerprint_key_id`). Events never hold a card number, so the engine never sees one and needs no key.
5. **Write.** Binary `COPY FROM STDIN` into the existing `<projection>__rebuild` tables, rows in primary-key order. The `internal_balances` reducer starts from all 5 internal accounts at 0, so all 5 rows are written even with no postings.

Runtime rules:

- The PyO3 function releases the GIL (`py.allow_threads`) for the whole rebuild and runs **its own tokio runtime**. It runs inside ledger-py's worker process (ADR 0006), so the API is unaffected.
- The bench sets `RAYON_NUM_THREADS=4`, matching the backend cpuset's 4 vCPUs. The Python engine is single-threaded. The bench reports CPU time beside wall time rather than hiding this difference (#23).
- Per-phase nanoseconds are measured inside the engine and returned in the dict. There is no OTel in Rust (#27).
- Output must be **byte-identical** to the Python engine's after the golden dump: JCS lines sorted by primary key, timestamps with 6 fractional digits and `Z`. The goldens are the referee (ADR 0005).

**What would reopen the design (#12):** in the first 10M-event bench, the Rust `read` phase is not clearly smaller than Python's, or `decode` dominates. Then revisit the feed, for example with a typed column projection instead of `jsonb`. No prototype was measured before this decision.

## 5. Image (ADR 0004, #23)

- The Dockerfile reads `ledger-py.tag` (passed as a build arg by `make image` and by CI). It installs **ledger-py at exactly that git tag** plus this wheel, on the same base image as ledger-py's, and sets `LEDGER_REPLAY_ENGINE=rust` and `LEDGER_BACKEND_NAME=ledger-py-rust` _(decided in spec)_.
- The wheel has its own semver version, independent of ledger-py's. The bench records both (`wheel_version`, `ledger_py_tag`) in every results file.
- Image platforms: `linux/arm64`, which Docker Desktop on Apple silicon runs, and `linux/amd64` for CI. Local wheel builds also target macOS arm64 for `cargo`/pytest development _(decided in spec)_.
- The image runs the same two services as ledger-py: `api` (`ledger-py serve`) and `worker` (`ledger-py worker`), on cpuset 2–5 with 4 GB.

## 6. CI (#24, ADR 0005)

**Required checks on every PR:**

- `cargo test`, including the upcaster fixtures once they exist;
- build the wheel and install it against the ledger-py tag in `ledger-py.tag`;
- **golden replay with the Rust engine** on the `small` corpus at `ledger-bench.ref`, through ledger-bench's reusable `golden.yml` (`engine: rust`, with the ledger-py and Rust wheels as `backend-artifact`): the dumps must match byte for byte;
- audit checks A1–A3 on the rebuilt projections;
- **Schemathesis** against the built image and `contracts/openapi.yaml` at the pin. This checks that the image's wiring (`/info`, settings) matches the contract _(decided in spec)_.

**Not blocking:** the nightly `medium` corpus (`schedule` + `workflow_dispatch`). A failed scheduled run opens or updates one `needs-triage` issue.

**Rollout of a reducer or event change:** ledger-bench (contracts + goldens) → ledger-py (bump its ref) → **this repo**. Here, bump `ledger-bench.ref` and `ledger-py.tag`, port the change, and match the goldens. Until then this repo stays on the old pins, and its CI stays green.

Rust is never tested live against Python in CI.

## 7. Decided in spec

Ids match the first draft of this PR. The shared ones (`OQ-S*`) are in the ledger-py spec §17. Those that matter here: S1 (the return entry is only on `AccountCredited{return}`), S5 (the projection tables), S19 (`LEDGER_BACKEND_NAME`) and S23 (Python creates the shadow tables).

| Id | Decision |
|---|---|
| OQ-R1 | The ledger-py tag is pinned in `ledger-py.tag`. The wheel has an independent semver version. |
| OQ-R2 | `ReplayError(RuntimeError)`; Python drops the shadow tables. |
| OQ-R3 | The same `COPY` column list as Python, with binary `jsonb` decoded after checking the version byte. |
| OQ-R4 | abi3 CPython ≥ 3.12; images `linux/arm64` + `linux/amd64`; macOS arm64 for local dev. |
| OQ-S13 (revised by the user) | Events never hold a full card number, only `card_last4` + an HMAC fingerprint + key id. The engine copies them and never handles a key. |
| OQ-R5 | This repo's local, uncommitted `AGENTS.md` still says Rust covers "settlement, risk rules". Before committing it, change it to "Rust only in the replay engine (ADR 0004)". |

**Still open:** nothing.
