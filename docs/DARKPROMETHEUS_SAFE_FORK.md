# DarkPrometheus Safe Fork Notes

This fork is optimized for private DarkPrometheus codebase discovery. It should
act as a bounded navigator, not a source of truth or a silent workspace mutator.

## Current Safety Defaults

- Set `CBM_DARKPROMETHEUS_SAFE=1` for DarkPrometheus runs. In this mode the
  MCP refuses indexing unless `CBM_ALLOWED_ROOT` is also set, skips background
  auto-index/watch registration, skips the remote update check, and defaults the
  cache to `~/.cache/codebase-memory-mcp-darkprometheus` unless `CBM_CACHE_DIR`
  is set explicitly.
- Local agent handoff/artifact directories are skipped during discovery:
  `.ai-bridge/`, `.codebase-memory/`, `output/`, `playwright-report/`, and
  `test-results/`.
- Secret-bearing files are skipped before language detection:
  `.env`, `.env.*`, `*.env`, `.envrc`, `.npmrc`, `.pypirc`, `.netrc`, private
  SSH key filenames, and certificate/key containers such as `.pem`, `.key`,
  `.p12`, and `.pfx`.
- `.ai-bridge/` and `.codebase-memory/` are ignored in this fork so local memory
  artifacts and coordination notes are not committed accidentally.

## Operating Policy

- Use `CBM_DARKPROMETHEUS_SAFE=1` and `CBM_ALLOWED_ROOT` when running this
  against DarkPrometheus repos.
- Keep `auto_index` and `auto_watch` disabled until the fork has been proven on
  Windows with a bounded cache directory.
- Prefer manual `cli index_repository` runs for the first pilot.
- Treat MCP results as navigation hints with file evidence. Inspect source files
  before editing.
