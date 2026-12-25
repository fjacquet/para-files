# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.3.1] - 2026-12-25

### Changed

- Dependencies refreshed; the filelock override is no longer needed and was removed.

## [2.2] - 2026-10-24

### Security

- **`make vuln` and the Security workflow now actually scan.** `uvx osv-scanner` never resolved
  (osv-scanner is a Go binary, not on PyPI) and `|| true` hid the failure, so no CI run had ever
  scanned `uv.lock`. `make vuln` now runs `osv-scanner scan source --recursive .` and fails on
  findings; fjacquet/ci v1.6.0 installs a pinned, checksum-verified binary in CI.
- Full `uv lock --upgrade` refresh closes 28 advisories: `pypdf` 6.20.0 → 6.21.2 (9),
  `virtualenv` 21.14.6 → 21.14.13 (12), `brotli` 1.2.0 → 1.2.1 (GHSA-9v8h-qqgm-4m35), `certifi` →
  2026.10.23 (GHSA-6q48-6c7w-9gw2).
- `filelock` 3.32.7 → 4.2.4 for GHSA-v4x8-3wr5-3wq8 (High), GHSA-9vhv-jxww-xfm5 and
  GHSA-567q-5qvw-pf92, through a uv `override-dependencies` because litellm caps `filelock<4`.

## [2.1] - 2026-10-12

Model first (ADR-014): the model reads every non-secret file, only verified ISBN books and pinned rules decide alone, and `--review` goes folder by folder.

### Breaking (migrating from 2.0)

- Unpinned rules no longer move files with `--apply`; they are hints for the model. Add `pin: true` (or `pin: exif` for camera photos) to the rules you trust; `tree --validate` warns about risky pins.
- `PARA_FILES_ISSUERS_GREEN` is removed; drop it from `.env`.
- The verdict cache key changed, so the first preview after upgrading asks the model again (about $5 per 1000 files).

### Added

- The model sees up to 10 of your past decisions for similar file names (names only), so your corrections teach it.
- `pin: true` / `pin: exif` on rules (`rules.yaml`); `tree` shows pinned counts.

### Changed

- ADR-014 (amends ADR-013) records model first; the spec, README, CLAUDE.md and the guides describe the new cascade, bands and hints.
- `--review` goes folder by folder: accept, skip or retarget a whole group, or go through it one by one; `2`/`3` pick the model's alternatives.
- The plan groups yellow files by proposed folder and says how many were decided by hints only; JSON adds `ranked`, `about` and `summary.by_signal`.
- **Model first.** Every non-secret file is read by the model unless a verified ISBN or a pinned rule decides. Unpinned rules and issuers are hints in the prompt; with no key (or the model off) the first hint is shown as a yellow suggestion and never moves alone. **Breaking:** unpinned rules no longer move files with `--apply`; pin the rules you trust. `PARA_FILES_ISSUERS_GREEN` is gone.
- Logs are quiet by default (warnings only, on stderr); `--verbose` shows debug lines.
- The model's prompt carries the file type, page count, title/author/subject, ISBNs, EXIF date, the whole preview (including OCR text), each folder's path, and the rule and issuer matches as hints; it also answers a short 'about'. Cached verdicts are keyed by prompt version, both models and preview size.

### Fixed

- Spreadsheets with a chart sheet, or with a stylesheet openpyxl rejects, get a text preview again (the second are read from their XML with `defusedxml`); pypdf and openpyxl chatter no longer clutters stderr.
- `sort --apply --review` refuses to start without a terminal instead of moving the green files and stopping at the first question.
- A file sent to another folder in `--review` keeps its year (and issuer, when it fits) subfolder instead of landing in the folder root.
- A model answer saved while the book lookup was offline (or the photo had no date) no longer overrides a verified ISBN or a pinned rule on the next run; `explain` now shows the saved model answer that `sort` would use.
- The model's one-line description is stripped of control characters, so a crafted document cannot send escape sequences to your terminal.
- Ctrl-C or end of input right after `?` in `--review` keeps the answers you already confirmed instead of aborting the whole sort.

## [2.0] - 2026-10-11

Stages 3 and 4 of the redesign: a new six-command CLI on the new core, and the old pipeline removed.

### Breaking (migrating from 1.x)

- The old commands are gone. Use `sort`, `explain`, `undo`, `clean`, `tree` and `init` (see `docs/cli/overview.md`).
- Configuration lives in `~/.config/para-files/`: `tree.yaml`, `rules.yaml` and `issuers.yaml` replace `personal_file_tree.yaml`. Settings are the `PARA_FILES_` names in `.env.example`.
- `PARA_FILES_PARA_ROOT` is the folder that holds `0_Inbox`, not the inbox itself.
- No local model (Ollama, MLX). The optional model fallback needs `OPENROUTER_API_KEY`.

### Fixed

- Book subjects match Thema keywords as whole words, and the most specific match wins: "Tax laws" no longer files a book under cloud computing ("aws"), nor "Fiction" + "Algorithms" a novel under programming languages ("go").
- `sort --json` output is valid JSON again: the PDF and MOBI readers import `pymupdf` instead of the deprecated `fitz`, which printed a warning to stdout.
- Spec §4.4: a file is moved or renamed only when its target path differs (books are renamed in place); an undone green move is not yet counted as a miss (decisions log).
- Books whose subject is "medieval history" go to the history folder (Thema `NH`) instead of the library root (the old map used a code that does not exist); a blank subject no longer files a book under computing.
- pypdf is now a `pypdf[crypto]` dependency, which brings `cryptography`: pypdf needs it to read AES-encrypted PDFs (bank statements are often encrypted this way); a test pins it.
- `.env.example` lists the current settings (it still described the removed MLX/LLM configuration).

### Removed (Stage 4)

- The old pipeline (`pipeline`, `mover`, `learner`, `reference_tree`, `classifiers/`, `encoders/`, `learning/`, `taxonomies/`), local AI (Ollama embeddings and local LLM), `config.py`, `types.py`, the Stage 1 `scripts/`, `config/thema.json` and `config/documents.json`, and ten unused `utils` modules. Every remaining module is reachable from the CLI. (6168 source lines left; 645 tests pass offline, 3 OCR tests skipped, from a clean clone.)
- Dependencies `semantic-router`, `einops`, `geopy`, `faker`, `bandit` and `httpx` (no longer a direct dependency; litellm still brings it).
- `.serena/` and `.claude/` are no longer tracked; `.planning/` moved to `docs/archive/planning/`. The root `VISION.md` moved to `docs/archive/vision-2026-10.md`, and the owner's home path in the archived planning notes is now `~/`.

### Changed (Stage 4)

- Thema folder names ship as package data (`para_files/data/thema_l1l2.json`, 234 codes), so books get their folders when para-files is installed from a wheel. A Thema code's folders come from its first one and two characters, so a code missing from the table still gets its level-1/level-2 folders.
- ADR-013 records the redesign and the end of local AI (supersedes ADR-010).

### Changed (Stage 3)

- **New CLI** on the Stage 2 core, six commands: `sort` (preview by default; `--apply` moves green files; `--apply --review` confirms or corrects yellow ones, each answer journaled as a label), `explain`, `undo`, `clean` (junk, empty folders, `--duplicates`; journaled), `tree` (leaves, settings, calibration progress, `--validate`), `init`. Entry point `para_files.cli.app:app`.
- `clean` never leaves the PARA root, never enters dot-folders, keeps bucket and leaf folders, and re-checks duplicates before trashing; `sort` refuses dot-folders and keeps bucket and leaf folders; owner confirmations of files already in place count as labels; `init --apply` is journaled.
- Docs rewritten for the new core and CLI (README, getting started, architecture, configuration, troubleshooting, CLAUDE.md); pages about the old pipeline moved to `docs/archive/`.
- Review fixes: `undo` treats a file already back in place as restored, so a retry after a partial undo finishes the run, and a kept non-empty folder no longer blocks marking it undone; `init` reads `PARA_FILES_PARA_ROOT` and `PARA_FILES_STATE_DIR` before the root has an inbox; `clean --duplicates` keeps the copy outside `0_Inbox` and without a copy suffix, never pairs a file with itself when the given folders overlap, and removes folders that the duplicates leave empty; each confirmed file counts once toward calibration; importing the CLI no longer loads the old pipeline or litellm.

