# Changelog

All notable changes to this project will be documented in this file.

## 2026-12-03 — typesafe-sdk 0.7.6

### Added
- **typesafe-sdk-0-7-6** — typesafe-sdk 0.7.6 (Python SDK for the TypeSafe AI API; system_one with Noul/Choice/Score/Box questions, Image assets, sync/async clients, retry policy, typed errors) (skills-python)

### Changed
- **README** — python table regenerated (69 → 70 skills; total 161 → 162)

## 2026-11-30 — prompt_toolkit 3.0.53

### Added
- **prompt-toolkit-3-0-53** — python-prompt-toolkit 3.0.53 (prompts with completion/validation/highlighting, choice, dialogs, full screen applications, key bindings, filters, progress bars, formatted text, asyncio integration) (skills-python)

### Changed
- **README** — python table regenerated (68 → 69 skills; total 160 → 161)

## 2026-11-30 — skills-misc Collection; solid-router 1.0.3

### Added
- **solid-router-1-0-3** — @solidjs/router 1.0.3 (components, primitives, data APIs, response helpers, advanced patterns) (skills-javascript)

### Deprecated
- **solid-router-1-0-0** (skills-javascript)

### Changed
- **skills-byterefinery → skills-misc** — collection renamed; a2a, agent-plugins-spec, agentskills, example, markdown, mcp, okf, plan, spr, tzip moved to `.agents/skills-misc/` (`do`, `jump`, `label` remain in skills-byterefinery)
- **README** — javascript and byterefinery tables regenerated, new misc table added (byterefinery 13 → 3, misc 10, total 160 unchanged)

## 2026-11-30 — General Collection Version Batch

### Added
- **celld-0-6-3** — self-hosted distributed Durable Objects runtime (skills-general, replaces 0.2.1)
- **duckdb-2-0-1** — DuckDB 2.0.1 C++ codebase (skills-general)
- **imagemagick-7-1-2-36** — ImageMagick CLI (skills-general, replaces 7.1.2-26)
- **open-meteo-1-8-0** — Open-Meteo API server 1.8.0 (skills-general, replaces 1.5.3)
- **pandoc-3-14** — Pandoc 3.14 CLI (skills-general, replaces 3.10)
- **pi-1-7-0** — Pi coding-agent harness 1.7.0 (skills-general, replaces 0.84.3)
- **poppler-26-11-0** — poppler CLI tools (skills-general, replaces 26.08.0)
- **rqlite-10-8-1** — rqlite 10.8.1 (skills-general, replaces 10.2.7)
- **usearch-2-26-6** — USearch 2.26.6 (skills-general, replaces 2.26.0)

### Deprecated
- **brew-6-0-15**, **cbc-2-10-13**, **celld-0-2-1**, **duckdb-1-5-3**, **emscripten-6-0-1**, **ffmpeg-8-1-2**, **ghostpdl-10-07-1**, **imagemagick-7-1-2-26**, **jq-1-8-2**, **litestream-0-5-16**, **nix-2-35-1**, **open-meteo-1-5-3**, **pandoc-3-10**, **pi-0-84-3**, **pkgx-2-11-0**, **poppler-26-08-0**, **redis-8-10-0**, **rqlite-10-2-7**, **sqlite-3-53-4**, **usearch-2-26-0**, **valkey-9-1-1**, **yq-4-53-3** (skills-general)

### Changed
- **README** — general table regenerated (9 skills); total 171 → 160

## 2026-11-30 — Version Bumps: SolidJS, docTR, yq; PDF Tooling Housekeeping

### Added
- **camelot-2-2-0** — PDF table extraction into pandas/CSV/JSON/Excel/HTML/SQLite (skills-python)
- **doctr-1-2-0** — PyTorch-based OCR toolkit (skills-python)
- **yq-4-4-5** — jq-based YAML/XML/TOML CLI processor (skills-python)
- **solid-2-0-4** — SolidJS 2.0 API (skills-javascript)

