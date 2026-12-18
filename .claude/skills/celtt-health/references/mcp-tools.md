# Celtt MCP Tools & Connection Reference

## Endpoints (Streamable HTTP / JSON-RPC 2.0)

| Region | Endpoint |
|---|---|
| Global / EU accounts | `https://api.celtt.com/api/mcp` |
| Turkey data region accounts | `https://api-tr.celtt.com/api/mcp` |

- Auth header: `Authorization: Bearer celtt-mcp-…` (configured in the client, never requested in chat).
- Registry name: `com.celtt/health`.

## Tool Catalog & Scopes

| Tool | Scope | Arguments | Purpose |
|---|---|---|---|
| `list_lab_tests` | `read:labs` (default) | `{}` (none) | Lists distinct tests with `count`, `latestDate`, `latestValue`, `unit`, `referenceRange` (up to 500 tests). |
| `get_lab_results` | `read:labs` (default) | `test_name?`, `date_from?` (`YYYY-MM-DD`), `date_to?` (`YYYY-MM-DD`), `limit?` (`1–200`, default `50`) | Returns individual lab rows newest-first. `test_name` is case-insensitive substring match. |
| `get_insights` | `read:labs` (default) | `{}` (none) | Rule-based scan of latest out-of-range values and one-way trends. Non-diagnostic. |
| `get_timeline` | `read:timeline` (opt-in) | `date_from?`, `date_to?`, `limit?` (`1–200`, default `50`) | Chronological events (labs, document titles, treatments, reminders) + `currentMedications`. |
| `list_dicom_studies` | `read:dicom` (opt-in) | `{}` (none) | Lists uploaded DICOM studies with kind, region, modalities, date, series/instance counts. |
| `get_dicom_study` | `read:dicom` (opt-in) | `study_id` (required) | Lists series in a study (modality, description, body part, slice count). De-identified. |
| `get_dicom_image` | `read:dicom` (opt-in) | `study_id` (required), `series_id?`, `index?`, `frame?`, `max_edge?` (`64–1536`) | Renders one slice as 8-bit PNG. Non-diagnostic; describe plainly and refer to radiologist/clinician. |
| `add_lab_result` | `write` (opt-in) | `test_name`, `value` (number), `date` (`YYYY-MM-DD`), `unit?`, `reference_range?` | Adds one lab result (skips exact duplicates). Requires explicit user request + confirmation. |
| `add_reminder` | `write` (opt-in) | `title`, `target_date` (`YYYY-MM-DD`), `category?`, `notes?` | Adds one follow-up reminder. Categories: `medication`, `imaging`, `lab_test`, `doctor_checkup`, `treatment_followup`. Requires explicit user request + confirmation. |

## Error vs Empty Result Handling

| Observation | Meaning | Action |
|---|---|---|
| HTTP 401 / auth error | Key invalid, expired (90d TTL), or revoked | Tell user to check or regenerate the key in Celtt `Settings → Data → MCP`. |
| `isError: true` mentioning scope | Key lacks `read:timeline`, `read:dicom`, or `write` permission | Skip optional tool or tell user which permission to enable on a new key. |
| `isError: true` mentioning KVKK/consent | Health-data explicit consent not recorded in Celtt | Direct user to grant consent in `celtt.com` and retry. |
| `count: 0` on `get_lab_results` or `list_lab_tests` | Endpoint returned zero matching rows | **Never** state the account has no records. Check filters, cross-check `list_lab_tests()` within consent, and suggest verifying region (`api.celtt.com` vs `api-tr.celtt.com`), signed-in account, and record sync. |
