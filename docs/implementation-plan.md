# Implementation Plan

This document turns the proposal in [ADR-001](adr/ADR-001.md) into a
sequenced development roadmap. Complete the phases in order unless a phase is
explicitly marked optional. Keep the ADR as the source of product and
calculation requirements; update it if implementation uncovers a decision
that changes those requirements.

This is a development plan, not permission to install or operate the
integration in a household Home Assistant instance. Obtain explicit approval
before deployment, importing household data, reloading, or restarting Home
Assistant.

## Copilot AI-credit estimate

The original estimate of **1,000-5,000 credits** remains a reasonable broad
planning envelope for the full plan, but it is not a measured estimate: the
repository has no implementation yet. The table below allocates a rough
baseline estimate across the phases. These assume Copilot is used throughout
implementation, focused tests, debugging, and review; they exclude human
development time and any non-Copilot service costs.

| Phase | Work | Estimated AI credits |
| --- | --- | ---: |
| 1 | Resolve implementation prerequisites | 40-120 |
| 2 | Establish the HACS integration repository | 80-200 |
| 3 | Define and persist the core data model | 150-400 |
| 4 | Implement and verify calculation primitives | 100-300 |
| 5 | Add setup and configuration | 100-250 |
| 6 | Build fuel entry and history workflows | 200-600 |
| 7 | Add summaries, dashboard, and alerts | 150-450 |
| 8 | Implement the initial CSV migration | 200-550 |
| 9 | Add optional maintenance tracking | 150-500 |
| 10 | Release readiness and household cutover | 100-300 |
| **Baseline total** | **All phases, including optional maintenance** | **1,270-3,670** |

Allow roughly **25-35% contingency** for unresolved Home Assistant API and
dashboard decisions, debugging, and rework. That puts the full-plan budget at
about **1,600-5,000 credits**. Deferring optional phase 9 lowers the baseline
to about **1,120-3,170 credits**, or approximately **1,400-4,300** with the
same contingency.

