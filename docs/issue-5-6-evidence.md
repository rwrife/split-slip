# Sharing, data ownership, and layout evidence

## Project closeout scope, 2026-12-11

The owner directed closeout around a working, building iPhone app and explicitly
excluded app deployment. Software acceptance for issues #5 and #6 is the
implemented backup/export/deletion and integrated regression coverage, verified
by the exact-main pinned native simulator run
[46479281614](https://github.com/rwrife/split-slip/actions/runs/46479281614)
at `fdb0080ccd33365bd76553a5d348ebe233bc887c`. That run completed successfully,
including the pinned iOS build, simulator journeys, and device-family guard.

Physical iPhone VoiceOver, PhotosPicker, Files-provider, share-sheet, offline,
and termination evidence remains **not run** and is deferred from this project
closeout; simulator results are not represented as hardware evidence. No signed
archive, upload, TestFlight processing, or App Store release is claimed. See
[release scope](release-checklist.md). Historical notes below retain test
counts and facts as they were recorded at the time.

Work continues from merged PR #12 (`12fdbe0`).

Current release configuration, 2026-11-30: the protected `testflight`
environment now exists with required reviewer `rwrife`, administrator bypass
disabled, and a `main`-only deployment branch policy. The missing-environment
notes below are historical. Deployment is outside the current closeout scope;
no release was attempted.

## Implemented

- Warm, adaptive receipt cards; search by item/person; full-card hit targets; prominent totals; person badges; reviewed finalized summaries; accessible item-removal controls.
- Preview all-person or selected-person text/CSV, share explicitly through the system sheet, or save CSV to Files. Text cells are quoted and formula-leading input is neutralized. Photos/internal UUIDs do not enter shared summaries.
- A version-1 folder backup with manifest, receipt JSON, and optional sanitized JPEGs. Each native export has a unique owned temporary name, cleaned on completion/cancellation and next launch, avoiding collisions after canceled exports. Validation rejects unsupported versions/currencies, duplicate identities, unknown rows/recipients, invalid weights and amounts, inconsistent finalized totals, unexpected paths, symlinks, and excessive sizes. Imports are fully staged before replacement confirmation.
- Transactional SwiftData collection replacement plus a durable cross-store recovery journal. A pre-restore folder remains exportable; failure and interrupted-restore recovery preserve original receipts. Successful restore resets workspace preferences; rollback restores prior selections.
- Confirmed receipt/all-data deletion, owned-photo cleanup, orphan-photo cleanup on delete-all, and removal of recovery copies. Exported copies and OS backups are explicitly outside deletion scope.
- Draft-to-finalized transitions use one database transaction. Photo copy failure prevents finalization; stored corruption/fetch failures surface errors rather than an empty library.
- Corrected JPEG DRI/DNL segment handling, strict real-image decoding on Apple, bounded 48 MP input/4,096-pixel working image, orientation application, and removal of metadata after re-encoding. Image replacement no longer deletes the original before writing its replacement.
- Protected manual release workflow and privacy/support/release-checklist documents. The release workflow has not been executed.

## Local verification, 2026-09-23 (America/Los_Angeles)

Host: Xcode **27.0 (27A266a)**, SDK **27.0**. This is supplemental evidence; the project pin remains **26.0.1 (17A400), SDK 26.0**. The pin selector explicitly reports that the required installation is absent. Existing local Xcode signing/project settings were preserved and excluded from the feature commit.

- **92 Swift tests passed**: 41 core tests and 51 domain/store tests. Cases include exact-cent exports, CSV injection/escaping, empty-draft + finalized backup round trip, real photo backup/deletion, unsupported data, symlinks/traversal/size bounds, tampered shares, injected replacement failure, process-interruption recovery, damaged orphan-photo deletion, durable SwiftData replacement, and corrupt-store reads without erasure.
- **21 Python helper tests passed**.
- Native simulator build passed; built `UIDeviceFamily == [1]` and bundle identifier `com.infinityball.splitslip` were verified.
- Four native journeys passed on **iPhone 18 Pro / iOS 27.0**: manual entry through finalization/preview/relaunch/correction, confirmed deletion/relaunch, reference selection/viewport continuity, and validation/participant-removal confirmation.
- Five native journeys passed on **iPhone 17e / iOS 26.5**, adding largest-accessibility-text layout and canceled native Files operations. Visual inspection caught an ineffective initial dark-mode launch override; an explicit simulator-only appearance override and simplified accessibility header were then added. The final create/finalize/preview, deletion, and accessibility/Files-cancellation journeys all passed again. Final screenshots confirm actual dark appearance and the simplified header.
- An additional full native Files journey passed on iPhone 17e / iOS 26.5: save a folder backup with a real photo, delete all local data, browse/select the backup in Files, confirm replacement, relaunch, and verify the restored photo.
- Release workflow YAML parses; `Scripts/release.sh` passes `bash -n`. Signing/export/upload were **not run**.
- GitHub metadata check found all four expected secret **names**; values were not read. Only the unprotected `copilot` environment exists. A protected `testflight` environment is an explicit release blocker.

The retained results are local `.xcresult` bundles under `/private/tmp/split-slip-*.xcresult`; these are not committed. The normal-size home screenshot in `docs/screenshots/home-simulator.png` is an actual simulator capture, not a design mockup.

## CI updates, 2026-09-26 (UTC)

- PR #16 (`test: scroll the list element in settled steps for virtualized rows`) merged after exact-head green CI at `47f9aee24d415bfe4b67b336b38378da02402064` (`Pinned iOS CI` run `36271912533`, job `108487861876`).
- PR #15 (`Include final Xcode signing and app configuration`) was rebased on current main to pick up the merged UI-test fixes, then merged after exact-head green CI at `89e8061059e02139cc279a01d624b89ab67a9d77` (`Pinned iOS CI` run `36273780393`, job `108492507285`).
- Main now carries both merges and passed exact-head CI at `40ab31f114f1a156bd5964483979351c1fb2ac06` (`Pinned iOS CI` run `36275317803`, job `108496825055`).

## Backup import hardening, 2026-10-14 (UTC)

`LibraryBackup.read(from:)` and the backup image read path no longer trust a
path-only precheck. Each imported child is reopened through `openat(rootFD, …,
O_NOFOLLOW)` against the descriptor of the originally selected folder, and the
kernel-reported descriptor is rechecked as a regular file with exactly one hard
link before any bytes are read. This rejects symlink swaps, hard-link
smuggling, directories, and oversized files even if a Files provider changes
the folder between enumeration and reading. New unit test
`rejectsHardLinksBeforeBackupRead` proves the hard-link case; existing symlink/
oversized/traversal tests remain green (13 backup-suite tests on Linux Swift
6.2, supplementary unit tier). Native device behavior with a real cloud Files
provider remains an open device gate.

## Backup image sanitization boundary, 2026-10-26 (UTC)

`LibraryBackup.init` now runs every programmatically supplied image through
the same `ReferenceImageSandbox.sanitize` boundary as folder imports. A caller
can no longer write metadata-bearing, non-JPEG, empty, or corrupt bytes
directly into backup files or recovery folders; oversized totals are still
rejected before any file is written. New test
`programmaticBackupSanitizesImagesBeforeWriting` proves EXIF/GPS marker removal,
JPEG output, and rejection of non-image payloads (102 Swift tests on Linux
Swift 6.2, supplementary unit tier; native pinned CI re-runs the same suite on
the Apple runner). Real-device share/Files evidence remains open, so this
change refs rather than closes #5.

## Backup import non-blocking file boundary, 2026-10-27 (UTC)

`readRegularBackupFile` now passes `O_NONBLOCK` alongside `O_NOFOLLOW | O_CLOEXEC`
when acquiring candidate backup files (via `openat` from the pinned folder root
or direct `open`). An attacker-supplied named pipe (FIFO) placed inside a
selected backup folder now fails immediately during read/open rather than
hanging the process indefinitely waiting for an external writer before `fstat`
can reject the non-regular file type. Added regression test
`rejectsFIFOWithoutWaitingForWriter` in `LibraryBackupTests` (103 Swift tests
on Linux Swift 6.2, supplementary unit tier; native pinned CI re-runs the same
suite on the Apple runner). Real iPhone share/Files evidence remains open, so
this change refs rather than closes #5.

## Still open

Real iPhone share/Files/VoiceOver/PhotosPicker/offline/termination evidence was unavailable on the headless executor and remains deferred. The protected TestFlight workflow is retained for a future, separately authorized release; it was not run. No TestFlight or App Store availability is claimed.


## September 24 usability follow-up

- The equal split action now sits above the editor tabs and applies to the whole receipt. People can have fixed dollar amounts; the remaining cents divide equally among automatic people in stable order. Item/adjustment edits immediately recalculate the remainder. Clearing an amount returns that person to automatic; overcommitted or invalid amounts block finalization.
- Item assignments remain available through “Assign by item.” Counters reserve space to the left of stationary switches, with 44-point controls and extra vertical padding.
- Visible confirmed deletion is available for each draft and finalized receipt. Finalized people expand downward: item splits display exact personal item/adjustment amounts; whole-receipt splits explicitly label the shared items’ full prices separately from the person’s total.
- Allocation rule 2 preserves receipt-wide fixed amounts in saved drafts, snapshots, corrections, and backups. Rule 1 remains readable. Backup manifests and store record versions prevent older builds from silently discarding the new split method.
- Small-screen data-operation feedback stays pinned onscreen. Files test navigation handles both filename field variants and the system’s remembered export folder.
- New receipts include a linked “Receipt total” starter item. Entering the total, adding people, and tapping “Split equally” is sufficient to finalize. Adding individual items replaces the starter; editing its amount or adding adjustments ends the automatic link. Corrections preserve the link.
- Local domain/core verification: 99 Swift tests passed. Native and pinned CI verification of the final update is tracked in PR #13.

The final request to push all changes also includes the existing local Xcode project configuration (automatic signing, app category, and portrait orientation). All local builds and simulator journeys above used that configuration. Pinned CI continues to disable signing explicitly.
