---
name: rag-ops
description: "Operate and diagnose a configured personal-RAG corpus through its management API: inspect documents and settings, ingest files, run OCR and indexing jobs, manage tags, remove indexed documents, switch vaults, store declared provider credentials, restart the warm query service, run the retrieval eval bench and review its questions, and monitor failures. Use for corpus or runtime operations, not for answering a question from the vault; use personal-rag for retrieval, cited answers, and query comparisons."
---

# RAG Operations

Noetrix version: 0.38.0. The server's `GET /health` reports its own `version`; when the two differ, this playbook may describe endpoints that server lacks, or miss newer ones.

Drive the management API on `http://127.0.0.1:8052` through JSON. Use the query
API on `http://127.0.0.1:8051` only for read-side diagnostics and verification.
Prefer API calls to browser automation.

## Enforce permission tiers

Call `GET /api/schema` before acting. Honor the permission tier attached to each
endpoint and job kind:

| Tier | Obligation |
|---|---|
| `read` | Execute when relevant without mutation approval. |
| `mutating` | State the exact intended change and obtain confirmation before executing. |
| `destructive` | Resolve exact targets and chunk counts, explain that deletion affects the index, and obtain explicit confirmation. |

Treat provider-secret writes, settings changes, uploads, ingest, OCR, retagging,
vault switching, restarts, and index jobs as mutations even when reversible.
Never broaden a confirmation from one target or operation to another.

Never delete source notes, notebooks, or PDFs. Use document deletion only to
remove indexed records and derived data.

## Start and discover the console

Start it the way this install runs:

- **Docker archive:** the launcher in the archive root starts both servers and
  waits until they are ready: `sh start.sh` on macOS and Linux,
  `powershell -ExecutionPolicy Bypass -File start.ps1` on Windows. A remapped
  port is in the archive's `.env` (`NOETRIX_CONSOLE_PORT`).
- **Windows checkout:** `rag console` from the project root; the launcher picks
  the project environment.
- **Any other checkout:** activate the project environment, enter its root, and
  run:

```sh
python -m uvicorn manage_api:app --host 127.0.0.1 --port 8052
```

Probe the management and query surfaces. The `curl` commands in this playbook run as written in bash, zsh and
`cmd.exe`. In Windows PowerShell, type `curl.exe` (plain `curl` there is an alias
for `Invoke-WebRequest`), and send a JSON body with `Invoke-RestMethod` and a
single-quoted `-Body`: PowerShell's quoting breaks the escaped JSON shown here.

```sh
curl http://127.0.0.1:8052/api/schema
curl http://127.0.0.1:8052/api/overview
curl http://127.0.0.1:8051/health
curl http://127.0.0.1:8051/config
curl http://127.0.0.1:8051/providers
curl http://127.0.0.1:8051/schema
```

Read live schemas instead of copying endpoint limits, job parameters, provider
names, counts, or preset names into this playbook.

If the operator has set `RAG_API_TOKEN`, every call except `GET /health` needs
`Authorization: Bearer <token>`: add `-H "Authorization: Bearer $RAG_API_TOKEN"`
to each `curl` call (`%RAG_API_TOKEN%` in `cmd.exe`). A `401` names the token as
the cause. Read it from the environment; never ask for it in chat or echo it,
and never set it through the API: it lives only in `.env`.

When the Noetrix MCP server is connected, prefer its tools to raw HTTP. They
call these same endpoints, carry each one's permission tier, and ask before
every mutating or destructive call: `noetrix_documents`, `noetrix_ingest`,
`noetrix_job`, `noetrix_engines` and `noetrix_set_engine` by name, everything
else through `noetrix_read`, `noetrix_change` and `noetrix_remove`. Setup is in
the project's `docs/mcp.md`.

## Inspect before changing

Use the read layer to resolve exact state:

```sh
curl http://127.0.0.1:8052/api/overview
curl "http://127.0.0.1:8052/api/documents?q=<term>&limit=20"
curl http://127.0.0.1:8052/api/facets
curl "http://127.0.0.1:8052/api/vault/search?q=<url-encoded-query>"
curl "http://127.0.0.1:8052/api/documents/preview?source_file=<source-key>&n=3"
curl http://127.0.0.1:8052/api/jobs
```

Use exact `source_file` keys returned by `/api/documents` for preview, retag, and
delete operations. Never reconstruct them from display labels.

Use `GET /api/vault/tree` and `/api/vault/search` to inspect vault-side files
without assuming a filesystem root. Use `/api/facets` to discover live domains,
courses, tags, and content types.

## Diagnose query behavior from the operations side

Read:

- `GET :8051/config` for effective retrieval defaults, active reranker model,
  device, mode, maximum length, and generation provenance.
- `GET :8051/providers` for configured generation aliases and key readiness
  without secret values.
- `GET :8051/schema` for current presets, rerank modes, comparison limits, and
  request fields.
- `GET :8051/chunks/{id}` for a stable evidence record when
  `lookup_available:true`.
