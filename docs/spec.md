# ledger-py-rust spec (delta)

Status: **draft, for review**. Once merged, it is the source for `[rust]` implementation tickets.

ledger-py-rust is **ledger-py with a Rust replay engine**, and nothing else. Everything not listed here is specified by [`ledger-py/docs/spec.md`](https://github.com/lrbengozi/ledger-py/blob/main/docs/spec.md) and runs unchanged, because it *is* ledger-py: the same package at the same tag (ADR 0004). Shared contracts, the glossary and the ADRs are in [ledger-bench](https://github.com/lrbengozi/ledger-bench).

Sources: the wayfinder map ([ledger-bench#1](https://github.com/lrbengozi/ledger-bench/issues/1)), mainly [#11](https://github.com/lrbengozi/ledger-bench/issues/11) (code sharing), [#12](https://github.com/lrbengozi/ledger-bench/issues/12) (PyO3 boundary), [#23](https://github.com/lrbengozi/ledger-bench/issues/23)/[#24](https://github.com/lrbengozi/ledger-bench/issues/24) (compose, CI) and [#27](https://github.com/lrbengozi/ledger-bench/issues/27) (observability); ADRs 0002–0005.

## 1. What differs from ledger-py

| Concern | ledger-py | ledger-py-rust |
|---|---|---|
| Request path, handlers, risk check, idempotency, event store, live projectors, simulator, API | ledger-py | **identical: the same ledger-py tag installed** |
| Replay engine used by `POST /admin/projections/rebuild` | Python (`python`) | **Rust (`rust`)** |
| `LEDGER_REPLAY_ENGINE` | `python` | `rust` |
| `GET /info` | `backend: ledger-py`, `replay_engine: python` | `backend: ledger-py-rust`, `replay_engine: rust` (how `backend` is set: OQ-S19) |
| Live projectors | Python reducers | **still the Python reducers**: only rebuilds use Rust |
| OTel | ledger-py's | the same; the Rust engine emits none |

The inline daily-limit check and the whole request path run in Python in both backends, so the request-path bench is expected to show no difference. That result is part of the deliverable (map).

## 2. Repo contents

```
Cargo.toml · pyproject.toml (maturin)   crate + wheel ledger_replay_rust
src/                                     the engine (§4)
python/ledger_replay_rust/__init__.py    thin Python shim implementing ReplayEngine (§3)
tests/                                   cargo tests + pytest for the shim
Dockerfile                               ledger-py @ exact tag + this wheel (§5)
ledger-bench.ref                         pinned ledger-bench commit (contracts + goldens)
.github/workflows/                       CI (§6)
docs/spec.md
```

**No app code** lives here: no handlers, reducers for live projections, routes or schemas (ADR 0004). Whether the Python shim is a separate module or the PyO3 module itself is an implementation choice.

## 3. Plug-in contract

- Wheel name `ledger_replay_rust`, built with maturin/PyO3.
- Registers an entry point named `rust` in the `ledger_py.replay_engines` group, pointing at an object that implements ledger-py's `ReplayEngine` Protocol (ledger-py spec §11.5):

```python
rebuild(dsn: str, projections: Sequence[str], up_to_position: int) -> dict
# returns {"wall_ns": int, "events": int, "phases_ns": {"read": int, "decode": int, "reduce": int, "write": int}}
```

- Python passes **only a DSN and a range, never event data** (#12). Python computes `up_to_position` (ADR 0003 guard) and **owns the shadow-table swap**. The engine never swaps and never chooses the range.
- ledger-py adds `getrusage` user/sys (which includes rayon threads) and peak RSS to form `RebuildMetrics`, and records `ledger.rebuild.duration` with `engine=rust`.
- How engine errors cross the boundary (exception type, partial shadow tables) is OQ-R2.

## 4. The engine (#12)

Pipeline, per rebuild:

1. **Read.** `tokio-postgres` streams `COPY (SELECT … FROM events WHERE global_position <= $up_to ORDER BY global_position) TO STDOUT (FORMAT binary)`. The column list is OQ-R3.
2. **Decode.** `data` (jsonb) decoded with `serde_json` into typed structs per `(type, schema_version)`, matching `ledger-bench/contracts/events/<Type>.v<N>.schema.json`.
3. **Upcast.** Older schema versions are upcast to the current one before reducing. None exist at v1. Each future upcaster is tested against `contracts/events/upcast-fixtures/<Type>/v<N>-to-v<N+1>.json`, the same fixtures as the Python upcasters.
4. **Reduce.** In memory, a Rust port of ledger-py's reducers, one per projection. Projections may run in parallel on rayon. That is safe because dumps are sorted by primary key. Reducers read only events: no clock, randomness, id generation, time zone, calendar or fees (ADR 0002).
5. **Write.** Binary `COPY FROM STDIN` into `<projection>__rebuild` tables. Who creates those tables is OQ-S23.

Runtime rules:

- The PyO3 function releases the GIL (`py.allow_threads`) for the whole rebuild and runs **its own tokio runtime**. ledger-py runs it on a worker thread behind the async rebuild job, so the API keeps serving.
- `RAYON_NUM_THREADS=4` in the bench (the backend cpuset has 4 vCPUs). The Python engine is single-threaded. The bench reports CPU time beside wall time rather than hiding this difference (#23).
- Per-phase nanoseconds are measured inside the engine and returned in the dict. No OTel in Rust (#27).
- Output must be **byte-identical** to the Python engine's after the golden dump (JCS lines sorted by primary key). The goldens are the referee (ADR 0005).

**What would reopen the design (#12):** if, in the first 10M-event bench, the Rust `read` phase is not clearly smaller than Python's, or `decode` dominates, revisit the feed (for example a typed column projection instead of `jsonb`). No prototype was measured before this decision.

## 5. Image (ADR 0004, #23)

- The Dockerfile installs **ledger-py at an exact git tag** plus this wheel, on the same base image as ledger-py's, and sets `LEDGER_REPLAY_ENGINE=rust`.
- The two backend images differ only by this wheel and that setting. The bench records `wheel_version` and `ledger_py_tag` in every results file (ledger-bench spec §8).
- Where the ledger-py tag is pinned (a file, a build arg) and how it relates to the wheel's version is OQ-R1.
- Same runtime settings as ledger-py in compose: cpuset 2–5, 4 GB, 4 uvicorn workers.

## 6. CI (#24, ADR 0005)

**Required checks on every PR:**

- `cargo test` (including the upcaster fixtures once they exist);
- build the wheel and install it against the **pinned ledger-py tag**;
- **golden replay with the Rust engine** on the `small` corpus at `ledger-bench.ref`, through ledger-bench's reusable `golden.yml`: the dumps must match byte for byte;
- audit checks A1–A3 on the rebuilt projections.

**Not blocking:** the nightly `medium` corpus (`schedule` + `workflow_dispatch`). A failed scheduled run opens or updates one `needs-triage` issue.

**Rollout of a reducer or event change:** ledger-bench (contracts + goldens) → ledger-py (bump its ref) → **this repo** (bump `ledger-bench.ref` and the ledger-py tag, port the change, match the goldens). Until then this repo stays on the old pins, and its CI stays green.

Rust is never tested live against Python in CI.

## 7. Open questions

Shared questions that block this repo too: **OQ-S5** (the projection tables the engine must write), **OQ-S23** (who creates the shadow tables), **OQ-S1** (where the return entry lives, which the reducers must agree on), **OQ-S19** (`/info.backend`). They are in the ledger-py spec.

| Id | Question | Affects |
|---|---|---|
| OQ-R1 | Where the exact ledger-py tag is pinned for the Dockerfile and for CI's "build against the pinned tag", and whether the wheel version tracks it. | §5, §6 |
| OQ-R2 | Error contract: which Python exception the engine raises, and whether it must drop partial `__rebuild` tables or leave cleanup to Python. | §3 |
| OQ-R3 | The exact `COPY` column list and binary decoding of `jsonb` (version byte + text) vs casting `data::text` in the query. | §4 |
| OQ-R4 | Wheel targets: CPython versions (abi3 or per-version) and platforms (linux/amd64 only for compose and CI, or also macOS arm64 for local dev). | §2, §5 |
| OQ-R5 | This repo's untracked `AGENTS.md` says "Rust only on CPU-bound hot paths (replay, settlement, risk rules)". The map and ADR 0004 narrow Rust to the replay engine only. The line should be updated before it is committed. | AGENTS.md |
