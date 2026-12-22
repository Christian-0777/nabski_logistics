# NLSI Exclusive Logbook 4.0 — Development Release Notes

> **Status: Draft / development scope.** This document records the intended 4.0 changes. It does not certify that the implementation, tests, builds, or installer are complete. Update this document with verified results before publishing a final release.

## Planned changes

### Trailer license plate country IDs

- Preserve the SCS-provided license plate country ID for each attached trailer.
- Retain indexed trailer identity and country information for multi-trailer configurations.
- Trace and correct filtering across telemetry collection, snapshot/IPC transport, local job history, completed-job serialization, desktop synchronization, API validation, and database persistence.
- Preserve existing trailer plate and country-name fields.
- Keep older job records and payloads valid when country IDs are absent.
- Avoid replacing valid stored country IDs with empty or unavailable values during job updates.

### Dashboard damage-event reliability

- Investigate the complete damage-event path from telemetry publication through application ingestion and Dashboard SUMMARY rendering.
- Ensure consecutive vehicle, trailer, and cargo damage events are retained and displayed independently.
- Prevent an event from being overwritten before the application consumes it.
- Preserve unique event IDs, sequence numbers, timestamps, chronological ordering, and legitimate duplicate protection.
- Ensure the SUMMARY updates when the active job's event collection changes, without requiring the user to reopen the job.
- Preserve existing event persistence and API synchronization.

### Data and compatibility

- Keep existing damage calculations and backend event metadata.
- Preserve truck, car, and coach/bus job functionality.
- Maintain compatibility with older local job records and API payloads.
- Use additive database migrations only if a schema change is demonstrated to be necessary.

### Release deliverables targeted

- NLSI Exclusive Logbook 4.0 Windows application.
- Version 4.0 SCS telemetry plugin DLL.
- Complete application payload.
- Version 4.0 installer.
- Updated release documentation and SHA-256 manifest, if included in the final release package.

## Verification checklist

Complete and record each item before removing the draft status:

- [ ] Trailer country IDs survive single- and multi-trailer serialization.
- [ ] Trailer country IDs survive API validation, persistence, and retrieval.
- [ ] Consecutive damage events are delivered, ingested, persisted, and rendered.
- [ ] Event ordering and duplicate protection are verified.
- [ ] Existing truck, car, and bus regression tests pass.
- [ ] API tests pass, including older payload compatibility.
- [ ] Application build succeeds.
- [ ] Telemetry plugin DLL builds for the required architectures.
- [ ] Payload contents are inspected and verified.
- [ ] Installer compiles and installation/upgrade behavior is tested.
- [ ] SHA-256 manifest is generated and independently verified.

## Release information

- Version: 4.0
- File version target: 4.0.0.0
- Product version target: 4.0
- Release date: To be set when the release is finalized.
- Publication status: Not confirmed by this draft.

## Notes

Do not describe planned fixes as completed until source changes and relevant verification evidence are available. Add known issues, migration instructions, compatibility notes, and actual test/build results before publishing the final 4.0 release.
