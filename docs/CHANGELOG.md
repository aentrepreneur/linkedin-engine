<!-- ================================================================= -->
<!-- Development By Angel Esquivel (Automation) [LINKEDIN-ENGINE 2026] -->
<!-- ================================================================= -->
<!-- LINKEDIN-ENGINE - Motor de generacion de contenido y audiencia para LinkedIn -->
# Changelog

| Campo | Contenido |
|---|---|
| Funcion | historial de versiones ejecutadas y capacidades verificadas (no es backlog) |
| Alcance | versiones del sistema con comportamiento verificado, en orden descendente |
| No cubre | backlog (`docs/PENDINGS.md`), pruebas (`docs/TESTING.md`) y evidencia fechada (`artifacts/reports/AAAAMM/`) |
| Se actualiza cuando | una version SemVer queda verificada; excedente de 150 lineas a `docs/history/CHANGELOG-AAAAMM.md` |
All notable changes to LinkedIn Engine will be documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [2.4.0] - 2026-08-20

### Added — Engagement Scraper (Apify Integration)

Automated LinkedIn engagement tracking via Apify actors. Replaces the
zero-data gap: 42 posts published, 0 with real engagement metrics.

- **`engine/engagement.py`** (new module, 380+ lines)
  - `scrape_engagement(days, dry_run)` — main entry point. Loads published
    posts, calls Apify, matches by text similarity (3 levels: exact→fuzzy→skip)
    or by LinkedIn URL, writes to both analytics.py and weekly_report.py.
  - `_call_apify_actor()` — async pattern: `POST /runs` → poll → `GET
    /dataset/items`. Uses `alizarin_refrigerator-owner~linkedin-post-scraper`
    actor in `google_search` mode (no cookies, ~$0.04/post).
  - `_poll_run()` — polls Apify run status with 5s interval, max 180s.
  - `_match_posts()` — 3-level matching: Level 0 (URL exact), Level 1
    (normalized text exact), Level 2 (fuzzy ≥ 0.75 via SequenceMatcher).
    Deduplication prevents double-matching.
  - `_write_metrics()` — dual-write to `Analytics.update_engagement()`
    and `weekly_report.update_engagement()`.
  - `linkedin_url_from_urn()` — converts `urn:li:share:123` to
    `https://www.linkedin.com/feed/update/urn:li:share:123`.
  - `_profile_circuit` — circuit breaker (3 failures → 5-min recovery).

- **`engine/generate.py`** — new CLI command `le engagement-scrape`
  - `--days N` (default 7), `--dry-run` flag.
  - Table output with matched posts and engagement totals.

- **`config/linkedin.yaml`** — new `scraping` section with actor_id,
  profile_username, cost_per_post_usd.

### Known Limitation

Google indexes LinkedIn posts with 1–2 week delay. Posts < 2 weeks old
return 0 results from Google-search-based Apify actors. Mitigation:
URL-based matching (Level 0) will work once posts are indexed. Manual
updates via `le engagement <post_id>` remain available as fallback.

### Tests

- New: `tests/test_engagement.py` (24 tests)
  - TestLinkedinUrlFromUrn (3), TestNormalizeText (5), TestExtractMetrics (3),
    TestMatchPosts (6, including URL match), TestLoadPublishedPosts (4),
    TestScrapeEngagement (3).

### Changed — Project Cleanup & Optimization

Comprehensive audit and cleanup: removed dead code, fixed deps, updated docs.

- **Deleted dead modules** (TEST-ONLY): `engine/analyzer.py`, `engine/auto_select.py`,
  `engine/formatter.py` — 0 production callers, only used by their own test files.
- **Deleted dead tests**: `tests/test_analyzer.py`, `tests/test_auto_select.py`,
  `tests/test_formatter.py` (66 tests total).
- **Deleted dead configs**: `config/formats.yaml`, `config/schedule.yaml`
  (0 references in production code).
- **Deleted dead scripts**: `scripts/dryrun_v230.py`, `scripts/run_with_validation.py`
  (one-shot scripts superseded by runner.py).
- **Deleted engine backup files**: 18 `*.backup.*` files in `engine/`.
- **Removed dead functions**:
  - `circuit.with_circuit_breaker()` — 0 usages
  - `runner._inject_section_emojis()` — 0 usages (anti-pattern 2026)
  - `scheduler._next_available_slot()`, `_best_time_for_day()` — 0 usages
  - `trends.load_pattern_index()` — 0 usages
  - `hashtags.get_hashtags_by_pillar()`, `get_hashtags_by_variant()` — 0 usages
- **Fixed pyproject.toml**: version `0.1.0` → `2.4.0`, added missing deps
  (`python-dotenv`, `python-dateutil`), added `[spell]` optional extra for
  `pyspellchecker`.
- **Fixed engagement.py**: import `PipelineError` from `circuit` (was `pipeline`).
- **Rewritten README.md**: removed 8 phantom commands (FASE 1/6/7), updated
  architecture diagram, test counts, and all sections to match v2.4.0 reality.


## v<major> - Releases anteriores archivadas (2026-12)


## v<major> - Releases anteriores archivadas (2026-10)


<!-- End Development By Angel Esquivel (Automation) [LINKEDIN-ENGINE 2026] -->
