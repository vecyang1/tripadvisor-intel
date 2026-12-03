# Changelog — tripadvisor-intel

All notable changes to this project will be documented in this file.

## [2026-12-04] - 2026-12-04

### Maintenance
- Auto-sanitize privacy files and local paths (`77ad0fe`)
- Auto-sanitize privacy files and local paths (`f80c0ad`)
- Auto-sanitize privacy files and local paths (`a38e8ff`)

## [2026-10-30] - 2026-10-30

### Fixed
- Ensure hermetic SQLite cache seeding and `TRIPADVISOR_DATA_DIR` isolation in E2E CLI and MCP subprocess tests, preventing test failures in headless CI runners without live network keys.

## [2026-10-19] - 2026-10-19

### Maintenance
- Enforce GitHub Actions quota hygiene (ubuntu-latest default, concurrency, paths-ignore) (`f686698`)

## [1.2.0] - 2026-10-04

### Features
- Integrate ulcs residential resolver with in-process fetch fallback (`f054bdc`)
- Integrate agent-search-sdk discovery and fix mobile api category mapping (`5a6026c`)
- Add GoogleSearchResolver for semantic URL/ID discovery and SerpApi multi-key rotation pool (`4a5381f`)
- Add DirectApiTransport bypassing DataDome with residential proxy support (`3ab569f`)
- Add 800-review stress test suite and progressive ingestion reporter (`9d9ea37`)

### Fixes
- Stub search_sdk module for CI environment and allow degraded doctor status without keys (`675fdea`)

### Maintenance
- Sanitize local machine paths and workspace tokens per github-ops gates (`05b60d4`)
- Add uv.lock (`ddad23b`)
- Add comprehensive evolution E2E test suite covering pagination, fallback, and MCP tools (`9a0602b`)

## [1.1.0] - 2026-09-03

### Added
- **Review Authenticity & Astroturfing Audit**:
  - Review author credibility analysis (throwaway account detection).
  - Bimodal polarization scoring (detecting unnatural 5★ vs 1★ splits).
  - Overall rating vs subratings disparity audit.
- **Defensive Multi-Lingual & URL Parsing**:
  - `extract_place_id`: Directly extracts Place IDs from full TripAdvisor URLs (`/Hotel_Review-g...-d12345-...`), query strings, or numeric IDs.
  - `parse_ranking_string`: Extended with multi-lingual regex matching for English, French, Vietnamese, and Chinese formats.
  - `safe_float` & `safe_int`: Support European comma decimals (`4,8` -> 4.8), bubble strings (`bubble_45` -> 4.5), and star strings (`4.5 of 5 stars`).
- **Expanded Adversarial Threat Vectors ("测遍会说谎的那一半")**:
  - Added regex threat vectors for bait-and-switch room transfers, food poisoning / acute gastrointestinal illness, broken air conditioning / infrastructure failure, unusable Wi-Fi, and review bribery / coercion.
  - Dynamically penalizes persona scores and injects warning caveats when acute red flags are detected.
- **Multi-Page Review Pagination & File Export**:
  - Added `reviews_pages` argument across SDK, CLI (`--reviews-pages`), and MCP server.
  - Added `--output / -o` argument to all CLI subcommands for direct file saving.
- **Expanded Test Suite**:
  - Expanded unit test suite to 31 tests in `run_tests.py` (100% pass).
  - Expanded live E2E test suite to 5 tests in `tests/test_e2e_live.py` (verifying live URL resolution, multi-vertical support, and review pagination).

## [1.0.0] - 2026-09-03

### Added
- **Core Architecture**:
  - `SerpApiTransport` integration supporting `engine=tripadvisor` and `engine=tripadvisor_place`.
  - Pydantic domain models: `PlaceSummary`, `PlaceDetail`, `Subrating`, `PriceRange`, `ReviewItem`, `ReviewDistribution`, `DossierReport`, `RedFlagItem`, `PersonaFitScore`.
  - Defensive parsers in `parsers.py` supporting comma-separated rank numbers, multi-format review distributions, and dictionary/string room features.
  - SQLite persistent cache with 48-hour TTL in `data/tripadvisor.db`.
- **Reasoning Engine**:
  - Value Discrepancy Index auditing property rating vs Value subrating.
  - Acute Red Flag regex scanner covering cleanliness, noise, scams/billing, and safety.
  - Multi-persona suitability evaluation (Solo Remote, Couples, Family).
  - Optional fail-open Gemini / VectorEngine LLM natural language synthesis.
  - Actionable walk-in brief and negotiation baseline generation.
- **Surfaces**:
  - Command-line interface `bin/tripadvisor-intel` with `search`, `place`, `reason`, `doctor`, and `cache` subcommands.
  - Python SDK `TripAdvisorClient`.
  - Standard JSON-RPC FastMCP server in `mcp_server.py`.
- **Verification**:
  - 23 unit tests in `run_tests.py` (100% pass).
  - 3 live E2E integration tests in `tests/test_e2e_live.py` against real TripAdvisor properties.