### Removed (Stage 3)

- The old commands (`classify`, `move`, `scan`, `inbox`, `rescan`, `bookstore`, `learn`, `migrate`, `routes`, `issuers`, `add-issuer`, `add-utterance`, `test-route`, `config`, `dedupe`), the `main.py` shim, their tests and docs. The old pipeline modules stay until the Stage 4 purge.
- The `update-formula` release job and the Homebrew formula: the job failed on every release.

## [1.9] - 2026-10-11

### Added (Stage 2)

- **New core (`para_files.core`)**, alongside the old pipeline (the CLI still uses the old one until Stage 3):
  - one `extract()` per file, with the secrets guard first (names, folders below the PARA root, archive entries, content);
  - four signals on leaf ids: case-insensitive rules, books by ISBN (lookups cached; the unused cover lookup is gone), issuers (patterns of 3 characters or fewer match whole words only) and an OpenRouter fallback through litellm (Gemini 3.8 Flash, then Sonnet 5.5, zero data retention on every request);
  - bands with kind caps, and a calibration cap: issuers and the fallback stay yellow until a kind has 100 owner-confirmed decisions;
  - an SQLite cache of verdicts keyed by content hash and config fingerprint;
  - sequential apply: contained, never overwriting, `.trash` for identical files, emptied folders removed, every step journaled (`mkdir`, `move`, `trash`, `rmdir`) with `proposed_leaf` and `decided_by`;
  - `undo` of a run, checked step by step.
- **Core settings**: env > `<config dir>/.env` > defaults. A `PARA_FILES_PARA_ROOT` that points at a bucket (such as `…/0_Inbox`) is refused with a message naming the variable.

## [1.8] - 2026-10-11

### Changed

- **No golden corpus; labels come from the owner's confirmations** — current placement in PARA is not trusted as ground truth, so the golden corpus and the authoritative bake-off are dropped. Signal 4 is Gemini 3.8 Flash (Sonnet 5.5 as fallback) by owner preference. The inbox is sorted progressively: each file the owner confirms or corrects becomes a label in the journal, and issuers and signal 4 stay yellow until a kind has 100 confirmed decisions. Stage 1 now ends with the approved tree and an inbox preview. `build_golden.py`, `run_baseline.py` and `bakeoff.py` stay in the repo, unused.

## [1.7] - 2026-10-11

### Added (Stage 1)

- **Canonical tree loader** — `para_files.core.tree` loads `tree.yaml`, `rules.yaml` and `issuers.yaml` from `~/.config/para-files/` strictly (unknown keys, unknown leaves, duplicate issuer patterns and retention/path mismatches are errors) and reports review warnings. Sanitized examples in `examples/`.
- **Secrets guard** — `para_files.core.secrets.secret_reason()` flags credential, key, recovery-phrase and similar files by name or content; Stage 1 tools never sample or send such files.
- **Config migration seeder** — `scripts/migrate_config.py` drafts `tree.yaml`, `rules.yaml` and `issuers.yaml` from the current PARA tree, the legacy routing rules and `config/documents.json`. It folds legacy twins, name variants, stray retention prefixes and synonym folders (retention prefixes defined by the taxonomy never merge), marks doubtful folders for a later return to `0_Inbox`, proposes a kind and retention per leaf, keeps the legacy pattern-and-extension semantics, and lists recurring inbox families as issuer candidates in `review.md`, and lists skipped folders and loose files. An existing draft is refused unless `--force` is passed, since its `tree.yaml` may hold your edits. Read-only on the PARA root.
- **Golden corpus builder** — `scripts/build_golden.py` samples up to 10 files per leaf (5 per knowledge leaf) from the approved tree into `~/.config/para-files/golden.jsonl`, never crossing into nested leaves and never sampling secret-looking or hidden files (in names, folders included). An existing `golden.jsonl` is refused unless `--force` is passed; a missing PARA root, an `--out` inside the PARA root and a run that samples nothing are refused too. Leaves whose root is a symlink are skipped, and unreadable folders are noted.
- **Evaluation script** — `scripts/eval.py` scores a predictions file against the golden corpus. It reports, overall, per kind and per signal: accuracy, green precision and coverage, yellow/red share, top-3 hit rate, best coverage at ≥ 98% precision, latency and cost per 1000 files. Knowledge rows are suggestions only: their block reports top-3, and the precision curves leave them out. `--baseline` adds the drop-rule figure (combined green coverage and the gain over the baseline), and `--only-predicted` prints its n against the golden n with a warning when they differ. Blank lines are skipped and duplicate or unmatched predictions are counted.
- **Baseline runner** — `scripts/run_baseline.py` runs the old pipeline over the golden corpus through symlinks and maps its categories onto the new leaves, so `eval.py` can score it. Signals 1-3 only (book detector, rules engine, taxonomy; the extension router is excluded), with semantic and LLM off, no OCR rename and geocoding off. ISBN metadata lookups and the LLM endpoint health probe still run (no file content is sent). Read the baseline as a lower bound: path-based rules cannot fire through symlinks, and the old `0264` filename pattern is gone.
- **Bake-off runner** — `scripts/bakeoff.py` runs Gemini 3.8 Flash, Claude Sonnet 5.5 (both at low reasoning effort) or Jev 1.13 over the files the baseline leaves undecided (and over knowledge files as top-3 suggestions). Every cloud request enforces zero data retention. A failed or empty answer is a red row, never a guess. Files outside the PARA root are refused, and secret-looking files are never sent: a secret name is checked on the file and on every folder above it, and secret content in the preview. Ctrl+C and worker errors cancel pending calls and keep every finished prediction. The API key comes from the environment, the working-directory `.env` or `<config dir>/.env`, and retry waits are capped at 60 seconds.

### Changed (Stage 1)

- **Personal reference tree moved out of the repo** — the default is now `~/.config/para-files/personal_file_tree.yaml`; `config/personal_file_tree.yaml` is untracked and still used as a fallback when the personal copy is missing. `$PARA_FILES_CONFIG_DIR` (default `~/.config/para-files`) now also locates the personal reference tree and home `.env`, with one rule shared by the settings loader and `core.tree.config_dir`. Setting it replaces the `~/.config/para-files` location entirely: the personal tree and the home `.env` are no longer read from there. Tests are sandboxed: HOME, the config dir and the working directory point into a temp dir, `.env` loading and inherited `PARA_FILES_*` variables are disabled, and the reference tree is the sanitized fixture, so no test reads the owner's PARA configuration. Two remaining personal identifiers were removed from tracked files.
- **Secrets guard tuned** — content values count only on the same line as their label and never when they are URLs (a bare "Password:" heading or a reset link passes); Keynote `.key` files are allowed while PEM private keys are still caught; `.pub` public keys and tax-record `Identifiants TVA` names pass; `.env` variants with several suffixes are flagged.

### Fixed (Stage 0 safety)

