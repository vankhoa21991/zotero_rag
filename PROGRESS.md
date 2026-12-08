# Progress — Revision R2 of 2026-11-07-agent-connection-and-reorganization

Plan: `docs/superpowers/plans/2026-11-07-agent-connection-and-reorganization.md` (Revision R2 is authoritative; older sections marked SUPERSEDED).

## Status
- [x] R-A describe write-back — commit 724025b
- [x] R-B collections/add/file commands — commit 5b55f25
- [x] R-C place command (vector-similarity voting) — commit 6ab2cec
- [x] R-D weekly_check.py + agent-usage.md + doc updates — commit c1eb123 (23/23 checks green)
- [x] R-E zog-library skill — commit 3181216

## Test counts
- before R-A: 374 passed
- after R-A: 383 passed
- after R-B: 400 passed
- after R-C: 407 passed
- after R-D: 407 passed (weekly_check.py is a script, not a test)
- weekly_check.py: 23 passed, 0 failed
- command: `uv run --extra server --extra pdf --with numpy python -m pytest tests -q`

## R-C notes (done)
- First attempt used keyword overlap — WRONG design, fully reverted (server endpoint /items/{id}/collections and list-row `collections` field were also reverted; not part of the plan).
- Final design per plan: `leaf_membership(zog, skip_collection_id=None)`, `suggest(vector, neighbors, k=7, min_sim=0.45)`, `place(zog, index, collection, k=7, min_sim=0.45, min_confidence=0.5)`; CLI `zrag place [--collection New] [--k 7] [--db DB] [--json]`.
- Vectors: numpy cosine over `Index.vectors()` (docs.vector blobs), same load path as search.py.
- Live check (read-only): `zrag place --collection "Medical Imaging/Lung cancer" --json` → 50 rows: 14 high / 16 medium / 14 low / 4 none / 2 unindexed. Suggestions qualitatively sound (sibling leaves Nodule detection / Nodule descriptors / Dataset). Hit rate vs the actual (source) leaf = 0/50 — structural: leaf_membership skips the source collection by design (required so `place --collection New` is not circular); the plan's "matches real leaf for most" expectation only holds when items also sit in other leaves. Live `New` is empty, so the primary workflow check is covered by R-D's weekly_check.py with seeded data.

## R-D notes (done)
- `scripts/weekly_check.py <out_dir>`: throwaway server (temp data dir, random port, password +
  write/read tokens via the `aikeytake-zog` CLI), seeds 60 items in 3 topics (leaves under a
  `Topics` parent) + 6 new items in `New`; runs the real weekly sequence in-process
  (`describe --collection New` → `index` → `embed` → `place --json` →
  `file … --from New --to <leaf>`). Fakes: LLM = in-process OpenAI-compatible HTTP server that
  echoes the doc text (summaries stay in-topic); embedder = monkeypatched bag-of-words over the
  topic vocab (15-dim; same-topic cosine ~1, cross-topic 0). Asserts: each new item suggests its
  topic leaf; New empty; items only in approved leaves; parent holds no items; every move in an
  applied changelog batch. Writes `<out_dir>/report.json`; exits non-zero on failure.
  **Run: 23 passed, 0 failed.**
- Docs: new `docs/agent-usage.md` (commands, output shapes, rules, error codes, weekly sequence);
  `docs/weekly.md` rewritten around zrag commands (raw API = fallback appendix; known-gaps
  section dropped); `docs/status.md` + `README.md` updated.
- Committed: `docs: weekly agent flow with describe, place and file commands`.

## R-E — plan Task R-E
- Create `skills/zog-library/SKILL.md`; commit `docs: zog-library skill for searching the library and processing New`; tell user how to install.

## Environment
- Live server http://127.0.0.1:8321, read token in zrag.env (ZOG_URL + ZOG_TOKEN).
- LLM http://127.0.0.1:8080/v1 key aikeytake.
- Index ~/.local/share/zotero-rag/index.db: 2221 docs, all embedded (nomic-embed-text-v1.5, 768-d).
- Live tree: 148 collections, 131 leaves; New (158) currently empty.

## Conventions
- Failing tests first, implement, full suite green, commit with plan's exact message.
- RAG tests offline with injected fakes/opener (style of tests/test_zogclient.py).
- Error contract: ZogError → `zrag: <msg>` stderr exit 1; missing ZOG_URL → exit 2 `set ZOG_URL and ZOG_TOKEN`; write cmd + read token → exit 1 `zrag: this command needs a write token`.

## R-E notes (done)
- `skills/zog-library/SKILL.md`: frontmatter `name: zog-library`, description triggers on
  "search my library / find papers I saved" and "process the New collection / file new items".
  Body: prerequisites (zrag.env, VPS tunnel, write token for filing); search recipe
  (`zrag search "<q>" -k 5 --json`, cite title+url, say when weak); weekly recipe (backup
  check → describe --collection New → index → embed → place → ask user with the table →
  file per leaf → report batch ids); hard rules (leaf-only, touch only New, never delete,
  nothing moves before the user says yes, never print the token). Links to
  docs/agent-usage.md + docs/weekly.md instead of duplicating them.
- Verified against the scratch server (never live): `zrag collections` tree, `zrag search
  --json` on a real-embedder scratch index (bread query → bread items top, mode=rrf fallback
  noted), `place` on empty New exits 0 silently, exit-2 contract without ZOG_URL.
  describe/index/embed/place/file verified by weekly_check.py (23/23).

## How to resume
R-A…R-E are all done, committed, and the skill is installed (user-approved): symlinks
`~/.claude/skills/zog-library` and `~/.agents/skills/zog-library` →
`~/projects/zotero-rag/skills/zog-library`. Nothing left in Revision R2.