- The `retrieval` echo of a targeted `/search` for what actually ran: `timings`
  and `cold` (a cold call's timings are a one-off load, not steady state),
  `lanes_run`, `hyde_cache`, and `gate` (what the relevance gate dropped).
- `POST :8051/compare` through `personal-rag` for evidence membership/rank and
  provider comparisons.

Distinguish `sources[].id` from `origin_id`. Treat `id` as effective comparison
identity and `origin_id` as indexed/live origin. Expect parent evidence to use
`parent:<id>` and live evidence to be non-dereferenceable.

Never compare raw reranker score magnitudes across methods.

## Manage provider credentials safely

Prefer the `:8052` console's Settings UI for a person entering or replacing a
provider credential. Keep the value out of shell history, process arguments,
terminal transcripts, and agent-visible logs.

Use `POST /api/providers/key` only from a trusted API client. Take the allowed
environment-variable name from `GET :8051/providers`, confirm the mutation, and
treat this as a placeholder request shape rather than a command containing a
real value:

```json
{
  "env": "<declared-api-key-env>",
  "value": "<secret-from-protected-input>"
}
```

Require automation to obtain the value from protected standard input or an
approved secret store, construct the JSON body in memory, submit it directly,
and avoid echoing or persisting the body. Never interpolate a real credential
into an inline curl command.

Use the endpoint's documented clearing form when removing a credential. Never
write a secret into YAML, source control, command logs, skill text, or an
undeclared environment-variable name. Never attempt to read a stored value back;
inspect only presence and compatibility.

For a configured MiniMax M3 Token Plan backend, require the subscription/credits
credential beginning `sk-cp-`. Reject a pay-as-you-go credential beginning
`sk-api-` for Token Plan quota. Preserve prefix-validation errors instead of
bypassing them.

Restart the warm query API after a credential change so it reloads environment
state.

## Change settings deliberately

Read editable fields, current values, allowed choices, and restart requirements:

```sh
curl http://127.0.0.1:8052/api/settings
```

Confirm the mutation, then send only intended dotted keys to
`POST /api/settings`. Do not copy a stale whole-settings payload over concurrent
changes. Respect each field's reported restart policy.

Preflight a cross-encoder before writing `retrieval.cross_encoder_model`.
Switching reranker is a config write plus a `:8051` restart, and every way it
can go wrong used to look identical from the console — the restart simply never
reported ready:

```sh
curl -X POST http://127.0.0.1:8052/api/rerank/check -H "Content-Type: application/json" -d "{\"model\":\"BAAI/bge-reranker-v2-m3\"}"
```

It downloads nothing. Read:

- `usable` — the verdict. Do not persist a model that reports `false`.
- `reachable` / `cached` — whether the hub answers, and whether the weights are
  already local. An uncached model means the next restart pays a download.
- `context_length` vs `max_length` — a configured maximum above the model's own
  limit is a guaranteed failure at query time, not a slow path.
- `warnings` — act on these before persisting.

A model reported unreachable is not automatically missing. A stale or revoked
Hugging Face token makes the hub answer **401**, which surfaces as
"repository not found" for *every* public model; this endpoint distinguishes
that case, so read its explanation instead of concluding the model was renamed.

Validate reranker combinations before persisting:

- Keep `BAAI/bge-reranker-base` at or below its 512-token context limit.
- Use a model's declared hard context limit, not a limit copied from another
  model.
- Configure an HTTP URL/model before choosing `http` reranking.
- Treat invalid model/limit/device combinations as explicit failures.

Set `retrieval.rerank_instruction` only as a durable, corpus-wide ranking
criterion. A criterion for one question belongs in the per-call field that
`personal-rag` owns, not in persisted configuration. It is ignored by
`rerank_mode: lexical`, `none` and `laya`.

Use `lexical` for a model-free low-power profile and `none` only for deliberate
fused-order diagnostics. Do not silently downgrade a failed configured
reranker.

The same writer handles the rerank pool, the ONNX backend and the citation
audit. Each needs a `:8051` restart:

- `retrieval.rerank_pool`: how many fused candidates, best first, the reranker
  scores (`0` = all; a call never gets fewer than its `top_k`). A candidate cut
  here cannot be returned. The shipped value was selected for the in-process
  MiniLM cross-encoder, but the cap applies to every rerank mode and every
  preset: `0` keeps the pre-0.33 ranking, e.g. for `lexical`, `http` or `laya`.
- `retrieval.cross_encoder_backend: onnx` is opt-in. It runs on CPU
  (`retrieval.cross_encoder_device` `auto` or `cpu`), takes only MiniLM-style
  cross-encoders (an Identity activation; any other model is refused when it
  loads), and on first use downloads `retrieval.cross_encoder_onnx_file` from
  the model's own Hugging Face repo, once, into the Hugging Face cache. On the
  development machine it measured slower than torch: measure before persisting it.
- `generation.audit_mode`: `null` keeps the legacy `generation.verify_citations`
  meaning (`true` runs `full`, `false` runs no audit); otherwise `off`,
  `deterministic`, `gated` or `full`. The writer quotes `off`, which YAML would
  read as a boolean. A mode other than `full` next to `verify_citations: true`
  fails startup. `generation.audit.min_coverage` (0 to 1) is the coverage below
  which the deterministic check flags a citation.
- `generation.audit.timeout_s`: for `gated` and `full`, the time limit in seconds
  for each attempt of the audit's model call; the client's own retries come on
  top. With those modes (or profile `strict`) in use, size
  `mcp.timeouts_s.query` and any SDK `timeout` above retrieval + generation +
  about three times this value, and `.compare` above the retrieval of every
  branch plus one generation with its audit (query-mode branches retrieve one at
  a time, then answer at once), or the caller gives up
  before the answers the fail-soft audit keeps. `mcp.timeouts_s` is not a
  Settings key: edit the `mcp:` block in `config.yaml` by hand and restart the
  MCP server, which reads it at start.

With `retrieval.warm_on_boot` on, read `warm_error` on `GET /health` after the
restart: it names a failed warm-up, while the service still serves and the
first request that needs the model tries again.

Verify each of these keys after the restart instead of assuming it took: the
values on disk through `GET :8052/api/settings`, and what ran through a
`/search` echo (`rerank_pool`, `reranked`, `candidates`, `reranker_backend`).

## Switch experimental features on deliberately

Some features are built and tested but unmeasured, so they ship **off**.
`GET /api/settings` lists them under `experimental`: each row carries an `id`, the
config `key` that switches it, a `label`, `what` it does, `why_off`, what stays
`unaffected`, its `surfaces`, and whether it is `on` in the config on disk. Read
`what` and `why_off` to the operator before proposing a switch.

- The flags (`graph.enabled`, `retrieval.laya.enabled`) are ordinary dotted keys:
  confirm, then send them through `POST /api/settings` in the form
  `GET /api/settings` lists. Nothing hot-applies; the response names what to
  restart (`:8051`, and graph mode also reloads the console page). Verify
  afterwards instead of assuming.
- **Laya also needs** the optional `laya` package (deliberately not in
  `requirements.txt`; the refusal message carries the exact pinned install command)
  and a checkpoint under `retrieval.laya.model_dir`;
  `docs/laya-finetune.md` is the manual. Without them the mode is refused with an
  error naming what is missing, never answered by another reranker. The flag alone
  does not prove it works: finish with a targeted `/search` using `rerank:"laya"`
  and read the result.
- **The relevance gate has no console switch.** Its keys are
  `retrieval.relevance_gate.{enabled, scorer, threshold}` in `config.yaml`. An
  enabled gate with no threshold, or an unknown scorer, is a startup error by
  design (`/health` reports `failed`, with the reason). Do not enable it until the
  operator has chosen a threshold on the eval's dev split; the per-call `gate` and
  `gate_threshold` fields on the query API let it be exercised without persisting
  anything.
- Experimental means unmeasured. Do not present either feature as an improvement.

## Enabling codemode

`noetrix_codemode` (the MCP tool that runs an agent-written Python script against an allowlist of read routes) ships off and is Windows only in this version. Turning it on is the operator's decision, never the agent's own: read the "Codemode" section of `docs/mcp.md` to the operator first, its "Does NOT protect against" list in particular, and confirm. Then: `RAG_API_TOKEN` set in `.env` and both services restarted, `mcp.codemode.enabled: true` in `config.yaml`, the MCP server restarted, and a `noetrix_health` call: when the tool is not listed, `tools.not_loaded.noetrix_codemode` names the condition that failed. Do not add a generating or non-read route to `mcp.codemode.allow`. codemode contains a buggy script; it is not a boundary against a hostile one.

## Queue and monitor jobs

Read `job_kinds` from `/api/schema`. Confirm mutating work, then enqueue one
specific job:

```sh
curl -X POST http://127.0.0.1:8052/api/jobs -H "Content-Type: application/json" -d "{\"kind\":\"<job-kind>\",\"params\":{}}"
```

Use the schema-defined parameters for common operations such as:

- PDF, notebook, code, Markdown, canvas/graph, or URL ingest.
- Index append or full rebuild.
- BM25 rebuild.
- Scoped HyPE construction.
- Metadata recalibration.
- The graph-mode seed embedder build (`graph_embed`, see the graph lane below).
- The route pointer sidecar (`route_pointers`, see below).
- A fetch-engine upgrade (`engine_update`, see below).

`engine_update` (`mutating`, `name`: one of the rows of `GET
/api/fetch-engines`) upgrades that one package in the console's own Python
environment and then installs its browser. It changes the runtime, so run
`POST /api/fetch-engines/{name}/check` first (itself `mutating`: it runs a
package-manager dry run against PyPI) and show the user its `changes`
(every package the upgrade would move, from a dry run) before asking for
approval. Inside a container the upgrade lasts only until the image is
rebuilt; there, bump the pin in `requirements.txt` instead.

`route_pointers` (`mutating`, no parameters) rebuilds
`retrieval.route.pointers_file`, the map from each generated chunk to the
primary pages it cites, which `generated_mode: route` reads. It reads the chunk
JSONLs and the vault and never writes a store; `python main.py route-pointers`
does the same from the command line. Run it, with approval:

- after an ingest that adds or changes generated content (maps, summaries);
- after a `provenance.generated_paths` edit and the `stamp-provenance` run that
  follows it, since either changes which rows are generated;
- in each vault after a vault switch. A switch applies nothing until `:8051`
  restarts, so restart it onto the target vault first. Then run the job when
  `GET :8051/health` shows `route` with a null `sidecar` and nonzero
  `generated_rows`. Under a configured `route`, such a vault instead shows
  `/health` `failed` with `RouteUnavailableError` (see the troubleshooting
  table). The sidecar path is a per-vault setting, so one vault's file never
  serves another.

`:8051` loads the sidecar only at startup, so restart it after the job. The
restart is automatic when `webui.auto_restart_rag` is on, which it is not by
default. Then read `route` on `/health`: `sidecar` names the loaded file, and
`with_pointers` counts the generated rows it routes. Agent files and rows with
no readable cite stay unrouted by design, so `with_pointers` below
`generated_rows` is normal.

Retrieval evaluation is not a job kind: the bench is a command line tool (see
below).

Avoid a full-corpus re-embed or unscoped HyPE build without explicit approval
and a reason supported by current corpus state. Prefer scoped append and
metadata operations.

Wait on the returned job ID with one long-poll call instead of a polling loop:

```sh
curl "http://127.0.0.1:8052/api/jobs/<job-id>/log?tail=40&wait=30"
curl "http://127.0.0.1:8052/api/jobs/<job-id>/log?offset=<offset-from-last-read>&wait=30"
```

`wait` (0-60 seconds) returns as soon as the log grows or the job's status
changes, and at once for a job that is no longer queued or running. `tail`
(0-500) returns the last N lines as a terminal shows them, with an `offset` to
resume from. Every response carries `job`, the job record with:

- `elapsed_s`, and `queue_position` while queued (1 = next).
- `progress`: `{done, total, line}` of the CURRENT phase, read from the log (a
  file, a page, a BM25 bar). Quote the line; never present it as the whole
  job's percentage.
- `typical`: `{median_s, runs}` over this job kind's past successful runs, and
  `eta_s` derived from it. Both are null with no history, and `eta_s` is null
  once the job is past its usual time. Report an ETA as "usually takes about X
  (from N runs)", never as a promise: runs of one kind differ in size.

`GET /api/jobs/<job-id>` returns the same record without the log.

Continue until the job reaches a terminal state. Read the log before retrying.
Use retry or cancel only through the corresponding schema-documented endpoint
and permission tier.

Report the job kind, target, terminal state, relevant counts, and any unresolved
error. Never describe queued work as complete.

## Ingest a graph lane deliberately

Canvas ingest is not another file type, and the console does not file it as
one. Two read-only endpoints exist because a graph needs answering questions no
other lane does:

```sh
curl http://127.0.0.1:8052/api/canvas/folders
curl -X POST http://127.0.0.1:8052/api/canvas/preview -H "Content-Type: application/json" -d "{\"include_path\":\"<folder>\"}"
```

`folders` reports which vault trees hold canvases, with counts — scope from that
rather than guessing a path substring. `preview` runs the real loader into a
scratch file, indexes nothing, and reports the chunk and edge counts, the share
of chunks that come out carrying edges, the context-inflation cost, and one
composed sample. Read a preview before queueing an ingest, and report its
numbers rather than predicting them.

Two things to get right:

- **Stamp the metadata.** Canvas filenames rarely carry a course keyword, so an
  unscoped run lands chunks as the generic domain. The preview says so
  explicitly when it would happen. Set `force_domain` / `force_tags`.
- **A scoped run needs its own output file.** The loader truncates whatever it
  writes, so a folder-scoped run pointed at the canonical canvas chunk file
  would shrink it to that folder: the dense index keeps every chunk because
  append upserts, while the sparse index is re-derived from the chunk files and
  loses the rest. The job builder refuses that combination; give a scoped run
  its own file.

`context_depth` above `0` inlines a neighbour's text into each chunk so the
chunk is self-contained. It duplicates text across chunks and inflates the
index. Treat it as a re-ingest decision with a measured cost — the preview and
the ingest log both report the share — not a default worth flipping on.

`#tags` written in an edge label become `tags` of both endpoint chunks on that
canvas's next ingest only while `canvas.label_tags` is true. The flag changes
metadata, never chunk ids or text.

To take one canvas out of the index, use the deletion flow below with its
`source_file`. The vault file stays, and :8051 forgets the chunks only after a
restart.

`POST /api/canvas/suggest_label` asks a language model for one edge's label,
relation, tags and alternatives, from the canvas posted in the body. It writes
nothing: a label reaches the file only through `POST /api/canvas/file`. It
does call a model, and a hosted one may bill, so it is tiered `mutating`.
Report the `backend` and routed `model` it answered with. `GET
/api/canvas/suggest_options` lists the backends, their key status and which
ones read images (`vision`).

### A graph-only seed embedder

`graph.embedding_provider` (null by default) names an embedder for graph
mode's query seeding. Seeding then reads a canvas-only collection,
`<collection>__graph`, which the `graph_embed` job builds. Read its state
before and after any change:

```sh
curl http://127.0.0.1:8052/api/canvas/embedder
```

Report the `verdict` (`off`, `missing`, `building`, `mismatch`, `stale`,
`ready` or `error`) and its `reason` as given.

- `graph_embed` drops and rebuilds that collection from scratch.
- It never writes the main collection or a chunk file.
- It is refused while the key is null, unknown or names the main embedder.
- `POST /api/canvas/reindex` queues it after its append when the key is set.
- Restart :8051 after a build. Until then, a warm :8051 answers a query-seeded
  `POST /graph/expand` with the reason, while `/query`, `/search` and seeding
  by chunk id keep working.

## Measure retrieval with the eval bench

The bench scores labelled questions per named pipeline configuration. It is a
command-line tool, not a console job: run `python main.py bench …` in the project
environment (`rag bench …` with the Windows launcher, which forwards to it). It
builds its own pipeline in-process, so on a small machine do not run it beside the
warm query API, OCR, or another heavy job.

| Subcommand | Does | State it touches |
|---|---|---|
| `bench sample` | Draws seed packs for drafting questions. | Writes `eval/seeds/`. |
| `bench draft --suite S [--n N]` | Drafts questions from that suite's seed pack with an LLM (provider `freellmapi` unless `--provider`). The model writes the question and its nuggets; the gold locator is read off the seed chunk, never written by the model. Resumable. | Appends to `eval/sets/<suite>.yaml`. Calls the provider, and the warm query API (`/search`, `/chunks/{id}`) for twins and for the unanswerable check. |
| `bench validate [--write-cache]` | Checks the question sets against the corpus. | Reads only; `--write-cache` writes `<sets>/.review_cache.json` (whole sets directory, so not with `--suites`). |
| `bench split` | Assigns `dev` / `test` to questions that have none, once. | Rewrites the sets files it changes. |
| `bench run --configs … [--split …] [--limit N]` | Scores configurations: `ladder`, `loo`, `factorial`, or comma-separated names from `eval/configs.yaml`. | Creates `eval/runs/<id>/`; a sealed split also appends to `eval/test_ledger.jsonl`. |
| `bench report <run_dir>` | Re-renders a finished run's `report.md`. | Rewrites that file. |

Rules that matter:

- **Confirm before anything that writes.** State what it will do, then proceed on
  approval. That includes `bench run`, which is slow and RAM-heavy;
  `--configs factorial` is the largest, so prefer a `--limit` smoke run first.
- **A draft is not a verified question.** A drafted record keeps
  `provenance.status: draft` until the operator verifies it in the console's Eval
  tab. Questions the operator writes carry `author: owner` and are reported apart
  from `author: draft`. A suite a draft run left short is topped up by running it
  again (seeds lost to an LLM error are asked again), then by `bench sample` for
  fresh seeds.
- **The test split is sealed.** Use `--split dev`, the default. Never pass
  `--unseal-test`, or `--split test` / `all`, without the operator's explicit,
  specific approval: every opening is logged to the ledger, and the test split is
  meant to be looked at once, after configurations and thresholds were chosen on
  dev. Never edit or delete the ledger or a run record, and never re-run to chase a
  better test number.
- **Exit codes.** `2` is a mistake in the command (`ERROR: …` on stderr: unknown
  suite, missing sets directory, sealed split, nothing to run). `1` means question
  rows failed (read each `error` in `per_query.jsonl`), or, for `bench validate`,
  that a gold file or locator does not resolve. Never describe a partial run as
  complete.
- **Read the report as written.** A ladder step counts only when its paired 95%
  interval excludes zero; a suite marked *diag* is a diagnostic; cold rows are left
  out of the latency percentiles. A configuration that needs an experimental
  feature (`laya-rerank`, `gate-laya`) fails loudly while the feature is off.
- **Run records and question sets quote the vault.** Summarise them for the
  operator; do not paste their text elsewhere.

The review queue is on this API, with the usual tiers. `GET /api/eval/progress`,
`GET /api/eval/questions` (filters `suite`, `status`, `split`) and
`GET /api/eval/questions/{qid}` are `read`. `POST /api/eval/questions/{qid}` with
`{"action": "verify" | "reject" | "edit"}` is `mutating`: it rewrites that suite's
sets file. Verifying is the operator's check that a drafted question is sound, so
do not verify, reject or edit on their behalf beyond the exact question and action
they named. An edit sends the whole replacement `record`, is validated by the same
schema the bench loads with, and cannot change `id`, `suite` or `split`. These
endpoints answer with real status codes (`400`, `404`), unlike the query API's
retrieval knobs.

## Handle uploads and the inbox

Inspect `/api/inbox` before ingesting. Upload only user-approved files:

```sh
curl -X POST http://127.0.0.1:8052/api/upload -F "files=@<local-file>"
```

Use `POST /api/ingest_inbox` with schema-defined metadata, chunking, OCR, and
conflict options. Treat a conflict response as a request to resolve possible
duplicates, not as permission to force ingest.

Use `/api/inbox/delete` only for confirmed inbox cleanup. Do not confuse it with
`/api/documents/delete`, which removes indexed records.

`/api/inbox/delete` deletes files from disk. To take a document out of the OCR
queue without deleting it, call `POST /api/ocrstudio/remove` with a path that
`/api/ocrstudio/files` lists as an import or an inbox PDF or image.
- It moves the file into the vault's `.trash`. Moving the file back restores
  it, together with its OCR Studio work.
- It answers 409 while the file is indexed.
- It is tiered `destructive`: confirm the exact file first.

## Use the import and OCR surfaces

Discover converted/import candidates through the schema and read endpoints.
Use the OCR scan endpoint to inspect which pages need OCR before queueing work.
Use fetch/convert/promote only after resolving exact files and permission tiers.

`POST /api/import/fetch` queues a fetch job whose `backend` is `auto` (the default),
`requests`, `crawl4ai`, `scrapling` or `crawlee`. `auto` tries crawl4ai, then
scrapling, then plain `requests`, using whatever is installed, and **never picks
`crawlee`**: that one is opt-in, by name. It renders the page with Crawlee's
`PlaywrightCrawler` in Chromium, then runs the same HTML-to-markdown conversion as
the others (the `format:"pdf"` print path does not use a backend). A backend that
is not installed, or whose crawl fails, makes the fetch job fail: read the job log,
report the cause, and let the operator choose another backend instead of retrying
with a different one yourself. In a container running as root, `crawlee` also needs
`CRAWLEE_DISABLE_BROWSER_SANDBOX=1` in its environment.

Inspect OCR readiness:

```sh
curl http://127.0.0.1:8052/api/ocr/status
```

The PaddleOCR lane has **three** states, not two, and collapsing them produces
the wrong advice every time:

| Reported | Meaning | Say |
|---|---|---|
| `configured: false` | No sidecar in the config at all. | It is not set up; offer to configure it. |
| `configured, reachable: false` | Nothing answers. | Almost always the container is deliberately stopped to reclaim memory between ingests. **Not a fault.** Offer to start it. |
| `reachable: true, engine_importable: false` | It answers HTTP and cannot OCR. | A real defect in the image. Quote `engine_error`; restarting will not help. |

`engine_importable: null` means unknown — an older sidecar image that predates
the field. Report it as unknown, never as broken: calling a working container
red is its own failure.

The sidecar returns **503** when its engine cannot import, so a bare
reachability test that treats any answer as "up" will file the third state
under the second.

The sidecar runs CPU or GPU on the same port and the same contract, so nothing
in the config distinguishes them. `device` on its `/health` is what tells you
which is running — and a GPU build that quietly fell back to CPU shows up only
as unexplained slowness, so read it before investigating page rates.

### Which ENGINE, which is a separate question from which device

The sidecar serves two, reported as `pipeline` (the default) and `pipelines`
(what this image can actually do):

| | `ocr` | `vl` |
|---|---|---|
| models | PP-OCRv6 detect + recognise | PP-DocLayoutV3 + PaddleOCR-VL-1.6-0.9B |
| output | plain text lines | markdown: headings, `$…$` LaTeX, HTML tables |
| cost | ~3 s/page, ~1.1 GB VRAM | ~30x that, ~7.9 GB VRAM |

Measured on a Pascal 8GB card over dense textbook pages: **`vl` is no better at
prose and roughly 30x slower**, so do not recommend switching a whole ingest to
it for a scanned novel. It wins where the STRUCTURE is the content — it
reconstructs a dynamic-programming table as real HTML with its headers, where
`ocr` returns the same digits with every relationship gone. That is a per-book
judgement (`pdf.paddle_ocr.pipeline`), not a global setting; on a 400-page book
the choice is roughly 20 minutes against 10 hours.

`pipelines.vl.available: false` always carries a `reason`. A CPU image has no
`PaddleOCRVL` at all and needs the GPU image; a GPU image built without the
`paddlex[ocr]` extras needs a rebuild. Quote the reason rather than guessing
which.

A request for an unavailable engine answers **501**. The sidecar never
substitutes the other one, so a page that came back is the engine that was
asked for.

Treat `POST /api/ocr/warm` as a mutating external action: confirm before sending
the tiny real model request because it may allocate or bill the configured
service. A successful warm-up proves that the OCR request path worked, not that
a later full ingest will succeed.

Choose `auto`, `tesseract`, `paddle`, `vlm`, or `none` only when currently
reported as valid. Start external OCR infrastructure through the project's
documented launcher when required; do not invent a model path or endpoint.

Avoid running memory-heavy OCR, evaluation, and query services together when
the host cannot support them.

## Retag indexed documents

Resolve exact source keys and preview representative chunks. Confirm the
metadata mutation, then call:

```sh
curl -X POST http://127.0.0.1:8052/api/documents/retag -H "Content-Type: application/json" -d "{\"source_files\":[\"<source-key>\"],\"add_tags\":[\"<tag>\"]}"
```

Use only schema-supported domain, course, add-tag, and remove-tag fields. Report
matched documents and updated chunks. Restart or rebuild only when the endpoint
or returned message says the warm/sparse state requires it. Read a `409`'s
`error`. A queued or running index job: wait for it, then repeat. A collection
being built: follow the way out it names (a build that was interrupted, or a
`--limit` run, does not finish by waiting). In both cases nothing was changed. A
chunk file that could not be rewritten: some files may already have the new
labels, so repeat the same request once nothing holds the file.

## Delete indexed documents safely

Before deletion:

1. Query `/api/documents` and resolve exact source keys.
2. Read chunk counts and preview representative chunks.
3. Echo the exact deletion set.
4. Explain that vault/source files remain on disk.
5. Obtain explicit confirmation.

Then call:

```sh
curl -X POST http://127.0.0.1:8052/api/documents/delete -H "Content-Type: application/json" -d "{\"source_files\":[\"<source-key>\"]}"
```

Report dense, sparse, and JSONL effects returned by the endpoint. Stop on any
partial failure and surface it; do not hide it with cleanup or a broad rebuild.

## Track and update changed documents (versioning)

Off by default. `GET /api/versions/status` says whether `versioning.enabled`
is on, and every other versions call refuses with a `400` naming that key
while it is off. Switching it on is a settings change: confirm it with the user.

1. Scan: `POST /api/versions/scan` with `{"scope": "all"}` (or `"monitored"`,
   or a vault folder) queues a `versions_scan` job. Wait for it, then read
   `GET /api/versions/changes`. It lists the rows that are not unchanged, each
   with `state`, indexed and current size and mtime, and `updatable` / `why_not`.
2. Documents indexed before versioning are `unknown`. Give them a baseline
   with `POST /api/versions/adopt` and `{"all_unknown": true, "verify": true}`.
   Report the `differs` list: those documents stay unknown.
3. Plan before you update: `POST /api/versions/plan` with
   `{"source_files": [...]}` or `{"all_modified": true}`. Show the user the
   per-file counts (`reembed`, `new`, `vanished`) and every `why_not`.
4. Only after the user confirms, `POST /api/versions/update` with the same
   selection. Send `confirm_embeds: true` only when the user accepted an
   `over_cap` plan. It is index-changing: restart `:8051` afterwards unless
   auto-restart is on.
5. History depth: `POST /api/versions/keep` with
   `{"source_files": [...], "keep": N}`, or `null` for the default
   (`versioning.keep_history`). It is `destructive`: lowering it deletes kept
   versions, so confirm first.

Never pass `allow_unknown` on your own: it updates a document whose indexed
bytes were never recorded. PDFs are detect-only.

## Switch or forget vault registrations

Read `/api/vaults` before switching. Treat `POST /api/vaults/switch` as a
mutation because it snapshots current settings and restores target settings.
Verify the target identity and paths returned by the API before confirming.

A switch carries each vault's own lane chunk files (`*.output_file`), figure,
canvas-backup and map-staging folders, inbox and tree root, and embedder
(`embedding.provider`, `local_model`, both prefixes). After a switch, read the
embedder from `/api/settings` before an ingest or re-embed: it is the target
vault's, not the one you last saw.

Treat forgetting a registration separately from deleting source data or indexed
documents. Follow the exact semantics reported by `/api/schema`.

Each vault keeps its own route sidecar (`retrieval.route.pointers_file`). A
switch applies nothing until `:8051` restarts, and until then `/health`
describes the previous vault. So restart `:8051` onto the target vault first,
then read `route` on `GET :8051/health`. If the target vault has no sidecar,
offer the `route_pointers` job there (see the jobs section). Under a configured
`route`, such a vault shows `/health` `failed` with `RouteUnavailableError`
instead.

## Restart and verify the warm query API

After an operation that changes indexes, loaded metadata, provider credentials,
or restart-required settings, confirm and call the management restart endpoint
reported by `/api/schema`, typically:

```sh
curl -X POST http://127.0.0.1:8052/api/service/restart
```

Poll `GET :8051/health` and read its `state`, not only `ready`:

| `state` | Meaning | Action |
|---|---|---|
| `loading` | Indexes and models still building. | Keep polling. Report progress. |
| `ready` | Warm. | Verify, then report success. |
| `failed` | The build raised. The process deliberately stays up to say why. | Read `error` and `hint`, then the startup log. Do not restart again blindly. |

A build failure is reported, never fatal: the service keeps answering `/health`
and returns 503 with the same reason from every retrieval endpoint, instead of
crash-looping under the supervisor while `/health` answers nothing at all.

When a restart comes back but never reports ready, tail the startup log rather
than guessing:

```sh
curl "http://127.0.0.1:8052/api/service/log?lines=120"
```

This is the other half of the restart lane. Quote the first causal error from
it; a restart that "did nothing" is almost always a build error recorded there.

Then verify with `GET :8051/config`, `/providers`, `/stats`, and a targeted
`/search`. Never claim that a restart or change worked until those checks pass.

## Triage failures explicitly

| Symptom | Action |
|---|---|
| Request rejected before a job ID | Fix schema validation; report that nothing ran. |
| Inbox conflict | Inspect duplicates; use force only after explicit confirmation. |
| Job failed | Read the log, preserve the first causal error, and retry only after correcting it. |
| `Reranking failed:` | Treat it as retrieval, inspect model/limit/device/HTTP settings, and preserve the underlying error. |
| `Reranking failed:` naming `retrieval.laya.enabled` | The experimental Laya reranker is off, or its package or checkpoint is missing. Offer the switch (see the experimental-features section) or let the caller pick another mode; never substitute one silently. |
| `Bad request:`, or an `error` field, on a retrieval call that answered HTTP 200 | A rejected per-call knob, not an outage. Fix the knob; restart nothing. |
| `/health` reports `failed` right after enabling the relevance gate | An enabled gate with no threshold, or an unknown scorer, is a startup error by design. Set the threshold or turn the gate off. |
| A `crawlee` fetch job fails | The package or its browser is missing, or, as root in a container, the sandbox flag is unset. It never falls back to another backend; report the cause from the job log. |
| `bench run` exits `2` or `1` | `2`: a mistake in the command, nothing ran. `1`: some question rows failed; read their `error` in `per_query.jsonl`, and report the run as partial. |
| `bench draft` exits `1` | Some seeds were skipped on LLM or transport errors; its summary counts them. Nothing written is lost. Run it again: those seeds are asked again. |
| `/health` reports `failed`: a collection "was embedded by … but the configured embedder is …" | The embedding fingerprint guard: `embedding.*` no longer describes the embedder that built the collection, and searching would compare vectors from two models. Set `embedding.*` back to the recorded one. Never reach for `rag stamp --force` to clear it: its sample check fails on a mismatched collection anyway, and `--force` exists only for a recorded fingerprint the operator confirms is wrong. |
| Startup log: a collection "has no embedding fingerprint" | It predates fingerprints and is served unchecked. With approval, run `python main.py stamp` once (`rag stamp` with the Windows launcher; add `--collection <name>` for the HyPE question collection): it re-embeds a sample of stored chunks and records the embedder only if they match their stored vectors. It writes a `<collection>.embedding.json` beside the store and changes no vector. |
| `/health` reports `failed` with `UnstampedProvenanceError` | Stored rows the provenance rule calls generated are not stamped `provenance: generated`, so `generated_mode` `drop` or `route` cannot keep them out of the dense lanes; the error names the files. With approval: back up `chroma_db` and the bm25 index first (the Chroma write keeps no `.bak`), then stop `:8051`, `:8052` and Streamlit (`--yes` exits `2` while any of them answers). Run `python main.py stamp-provenance --dry-run` and read its plan, then `--yes`, then `python rebuild_bm25.py`, then restart and poll `/health`. The error names each row `in Chroma but not in the bm25 index` by id, with its file (up to ten, then how many more). A row still reported after the stamp and the rebuild exists only in the Chroma chunk collections, with no JSONL row behind it: with approval, back up `chroma_db`, then remove exactly those ids from the chunk collections. Never delete their source to clear them: that removes its valid JSONL, Chroma, HyPE and parent rows too. The stamp is metadata-only: it never re-embeds and never changes an id. |
| `/health` reports `failed` with `RouteUnavailableError` | `retrieval.generated_mode` is `route`, the store holds generated rows, and no route pointer sidecar exists; `hint` names the fix. With approval, run the `route_pointers` job (or `python main.py route-pointers`), then restart `:8051` and poll `/health` until `route.sidecar` names the file. The build never re-embeds or writes a store. |
| HTTP `409` from `/search`, `/query`, `/evidence_pack` or `/compare` | A per-call `generated_mode: "route"` on a store with generated rows and no route sidecar loaded. It is a real status, not a knob error, and `detail.error` names the same fix: with approval, run `route_pointers`, then restart `:8051` (automatic when `webui.auto_restart_rag` is on). Route also needs `retrieval.sparse_backend: bm25s`, and tantivy is refused first: on tantivy a per-call route is a knob error naming it, never this 409. |
| `bench run` refuses the test split | Working as designed. Do not add `--unseal-test` without the operator's explicit approval. |
| BGE base fails around long inputs | Ensure its configured maximum is no greater than 512. |
| HTTP reranker transport/status/schema error | Fix the external service; do not report a provider outage or silently fall back. |
| Provider key is present but incompatible | Replace it with the declared credential type; never bypass prefix checks. |
| MiniMax returns billing/auth failure | Confirm that the configured M3 Token Plan entry has a compatible `sk-cp-` subscription key and test reachability separately. |
| OCR readiness fails | Inspect `/api/ocr/status`, configured preset, and external OCR service before ingesting. |
| PaddleOCR sidecar reachable but every page fails | Read `engine_importable`/`engine_error`: the engine cannot import. A rebuild fixes it; a restart does not. |
| PaddleOCR sidecar unreachable | Usually stopped on purpose to reclaim memory. Offer to start it; do not report it as a fault. |
| Dense/sparse/JSONL counts diverge unexpectedly | Run read-side integrity checks before proposing a rebuild. |
| Query API shows stale state after a successful job | Restart `:8051`, poll health, and verify a targeted search. |
| Restart returns but `/health` never leaves `loading` | Tail `GET /api/service/log`; report the first causal error instead of restarting again. |
| `/health` reports `state:"failed"` | Read `error` and `hint`, then the startup log. The 503 from retrieval endpoints is the diagnosis, not a transport fault. |
| Every public reranker reports "repository not found" | Suspect a stale or revoked Hugging Face token, not a missing model. `POST /api/rerank/check` distinguishes 401 from genuinely absent. |

Raise errors explicitly. Never turn an unavailable dependency, partial write,
or failed restart into a success message.

## Keep the boundary with personal-rag

Use `personal-rag` to:

- Search and answer from the corpus.
- Inspect stable evidence.
- Compare presets, rerankers, and generation providers.
- Run iterative self-RAG over retrieved chunks.

Use this skill to:

- Change the corpus, metadata, settings, credentials, vault, or service state.
- Run the eval bench, review its question sets, and switch experimental features
  on or off.
- Monitor long-running operational work.
- Diagnose failures that require configuration or corpus action.

After each successful operation, hand verification back to `personal-rag` with
the smallest targeted read that proves the intended outcome.