### Deprecated
- **camelot-2-0-0**, **docling-2-115-0**, **doctr-1-9-0**, **doctr-1-0-1**, **yq-4-1-2** (skills-python)
- **solid-1-9-16**, **solid-2-0-0-rc-0** (skills-javascript)

### Changed
- **README** — tables regenerated; 178 → 173 skills total (python 71 → 68, javascript 53 → 51)

## 2026-11-27 — Web Framework & UI Skill Updates, Reference Restorations

### Added
- **camelot-2-2-0** (skills-python)
- **doctr-1-9-0** (skills-python)

### Changed
- **dspy** — skill updated 3.3.1 → 3.5.0 (skills-python)
- **docling** — skill updated 2.153.0 → 2.154.0 (skills-python)
- **ruff-0-17-6** — skill rewritten with a six-file reference layout (skills-python)
- **alpinejs-3-17-5** — ported @alpinejs/ui headless-components reference, verified against v3.17.5 source (skills-javascript)
- **vue-router-5-5-2** — completed skill (route prop, loadRouteLocation, state, query parsing, v4→v5 migration, dangling ref fixed) (skills-javascript)
- **cytoscape**, **vega-lite**, **solid-meta**, **oat** — restored missing reference content (skills-javascript)
- **mermaid-12-3-0**, **vega-lite-6-5-0** — validation scripts ported to the new versions (skills-javascript)
- **chart-js-4-6-2**, **pinia-4-1-0**, **tailwindcss-4-3-5**, **vue-3-5-46** — updated (skills-javascript)
- **jco-1-42-0**, **docx-preview-0-4-0** — updated (skills-javascript)
- Removed the superseded `doctr` and `dspy` version directories from the skill tree

## 2026-11-26 — Major Update: Python & JavaScript Skill Version Batch

### Added (skills-python)
- **aiohttp-3-14-5**, **autogluon-1-6-3**, **basedpyright-1-40-2**, **black-26-10-1**, **duckdb-python-2-0-1**, **dspy-3-5-0**, **doctr-1-9-0**, **docling-2-153-0**, **docling-mcp-3-5-1**, **docling-serve-1-40-0**, **huggingface-hub-2-4-0**, **openai-python-3-60-0**, **openmeteo-requests-1-7-6**, **pandas-3-1-1**, **plotly-py-7-2-0**, **pulp-4-3-1**, **pyodide-314-0-8**, **pyomo-6-11-0**, **pyotp-2-12-1**, **pypdf-7-1-1**, **pytest-9-2-0**, **pytest-asyncio-1-5-0**, **redis-py-8-2-0**, **ruff-0-17-6**, **scrapling-0-5-1**, **scipy-1-18-1**, **sqlalchemy-2-1-9**, **tinydb-4-9-0**, **transformers-5-24-1**, **ty-0-0-111**, **uv-0-13-10**, **valkey-py-6-2-0**, **yfinance-1-8-0**

### Added (skills-javascript)
- **alpinejs-3-17-5**, **chart-js-4-6-2**, **cytoscape-3-35-0**, **daisyui-5-8-2**, **docx-preview-0-4-0**, **handlebars-4-7-10**, **hybrids-9-2-2**, **jco-1-42-0**, **katex-0-19-1**, **mermaid-12-3-0**, **oat-1-1-0**, **pinia-4-1-0**, **pixijs-8-23-0**, **pixijs-sound-6-0-3**, **pixijs-ui-2-4-1**, **plotly-js-4-3-0**, **react-19-3-1**, **regular-table-0-9-2**, **reveal-js-6-0-2**, **solid-1-9-16**, **solid-icons-2-0-0**, **solid-meta-0-29-8**, **solid-router-2-0-1**, **tailwindcss-4-3-5**, **tanstack-react-query-5-108-4**, **three-js-0-187-0**, **vega-lite-6-5-0**, **vue-3-5-46**, **vue-router-5-5-2**

