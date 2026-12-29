# Changelog

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed
- Backend: Non-anomaly logs now always report severity `low`; previously a log with `is_anomaly=False` could be labeled `medium`/`high`/`critical` when `anomaly_threshold` was configured above a severity band. Severity bands are now gated behind the anomaly classification in `AnomalyDetector.evaluate()`.
- Backend: Added regression test `test_non_anomaly_never_gets_elevated_severity` in `backend/tests/test_thresholds.py`.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.1 — work-in-progress checkpoint

### Added
- Backend: Added `level_debug_weight` threshold configuration key (default 0.05) for DEBUG log level weighting in anomaly scoring.
- Backend: Added `level_debug_weight` to database default seeding in `init_db()`.
- Backend: Added `level_debug_weight` to `THRESHOLD_BOUNDS` validation in `thresholds.py` with bounds (0.0, 1.0).
- Backend: Added DEBUG level handling in `AnomalyDetector.evaluate()` to include debug weight in raw_score.
- Backend: Added test for detector using `level_debug_weight` from database.
- Frontend: Updated `ThresholdView.tsx` to include `level_debug_weight` in threshold management UI.

### Fixed
- Detector now correctly includes DEBUG log level weight in anomaly score calculation.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

### Fixed
- Threshold configuration UI: Fixed input bounds for entropy thresholds (`entropy_high_threshold`, `entropy_low_threshold`) which previously couldn't be edited due to hardcoded min/max of 0-1. Added dynamic bounds per threshold type.
- Backend API: Added server-side validation for threshold values with reasonable bounds per configuration key to prevent misconfiguration.

### Added
- Frontend `getThresholdBounds()` helper in `ThresholdView.tsx` providing appropriate min/max/step values for each threshold type.
- Backend `THRESHOLD_BOUNDS` dictionary and `_validate_threshold_value()` function in `thresholds.py` for server-side validation.

## 1.4.0 — work-in-progress checkpoint

### Added
- Frontend test for ThresholdView component (`frontend/src/__tests__/ThresholdView.test.tsx`) covering threshold configuration table rendering, edit/save functionality for analyst/admin roles, read-only mode for viewer role, error handling, and usage notes visibility.
- Updated feature-plan.json to include frontend test path for detector-threshold-configuration feature.

### Fixed
- detector-threshold-configuration feature now complete with both backend (6 tests) and frontend (8 tests) test coverage, matching the configurable-service-dependencies feature pattern.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## [1.1.0] - 2026-10-07

All notable changes to `log-anomaly-detector-alan-vo` will be documented in this file.

The format is based on [Keep a Changelog](https://keepchangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-10-15

### Added
- Configurable service dependency topology persisted in SQLite database.
- REST API endpoints for dependency CRUD operations: `GET/POST/PATCH/DELETE /api/dependencies`.
- Correlator now reads live topology from database instead of hardcoded constants.
- Frontend DependencyView component for viewing and managing service dependencies (analyst/admin mutate, viewer read-only).
- Default topology seeded on first run for backward compatibility (db-proxy, cache-layer, auth-service, payment-service).
- Full audit trail for all dependency mutations.
- Backend tests (7) and frontend test (1) for new dependency topology feature.

## [1.1.0] - 2026-10-07
## [1.0.0] - 2026-10-07

### Added
- Modular FastAPI backend with persistent SQLite storage and transactional mutations.
- Deterministic log parsing engine implementing token-based template mining and parameter extraction.
- Statistical offline anomaly detector evaluating frequency z-scores, token entropy, and sliding-window bursts.
- Cross-service event correlation engine with temporal cascade clustering and root-cause candidate identification.
- Opt-in LLM advisory service supporting OpenAI-compatible, Anthropic, Gemini, and Ollama providers with server-side adapters.
- Role-based access control (viewer, analyst, admin) with secure Keycloak OIDC authorization code flow, PKCE, state/nonce verification, and HttpOnly SameSite cookies.
- Real-time audit log tracking mutations, status updates, and postmortem exports.
- Reproducible ML evaluation pipeline comparing template mining against baseline frequency thresholding on a labeled ground-truth benchmark dataset.
- React + TypeScript + Vite dashboard with responsive log stream viewer, incident timeline inspection, advisory panel, and evaluation metrics visualization.
- Production-ready Dockerfiles with non-root security contexts and compose.yaml Keycloak integration.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
