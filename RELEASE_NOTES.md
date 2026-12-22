# NLSI Exclusive Logbook — Release Notes Index

This file is the top-level release index. The detailed release summaries are maintained in [`docs/RELEASE_HISTORY.md`](docs/RELEASE_HISTORY.md), and official release assets are published on [GitHub Releases](https://github.com/Christian-0777/nabski_logistics/releases). The [v4.0 detailed notes](docs/RELEASE-NOTES-v4.0.md) and section below are a development-scope draft, not confirmation that implementation, tests, builds, or release packaging are complete.

## v4.0 development scope — draft, not yet verified

The following items describe the intended 4.0 work based on the current development requirements. They are not release claims. Promote this section to final release notes only after the source changes, tests, application/DLL builds, payload, and installer have been verified.

- Preserve each attached trailer's license plate country ID in its indexed trailer record, including multi-trailer configurations.
- Trace and correct any application or API field filtering that removes indexed trailer country IDs between SCS telemetry, local job records, synchronization payloads, API validation, and database persistence.
- Correct the damage-event delivery and dashboard rendering path so consecutive vehicle, trailer, and cargo damage events are not overwritten or omitted before appearing in the Dashboard SUMMARY card.
- Preserve unique event IDs, sequence numbers, timestamps, event ordering, and duplicate protection across telemetry delivery, job-history ingestion, local persistence, and API synchronization.
- Keep existing damage metadata in backend records while retaining the established human-readable event presentation in the dashboard.
- Preserve existing truck, car, and coach/bus job functionality and backward compatibility with older job records and payloads.
- Target a version 4.0 application, telemetry plugin DLL, complete payload, and installer after successful build and packaging validation.

### Verification status

Implementation status: not established by this documentation update. Automated test results, live-game validation, API/database verification, build results, installer validation, and checksum results must be added only after they have actually been completed.

## Current working-tree release

### v3.7 (stable)

- Fixes duplicate job-summary event entries caused by repeated telemetry updates or event refreshes; event deduplication applies consistently to truck, bus, and car jobs.
- Captures cargo mass from the SCS `cargo.mass` telemetry attribute and persists the cargo weight with the job record.
- Includes the recorded cargo weight in the desktop job-sync payload and sends it through the NLSI API job synchronization path.
- Updates the application, production telemetry plugin, and release package metadata to 3.7.

### v3.6 (stable)

- Captures engine, transmission, cabin, chassis, and wheel wear independently.
- Tracks cargo damage per attached trailer index, keeps identity and sparse indices, and clears stale values on detach or replacement.
- Persists and displays the telemetry in completed truck jobs, and synchronizes it through the desktop/API JSON path.
- Adds optional typed API columns through the additive `011_job_vehicle_and_trailer_cargo_damage.sql` migration; JSON sync remains supported without it.
- Updates application, telemetry plugin, installer, and package metadata to 3.6 while retaining the existing 3.5 upgrade path.

See [v3.6 release notes](docs/RELEASE-NOTES-v3.6.md) and
[installation notes](docs/INSTALLATION-v3.6.md).

### v3.5 (stable)

- Displays planned boarding passengers on the live bus timetable's FROM row, including when timetable times are unavailable.
- Collects trailer body, chassis, and wheel wear from their SDK 1.17 channels and stores the valid arithmetic-mean damage in completed `.nlsi` records.
- Carries trailer damage through the existing job-sync payload and API retrieval; adds optional typed API columns through the additive `010_trailer_damage.sql` migration.
- Updates application, telemetry plugin, installer, and package metadata to 3.5 while retaining the existing 3.4 upgrade path.

### v3.4 (stable)

- Records the game's own SDK 1.17 cargo, source company, and destination company ids on every job record, for truck, car, and bus jobs.
- Carries the three identifiers through the telemetry plugin, `.nlsi` job records, desktop history merge, job sync requests, API job responses, and dedicated nullable `jobs` columns; unavailable incoming ids never erase previously recorded values.
- Adds the additive API migration `008_job_cargo_company_ids.sql`, ordered after `006_job_city_ids.sql` and `007_location_lookup.sql`, with guarded backfill from verified `job_details` values.
- Reveals passenger counts on the live Route Card only after a matching `stop_reached` event, and formats arrival/departure weekdays as three-letter uppercase abbreviations (`MON - 08:30`).
- Updates application and telemetry plugin metadata to 3.4.

### v3.3 (stable)

- Stores the game's own source and destination city ids on every job record, for truck, car, and bus jobs.
- Records source and destination city id and name metadata on ferry and train transport events.
- Presents job origin and destination as city-only labels; country names are no longer rendered in FROM and TO.
- Adds a SQLite-compatible additive API migration for job and transport city id columns.
- Updates application and telemetry plugin metadata to 3.3.
### v3.2 (stable)

- Updates application and telemetry plugin metadata to 3.2.
- Improves route timetable header styling and cell alignment.
- Displays missing actual arrival and departure times as `•••`.
- Shows the latest active-job event first in the dashboard Summary card.
- Preserves existing `.nlsi` history and all previous release artifacts.

### v3.1 (stable)

- Corrects dashboard route row heights using each label's final wrapped width.
- Recalculates route heights after route rendering and window resizing.
- Uses the default Qt route-layout constraint for compact, scrollable itineraries.
- Updates application and telemetry plugin metadata to 3.0.
- Preserves existing `.nlsi` history and all previous release artifacts.

### v2.9 (stable)

- Formats bus punctuality differences in hours and remaining minutes in both route and completed-job displays.
- Aligns dashboard origin, intermediate, and destination route rows using a shared Qt grid layout.
- Updates application and telemetry plugin metadata to 2.9.
- Preserves existing `.nlsi` history and all previous release artifacts.

### v2.8 (stable)

- Updates application and telemetry plugin metadata to 2.8.
- Fixes event metadata leaking between snapshots, including refuel amounts being inherited by Job Delivered.
- Keeps passenger-service route cards compact and content-sized.
- Preserves existing `.nlsi` history and all previous release artifacts.

### v2.7 (stable)

- Removes the Beta designation. Application, production plugin, and installer report FileVersion `2.7.0.0` / ProductVersion `2.7`.
- Sizes the passenger-service route card to its content: every stop renders at its natural height, with no unused space, clipping, overlap, or inner scrollbar.
- Records `Job Taken`, `Ferry`, `Train`, `Toll`, `Refuelling`, and `Job Delivered` from one shared job lifecycle for every job type. Repeated telemetry or configuration refreshes never duplicate an event, and a cancelled or abandoned job never receives a delivery event.
- Detects refuelling as a session: increases accumulate while the pump runs and exactly one event is published after the level settles, carrying the fill total and the instant of the final increase. Incomplete fills are discarded.
- Stamps every event with the plugin's UTC instant and renders it as `EVENT NAME - DAY | DD MMM YYYY | HH:mm` in Asia/Manila (UTC+08:00), 24-hour, uppercase weekday and month, in both the Dashboard SUMMARY card and completed-job details.
- Reports the passengers who boarded at the origin in the passenger-service Time Table `FROM` row, using the existing column layout, colours, and alignment.
- Keeps a per-job event collection inside each `.nlsi` record, saved at delivery and restored in completed-job details. The change is additive: existing records load unchanged and history is never rewritten.
- Packages the x64 dashboard, x64/x86 production plugins, required Qt runtime files, application resources, and managed-file manifest, and builds the 2.7 installer from that payload.

See [v2.7 release notes](docs/RELEASE-NOTES-v2.7.md) and [installation notes](docs/INSTALLATION-v2.7.md). This working-tree build is not represented as a published GitHub release.

### v2.6 Beta (previous working-tree release)

- Migrates the production SCS telemetry plugin to SCS Telemetry SDK 1.17 for both supported architectures.
- Removes the route-card ETA and reports per-stop actual-time punctuality in full game-minute deltas across midnight, weekday, and multi-day crossings.
- Adds a `FROM — [Origin City]` row above `STOP 1` in the passenger-service Time Table without renumbering stops or moving passenger counts.
- Renders `SCHEDULED ARRIVAL` / `SCHEDULED DEPARTURE` as `Weekday - HH:MM | -20 mins`, `+20 mins`, or `On time`.
- Records a chronological event history inside each `.nlsi` job record with deduplication and restart persistence.
- Publishes ferry, train, toll, completion/cancellation, and refuel events; refuel detection uses the existing fuel telemetry.
- Lists the active job's events in a scrollable Dashboard SUMMARY card.
- Updates application and production plugin metadata to FileVersion `2.6.0.0` / ProductVersion `2.6 Beta`.
- Packages the x64 dashboard, x64/x86 production plugins, required Qt runtime files, and managed-file manifest.

See [v2.6 Beta release notes](docs/RELEASE-NOTES-v2.6-beta.md) and [installation notes](docs/INSTALLATION-v2.6-beta.md). This working-tree build is not represented as a published GitHub release.

### v2.5 Beta (previous working-tree release)

- Renders bus game time as `Weekday - HH:MM` in the Dashboard route card and the Completed passenger-service Time Table, using the SCS in-game minute counter only.
- Removes the Profile banner, avatar, downloaded profile images, Task History, and rank progression.
- Shows the authenticated account username and the server-supplied `Level N: Title` in one identity line; the desktop never derives a level locally.
- Keeps Monthly Task, account status, role, and sync state.
- Updates application and production plugin metadata to FileVersion `2.5.0.0` / ProductVersion `2.5 Beta`.
- Packages the x64 dashboard, x64/x86 production plugins, required Qt runtime files, and managed-file manifest.

See [v2.5 Beta release notes](docs/RELEASE-NOTES-v2.5-beta.md) and [installation notes](docs/INSTALLATION-v2.5-beta.md). This working-tree build is not represented as a published GitHub release.

### v2.3 Beta (previous working-tree release)

- Clears all current-job dashboard fields when no active job remains, without removing completed records or XP.
- Retains every captured passenger-service stage through `.nlsi` persistence and displays all stops in the completed-job timetable.
- Removes PDF export and its now-exclusive report-generation helper.
- Updates application and production plugin metadata to FileVersion `2.3.0.0` / ProductVersion `2.3 Beta`.
- Packages the x64 dashboard, x64/x86 production plugins, required Qt runtime files, and managed-file manifest.

See [v2.3 Beta release notes](docs/RELEASE-NOTES-v2.3-beta.md) and [installation notes](docs/INSTALLATION-v2.3-beta.md). This working-tree build is not represented as a published GitHub release.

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

See [v1.9.4 Beta release notes](docs/RELEASE-NOTES-v1.9.4-beta.md) and [installation notes](docs/INSTALLATION-v1.9.4-beta.md). This candidate is not identified as a published GitHub release by this documentation.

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

See [`docs/RELEASE_HISTORY.md`](docs/RELEASE_HISTORY.md) for the expanded summaries and limits on undocumented versions.

## Beta notice

All entries refer to Beta releases. Planned features, unverified live-game behavior, and environment-dependent API behavior must not be presented as confirmed shipped functionality. Check each release page for exact artifacts, validation results, and known limitations.