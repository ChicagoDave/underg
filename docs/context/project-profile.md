# Project Profile

**Generated**: 2026-11-16
**Repository**: underg

## Domains

- **Domain Modeling — 1979 World Data (port source)** — `original/UNDERG.BAS`, `original/LOOK.BAS` (vendored 1979 RSTS/E BASIC-PLUS source, read-only reference) decoded by `scripts/extract_world.py` into `extracted/world.json` (87 rooms, 45 objects, 14 directions). This decode, the oracle, and the archived plan records are the inputs a future port starts from. Not a service or app.
- **CLI / Tooling — Interpreter Oracle** — `original/bplus.c` is a hand-written BASIC-PLUS interpreter (C), compiled locally to `original/underg` (gitignored) and spawned as a subprocess by `scripts/oracle-smoke.sh` (golden-diff regression) and `scripts/oracle_run.py` (`run(commands) -> str` and a CLI; each run in a fresh temp directory so `UNDER?.DAT` save files cannot leak between runs). `original/check_data.py` validates the DATA block decodes to 1263 values.
- **CLI / Tooling — World Extractor** — `scripts/extract_world.py` (Python 3, stdlib only) decodes the world tables to JSON; held to the original by `tests/test_extract_world.py` (stdlib `unittest`, 13 tests, expectations anchored in the source or the oracle transcript).
- **CLI / Tooling — Chord Story Toolchain (dormant)** — `@sharpee/devkit` 5.6.0 (provides the `sharpee` CLI), `@sharpee/platform-browser` and `@sharpee/sharpee` at ^5.6.0; Chord language **4.0.1** (`CHORD_LANGUAGE_VERSION` in `node_modules/@sharpee/chord/version.js`). Still installed and exercised only by the six throwaway spikes under `spikes/` (`toolchain-smoke`, `room-name`, `seen-unseen`, `duplicate-names`, `world-shape`, `verb-shape`). The Chord 4.0.1 port itself is archived (see Notes); no live `.story` port exists at the root.
- **API / Service**: not applicable — no server, no routes, no network boundary.

## Tech Stack

- **Language**: C (`original/bplus.c`, the oracle interpreter); Python 3 (local 3.14; `scripts/extract_world.py`, `scripts/oracle_run.py`, `original/check_data.py`, `tests/test_extract_world.py`); Chord (story DSL, language v4.0.1) in `spikes/` only; BASIC-PLUS (`original/*.BAS` — vendored 1979 source, not edited).
- **Runtime**: native binary (compiled oracle `original/underg`); Python 3 interpreter; Node.js (local v25; hosts the `sharpee` CLI for the spikes).
- **Framework**: Sharpee platform 5.6.0 — `@sharpee/devkit` (CLI: build/test), `@sharpee/chord` (compiler, transitive), `@sharpee/branch-tester` (transitive; tree-document card runner). Used by the spikes only.
- **Data layer**: none — no database, no ORM. World state is the decoded `extracted/world.json`.
- **Messaging**: none detected.
- **Test framework**: Python stdlib `unittest` for the extractor; a bespoke bash + diff harness (`scripts/oracle-smoke.sh`) for the C oracle, gating on `tests/golden/oracle-smoke.txt`; `@sharpee/branch-tester` (card-based tree documents) for the toolchain-smoke spike.
- **Test command**: `bash scripts/oracle-smoke.sh && python3 -m unittest discover -s tests && npx sharpee test spikes/toolchain-smoke/toolchain-smoke.story`
  <!-- Verified green 2026-11-16 (oracle golden match; 13 unittest tests; toolchain-smoke 4 cards / 7 assertions). package.json's `npm test` (`sharpee build --test`) runs neither the oracle regression nor the Python suite. The archived port's tests under archive/chord-4.0.1-port/tests/ are frozen and not run in place (they resolve story/ from the root); unittest discovery does not reach them. When a new port lands, retarget the third command from the spike to the real story. -->
- **Build tool**: `cc` (C99, for the oracle — invoked directly in `scripts/oracle-smoke.sh`, no Makefile; `original/build.bat` for Windows); `sharpee build` (Chord compiler, via devkit) for spikes.
- **Package manager**: npm (`package-lock.json` present); no Python dependency manifest (stdlib only).
- **CI/CD**: none detected — no `.github/workflows/`, `Jenkinsfile`, or `.gitlab-ci.yml`.
- **Monorepo**: No — single flat repo; Sharpee is a separate monorepo consumed here only as published npm packages.

## Conventions

