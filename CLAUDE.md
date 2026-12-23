# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**para-files** files documents into a PARA tree (Projects, Areas, Resources, Archives). Records are filed by retention, books by ISBN, and everything else is decided by rules and issuers or suggested by an optional cloud model (via litellm and OpenRouter, zero data retention). Nothing moves without `--apply`; every run is journaled and `undo` reverses it. OCR features require macOS (Apple Silicon).

For detailed project information, see the full documentation at [docs/index.md](docs/index.md).

## Development Principles

- **Don't reinvent the wheel** - Use established libraries (loguru, pydantic, etc.).
- **Functional programming** - Prefer pure functions, avoid side effects, use immutable data.

## Code Style

- **Future imports**: `from __future__ import annotations` in all modules
- **Logging**: Use `from loguru import logger` (not standard logging)

## Key Files

All modules under `src/para_files/` are reachable from the CLI (`tests/test_reachability.py`).

## Filename Sanitization

**All paths and filenames must be filesystem-safe.** Use centralized utilities:

```python
from para_files.utils.filename_sanitizer import sanitize_filename, sanitize_path_component

# For filenames (replaces invalid chars with _)
sanitize_filename("Hello: World#1")  # → "Hello_World_1"

# For path components (preserves spaces, replaces & with 'et')
sanitize_path_component("Arts : généralités")  # → "Arts - généralités"
```

**Invalid characters handled:** `, # " * : < > ? / \ |`

## Thema Book Classification

Books use **hybrid naming**: `{CodeValue}_{ShortName}`

```python
from para_files.core.thema import thema_folders

thema_folders("UB")
# → "U_Informatique_et_technologies_de/UB_Themes_generaux"
```

**Path format:** `3_Resources/livres/{L1_Code_ShortName}/{L2_Code_ShortName}` (the `3_Resources/livres/` part comes from the library leaf in `tree.yaml`)

- Max 2 hierarchy levels after `livres/`
- Accents removed (é→e, ç→c)
- Descriptions shortened and sanitized

## Architecture

### Classification Cascade (core)

The cascade stops at the first step that decides. Secret files are checked first and never reach a step.

1. **Secrets guard** - name, folder, archive entry or content match: red, never sent or moved
2. **Verified ISBN book** (1.0) - ISBN lookup, Thema subject for the library folder; green
3. **Pinned rule** (1.0) - `rules.yaml` glob with `pin: true`, or `pin: exif` on a file with an EXIF date; green (library leaves stay yellow)
4. **Model** - OpenRouter ranks up to three leaves through litellm, primary then backup model; it reads every other non-secret file, with the rule, heuristic-book and issuer matches as hints and up to 10 past owner decisions as examples
5. **Hint** - when the model is off or silent, the first hint (rule, heuristic book or issuer), always yellow

No leaf means red (stays in place). Bands: a model verdict is green only if its kind has `PARA_FILES_CALIBRATION_MIN` confirmed decisions and its confidence is at least `PARA_FILES_FALLBACK_GREEN` (0.9); below `PARA_FILES_FALLBACK_RED` (0.3) it is red; otherwise yellow. Hints are always yellow. Caps: knowledge is never green; library is green only with an ISBN or a fitting issuer. Only model verdicts are cached, and the cache is not read with the model off. `sort --apply` moves green files; `--review` confirms yellow ones, folder by folder. `apply` is sequential, never overwrites, and journals each operation before it happens. `undo` replays the journal backwards.

See [docs/architecture.md](docs/architecture.md) for the diagrams.

## Platform Constraint

OCR features require **macOS** (Apple Silicon) because Vision Framework is macOS-only.
There is no local model server: the core runs without any model on the machine. The cloud fallback is optional and needs an OpenRouter key.

## Documentation

All user-facing documentation is in the `docs/` directory:

- **[Index](docs/index.md)** - Map of the documentation
- **[Archive](docs/archive/README.md)** - Pre-2026-10 pages, for reference only; they do not describe the current tool

**Important**: Keep documentation in sync with code changes. Update `docs/` when making changes, especially for:

- New CLI commands
- Configuration changes
- Architecture modifications
- New features

## Documentation Maintenance

**Always update documentation when making changes:**

| Change Type | Update |
|-------------|--------|
| New feature/command | `CHANGELOG.md` (Unreleased), relevant doc page |
| Bug fix | `CHANGELOG.md` (Unreleased) |
| Architecture change | `docs/architecture.md`, `CHANGELOG.md` |
| Config change | `docs/configuration.md`, `CHANGELOG.md` |
| Breaking change | `CHANGELOG.md` with migration notes |

Before committing:

1. Update `CHANGELOG.md` under `[Unreleased]`
2. Update relevant doc pages in `docs/`
3. Add docstrings for new public functions

## Documentation Preferences

### Diagrams: Use Mermaid

**Never use ASCII box art** - always use **Mermaid diagrams**:

```mermaid
flowchart TD
    A[Step 1] --> B[Step 2]
    B --> C[Result]
```

ASCII boxes are fragile across renderers. Mermaid renders consistently.

### Document Structure

- **One topic per file** - Keep pages focused and scannable
- **Use headers** - Clear hierarchy
- **Include examples** - Code examples are essential
- **Link between docs** - Cross-reference related pages
- **Tables over prose** - Use tables for reference material

## Configuration via Environment Variables

Settings use `pydantic-settings` (`CoreSettings` in `core/settings.py`):

| Prefix | Config class | Examples |
|--------|-------------|----------|
| `PARA_FILES_` | `CoreSettings` | `PARA_FILES_PARA_ROOT` (required), `PARA_FILES_FALLBACK_MODEL`, `PARA_FILES_CALIBRATION_MIN`, `PARA_FILES_MAX_WORKERS` |
| none | `CoreSettings` | `OPENROUTER_API_KEY` (also accepted as `PARA_FILES_OPENROUTER_API_KEY`, `PARA_FILES_LLM_API_KEY`) |

Priority: init arguments > environment variables > `~/.config/para-files/.env` (or `$PARA_FILES_CONFIG_DIR/.env`) > defaults. There is no YAML settings source. The full table is in [docs/configuration.md](docs/configuration.md#settings).

## CLI Module Pattern

Commands live in `src/para_files/cli/`. Each `*_cmd.py` imports `app` from `cli/app.py` and registers one command with `@app.command()`; `cli/__init__.py` imports every command module. The entry point is `para_files.cli.app:app`. Shared helpers: `cli/common.py` (settings and context with readable errors), `cli/output.py` (plan printing, JSON), `cli/review.py` (the `--review` loop). Commands call `para_files.core`; they never import the old pipeline.

To add a command:
1. Create `src/para_files/cli/yourcommand_cmd.py` with `@app.command("yourcommand")` (Typer)
2. Import the module in `src/para_files/cli/__init__.py`
3. Add tests in `tests/test_cli_yourcommand.py` (use `tests.core_helpers.setup_cli`)

## Performance Notes

- Classification runs in a thread pool (`PARA_FILES_MAX_WORKERS`, default 4; `sort --workers` overrides it)
- SQLite cache (`PARA_FILES_CACHE_PATH`): ISBN lookups and verdicts keyed by content hash and config fingerprint, so `sort` then `sort --apply` asks the model once per file
- `apply` runs sequentially; each operation is journaled and fsynced before it happens
- Config is loaded once per run (`build_context`); a model is asked only when a key is set and the fallback is enabled
