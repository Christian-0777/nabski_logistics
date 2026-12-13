# NLSI Exclusive Logbook — Release Notes Index

This file is the top-level release index. Official release assets, when published, are available from [GitHub Releases](https://github.com/Christian-0777/nabski_logistics/releases).

## Current working-tree release

### v2.6 Beta

- Migrates the production SCS telemetry plugin to SCS Telemetry SDK 1.17 for both supported architectures.
- Removes the route-card ETA and reports per-stop actual-time punctuality in full game-minute deltas across midnight, weekday, and multi-day crossings.
- Adds a `FROM — [Origin City]` row above `STOP 1` in the passenger-service Time Table without renumbering stops or moving passenger counts.
- Renders `SCHEDULED ARRIVAL` / `SCHEDULED DEPARTURE` as `Weekday - HH:MM | -20 mins`, `+20 mins`, or `On time`.
- Records a chronological event history inside each `.nlsi` job record with deduplication and restart persistence.
- Publishes ferry, train, toll, completion/cancellation, and refuel events; refuel detection uses the existing fuel telemetry.
- Lists the active job's events in a scrollable Dashboard SUMMARY card.
- Updates application and production plugin metadata to FileVersion `2.6.0.0` / ProductVersion `2.6 Beta`.
- Packages the x64 dashboard, x64/x86 production plugins, required Qt runtime files, and managed-file manifest.

This is a working-tree Beta summary. It does not by itself confirm that a compiled installer or downloadable release asset has been published.

### v2.5 Beta (previous working-tree release)

- Renders bus game time as `Weekday - HH:MM` in the Dashboard route card and the Completed passenger-service Time Table, using the SCS in-game minute counter only.
- Removes the Profile banner, avatar, downloaded profile images, Task History, and rank progression.
- Shows the authenticated account username and the server-supplied `Level N: Title` in one identity line; the desktop never derives a level locally.
- Keeps Monthly Task, account status, role, and sync state.
- Updates application and production plugin metadata to FileVersion `2.5.0.0` / ProductVersion `2.5 Beta`.
- Packages the x64 dashboard, x64/x86 production plugins, required Qt runtime files, and managed-file manifest.

### v2.3 Beta (previous working-tree release)

- Clears all current-job dashboard fields when no active job remains, without removing completed records or XP.
- Retains every captured passenger-service stage through `.nlsi` persistence and displays all stops in the completed-job timetable.
- Removes PDF export and its now-exclusive report-generation helper.
- Updates application and production plugin metadata to FileVersion `2.3.0.0` / ProductVersion `2.3 Beta`.
- Packages the x64 dashboard, x64/x86 production plugins, required Qt runtime files, and managed-file manifest.

## Latest verified published release

### v1.8.8 Beta

- Unified application scrollbar styling.
- Added authenticated, read-only monthly task retrieval from existing website task records.
- Added current-month TASK progress and task history to Profile, ahead of RANK.
- Preserved v1.8.7 job synchronization safeguards.
- No database migration required; missing task rows are reported as not initialized.

[Release page](https://github.com/Christian-0777/nabski_logistics/releases/tag/v1.8.8-beta)

## v1.9.4 Beta candidate

- Migrates the CMake SDK include configuration to the available SCS SDK 1.16 headers.
- Retains the existing SCS telemetry event registrations and callback signatures.
- Updates application, plugin, and installer version metadata to 1.9.4.0 / 1.9.4 Beta.
- Adds a release pipeline for x64 and x86 plugin builds, Qt runtime deployment, and the matching Qt 6.12 WebP image-format plugin.

This candidate is not identified as a published GitHub release by the available documentation.

## v1.9.5 Beta candidate

- Adds market-aware job capture for Freight Market, Cargo Market, External Contracts, External Market, and Quick Jobs.
- Preserves the original SDK market value in `job.market.raw`.
- Adds the market to current and completed job views and generated PDF reports.
- Keeps old `.nlsi` records readable without market fields.

This candidate is not identified as a published GitHub release.

## v1.9.6 Beta candidate

- Shows trailer details only for the exact raw SDK markets `cargo_market` and `external_market`.
- Preserves raw market values in completed `.nlsi` job records and safely hides trailer details for older records without market data.
- Replaces game plugin DLLs only when NLSI ownership is established, verifies the installed DLL hash, and records each deployment outcome in the installer log.
- Updates application, plugin, installer, and release metadata to 1.9.6 Beta.

This candidate is not identified as a published GitHub release.

## v1.9.9 Beta candidate

- Adds a bus-specific dashboard route card with dynamically initialized stages and planned timetable display.
- Preserves ordered repeated SCS bus attributes, validates stage counts, and retains route/timetable data in completed jobs.
- Updates the application and production telemetry plugin to version 1.9.9 Beta.
- Builds the x64 application and production plugin without generating an installer.

This candidate is not identified as a published GitHub release.

## v2.0 Beta candidate

- Expands the bus ROUTE card to show every route stop without a nested scrollbar or height cap.
- Converts planned game-time arrivals into estimated real-world clock times using the 4x SCS game-time multiplier.
- Subscribes to the SCS `game.time` channel and refreshes arrival estimates as telemetry changes.
- Removes the visible `(FALLBACK)` cargo suffix while keeping cargo source metadata.
- Upgrades recognized 1.9.7-1.9.9 Beta plugin installations to the 2.0.0.0 plugin with SHA-256 verification and rollback.
- Updates the application, plugin, and installer to 2.0 Beta.

This candidate is not identified as a published GitHub release.

## Previous releases

| Version | Summary |
|---|---|
| 1.8.7 Beta | Broader eligible-role job sync, account ownership checks, retryable failures, strict server acknowledgement, Profile TASK placeholder. |
| 1.8.6 Beta | Safer origin/destination country formatting and release metadata/staging checks. |
| 1.8.5 Beta | Authentication/profile refresh corrections, API diagnostics, job-sync route forwarding, ngrok JSON response handling. |
| 1.8.4 Beta | Clearer online/offline/local status, profile identity separation, local history preservation, strict sync acknowledgement. |
| 1.8.2 Beta | Account validation, local-data preservation, driver invitation/password workflow and release metadata. |
| 1.8.1 Beta | Encrypted API credential removal and account revalidation before sync. |
| 1.8.0 Beta | Profile page, account connectivity, local mode, optional API configuration, and data preservation. |
| 1.7.5 Beta | Summary event history, currency display, numeric formatting, installer improvements. |
| 1.7.4 Beta | Preferences, encrypted DPAPI profile storage, centralized display conversions, PDF reporting. |
| 1.7.3 Beta | Telemetry provider stability, active-job field resilience, brake/retarder display, managed plugin update behavior. |
| 1.7.2 Beta | Dashboard sidebar and telemetry presentation refinements. |

## Beta notice

All entries refer to Beta releases. Planned features, unverified live-game behavior, and environment-dependent API behavior must not be presented as confirmed shipped functionality. Check each release page for exact artifacts, validation results, and known limitations.