- **Test location**: Python tests in top-level `tests/`; oracle golden output in `tests/golden/`; Chord spike tests beside their story as a `<story-name>.tests/` directory (`manifest.json` + card files; only `spikes/toolchain-smoke/` has one, with the legacy `toolchain-smoke.tests.json` still beside it).
- **Test naming**: `test_*.py` for unittest; `oracle-smoke.txt` for the golden transcript; `<story-name>.tests/` for branch-tester trees.
- **Source structure**: content-port-source shape — `original/` (vendored source, oracle interpreter, validation script, reconstruction notes), `scripts/` (extractor and oracle tooling), `extracted/` (decoded world JSON), `spikes/` (one directory per toolchain/gap question, each `<name>.story` + `<name>.config.json`), `tests/` (Python tests, golden transcript), `archive/chord-4.0.1-port/` (frozen retired port: `story/`, `scripts/`, `tests/`, `README.md`).
- **TypeScript strict mode**: N/A — no TypeScript in this repo.
- **Import style**: Python uses stdlib imports with `from __future__ import annotations` (tests add `scripts/` to `sys.path` and import the module directly); C uses `#include`; Chord spikes use fielded `story` headers, `create the <X>` blocks, and `import "<file>"` for sibling `.chord` files.

## Mutation Signatures

### Domain Modeling — 1979 World Data / World Extractor (extract_world.py)
- **Mutation calls**: writing `extracted/world.json` (the extractor's only side effect).
- **Reporting without mutation**: reporting decode counts on stdout without the JSON on disk reflecting them.
- **Test assertions — verify**: assertions on decoded rooms/exits/objects against values anchored independently in `UNDERG.BAS`/`LOOK.BAS` or the oracle transcript.
- **Test assertions — insufficient**: asserting the extractor agrees with its own previous output (would pass on a transposed matrix decode).

### CLI / Tooling — Interpreter Oracle (bplus.c / oracle_run.py / oracle-smoke.sh / check_data.py)
- **Mutation calls**: `original/underg` writing `UNDER?.DAT` save files (cleaned before and after each run by `scripts/oracle-smoke.sh`; confined to a fresh `tempfile` directory per call by `scripts/oracle_run.py`); `oracle_run.py` copying `UNDERG.BAS`/`LOOK.BAS` into that temp directory; the interpreter's in-memory `M%`/`O%`/`X%` array mutations, observable only via the stdout transcript.
- **Reporting without mutation**: any change to `bplus.c`, `oracle_run.py`, or the smoke command sequence not re-verified against `tests/golden/oracle-smoke.txt`; an `oracle_run.py` change that leaves save files behind in the repo or reuses a directory across runs.
- **Test assertions — verify**: `diff -u` between the golden transcript and a fresh run of the real compiled binary with a clean save-file slate (the rule 13a REAL-PATH test; no stub interpreter); for `oracle_run.py`, that two consecutive runs are independent (no `UNDER?.DAT` carried over).
- **Test assertions — insufficient**: "compiled" or "exited zero" without the golden diff; asserting on `oracle_run.py`'s return value against a stubbed subprocess.

### CLI / Tooling — Chord Story Toolchain (spikes; any future port)
- **Mutation calls**: `create the <Entity>` blocks (Chord 4.x: the kind leads every block — `a room`, `a thing`); `change the player to <character>` in a `before the game starts` block; `move <entity> to ...`, `make <actor> wear/take off <item>`, `raise`/`lower` counters; `states:` pairs for world flags; movement (`north to`) and inventory changes driven by stdlib actions or `define action` / `extend action` blocks.
- **Reporting without mutation**: room/object prose printed on `look`/`examine` (including `room name:` text) without any change to player location, inventory, or a named state — narration alone is not a mutation.
- **Test assertions — verify**: branch-tester `states` assertions on post-command world state (player location, inventory, named states), paired with `contains`/`notContains` on the narration that state change produces.
- **Test assertions — insufficient**: `contains`/`notContains` on printed text alone for a command that should mutate world state.

## Notes

No active plan: `docs/context/.current-plan` is absent. The plan `port-underground-v1-chord` is ABANDONED (owner ruling, 2026-11-10; Phases 1-5 DONE, 6-7 ABANDONED, not started) and archived at `docs/work/archive/port-underground-v1-chord/` with its records (`mapping.md`, `original-issues.md`, `deviation-ledger-draft.md`, `chord-gap-g9.md`). The Chord 4.0.1 port it produced is frozen in `archive/chord-4.0.1-port/` (`underg.story` + fourteen `.chord` files, four port-only scripts, three test files; last green at commit `6bf0cfa`); its README says not to copy from `story/` into a new port. A new port is on hold by the owner pending a new Chord version and a code-generation primer. Live at the root: `original/`, `extracted/world.json`, `scripts/extract_world.py`, `scripts/oracle_run.py`, `scripts/oracle-smoke.sh`, `tests/test_extract_world.py`, `tests/golden/`. `scripts/oracle_run.py` has no test of its own. The header comment of `scripts/oracle-smoke.sh` still says "Phases 6-7 generate branch-tester cards from this same binary", which no longer describes any live plan. `package.json`'s description still reads "Chord port of UNDERGROUND V1". `documentationStandard` in `.devarch/descriptor.json` is `always`.