### Deprecated
- The superseded previous version of each added package above, including react-19-3-0, pyomo-6-10-1, pyodide-314-0-2, pypdf-6-14-2, pytest-9-1-1, pytest-asyncio-1-4-0, redis-py-8-1-0, ruff-0-16-3, cytoscape-3-34-0, pulp-3-3-2, vue-router-5-2-0, scipy-1-17-1, tanstack-react-query-5-77-2, vega-lite-6-4-3, solid-router-1-0-0 and -2-0-0-next-35, solid-meta-0-29-4, duckdb-python-1-5-5, solid-1-9-13, docling-serve-1-29-0, mermaid-11-15-0, scrapling-0-4-12, pandas-3-0-3, docling-mcp-3-0-0, sqlalchemy-2-0-51, openmeteo-requests-1-7-2, tinydb-4-8-2, openai-python-3-19-2, transformers-5-14-1, oat-0-8-0, brython-3-14, black-26-5-1, basedpyright-1-39-10, ty-0-0-72, hybrids-9-1-22, katex-0-18-2, autogluon-1-5-0, uv-0-12-5, huggingface-hub-1-23-0, valkey-py-6-1-1, aiohttp-3-14-1, alpinejs-3-16-3, yfinance-1-5-1, plotly-py-6-8-0, regular-table-0-8-6, solid-icons-1-2-0

### Changed
- **README** — tables regenerated as each merge landed

## 2026-10-23 — Brython 3.14 & 3.15

### Added
- **brython-3-14**, **brython-3-15** (skills-python)

## 2026-10-05 — aiosqlite 0.22.1

### Added
- **aiosqlite-0-22-1** (skills-python)

## 2026-10-04 — SolidJS Icons & Router

### Added
- **solid-icons-1-2-0**, **solid-router-2-0-0-next-35** (skills-javascript)

## 2026-10-03 — LocAR.js, daisyUI, Category Deprecations, skman Grounding Rule

### Added
- **locar-0-2-12** — location-based AR (skills-javascript)
- **daisyui-5-7-47** — deprecates 5.6.3 (skills-javascript)

### Deprecated
- **next** 15/16 and **zod** 3.25.36 skills (skills-javascript)
- **PocketBase**, **MUI Material 6.5.0**, **MUI X 8.14.0** skills (skills-javascript)

### Changed
- **skman** — requires every skill's commands, flags, and gotchas to be grounded in source material actually read, to prevent hallucinated content

## 2026-09-24 — tagged-jsx, SolidJS 2.0 RC, Oat, OpenAI Python

### Added
- **tagged-jsx-0-50-0-next-44**, **solid-2-0-0-rc-0** (skills-javascript)
- **oat-0-8-0** — deprecates 0.7.1 (skills-javascript)
- **openai-python-3-19-2** — deprecates 3.6.0 (skills-python)

## 2026-09-12 — MUI, MUI X, TanStack Query, Zod

### Added
- **MUI Material**, **MUI X**, **TanStack Query**, **Zod** skills (skills-javascript)

## 2026-09-10 — React & Next.js Consolidated into skills-javascript

### Changed
- React and Next.js skills moved from the core collection into skills-javascript
- Next.js skill retargeted to 15.5.25; react 18.3.1 added, then both reorganized into consolidated **React 18/19** and **Next.js 15/16** skills (skills-javascript)

## 2026-08-30 — Teich 0.3.6, OpenAI SDK 3.6.0, DSPy 3.3.1

### Added
- **teich-0-3-6** agent tracing data infrastructure (skills-python)
- **openai-python-3-6-0** (skills-python)
- DSPy skill bumped to 3.3.1 (skills-python)

### Changed
- **skman** — LFM2.5-2.6B reasoning-analysis assets added, example scripts moved

## 2026-08-29 — openai-python 3.6.0, pi 0.84.3, dspy 3.3.1

### Added
- **openai-python-3-6-0** skill (skills-python)

### Changed
- **pi** skill upgraded to 0.84.3; **dspy** bumped to 3.3.1
- **skman** — optimization scripts renamed with `example_` prefix, uv project files dropped

## 2026-08-28 — dom-expressions, alpinejs-component, alpinejs

### Added
- **dom-expressions-0-50-0-next-44** — covering all five packages (skills-javascript)
- **alpinejs-component-3-0-0** — light-DOM x-component directive (skills-javascript)
- **alpinejs-3-16-3** — deprecates 3.15.12 (skills-javascript)