- **OCR rename is off by default** — `ocr_rename.enabled` now defaults to `false`. Before, `scan`, `move --dry-run`, `inbox`, `rescan` and `learn` could rename generic PDFs on disk while classifying. Enable with `PARA_FILES_OCR_RENAME__ENABLED=true`.
- **One failing signal no longer aborts classification** — the pipeline now catches any `Exception` from a classifier (litellm provider errors were not caught), so the next signal runs and the circuit breaker records the failure. Ctrl+C now aborts the run instead of returning a default result that `move` would act on; in parallel runs, queued files are dropped and only files already in progress finish. Ctrl+C during an LLM call or embedding initialization is no longer swallowed either.
- **LLM categories cannot escape the PARA root** — `_sanitize_category` now rejects any category containing a `..` segment or a backslash, even behind an allowed prefix such as `3_Resources/documentation/`.
- **Targets must stay inside the PARA root** — `get_target_path` now refuses any category that resolves outside `para_root` or to `para_root` itself (for example the `generic_folders` rule, which has no destination and used to drop files loose into the root). `inbox` reports such files as errors and continues. `learn` reports such files with a clean error instead of a traceback. `rescan` applies the same check. A PARA subfolder that is a symlink to a folder outside the PARA root is also refused.
- **Moves within a run never overwrite and run one at a time** — parallel `move` could silently replace a file when two files with the same name went to the same folder. Moves are now serialized within the process, `rename_with_date` never reuses a taken name, a final check refuses to replace an existing file, and a suggested filename containing a path is refused. Two para-files runs started at the same time are not coordinated with each other.
- **`bookstore` no longer deletes different books that share an ISBN** — an ISBN duplicate is deleted only when its content is identical to the first file; other editions or scans are kept and reported. Move and rename now run as one step, so two books renamed to the same title cannot overwrite each other. The summary now reports kept and deleted ISBN duplicates separately, and an unreadable file is skipped instead of stopping the run. A duplicate that cannot be deleted is reported as such, not as deleted.

### Removed (Stage 0 safety)

- **`--conflict overwrite`** and `ConflictStrategy.OVERWRITE` — the tool no longer replaces existing files. Use `rename` or `rename_with_date`.

### Documentation

- **Personal tree paths corrected** — `docs/configuration/paths.md` and `docs/cli/config.md` document `~/.config/para-files/personal_file_tree.yaml` (or `$PARA_FILES_CONFIG_DIR`) with the legacy `config/` path as fallback; `scripts/analyze_inbox.py` defaults to the same tree as the classifier.
- **Mission re-grounded** — records file themselves, everything else is suggested. `4_Archives` is defined as the records retention vault ([ADR-012](docs/adr/ADR-012-records-and-para.md), amending ADR-001). The redesign spec gains content kinds, band caps by kind, a secrets guard, per-kind success criteria and the preliminary bake-off results. VISION.md mission and principles updated.
- **Local AI dropped from the redesign** — in the preliminary bake-off, gemma4 on Ollama was the slowest candidate and less accurate than every cloud model (17% exact, 78 minutes for 206 files, 50 server disconnects). Ollama code is removed in Stage 4.
- **Signal-4 candidates: Gemini 3.8 Flash > Claude Sonnet 5.5 > Jev 1.13** — the owner's order of preference, which also breaks ties in the Stage 1 bake-off. Every request enforces zero data retention. In the preliminary run, Gemini and Sonnet beat Jev and Haiku 5.5, which is dropped, mostly on knowledge files (51% and 46% exact, against 33%). None beat the old rules on records.
- **Inbox first, tree cleanup in batches** — the redesign now starts with the inbox. The existing PARA tree is reorganized in batches on demand (one complete folder per batch, quick wins first), following a written cleanup policy: retention prefixes the taxonomy defines never merge, legacy twins fold into their prefixed folder, and doubtful files go back to `0_Inbox`.

### Fixed

- **LLM classifier returning 0_Inbox at 100% confidence** — PDFs with opaque filenames were
  confidently classified to `0_Inbox` by the LLM, bypassing the pipeline's own DEFAULT fallback.
  Three fixes applied:
  - `_parse_response()` now rejects `0_Inbox` — the LLM admitting uncertainty should not count
    as a confident classification
  - System prompt no longer says "If unsure: use 0_Inbox" — replaced with "return confidence 0.0"
  - Removed `0_Inbox` from fallback category list when no valid_categories are provided
- **PDF metadata extraction for non-standard PDFs** — Added pymupdf (fitz) fallback in
  `extract_pdf_metadata()` when pypdf fails with errors like "Could not read Boolean object".
  The fallback extracts title, author, subject, and ISBNs, giving downstream classifiers
  (TaxonomyClassifier, BookDetector) data to work with instead of returning None.

### Changed

- **Parallel move command** — `move` now uses `ThreadPoolExecutor` for concurrent file processing,
  matching the existing pattern in `scan` and `classify`. Significant speedup for large batches
  of files with I/O-bound Ollama calls.
- **Default `max_workers` raised from 1 to 4** — all commands (`scan`, `classify`, `move`) now
  process files in parallel by default. Tune via `PARA_FILES_MAX_WORKERS` env var.

### Fixed

- **Double-classification bug in `move` command** — files were classified twice (once to check
  skip_unclassifiable, then again in `_process_single_move`). Now classified once and the result
  is passed through, giving an immediate 2x speedup for the move command even without parallelism.

### Changed

- **LLM fallback: mlx-lm → litellm/Ollama** — replaced native MLX-LM (Qwen2.5-1.5B) with
  litellm calling Ollama (ministral-3:8b by default). 5x larger model, much better classification
  accuracy for technical documents. Configure via `PARA_FILES_LLM_*` env vars.
- **Embeddings: MLX → Ollama** — replaced mlx-embedding-models with litellm.embedding()
  calling Ollama's nomic-embed-text. Same 768-dimensional vectors, now cross-platform.
- **Removed MLX dependency** — mlx, mlx-lm, and mlx-embedding-models are no longer required.
  Only OCR (Vision Framework) remains macOS-specific.
- **LLM enabled by default** — `PARA_FILES_LLM_ENABLED` now defaults to `true` with
  `ollama/ministral-3:8b` model and `http://localhost:11434` API base.

### Added

- **Placeholder resolver utility** (`para_files/utils/placeholder_resolver.py`): New shared `clean_unreplaced_placeholders()` function replaces three divergent implementations across `rules_engine.py`, `semantic_classifier.py`, and `taxonomy_classifier.py` — eliminates 43 lines of duplicated regex logic and ensures consistent cleanup of `{year}`, `{issuer}`, `{location}`, and other template tokens
- **Pipeline exception isolation tests**: New `TestClassificationPipeline` methods prove that a classifier raising `RuntimeError` or `ValueError` is skipped and the next classifier runs, rather than crashing the entire pipeline
- **Concurrent bookstore conflict resolution tests**: `TestConcurrentIsbnDeduplication` and `TestFileMoverConcurrentConflicts` prove that 5 concurrent workers registering the same ISBN produce exactly 1 winner with no data loss, and that `ConflictStrategy.RENAME` produces unique filenames under concurrent writes
- **Rules engine edge case tests**: 14 new tests in `TestUnicodeAndSpecialCharFilenames` and `TestOverlappingPatterns` cover accented Latin filenames (Résumé, Décompte), CJK filenames, glob metacharacters in filenames (`[`, `]`, `*`), parentheses, ampersand, first-rule-wins ordering, and AND logic (extension + pattern must both match)
- **MLX encoder per-text progressive truncation** (`_encode_single`): Replaces the silent zero-vector batch fallback with a 4-level retry (700 / 400 / 200 / 100 chars) — technical specifications, source code, and symbol-dense documents now receive a real semantic embedding instead of a zero vector

### Fixed

