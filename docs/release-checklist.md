# Release evidence gates (#6 and #7)

## Project closeout decision, 2026-12-11

The owner explicitly excluded app deployment from the requested closeout.
Issue #7's signing, archive, TestFlight, and App Store work is therefore
deferred and will be closed as out of scope—not reported as completed. No
release workflow was dispatched; no signed archive, upload, or Apple processing
is claimed. This checklist is retained only for a separately authorized future
release.

## Implemented release path

`.github/workflows/release.yml` is manually dispatched from main. It checks that the `testflight` environment exists and has required reviewers, requires a device/CI evidence URL, runs exact-SHA pinned native CI, then invokes `Scripts/release.sh`. The script uses the four existing `ASC_*` repository secrets, creates a private temporary API-key file with cleanup, verifies the pinned toolchain, archives, verifies the signature, bundle ID, and `UIDeviceFamily == [1]`, and exports an IPA with provenance. Upload is an explicit input defaulting to false. No workflow submits to public App Store review.

Upload (when enabled) goes through `xcodebuild -exportArchive` with an upload-destination `ExportOptions.plist`, not `altool` — Apple removed `altool` in Xcode 26, so the pinned 26.0.1 toolchain has no legacy upload tool. `Scripts/tests/test_release_hygiene.py` (11 static tests, run in every CI helper phase) fails the repo if `altool` returns to the release path, if secrets could be echoed, if the key file loses its private-dir/EXIT-cleanup/`unset` discipline, or if the workflow loses manual-dispatch-only triggers, read-only permissions, the protected `testflight` environment, secrets scoped to the environment job, or the upload-defaults-to-false input. These are static repository-posture proofs only.

A configured key is not proof of certificate/profile permissions. GitHub environment access, App Store agreements, signing assets, and an app record must be verified by the account owner. Missing protection or unavailable exact Xcode pin fails the workflow. An upload response is not proof that Apple processing finished.

## Release protection verified, 2026-11-30

The `testflight` GitHub environment now exists. Live API readback confirmed
required reviewer `rwrife`, `can_admins_bypass: false`, and a custom deployment
branch policy allowing only branch `main`. Self-review is allowed so the owner
can approve a release they initiate; automation must not approve that review
on the owner's behalf. No secrets were read or changed.

This removes the missing-environment blocker, not the physical-device,
signing, upload, or processing gates. No release workflow was dispatched.

## Release acceptance checklist

- [x] Configure the `testflight` environment with owner review, administrator bypass disabled, and only `main` allowed (API-verified 2026-11-30).
- [ ] Observe a real release waiting for owner approval and verify it cannot archive before approval. Configuration readback is not runtime gate evidence.
- [ ] Confirm the App Store Connect app record for `com.infinityball.splitslip`, agreements, distribution signing/provisioning access, and a build number newer than any existing Apple build.
- [ ] Review exact-head pinned CI artifacts: Xcode 26.0.1 (17A400), SDK 26.0, domain tests, simulator UI journeys, built device family, and failure diagnostics.
- [ ] Real iPhone: record device model, iOS build, app SHA/build number, VoiceOver reading order, accessibility text, rotation, selected-photo import/cancellation, denied/unavailable assets, and termination/relaunch recovery.
- [ ] Real iPhone: text and CSV share sheets; backup save, selected Files-provider import, restore cancellation, successful restore with photos, and delete-all. Repeat offline. Verify exported names/amounts match the preview.
- [ ] Inspect permissions and entitlements; verify no runtime network dependency. Check photo exports for EXIF/location metadata.
- [ ] Retain a real signed archive, IPA, signature verification, `[1]` device family, and provenance.
- [ ] If uploaded, record the Apple build identifier, upload response, and successful processing/TestFlight status. Resolve encryption/export-compliance questions in the owner account.
- [ ] Prepare actual iPhone screenshots, app description, and hosted support/privacy URLs based on `docs/support.md` and `docs/privacy.md`.
- [ ] Obtain explicit owner approval before public App Store submission.

## Protected release handoff

After the physical-device record in [issue #6 evidence](issue-6-evidence.md)
and the account/signing prerequisites above are complete, set
`DEVICE_EVIDENCE_URL` to the actual retained device/CI results. On an authorized
GitHub CLI host, request an archive without an upload:

```bash
: "${DEVICE_EVIDENCE_URL:?Set the URL of completed real-device and pinned CI evidence}"
gh workflow run release.yml --repo rwrife/split-slip --ref main \
  -f device_evidence="$DEVICE_EVIDENCE_URL" -f upload_to_testflight=false
```

The owner reviews the pending `testflight` deployment in Actions. Retain the
signed candidate and provenance before claiming an archive exists. An eventual
dispatch with `upload_to_testflight=true` still requires owner review; only an
actual Apple build identifier and successful processing can establish TestFlight
availability. Neither dispatch submits to public App Store review.

Local Xcode 27 simulator evidence is supplemental. It does not replace the pinned CI or real-device gates. The release workflow has been prepared but has not been executed or uploaded by this task.