## 2026-08-25 — PocketBase 0.40.1 + js-sdk, skman GEPA Scripts

### Added
- **pocketbase-0-40-1** with **js-sdk-0-28-0** — deprecates pinned 0.39.11 (skills-general)
- **skman** — DSPy GEPA skill-optimization scripts (uv project setup, `pi` CLI driven reflection/evaluation, exact-answer verification, DSPy model setup skeleton)

## 2026-08-23 — SLM Reliability Pass: example, tzip, webfetch

### Changed
- **example** — enforced never-read contract, removed anchor tokens, reliable branch selection for 2.6B-class models
- **tzip** — trigger clarity, Gotchas stopping SLM misfires and SKILL.md re-reads, reliable mode switching
- **webfetch** — reliably drivable by 2.6B-class models in all modes

## 2026-08-19 — Example Skill & tzip Tightening

### Added
- **example** — "Hello" skill demonstrating the Agent Skills format (instructions in `03-hello` reference)

### Changed
- **tzip** — tightened Overview wording and precise mode-communication pattern

## 2026-08-15 — skman: Multi-Category README Tables

### Changed
- **skman** `generate` now scans the `--skills-dir` collection plus every
  sibling `skills`/`skills-*` collection directory in the same parent
  directory, emitting one table per non-empty category — the first keeps the
  `## Skills Table` heading, siblings get `## <Category> Skills` (e.g.
  `## Python Skills`) — followed by a per-category Statistics summary with
  the overall total (previously only the single `--skills-dir` collection
  was listed)
- **skman** README generated region moved from a single end-of-file marker to
  per-block HTML comment markers (`<!-- SKMAN:TABLE:<label> -->`,
  `<!-- SKMAN:STATS -->`); `generate` replaces block contents in place, adds
  marker blocks automatically for new `skills-*` directories, and drops
  blocks for removed ones; the legacy single-marker layout is migrated on
  first run
- **skman** `generate` gained `--only` to regenerate a single category's
  table (accepts a category label, directory basename, or path); other tables
  are kept as-is and Statistics is recomputed from all collections
- **README** regenerated with all category tables: core, byterefinery,
  general, go, javascript, models, python (156 skills total)

## 2026-06-30 — New Skill, do Restructured

### Added
- **open-meteo-1-5-3** — R client for the Open-Meteo Weather API; forecast,
  historical, climate, air quality, marine, snow, and alerts endpoints with
  R-specific data handling (data frames, tibbles, ggplot2) (skills-general)
- **openmeteo-requests-1-7-2** — Python client for the Open-Meteo Weather API
  using FlatBuffers for zero-copy data transfer; sync/async clients, NumPy/
  Pandas/Polars integration, caching, retries (skills-python)
- **timesfm-2-0-1** — TimesFM 2.0.1 pretrained decoder-only foundation model for
  zero-shot time series forecasting from Google Research (skills-python)

### Changed
- **antv-infographic-0-2-19** — cloned official @antv/infographic 0.2.19 repo, extracted
  and validated all 41 infographic code blocks from site docs; created
  `references/06-official-examples.md` with every example organized by type
  (list, sequence, hierarchy, compare, relation, statistics, syntax patterns,
  design, theme, data/resource), each with source file, validation status,
  render size, and notes; found 1 deprecated template
  (`quadrant-quarter-simple-card` → `compare-quadrant-quarter-simple-card`)
  (skills-javascript)