- **`classify` exit code**: exits 1 when any file failed to classify (in JSON, human and parallel output alike), so scripts can detect partial failure; per-file error output is unchanged.
- **PDF classification pipeline bypass**: PDFs (and other document formats) were all routing to `0_Inbox (80% extension_router)` instead of being classified. Three compounding bugs fixed:
  - **ExtensionRouter catch-all blocked LLM** (`extension_router.py`): Added `PASSTHROUGH_EXTENSIONS` frozenset for document formats (`.pdf`, `.docx`, `.xlsx`, `.epub`, etc.) — these now return `None` so downstream classifiers (Semantic/LLM) can handle them instead of being swallowed by the catch-all
  - **SemanticClassifier MIN_CONTENT_LENGTH too high** (`semantic_classifier.py`): Lowered from 50 to 10 — filename fallback content (`"Filename: file.pdf"` ≈ 30 chars) was being rejected
  - **MLX native LLM disabled** (`.env`): Enabled `PARA_FILES_MLX_LLM_ENABLED=true` to activate the local Qwen2.5 LLM fallback via `mlx-lm`; changed default from `False` to `True` so LLM fallback works out-of-the-box
  - **Nested config models ignored .env file** (`config.py`): `MLXConfig`, `LLMConfig`, `LoggingConfig`, and `ExtensionRoutingConfig` did not have `env_file=".env"` — since `load_config()` pre-instantiates them before the root `Config`, they never read `.env` values. Added `env_file=".env"` to all nested `BaseSettings` models
  - **MLX-LM generate API breakage** (`mlx_llm_classifier.py`): Replaced deprecated `temp=0.0` kwarg with `sampler=make_sampler(temp=0.0)` — `mlx-lm >=0.22` removed the `temp` parameter from `generate_step()`, causing `TypeError` at inference time
  - **LLM hallucinated invalid paths** (`mlx_llm_classifier.py`, `pipeline.py`): The Qwen2.5 LLM was producing paths like `C:/Users/...`, `/home/<user>/...`, and `archives/factures/2023/Denver` because the static system prompt lacked real PARA categories. Fixed by building a dynamic prompt with all 49 valid category patterns from `documents.json` and adding `_sanitize_category()` output validation that rejects absolute paths, Windows paths, and categories without a valid PARA prefix
- **File extension case sensitivity** (`file_utils.py`): `FileMetadata.extension` is now normalized to lowercase at construction time — files named `.PDF`, `.EPUB`, `.CHM` are now classified correctly instead of falling through extension checks
- **OCR rename confidence threshold** (`config.py`): Default `OCRRenameConfig.min_confidence` raised from `0.3` to `0.7` — bank statement headers and other low-signal text no longer trigger erroneous file renames
- **Silent ISBN enrichment failures** (`isbn_lookup.py`): Bare `pass` statements replaced with `logger.warning("ISBN description/cover URL enrichment failed for {isbn}: {ExcType} {msg}")` — enrichment failures are now visible in logs with the specific step (description vs. cover URL) that failed
- **Silent PDF page extraction failures** (`pdf_metadata.py`): Bare `except` in the page loop now calls `logger.debug("Failed to extract text from page {N} of {file}: {ExcType} {msg}")` — corrupted or encrypted pages are traceable without flooding logs
- **Missing file misreported as OCR failure** (`pipeline.py`, `file_utils.py`): `FileNotFoundError` in `_ocr_pdf_first_page` is now re-raised instead of swallowed, and `classify_file` checks file existence upfront — OneDrive TOCTOU failures now surface as `FileNotFoundError` rather than a misleading "OCR failed for PDF" log entry

### Added

- **Comprehensive subject mappings for book classification**: Expanded THEMA code mappings to cover all major subject areas
  - Added humanities (philosophy, ethics, religion, aesthetics, logic, metaphysics)
  - Added social sciences (sociology, anthropology, politics, education, psychology)
  - Added arts & literature (visual arts, music, cinema, theatre, poetry, fiction, creative writing)
  - Added history & geography (ancient, medieval, modern history, biographies)
  - 100+ new subject keywords with accurate THEMA classification codes
  - Enables proper classification of educational materials across all disciplines

### Fixed

- **Book detection threshold architecture**: THEMA subject detection now contributes to book scoring
  - THEMA detection moved BEFORE threshold check instead of after
  - Subject identification now adds +0.4 to detection score as a strong signal
  - Fixes issue where low-scoring educational PDFs were rejected before subject analysis
  - Great Courses PDFs now correctly classified by subject matter (Philosophy, Political Science, etc.)
- **Default book classification**: Changed fallback from Computing to Reference/Interdisciplinary
  - Previously all unmatched books defaulted to "U" (Informatique)
  - Now defaults to "G" (Reference/General) for better semantic accuracy
- **Electronics & engineering keywords**: Corrected THEMA codes for electronics subjects
  - Changed from TH (Energy Engineering) to TJ/TJF (Electronic Engineering)
  - Added specific terms: microprocessor, microcontroller, digital logic, circuits, embedded systems
  - Prevents electronics books from misclassifying as philosophy/logic

### Added

- **Smart renaming for CHM and MOBI files**: Files are now renamed using their document title during classification
  - BookDetector now processes `.pdf`, `.chm`, and `.mobi` files
  - **CHM files**: Extracts title from HTML content using 7z extraction
  - **MOBI files**: Extracts title from metadata using PyMuPDF
  - ISBN lookup works for CHM and MOBI files just like PDFs
  - CHM files get base confidence of 0.8 as documentation/help files
  - MOBI files get base confidence of 0.8 as ebook files
  - Extracted titles are sanitized and used as `suggested_name` for file renaming
- **Parallel processing in bookstore command**: 8x faster processing with `--workers` option
  - Default: 8 parallel workers for ISBN extraction and API lookups
  - Thread-safe ISBN deduplication with proper locking
  - Use `-w 1` for sequential processing (old behavior)
- **CHM and EPUB support in bookstore command**: Extended book detection beyond PDFs
  - New `chm_metadata.py`: Extracts ISBNs from Microsoft Compiled HTML Help files using 7z
  - New `epub_metadata.py`: Extracts ISBNs from EPUB files via OPF metadata
  - Bookstore now scans `.pdf`, `.chm`, and `.epub` files automatically
  - Renamed files preserve original extension (e.g., `Author - Title (Year).epub`)
- **Auto-correct date in filenames**: New `auto_correct_date` option for routing rules
  - Detects when filename date (e.g., `201304-Expense.pdf`) differs from content date
  - Automatically suggests corrected filename in ISO format (e.g., `2014-04-Expense.pdf`)
  - Preserves month from filename when content only has year
  - Works with `date_source: "content"` rules
- **YYYYMM filename pattern support**: Added support for 6-digit date format in filenames
  - Patterns like `201304-` now correctly extract as April 2013
  - Previously only YYYYMMDD (8-digit) was supported

### Fixed

- **ISBN lookup now prefers Open Library**: Changed service order from `goob→openl→wiki` to `openl→wiki→goob`
  - Google Books API often returns wrong metadata for valid ISBNs
  - Open Library has more reliable book data
  - Significantly improves coherence matching accuracy
- **Space-separated ISBNs now detected**: Fixed ISBN extraction to catch formats like `ISBN 0 7506 67362`
  - Now uses regex patterns FIRST to find candidates, then validates with isbnlib
  - Previously `isbnlib.get_isbnlike()` missed space-separated formats
  - Significantly improves book detection rate for older publications
- **Rename conflict handling in bookstore**: Files are now renamed with counter suffix when target exists
  - Previously silent skip when `Author - Title (Year).pdf` already existed
  - Now uses `Author - Title (Year)_1.pdf`, `_2.pdf`, etc.
- **Rejection stats in bookstore summary**: Shows breakdown of why books were not detected
  - `No ISBN in file`: File had no ISBN in first 20 pages
  - `API lookup failed`: Google Books API returned no results
  - `Title mismatch`: ISBN lookup title didn't match filename
- **Duplicate books in bookstore command**: Added ISBN-based and content-based deduplication
  - Tracks processed ISBNs to skip duplicate books
  - Uses `FileMover` for content-based duplicate detection
  - Shows summary of skipped duplicates
- **ISBN false positives in bookstore command**: Consolidated ISBN validation logic (DRY)
  - Created shared `find_matching_book_info()` function in `isbn_lookup.py`
  - Both `BookDetector` and `bookstore` command now use the same ISBN coherence validation
  - Prevents false positives from promotional ISBNs embedded in PDFs (e.g., all books getting ISBN 9789786468600)
  - Iterates through all ISBNs found to match filename with lookup title