These are planning ranges, not guarantees or per-task quotes. Copilot usage is
based on model and token consumption; long agent sessions, large contexts, and
repeated iterations can increase it. Under current GitHub billing,
**1 AI credit = $0.01 USD** of metered usage, but the amount actually billed
depends on the plan's included allowance, any applicable legacy billing, and
usage budgets. See [GitHub's model pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
and [individual-plan AI-credit allowances](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing).

Re-estimate after phases 2 and 4 using actual Copilot usage. If either phase
exceeds its estimate, revise the remaining phase ranges before proceeding.

## 1. Resolve implementation prerequisites

- Confirm the Home Assistant versions to support and choose the integration
  domain, display name, and minimum supported version.
- Choose a license appropriate for the intended distribution; a public HACS
  default-store submission has additional license requirements.
- Confirm CSV field mappings, source units, vehicle names, and the historical
  assumptions needed for the initial import.
- Choose supported Home Assistant APIs and the mobile-friendly entry/history
  interface.
- Investigate whether a dashboard can be created and maintained without
  overwriting user edits or conflicting with an existing dashboard. Record
  whether dashboard creation will be part of the integration or handled
  locally.
- Keep Google Sheets access, credentials, and synchronization out of scope.

**Exit:** The unresolved choices needed to define the integration structure,
supported APIs, and import workflow are recorded in the ADR or agreed design.

## 2. Establish the HACS integration repository

- Create the single integration package at `custom_components/<domain>/`.
- Add its Home Assistant `manifest.json` with the required metadata and a
  root-level `hacs.json` with the HACS display name.
- Add `brand/icon.png` and a useful installation/configuration README.
- Set up focused tests plus Home Assistant's integration validation and HACS
  validation in CI. Keep the integration compatible with the supported Home
  Assistant versions.
- Add only generic defaults and examples to source control; never include
  household records, exports, credentials, or personally identifying data.

**Exit:** The package is discoverable in the expected HACS layout, validation
passes, and the repository contains no household data.

## 3. Define and persist the core data model

- Model vehicles and fuel entries with stable IDs, source values and units,
  normalized calculation values, provenance, estimates, and explicit unknowns.
- Implement versioned runtime storage through supported Home Assistant APIs.
  Serialize concurrent writes and provide safe migration behavior.
- Implement backup, export, and restore before relying on runtime storage for
  household records.
- Add focused tests for validation, restart persistence, migrations, backup
  and restore, and concurrent updates.

**Exit:** Records survive restart and supported upgrades; backups can be
restored; invalid or unknown values are preserved or flagged rather than
silently guessed.

## 4. Implement and verify calculation primitives

- Implement unit and currency-aware conversion helpers, using decimal
  arithmetic for money and retaining original entry values.
- Implement chronological ordering, odometer validation, full/partial/missed
  fill handling, and full-to-full economy calculations.
- Implement the weighted most-recent-`N` full-entry average, including the
  specified behavior for invalid legs and windows with no valid measurements.
- Implement purchase totals, incomplete/estimated totals, and economy-threshold
  conversions without conflating US and Imperial units.
- Test boundary conditions, same-date ordering, gaps, edits/deletions that
  change later calculations, and each required unit conversion.

**Exit:** Calculation tests cover the ADR's calculation contract, and
uncertainty is represented explicitly rather than as zero or a guessed value.

## 5. Add setup and configuration

- Implement the required configuration flow for the initial vehicle and
  applicable preferences.
- Support adding, renaming, and retiring vehicles without losing associated
  history.
- Add editable settings for units, currency, entry mode, economy thresholds,
  running-average window, optional fuel grades, and sidebar visibility where
  applicable.
- Keep maintenance settings optional and avoid requiring them during initial
  setup.
- Test setup completion, invalid values, defaults, and later setting changes
  without reinterpreting historical entries.

**Exit:** A fresh installation can be configured without editing files, and
settings changes preserve existing records and calculation meaning.

## 6. Build fuel entry and history workflows

- Implement supported Home Assistant interfaces for creating, viewing,
  correcting, and deleting fuel entries.
- Provide the mobile-friendly flow for date, odometer, vehicle, fill status,
  quantity or paid total, unit price/discount, location, and notes.
- Clearly show when quantity, cost, or economy is estimated, unknown, invalid,
  or awaiting review.
- Recalculate affected results after entry changes and require confirmation
  before deletion.
- Test the end-to-end entry and correction workflows, including vehicle
  isolation, partial fills, missed fills, and the deferred-entry workflow when
  Home Assistant is unavailable at the pump. Offline entry is not required;
  users can save the receipt and odometer and enter them after returning home.

**Exit:** Users can enter and correct records on a phone, and displayed values
match the tested calculation primitives.

## 7. Add summaries, dashboard, and alerts

- Show per-vehicle latest economy, weighted average and valid-leg count, dated
  trend, monthly recorded distance, spending, and active alerts.
- Show fleet totals with the ADR's month attribution rules and separate totals
  by currency; clearly label incomplete or approximate totals.
- Implement only the dashboard creation approach approved in phase 1. Preserve
  user edits, avoid path conflicts, and report setup failures explicitly. If
  integration-managed creation is not supported, document the local dashboard
  alternative instead.
- Implement low-economy notifications and high-economy review flags, including
  deduplication, dismissal, correction, and unit changes.
- Test gaps in graphs, month boundaries, mixed currencies, alert thresholds,
  alert lifecycle, dashboard conflicts, and restart behavior.

**Exit:** The dashboard and alerts reflect the same source records and
calculations, with missing or estimated data visibly distinguished.

## 8. Implement the initial CSV migration

- Build a mapping and review flow for one or more manually exported CSV files.
- Preview column mappings, units, vehicle mapping, assumptions, and rows that
  are invalid, ambiguous, or potentially duplicated before importing.
- Preserve raw values and provenance in runtime storage. Import submitted
  fields, not calculated-only spreadsheet rows.
- Save valid rows while reporting row-level failures; support safe resume and
  re-runs without collapsing identical legitimate submissions.
- Require a backup and user approval before import. Compare resulting counts
  and totals with the export, explain differences, and keep the original form
  and spreadsheet intact.
- Test partial failures, interrupted/repeated imports, duplicate detection,
  estimated dates, missing required data, and multi-vehicle mapping.

**Exit:** A test import is resumable and auditable, and its results can be
reconciled against the source export without inventing missing data.

## 9. Add optional maintenance tracking

- Implement configurable maintenance items, per-vehicle schedules, service
  history, and due notifications without making maintenance mandatory for fuel
  tracking.
- Support one-time, distance-based, and date-based schedules as specified in
  the ADR; keep maintenance costs separate from fuel spending.
- Preserve schedules and service records when the feature is disabled, and
  include them in backup, export, and restore.
- Test recurrence, due calculations, completion, vehicle isolation, restart,
  and feature disable/re-enable behavior.

**Exit:** Maintenance is usable when enabled and has no setup or workflow
requirements for users who leave it disabled.

## 10. Release readiness and household cutover

- Run the focused suite, full test suite, Home Assistant validation, HACS
  validation, and supported-version checks. Resolve failures before release.
- Publish a release and document installation, configuration, backup,
  restore, migration, and known limitations.
- Treat inclusion in HACS's default repository list as a separate optional
  publication step; meet its additional checks only if pursuing that listing.
- Before household cutover, explain intended live changes and obtain explicit
  permission. Back up Home Assistant data and the spreadsheet, import only
  after approval, verify counts/totals and rollback, and leave the form and
  spreadsheet intact.

**Exit:** Release checks pass, and household cutover is performed only with
explicit approval and a verified recovery path.