- **antv-infographic-0-2-19** — moved `## Usage` section (browser API, SSR,
  streaming, export, events, update/destroy, custom resource loader, editor)
  to `references/07-usage.md`; replaced with 6 concise ````infographic`
  code blocks in SKILL.md — one per infographic type (list, sequence,
  hierarchy, compare, relation, statistics) — for immediate reference
  (skills-javascript)
- **antv-infographic-0-2-19** — narrowed supported extensions to `.ifgc`
  (standalone spec) and `.md` (fenced code blocks) only; removed
  `.infographic` and `.info` from scripts and docs; fixed JS template
  literal breakage from triple-backtick literals in help text
  (skills-javascript)
- **antv-infographic-0-2-19** — expanded SKILL.md CLI documentation: added
  script architecture (two-file setup, Bun runtime), validation details
  (`parseSyntax()` source, input modes, options, exit codes), rendering
  pipeline (`renderToString()` via `linkedom`, validate-then-render, output
  naming rules); added official `.ifgc` extension to scripts and docs
  (skills-javascript)
- **antv-infographic-0-2-19** — added CLI scripts for syntax validation and SVG
  rendering via SSR; `infographic.sh validate` and `infographic.sh render`
  support standalone `.infographic` files, fenced blocks in `.md`, stdin, and
  recursive directory scanning (skills-javascript)
- **antv-infographic-0-2-19** — tagged all 32 infographic syntax code blocks
  with ` ```infographic ` language hint across 4 reference files; fixed parser
  errors (quoted color values, invalid stylize type) found during validation
  with the official `parseSyntax()` parser (skills-javascript)
- **do** — rewrote overview with punchier headline; tightened usage and gotcha
  sections for brevity (removed redundant phrasing, kept all rules intact)

## 2026-06-29 — do Meta Skill

### Added
- **do** — Meta skill for direct execution; perform requested action and stop, no extra output

## 2026-06-28 — New Skills Batch, Category Reorganization, skman Hardening

### Added
- **htm-3-1-1** — JSX-like tagged template syntax for JavaScript (skills-javascript)
- **pinecone-router-7-6-0** — Router library for Pinecone web frameworks (skills-javascript)
- **autogluon-1-5-0** — Automated ML for tabular, time series, and multimodal data (skills-models)
- **chronos-forecasting-2-3-0** — Time series forecasting model (skills-models)
- **timesfm-2-5-200m-pytorch** — Google Time-Series Foundation Model via PyTorch API (skills-models)
- **timesfm-2-5-200m-transformers** — Time-Series Foundation Model via HuggingFace Transformers (skills-models)
- **amazon-chronos-2** — Amazon's zero-shot time series forecasting model (skills-models)
- **pytorch-2-12-1** — PyTorch deep learning framework with full reference coverage (skills-python)
- **toto-2-2-0-0** — DataDog's time series forecasting library (skills-python)
- **transformers-5-12-1** — HuggingFace Transformers library with pipelines, training, and multimodal (skills-python)
- **uni2ts-2-0-0** — Universal time series modeling framework (skills-python)
- **datadog-toto-2-0-2-5b** — DataDog's time series model with GluonTS integration (skills-models)
- **salesforce-moirai-2-0-r-small** — Salesforce's multivariate time series model (skills-models)

### Changed
- **skman** — scripts/assets are never scaffolded automatically; `--with-scripts` flag required on explicit request
- **pytorch-2-12-1** — moved code examples from main SKILL.md into reference files for progressive disclosure
- **amazon-chronos-2** — restructured SKILL.md; moved advanced usage and benchmarking to reference files
- Renamed `timesfm-200m-transformers-2-5` → `timesfm-2-5-200m-transformers` for consistent naming
- Renamed `skills-ai-ml` category directory to `skills-models`

## 2026-06-28 — skman: Remove Trigger Terminology, README Cleanup

### Changed
- **skman** SKILL.md removed all references to "trigger terms" and "under-triggering"
  from description writing guidelines. Replaced with neutral guidance: descriptions
  should be specific and include relevant context (file extensions, tool names,
  task types) so the agent knows when to apply the skill
- Progressive Disclosure section rewritten to avoid implementation details about
  how skills are triggered; metadata is now described as "always visible to the
  agent" and SKILL.md body as "loaded on demand"
- **README** install section cleaned up: removed inline skill name lists from
  category headers (e.g. `Core Skills (git, plan, …)` → `Core Skills:`), added
  clarifying prose for the All Skills installation method, and trimmed trailing
  blank lines

## 2026-06-27 — README and Install Fixes