- **Expense reports routing to wrong year**: Changed `notes_frais` rule from `date_source: "file_modified"` to `date_source: "content"`
  - Files now route based on document content date, not filesystem date
  - Prevents old documents from routing to current year when copied/touched
- **Silenced noisy library logs**: Reduced log spam from third-party libraries
  - **isbnlib**: ISBN lookup 404s no longer spam CRITICAL/WARNING (expected fallback behavior)
  - **pypdf**: "Ignoring wrong pointing object" warnings silenced (common in scanned PDFs)

### Changed

- **ISBN lookup logic refactored (DRY)**: Single source of truth for ISBN validation
  - Moved `is_title_coherent_with_filename()` to `isbn_lookup.py`
  - New `find_matching_book_info()` encapsulates iteration and validation
  - Removed duplicate logic from `book_detector.py` and `bookstore_cmd.py`
- **Pipeline reorder: book_detector before rules_engine**: Books with ISBN now get proper Thema classification
  - Book Detector runs FIRST (96-100% confidence) before Rules Engine (95%)
  - Fixes misclassification of books like "Microsoft Press Exam Ref..." being routed to exam materials
  - Books are now classified via ISBN/metadata/Thema before pattern-based rules can capture them

### Added

- **Technical publisher books rule**: Routes known publishers to books before `*Exam*` pattern
  - Microsoft Press, O'Reilly, Apress, Packt, Manning, Pragmatic, No Starch, Wiley, Pearson, etc.
  - Routes to `3_Resources/livres/informatique` as fallback for books without ISBN
- **Citrix/NetScaler documentation rule**: Prevents NetScaler docs from Microsoft certification routing
  - Patterns: NetScaler, Citrix, XenServer, XenApp, XenDesktop, ADC
  - Routes to `3_Resources/docs/Citrix/{YYYY}`
- **Veeam documentation rule**: Prevents Veeam docs from being classified as insurance/pension
  - Patterns: Veeam, "V 12...", Log Analyzer, Backup Replication, VBR Guide
  - Routes to `3_Resources/docs/Veeam/{YYYY}`
- **Case studies rule**: Marketing/technical case studies no longer route to invoices
  - Patterns: CaseStudy, CustomerStory, SuccessStory
  - Routes to `3_Resources/docs/case-studies`
- **Fujitsu Storage documentation rule**: Prevents Fujitsu storage docs from AVS/pension routing
  - Patterns: Fujitsu Storage, Eternus, Virtual Appliance, Primergy
  - Routes to `3_Resources/IT/Storage/{YYYY}`

### Fixed

- **HP-Technical pattern capturing donation files**: Fixed overly broad regex `[0-9A-Z]{4}-*` that matched year-prefixed files
  - Changed pattern from `[0-9A-Z][0-9A-Z][0-9A-Z][0-9]-*` to `[A-Z][0-9A-Z][0-9A-Z][0-9A-Z]-*`
  - Now requires first character to be a letter (HP product codes start with letters, not years)
  - Prevents `2016-amnesty.pdf`, `2017-unicef.pdf` etc. from routing to `3_Resources/docs/HP-Technical/`
  - Donation files now correctly route to `4_Archives/10y_dons/{issuer}/{year}` via domain KB
- **MLX token limit crash in TechnologyExtractor**: Reduced content limit from 2000 to 400 characters
  - Prevents `IndexError: list index out of range` when text tokenizes to >512 tokens
  - Some texts tokenize poorly (e.g., 700 chars → 800+ tokens), causing model failure
  - 400 chars safely stays under the MLX model's 512 token limit
- **Remaining `%s` logging in pipeline.py**: Converted 2 remaining printf-style log calls to loguru `{}` format
- **EMC document misclassification**: Added comprehensive Dell EMC product portfolio to TechnologyExtractor
  - ~45 Dell EMC products in TECHNOLOGY_DESCRIPTIONS with semantic descriptions
  - ~80 keyword mappings for filename-based detection
  - Categories: Storage (PowerMax, PowerStore, PowerScale), Data Protection (PowerProtect, DataDomain), Legacy (VMAX, VNX, Isilon), HCI (VxRail, VxRack), Networking (Connectrix, SONiC)
  - Added OpenStack as distinct from OpenShift (previously conflated)
  - Prevents XtremIO→Oracle, OpenStack→OpenShift, EMC World→MariaDB misroutes

### Changed

- **Unified logging with loguru**: Replaced standard Python logging with loguru across all 32 source files
  - Console output: Colored, human-readable format
  - File output: JSON Lines to `{PARA_ROOT}/logs/operations.log`
  - Automatic rotation, retention, and compression
  - Thread-safe async writes with `enqueue=True`
- **Removed CleanupLogger**: Custom audit logger replaced by loguru's built-in file logging
- **OCR logs moved to DEBUG level**: Reduced console noise by changing verbose OCR messages to DEBUG
  - "PDF appears scanned, trying OCR" now only shows with `--verbose`
  - "OCR extracted N chars from PDF" now only shows with `--verbose`
- **Streaming rescan command**: `rescan` now processes files as discovered instead of loading all into memory
  - Generator-based file discovery for lower memory usage
  - Reuses single TaxonomyClassifier instance (faster classification)
  - Shows progress every 100 files with live move count
  - Better for large archives (10k+ files)
- **Enhanced rescan logging**: Much more informative output showing exactly what's happening
  - Each moved file shows source filename and full destination path
  - Summary includes category breakdown (moves per category)
  - Errors section shows first 5 failures with filenames
  - Dry-run mode clearly indicates simulated moves

### Added

- **Intelligent PDF OCR triggering**: OCR now evaluates text quality, not just length
  - New `_calculate_text_quality()` function scores extracted text (0.0 - 1.0)
  - Evaluates: alphabetic ratio, word quality, spacing, word length, PDF metadata patterns
  - OCR triggered if quality < 0.3 (garbage/metadata) or length < 50 chars
  - Compares pypdf vs OCR quality and uses the better result
  - Fixes scanned PDFs that pypdf extracts as metadata garbage (e.g., sword.pdf payslip → photos)
- **OCR-based pre-classification file renaming**: Automatically rename generic PDFs before classification
  - Detects generic filenames: `scan_001.pdf`, `IMG_1234.pdf`, `document.pdf`, timestamps, UUIDs, etc.
  - Extracts metadata from OCR text: date (ISO, European, French/English text formats), issuer, document type
  - Renames to descriptive format: `{YYYY-MM-DD}_{issuer}_{type}.pdf`
  - Helps rules engine match on descriptive names instead of generic scanner output
  - New modules: `filename_detector.py`, `ocr_metadata.py`, `smart_renamer.py`
  - Configuration: `ocr_rename.enabled`, `ocr_rename.min_confidence`, `ocr_rename.dry_run`
  - Default: enabled with 30% minimum confidence threshold
- **Configurable logging settings**: New `LoggingConfig` in config.py with customizable options
  - `level`: Log level for file output (DEBUG, INFO, WARNING, ERROR)
  - `rotation`: Size-based rotation (e.g., "10 MB", "100 MB")
  - `retention`: How long to keep logs (e.g., "30 days", "1 year")
  - `compression`: Format for rotated logs (gz, bz2, xz, zip)
  - Configure via YAML (`logging:` section) or env vars (`PARA_FILES_LOG_*`)
- **Fuzzy matching for issuers**: TaxonomyClassifier now uses difflib.SequenceMatcher for typo tolerance
  - Threshold: 85% similarity required for fuzzy matches
  - Confidence penalty: 95% of base confidence for fuzzy matches
  - Handles OCR errors and misspellings (e.g., "Swicom" → "Swisscom")
  - Fuzzy matches tracked in extracted_params: `fuzzy_match`, `fuzzy_similarity`
- **PDF metadata for classification**: TaxonomyClassifier now uses PDF author/title/subject for better matching
  - PDF author is checked first for issuer matching (most reliable source)
  - PDF title/subject are prepended to content for keyword matching
  - New fields in FileMetadata: `pdf_title`, `pdf_author`, `pdf_subject`
  - extract_file_metadata() now extracts PDF metadata automatically
- **Retention-based folder prefixes**: TaxonomyClassifier now adds retention policy prefixes to folder names
  - `10y_` for 10_years retention
  - `5y_` for 5_years retention
  - `ctr_` for contract_duration
  - `2y_` for warranty_2_years
  - `ret_` for retirement
  - Permanent folders have no prefix (go to 3_Resources)
  - Example: `4_Archives/fiscalite/{year}` → `4_Archives/10y_fiscalite/{year}`
  - Retention info now included in `extracted_params` of ClassificationResult
- **Updated documents.json with retention prefixes**: All 48 document types now have `para_pattern` with retention prefix
  - Automated update script at `scripts/update_documents_json.py`
  - Enables visual identification of retention requirements in folder structure
- **Retention rules for additional folders**: Added retention configuration for:
  - `agriculture` (contract duration)
  - `assurances` (contract duration)
  - `comptabilite` (10 years)
  - `correspondance` (permanent → 3_Resources)
- **Rewritten `migrate` command**: FAST folder-based migration with PARA relocation
  - Renames folders to add retention prefixes (e.g., `fiscalite` → `10y_fiscalite`)
  - Moves permanent folders to `3_Resources/` (no prefix needed)
  - Moves time-limited folders to `4_Archives/` with retention prefix
  - O(folders) instead of O(files) - completes in seconds, not hours
  - **Executes by default** - use `--dry-run` for preview mode
  - Filter by category (`--category fiscalite`)
  - JSON output for scripting (`--json`)
  - **New: `--merge` flag** for merging folders when destination already exists
    - Moves unique files to destination
    - Removes duplicate files (identical content)
    - Renames conflicting files with `_from_archives` suffix
  - Example: `uv run para-files migrate /path/to/PARA`
- **New `rescan` command**: Re-classify files already in PARA archives (SLOW)
  - Per-file classification for fixing misclassified documents
  - Use when taxonomy changed or files need reclassification
  - **Executes by default** - use `--dry-run` for preview mode
  - Same options: `--category`, `--json`, `--cleanup`
  - Example: `uv run para-files rescan /path/to/PARA`

### Fixed