### Changed
- Renamed **Base Tools** category to **General Tools** (directory: `skills-base` → `skills-general`)
- Install commands: each category now extracts to its own directory matching repo
  structure (`skills`, `skills-general`, `skills-python`, `skills-javascript`) instead
  of all extracting into flat `.agents/skills/`
- Skills table regenerated from SKILL.md frontmatter with full descriptions (proper
  YAML block scalar parsing) and category description paragraphs
- Skill links updated to use correct category paths

### Fixed
- Install command mkdir/tar mismatch: `mkdir` created category directory but `tar`
  extracted into `.agents/skills/` (non-existent for that category), causing failures
- YAML block scalar descriptions (`>` multiline) showing as literal `"\>"` in table
- Stale skill table links pointing to wrong directories

## 2026-06-27 — Initial Release

### Added

#### General Skills
- **git** — Git version control with conventional commits, worktrees, submodules, and advanced workflows
- **plan** — Phase/task based workflow system with PLAN.md as single source of truth
- **skman** — Scaffold, validate, and inspect agent skills (SKILL.md files)
- **tzip** — Lightweight token-pruning communication mode for concise agent responses
- **webfetch** — Fetch web pages as markdown or HTML for LLM consumption
- **websearch** — Web search via DuckDuckGo returning markdown, CSV, or JSON

#### Base Tools
- **cbc-2-10-13** — COIN-OR Cbc open-source MILP solver (branch-and-cut)
- **duckdb-1-5-3** — High-performance analytical OLAP database with embedded SQL engine
- **jq-1-8-2** — Lightweight command-line JSON processor
- **pandoc-3-10** — Universal document converter (Markdown, HTML, LaTeX, PDF, Word, etc.)
- **rqlite-10-2-4** — Distributed SQLite database with Raft consensus
- **yq-4-53-3** — YAML/JSON/XML/TOML/INI processor using jq-like expressions

#### Python Libraries
- **basedpyright-1-39-8** — Static type checking for Python (stricter fork of pyright)
- **duckdb-python-1-5-4** — DuckDB Python client API reference and usage patterns
- **formulas-1-3-4** — Evaluate Excel formulas in Python without Excel
- **matplotlib-3-11-0** — Plotting library for data visualization (pyplot and OOP APIs)
- **networkx-3-6-1** — Graph library for creating, manipulating, and analyzing complex networks
- **numpy-2-4-6** — Core library for numerical computing in Python (ndarrays, broadcasting, linear algebra)
- **pandas-3-0-3** — Data manipulation and analysis library (DataFrames, Series, time series)
- **pulp-3-3-2** — Python LP/MILP modeler for linear and mixed-integer programming
- **pyomo-6-10-1** — Python optimization modeling (LP, MIP, NLP, MINLP, DAE, GDP)
- **pytest-9-1-0** — Write, run, and debug Python tests with fixtures and parametrization
- **pytest-asyncio-1-4-0** — Test async/await code with pytest using event loops and async fixtures
- **requests-2-34-2** — Python HTTP client library (REST APIs, sessions, streaming)
- **ruff-0-15-18** — Extremely fast Python linter and code formatter written in Rust
- **scikit-learn-1-9-0** — Machine learning library (classification, regression, clustering, pipelines)
- **scipy-1-17-1** — Scientific Python library (optimization, integration, statistics, signal processing)
- **sqlalchemy-2-0-51** — ORM and Core toolkit for Python database access
- **sympy-1-14-0** — Symbolic mathematics (algebra, calculus, ODE/PDE solving, CAS)
- **ty-0-0-51** — Astral's fast Python type checker (10x-100x faster than mypy/Pyright)
- **uv-0-11-23** — Manages Python packages, projects, scripts, tools, and versions with extreme speed

#### JavaScript Libraries
- **mermaid-11-15-0** — Diagram syntax reference (flowchart, sequence, state, class, gantt, ER, etc.)
- **vega-lite-6-4-3** — High-level grammar for interactive data visualizations

### Statistics
- **General Skills**: 6
- **Base Tools**: 6
- **JavaScript Libraries**: 2
- **Python Libraries**: 19
- **Total Skills**: 33