- **HEIC photo misrouting during rescan (Part 2)**: Photos were still misrouting to certifications folder
  - Root cause: `source: "0_Inbox"` constraint on photos/videos/screenshots rules blocked matching during rescan
  - Fix 1: Removed `source:` constraint from `photos`, `videos`, `screenshots` rules (extension-based rules don't need source restriction)
  - Fix 2: Added `MEDIA_ONLY_EXTENSIONS` in file_utils.py to skip OCR for pure media files (defense-in-depth)
  - OCR on photos could extract misleading text (e.g., photo of certificate → "certification" keyword → misroute)
- **Comprehensive routing rules validation**: Reviewed all 216 routing rules for consistency
  - Removed duplicate `amiante_docs` rule (consolidated into `amiante_documents`)
  - Removed `*VTSP*` pattern from `vmware_docs` (VTSP is a certification, not documentation)
  - Removed overlapping patterns: `*[Bb]ateau*` from `loisirs_voile`, `*[Cc]over*[Ll]etter*` from `lettres_accompagnement`
  - Fixed `amiante_documents` destination to include `{YYYY}` for date-based organization
  - Added clarifying comments throughout YAML for maintainability
- **Photo/image routing during rescan**: Photos and images were being misrouted to fiscal folders
  - Root cause 1: `rescan` command bypassed RulesEngineClassifier by using TaxonomyClassifier directly
  - Root cause 2: `source:` constraint in routing rules was never enforced
  - Fix 1: `rescan` now uses full ClassificationPipeline with all classifiers in priority order
  - Fix 2: RulesEngineClassifier now validates `source:` constraint (e.g., files must be in `0_Inbox`)
  - Added `CAT_10_MEDIA` category in documents.json for photos, videos, and screenshots
  - Removed duplicate routing rules in personal_file_tree.yaml (vmware_documentation, credit_agricole, etc.)
- **CI/CD ruff compliance**: Added `# noqa: BLE001` comments to intentional broad exception catches
  - Defensive error handling for external tools (OCR, pandoc, exiftool, MLX)
  - Prevents pipeline crashes from unexpected external tool failures

### Changed

- **CLI commands execute by default**: All file-operation commands now execute immediately
  - Use `--dry-run` flag to preview changes without executing
  - Affected commands: `migrate`, `rescan`, `clean`, `dedupe`, `move`, `init`
  - More intuitive UX: commands do what they say by default
- **THEMA book classification**: Book detector now uses official THEMA v1.6 international book classification
  - Replaces custom technology categories with standardized THEMA codes
  - PARA paths now use hybrid naming: `{CodeValue}_{ShortName}` (e.g., `3_Resources/livres/U_Informatique/UB_Programmation`)
  - Max 2 hierarchy levels for cleaner paths
  - Accents removed for filesystem compatibility (é→e, ç→c)
- **Centralized filename sanitization**: New `filename_sanitizer.py` utility for all filename/path operations
  - Handles all invalid characters: `, # " * : < > ? / \ |`
  - Used by book detector, geolocation, and Thema path building
  - New `thema_lookup.py` service for subject-to-THEMA code mapping
  - Supports computing, business, and science subject mappings
  - Result includes `thema_code` in extracted_params for traceability
- **New routing categories**:
  - `billets_avion` - Flight tickets with airline issuers (Swiss, Lufthansa, etc.)
  - `documents_voyage` - Travel documents (ESTA, Visa applications)
  - `conferences` - Professional conference registrations
  - `voyages` (hotels) - Hotel invoices with issuers (Radisson, Hilton, Marriott, Accor, etc.)
- **Filename date extraction**: New `date_source: "filename"` option extracts year from filenames
  - Supports patterns: `YYYY-MM-DD`, `YYYYMMDD`, and standalone `YYYY`
  - Used for conferences to avoid incorrect file modification dates
- **Content date extraction**: New `date_source: "content"` option extracts year from PDF content
  - Prioritizes fiscal year patterns (`Année fiscale`, `Exercice`, `Fiscal Year`)
  - Falls back to filename patterns, then removes `{YYYY}` from path if not found
  - Used for certificates where year is in document content
- **SONiC networking documentation routing**: Dell SONiC documents now route to Dell-EMC docs
  - Added `*[Ss]onic*` and `*SONiC*` patterns to dell_emc_documentation rule
  - Added `SONiC` and `Networking` to known_technologies
- **Issuer-based routing for IFU documents**: Bank documents now route by bank name
  - New `{issuer}` placeholder in routing rules for dynamic issuer extraction
  - Added `RuleIssuer` model in types.py for pattern-based issuer matching
  - Word boundary matching for accurate issuer detection (avoids "UBS" in "CLUBS")
  - IFU documents route to `4_Archives/banques/{issuer}/{YYYY}` (e.g., `Credit_Agricole/2023`)
  - Supported banks: Credit Agricole, BNP Paribas, Société Générale, LCL, Boursorama, Fortuneo
- **CAMT.053 bank statement routing**: ISO 20022 XML bank statements now route by bank
  - New `camt_statements` rule for CAMT.053 files
  - BIC code detection (BCVLCH2L, POFICHBE, UBSWCHZH, etc.)
  - Routes to `4_Archives/banques/{issuer}/{YYYY}` (e.g., `BCV/2025`)
- **Red Hat documentation routing**: Red Hat technical documents now route with technology subfolder
  - Patterns: `*[Rr]ed*[Hh]at*`, `*RH-*`, `*RHEL*`, `*[Oo]pen[Ss]hift*`, `*[Aa]nsible*`, `*AAP*`, etc.
  - Routes to `3_Resources/docs/Red_Hat/{technology}`
  - Known technologies: RHEL, OpenShift, Ansible, AAP, Satellite, JBoss, Ceph, Quay, ACM

### Changed

- **documents.json patterns simplified**: Removed `_perm` suffix from `3_Resources` patterns
  - Resources folder = permanent by definition, no suffix needed
  - Example: `3_Resources/administratif_perm/identite` → `3_Resources/administratif/identite`
  - Archives still use retention suffixes: `_10y`, `_5y`, `_ret`, `_ctr`

### Fixed

- **Bug: `required_context` not loaded**: TaxonomyLoader was not loading `required_context` from documents.json
  - This caused false positives like hotel invoices matching "spectacles" due to "ticket" keyword
- **False positive "Zurich"**: Insurance issuer patterns now require "Zurich Versicherung/Insurance/Assurance"
  - Previously matched airport/city name in flight documents
- **False positive "Visa"**: Credit card keyword changed from "Visa" to "Carte Visa"
  - Added `required_context` for banking terms to prevent ESTA matches
- **False positive "certificat"**: Certificate patterns refined to exclude 3e pilier attestations
  - Removed generic `*[Cc]ertificat*` pattern
  - Added vendor-specific patterns: `EMC *[Cc]ertif*`, `VMware *[Cc]ertif*`, etc.
- **False positive "chat"**: Animaux category now requires animal-related context
  - Previously matched networking documents (SONiC) containing "chat" word
  - Added `required_context` with animal-specific terms (animal, vétérinaire, vaccination, etc.)
- **Year extraction 1976**: Previously extracted birth year from 3e pilier documents
  - TaxonomyClassifier now prioritizes fiscal year patterns in content
- **Year extraction with parentheses**: Filenames like `E-IFU - 2023(...)` now extract year correctly
  - Extended regex separators to include `(` and `)` characters
  - Previously failed for files like `E-IFU - 2023(31_12_2023).pdf`
- **European date formats in filenames**: Added support for DD_MM_YYYY, DD-MM-YYYY, DD.MM.YYYY
  - Previously only supported YYYY-MM-DD and YYYYMMDD formats
- **Enhanced fiscal year extraction from content**: Added many French fiscal patterns
  - Now matches: "réalisées en 2023", "perçus en 2023", "versés en 2023", "payés en 2023"
  - Also: "année 2023", "période 2023", "déclaration 2023", "IFU 2023"
  - Changed `ifu_documents` rule (formerly `banques_france`) to use `date_source: "content"` for accurate fiscal year
- **Bug: issuers not loaded from YAML**: `ReferenceTree._parse_routing_rules()` wasn't loading `issuers` field
  - Added parsing of `issuers` and `known_technologies` fields from routing rules
  - BIC codes like `BCVLCH2LXXX` now match patterns like `BCVLCH2L` (prefix matching)
- **False positive "Don"**: English "don't" was matching French "Don" keyword for donations
  - Changed keywords from generic "Don" to specific phrases: "Reçu de don", "Confirmation de don", etc.
  - Added `required_context` with French donation terms (reçu, attestation, déductible, merci, etc.)
- **CRITICAL: Prevented file deletion when source=destination**: Files already in correct location were being deleted as "duplicates"
  - Added safety check in `FileMover.move()` to skip when source.resolve() == destination.resolve()
  - Added defense-in-depth check in `_handle_duplicate()` with warning log
  - Files now return "skipped" with message "File already in correct location"
- **False positive "Orange"**: Color "orange" in product descriptions was matching Orange telecom
  - Changed pattern from generic `"Orange"` to specific: `"Orange France"`, `"Orange SA"`, `"orange.fr"`, etc.

### Changed

- **Pipeline v2.0**: Simplified from 6 signals to 4 signals for classification
  - Removed: ValidatedDB, DomainKB, SemanticRouter, LLMFallback (Ollama)
  - Added: TaxonomyClassifier, MLXLLMClassifier (native MLX-LM)
  - New signal order: RulesEngine (95%) → BookDetector (92%) → TaxonomyClassifier (90%) → MLX-LLM (60%)
- **Taxonomy-based classification**: Unified issuer + keyword matching via `documents.json`
  - Replaced separate DomainKB and SemanticRouter classifiers
  - All issuers migrated from YAML to JSON taxonomy
  - Word boundary matching for accurate issuer detection
- **MLX-LM native inference**: Replaced Ollama server with in-process MLX-LM
  - No external server required
  - Lazy model loading for fast startup
  - Supports mlx-community models (Qwen, Phi, Llama)
- **CLI refactoring**: Split `main.py` (1818 lines) into modular `cli/` package
  - One file per command (~400 lines max each)
  - Shared utilities in `cli/shared.py`
  - Backward compatibility maintained via re-exports
  - All 656 tests pass without modification
- **Move command**: `--cleanup-empty` now enabled by default (use `--no-cleanup-empty` to disable)

### Added

- **New routing rule**: `immobilier_france` for French real estate documents (SAFER, notaire, cadastre)
- **70+ new known issuers** from pre-classified invoice folders:
  - Banques: American Express, SwissQuote, Neon, TradeDirect, Credit Agricole...
  - Téléphonie: UPC, Orange, SFR, Bouygues Telecom, Cegetel...
  - Energie: EDF, ERDF, GDF, Engie
  - Matériels: digitec, Brack, Conrad, Hornbach, Apple, Nespresso...
  - Santé: M-Thérapies, Silhouette, Ostheopathe
  - Transport: AirFrance, Hertz, europcar, ByJuno...
  - Licences: Abbyy, Commvault, Crashplan, PearsonVue...
  - Dons: Unicef, Amnesty, Wikimedia, Croix Rouge, Rega...
- **Health reimbursement routing**: Extended patterns for `*Remboursement*invoice*`, `*M-Thérapies*`
- **Technology extraction for documents**: MLX-based semantic matching for technology categorization
  - New `TechnologyExtractor` utility class with dual-strategy detection
  - Filename pattern matching for fast detection (95% confidence)
  - Content-based MLX semantic similarity for accurate detection
  - Supports 25+ technologies: MariaDB, PostgreSQL, Kubernetes, VMware, Docker, etc.
  - Used for `{technology}` placeholder in routing destinations
  - BookDetector refactored to use TechnologyExtractor (removes code duplication)
- **Dell-EMC documentation routing**: Automatic classification with technology subfolders
  - Patterns for PowerFlex, PowerStore, VxRail, Unity, Isilon docs
  - Dell document prefix `H[0-9]*_*` detection
  - Technology extraction routes to `3_Resources/docs/Dell-EMC/{technology}`

### Fixed

- **MLX encoder token limit handling**: Improved error recovery for texts exceeding model's token limit
  - Default `max_chars` increased to 1000 (from 700) for better content coverage
  - Added `fallback_chars` (700) for automatic retry on IndexError
  - Uses `logging.exception` for better error diagnostics

### Added

- **Parallel file processing**: Configurable multi-threaded classification for faster processing
  - New `max_workers` configuration option (default: 1, max: 16)
  - Set via `PARA_FILES_MAX_WORKERS` environment variable or in config
  - `classify` and `scan` commands support parallel processing
  - `move` command remains sequential for file operation safety
  - Thread-safe lazy loading of MLX encoder with double-check locking
  - Thread-safe SQLite geolocation cache with RLock synchronization
- **Intelligent Inbox Cleanup** (`clean` command): Automated cleanup of temporary and junk files
  - Removes Apple temp files: `.DS_Store`, `._*` (AppleDouble), `.Spotlight-V100`, `.Trashes`
  - Removes Windows temp files: `Thumbs.db`, `desktop.ini`
  - Removes editor backup files: `*~`, `.swp`, `.swo`
  - Optional `.nfo` file cleanup with `--nfo` flag
  - Empty directory removal with bottom-up traversal
  - Audit logging to JSON (`--log` option)
  - Full dry-run support with `--dry-run`
- **NFO file parser**: Extracts classification hints from `.nfo` files
  - Parses title, category, year, author, publisher, language, tags
  - Multi-encoding support (UTF-8, CP437, Latin-1, Windows-1252)
  - Automatic association with media files
- **Move command enhancements**:
  - `--skip-unclassifiable`: Skip files that cannot be classified instead of warning
  - `--cleanup-empty`: Remove empty directories after moving files
- **Automatic duplicate detection**: Smart deduplication when moving files
  - Compares files with same name by SHA256 hash before moving
  - Deletes source file if identical to destination (avoids creating `file_1.txt`, `file_2.txt`)
  - Quick size check before expensive hash computation
  - Enabled by default, can be disabled with `deduplicate=False`
  - Full dry-run support showing "would delete duplicate"
- **Dedupe command** (`dedupe`): Cleanup suffixed duplicate files
  - Scans for files with `_N` suffix (e.g., `file_1.pdf`, `document_2.txt`)
  - Compares with original file by SHA256 hash
  - Deletes suffixed duplicates if content is identical
  - Keeps files with different content (reports them in verbose mode)
  - Supports `--dry-run`, `--recursive`, `--json`, `--verbose` options
- New utilities in `para_files.utils`:
  - `cleanup.py`: Junk file detection and deletion
  - `nfo_parser.py`: NFO file parsing with encoding fallback
  - `cleanup_log.py`: Audit logging for cleanup operations
- **Geolocation for photos and videos**: Photos and videos with GPS EXIF data now include location in the destination path (e.g., `4_Archives/photos/2024/Switzerland/Geneva/06/IMG_1234.jpg`)
  - Separate `{country}` and `{location}` placeholders for flexible path configuration
  - Uses reverse geocoding via Nominatim/OpenStreetMap
  - LRU-cached lookups for efficiency
  - Graceful fallback when no GPS data or lookup fails
- **Makefile**: Standardized build automation
  - `make all`: Full pipeline (deps, setup, lint, format, typecheck, test)
  - `make quality`: Quick lint + typecheck
  - `make fix`: Auto-fix linting issues
  - `make test-cov`: Run tests with coverage
  - `make clean`: Remove build artifacts
- **Book detector classifier** (Signal 2.5, 92% confidence): Intelligent detection of technical books in PDF format
  - Multi-signal analysis: ISBN extraction, PDF metadata, content structure, file size
  - ISBN lookup via Google Books/Open Library for book enrichment
  - Automatic technology categorization (Python, JavaScript, Kubernetes, etc.)
  - Routes books to `3_Resources/livres/{technology}`
- New `BOOK_DETECTOR` classification source for book detection results
- `geopy` dependency for GPS reverse geocoding
- Comprehensive test suite for book detection (83 new tests, 621 total)
- New routing rules based on inbox analysis:
  - `.dng` (Adobe DNG raw) extension added to photos
  - VMware documentation routing (`*VMware*`, `*vSphere*`, `*vSAN*`, etc.)
  - Training certificates routing (`*Certificate*`, `*Completion*`, `*Badge*`)
  - Software licenses routing (`.lic`, `.license`, `.key` extensions)
  - Financial transactions CSV routing
  - French tax documents route (`impots-france`)
  - TV redevance route with Serafe/Billag issuers
- New known issuers:
  - Transport: Mobility, mobility-genossenschaft (car sharing)
  - Redevances: Serafe, Billag (TV/radio tax)
- **documentation-master** Claude Code skill for documentation guardianship and onboarding:
  - Developer onboarding guide with environment setup and codebase orientation
  - User onboarding guide with quick start and common workflows
  - Documentation templates for README, CHANGELOG, docstrings, and PRs
  - Audit checklists for quick, weekly, monthly, and pre-release reviews
- GitHub Actions CI workflow with macOS-14 runner (Apple Silicon)
- New 2_Areas routes for personal collections:
  - `perso-photos`: Collection photos personnelles
  - `perso-notebooks`: Notes personnelles (OneNote, carnets)
  - `perso-mindmaps`: Cartes mentales (xmind)
  - `perso-wallpapers`: Fonds d'écran
- New 3_Resources routes with organized structure:
  - `livres/{technology}`: Livres techniques par technologie (Ansible, Python, Go, etc.)
  - `cours/{topic}`: Formations et cours par sujet (AI, Cloud, Security, etc.)
- Known technologies for livres: 19 categories (Ansible, C++, Cloud, Containers, etc.)
- Known topics for cours: 19 categories (AI, Automation, Cloud, Containers, etc.)
- GitHub Pages documentation site with Jekyll
- Dependabot for automated dependency updates
- MIT LICENSE file
- CONTRIBUTING.md with development guidelines
- Architecture documentation with Mermaid diagrams
- New routes in reference tree (from all-files.txt analysis):
  - `factures-materiels`: Shopping/retail invoices (fnac, Migros, Manor, digitec, etc.)
  - `factures-prevoyance`: Pension documents (2e/3e pilier, LPP, libre passage)
  - `factures-enfant`: Children expenses (crèche, garderie, activités)
  - `factures-voyages`: Travel documents and invoices
  - `salaires`: Salary archives by employer/year
- New known issuers:
  - Assurances: Generali, SwissCaution, Swiss Life, Maif, Allianz, ECA
  - Cloud: SwitchPlus, Azure, Infomaniak, AWS, OVH, Hetzner
  - Santé: CHUV, HUG, Pharmacie
  - Materiels: fnac, Migros, Manor, coop@home, digitec, Galaxus, Nespresso
  - Prévoyance: Generali, Vaudoise, Swiss Life, Retraites Populaires, PUBLICA
  - Enfant: Commune de Montreux, Leukerbad Skischule
  - Voyages: ebookers, Interhome, Ulys, Kontiki, airlines

### Documentation

- Fixed Jekyll just-the-docs navigation structure:
  - Created missing parent pages: `cli.md`, `tasks.md`, `configuration.md`, `troubleshooting.md`, `advanced.md`
  - Added `has_children: true` to parent pages enabling proper sidebar navigation
  - Fixed broken links in `index.md` (mlx-embeddings, custom-classifier)
  - Standardized `nav_order` across all parent pages for logical menu ordering

### Changed

- Moved `personal_file_tree.yaml` to `config/` folder
- Centralized configuration defaults in `config.py`
- LLM fallback now uses configurable content preview chars
- Enhanced `factures-cloud` route with AWS, Azure, Infomaniak utterances
- **Breaking**: Changed all factures patterns from `{year}/Category/{issuer}` to `Category/{issuer}/{year}` for better folder organization
- **Breaking**: Restructured archives for proper PARA semantics:
  - `banques` → `4_Archives/banques/{issuer}/{year}` (bank statements, not invoices)
  - `impots` → `4_Archives/impots/{year}` (tax declarations)
  - `prevoyance` → `4_Archives/prevoyance/{issuer}/{year}` (pension attestations)
  - `voyages` → `4_Archives/voyages/{destination}/{year}` (travel documents)
  - `dons` → `4_Archives/dons/{organization}/{year}` (donation receipts)
  - Only actual invoices remain under `factures/`

### Fixed

- Hardcoded content preview limit in LLM fallback classifier

## [0.1.0] - 2025-12-26

### Added

- Initial release with 5-signal classification pipeline
- MLX semantic routing using `nomic-embed-text-v1.5` embeddings
- PARA folder structure support (Projects, Areas, Resources, Archives)
- CLI commands: `classify`, `move`, `scan`, `init`, `tree`, `routes`, `issuers`
- Learning commands: `learn`, `add-issuer`, `add-utterance`, `test-route`
- Configuration management with YAML reference tree
- Multi-file support for classify and move commands
- Dry-run mode for safe previewing
- JSON output format for scripting
- Conflict resolution strategies (skip, overwrite, rename, rename_with_date)
- Date prefix option for organized file naming

### Technical

- macOS-only (Apple Silicon required for MLX)
- Python 3.12+ with strict type checking
- Pydantic for configuration validation
- Comprehensive test suite (318+ tests)
