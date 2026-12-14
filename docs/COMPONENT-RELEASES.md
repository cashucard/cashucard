# Component releases

Each component has its own release version and tag. A commit can affect several
components; release the components that need delivery. The pipelines below
require the external environment and signing setup listed here.
Release helpers require Python 3.13 (configured explicitly in their workflows).
Existing store identities, upload keys and Cloudflare recovery secrets remain the
authorities. Do not generate replacement signing keys to make CI pass.

## Identity and compatibility

| Component   | Current manifest identity                                        | New release tag              |
| ----------- | ---------------------------------------------------------------- | ---------------------------- |
| Firmware    | `applet/pom.xml`: 3.2.0; tracked CAP `cashu-javacard-3.2.0.cap`, APDU version 3.2 (approved 2026-12-14) | `firmware-v3.2.0` |
| cardkit     | `tools/cardkit/package.json`: 0.6.0                              | `cardkit-v0.6.0`             |
| Ops-service | `ops/package.json`: 0.2.1                                        | `ops-v0.2.1`                 |
| Provisioner | `apps/provisioner/package.json`: 1.0.1, build 19                  | `provisioner-v1.0.1-build.19` |

These examples identify source versions. Existing store build numbers remain
reserved; use a new build number for a new upload. The next mobile release needs
a new monotonically increasing build in package.json, Android Gradle and iOS
Info.plist. Historical `v2.1.0` and `provisioner-v1.0.0-beta.1` releases remain
valid historical records; do not move or retag them. Corrected firmware Maven
metadata does not alter the CAP.

Provisioner 1.0.1 build 19 is the first store build that makes 3.2 cards. It carries what 1.0.0 build 18 carried and
nothing else. Build 18 (`provisioner-v1.0.0-build.18`) was tagged and not released to a store: version 1.0.0 is live on
the App Store, which lists it as 1.0, and Apple accepts a later build only under a higher version, so the version moves to 1.0.1 in
package.json, Android Gradle (`versionName`) and iOS Info.plist (`CFBundleShortVersionString`), and the build to 19.

Provisioner build 18 makes 3.2 cards. It installs the released 3.2 card file (`firmware-v3.2.0`, load file sha256
`c525db93…`, 44,881 bytes), on the app's list of approved load files since the owner's approval of 2026-12-14 (D260).
It reads 2.1, 2.2, 3.0, 3.1 and 3.2 cards, so the 3.1 cards earlier builds made are still read; build 17 and earlier
refuse a 3.2 card. It holds no other change from build 17. The 3.2 file's chip run of 2026-11-26 used desktop tools,
and no install of it by this app is on record yet. The [cardkit 0.6.0 notes](../tools/cardkit/README.md#060) say what
changes for a host.

Provisioner build 17 can retry an interrupted install on the original blank J3R180.
It shows the home-screen label **Cashu Setup** on iPhone and Android. The reset
screen explains how the holder can settle retained entries when changing mints.
The [physical qualification](reports/HARDWARE_TEST_REPORT_2026-11-27.J3R180.md)
covers the iPhone retry. The [cardkit 0.5.0 notes](../tools/cardkit/README.md#050)
describe the optional host API used by Setup.

Provisioner build 16 (the app is named Cashu Card Setup; the version stays 1.0.0) holds, since build 15: the released 3.1 card
file (`firmware-v3.1.0`, load file sha256 `b2afa9a8…`) on the app's list of approved load files (#266); the app reads 2.1, 2.2,
3.0 and 3.1 cards; the new name (#265); the card maker's name and tag address set in the app, with no maker built in (D239,
#267); and the "Other mint…" cell (ENG-857, #251). On 2026-11-24 the operator installed the released 3.1 file with a development-signed build of build 16 (commit `a5ed77e`) on a J3R180 keyed for SCP02 and on a J3R452 keyed for SCP03 (`reports/HARDWARE_TEST_REPORT_2026-11-24_setup-build-16.md`). Not shown: an install on a J3R180 keyed for SCP03, and an install by the released files themselves (they differ from that build by one display fix, #269).

Firmware 3.2.0 (D244 to D259) is the tracked file (load file `c525db93…`, 44,881 bytes). On 2026-11-26 it passed the whole chip run on three cards: a CardLogix J3R180 keyed for SCP03, an NXP J3R180 keyed for SCP02 and a J3R452 (`reports/HARDWARE_TEST_REPORT_2026-11-26_3.2-final.md`); it is on refcheck's PROVEN list. The owner approved it on 2026-12-14 (D260): it is released as `firmware-v3.2.0`, tagged after the merge, and its load file is on the set-up app's list of approved load files (D74). The chip run was made on commit `70bff21` (branch `card-3.2-waits`), which is not in this repository's history: the source here was laid out to build the same file (`2088d33`). The file that ran is the tracked file, CAP sha256 `a94f6acd…`, as the report's table gives, and CI's rebuild of the tracked CAP ties that file to this source. Firmware 3.1.0 is the first released card version of the 3.x line: 3.0 is never released, and no `firmware-v3.0.0` tag
will be cut (D237). 3.0 is the 3.0 wire after the merge of 2026-11-19: `SELECT` and `GET_INFO`
answer `03 00`, and the decisions are D183 to D230 (spec/APDU.md); it is a development step, as 2.3 was. Firmware 3.1.0 is
3.0's wire answered sooner (`03 01`, D231 to D237). The `cashu-javacard-3.1.0.cap` tracked until 3.2 (load file `b2afa9a8…`, with
D236's review fixes) was installed and paid from at a test mint on card 58206920, a J3R180 keyed for SCP03 according to
the card's supplier, on 2026-11-23 (docs/reports/HARDWARE_TEST_REPORT_2026-11-23_58206920_3.1-review.md). The same day it was installed and paid from at
a test mint on a J3R452, card 36813121, and on a J3R180 keyed for SCP02, card 09334220: runs the owner counts on the
contributor's logs (docs/reports/HARDWARE_TEST_LOGS_2026-11-23_3.1-review/), with the gaps D238 lists. The file before it (load file `9ed12359…`, 3.1
on D228's review fixes) was installed and paid from at a test mint on card 58206920 on 2026-11-21
(docs/reports/HARDWARE_TEST_REPORT_2026-11-21_58206920_3.1-merged.md); the 3.0 file it sits on (load file `99a66ba7…`,
with D228's review fixes) was installed and paid from at a test mint on the same card on 2026-11-22
(docs/reports/HARDWARE_TEST_REPORT_2026-11-22_58206920_3.0-ib.md; see D230 for what that run covered), and stays on
refcheck's PROVEN and in the history, with no tag of its own. `firmware-v3.1.0` was tagged at b9a65fc and released on 2026-11-24, on the operator's approval.
No J3R180 keyed for SCP02 will be given a 3.0 file: according to the card's supplier the chip's manufacturer has retired that keying (D229). 330ffa1's
file, load file `4014e7f1…`, and the 3.0 file `d69742d0…` (9ac55c1) were installed and paid from at a test mint on card
58206920 on 2026-11-21 (docs/reports/HARDWARE_TEST_REPORT_2026-11-21_58206920_3.1.md,
docs/reports/HARDWARE_TEST_REPORT_2026-11-21_58206920_3.0-neutral.md). The last firmware this repository counts as run on a
J3R180 keyed for SCP02 was numbered 2.3 (`02 03`, `cashu-javacard-2.3.0.cap`, load file `05c9b847…`), never
released under a tag.

Firmware's protocol major/minor follows SELECT/GET_INFO. An applet behavior change
ships its rebuilt CAP, hash and generated load-file pins together, with hardware
evidence as required by AGENTS. A host API change uses cardkit's independent
compatibility policy. Ops schema/recovery changes retain migration compatibility
and fences; redeploying old code is not a database rollback.

## Verification and tags

Update the component's manifest and its entry in [the release notes](RELEASE-NOTES.md) in a reviewed PR.
After merge, tag that exact main commit with its component tag. The release
identity guard is loaded from main, verifies tag ancestry before checking out
the requested commit, and validates its manifest/native versions and tag target; branches, mismatched versions and legacy tag shapes are rejected.

`component-release.yml` handles component tags or an explicit dispatch of an
existing tag. It calls the complete reusable CI workflow with `full: true` before
building artifacts. The source checkout is fixed to the verified commit.

- Firmware publishes the exact tracked `.cap`, its hash in `SHA256SUMS`, and
  provenance. The rebuilt CI CAP proves code equivalence but is not substituted
  for the pinned release file (its manifest contains a build timestamp).
- cardkit publishes an npm-installable `.tgz` with JavaScript, declarations,
  React Native source and declared public exports. There is no npm-registry push.
- Ops publishes a tarball containing separate staging and production bundles,
  their tagged Wrangler configurations and a file hash/provenance manifest.
  It also publishes `ghcr.io/cashucard/ops-service:X.Y.Z` for Linux AMD64 and
  ARM64, with OCI build provenance and an SBOM. `ops-container.json` records
  the immutable registry digest and source commit in the signed release
  provenance. Existing image versions are refused before publishing; the
  GitHub release waits for successful image publication and platform checks.
- Provisioner builds signed AAB/IPA candidates into a **draft** GitHub release,
  with the unchanged pinned applet CAP attached.
  No automatic build-number increments, certificate creation or store submission
  occurs. TestFlight's internal-only export flag is explicitly false.

Component tag releases are serialized and never overwritten on a rerun. An
already published artifact remains authoritative; an existing unfinished draft fails with an explicit recovery instruction.
Inspect and finish or remove that abandoned draft before retrying; artifacts are
never silently replaced under a released tag. A failed candidate build
can be retried before publication with the same committed identity.

## Ops deploy

For standalone hosting, use the [container runbook](../ops/docker/README.md).
The first GHCR package may require a package administrator to set its visibility
to Public in GitHub Package settings. Verify anonymous access before announcing
availability. The workflow uses its repository token with `packages: write`;
it needs no registry password stored as a repository secret. GitHub documents
[container package visibility and repository linkage](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

Configure GitHub environments `ops-staging` and `ops-production` with appropriate
reviewers/deployment branch rules, a narrowly scoped `CLOUDFLARE_API_TOKEN` secret
and public `CLOUDFLARE_ACCOUNT_ID` variable. Repository code cannot configure or
prove those controls; an organization administrator must set them.

Dispatch **Deploy versioned ops service** with an existing published `ops-vX.Y.Z`,
a target, and the exact tag repeated as confirmation. It verifies main ancestry,
downloads the artifact from that release, rejects unsafe archive paths/links,
checks every file against provenance and the tagged configurations, then uploads
the prebuilt target bundle with `--no-bundle --keep-vars`. Secrets are exposed only
to the final deploy step. Production and staging keep their own Worker/DO/R2
bindings, migration history, variables and cron schedules. This is not a bootstrap
or a credential rotation pipeline.

Before the first production use, validate a staging deployment, backup freshness,
operator access and recovery admission using the existing runbooks. A manual
production deployment remains an explicitly approved action. The workflow cannot
prove that the deployed service's live backup/custody state is ready.

## Provisioner signing and upload

Configure GitHub environment `provisioner-release`, protected for release tags.
Store existing signing material as environment secrets; never commit it:

| Platform | Secret inputs / public pin                                                                                                                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android  | `CASHU_ANDROID_KEYSTORE_BASE64`, `CASHU_ANDROID_UPLOAD_STORE_PASSWORD`, `CASHU_ANDROID_UPLOAD_KEY_ALIAS`, `CASHU_ANDROID_UPLOAD_KEY_PASSWORD`; variable `CASHU_ANDROID_UPLOAD_CERT_SHA256` pins the existing registered upload certificate. |
| Apple    | `CASHU_APPLE_DISTRIBUTION_P12_BASE64`, `CASHU_APPLE_DISTRIBUTION_P12_PASSWORD`, `CASHU_APPLE_PROFILE_BASE64`; existing team `H7UAM79QQP`, bundle `com.islandbitcoin.provisioner`, App Store profile including NFC TAG entitlement.          |

Mobile workflows use Ruby 3.3 with Bundler 2.6.9, matching the lockfile. The
unprivileged native CI job loads locked Fastlane and lists lanes without
credentials and round-trips a property list before any signed release/upload is
attempted. The lock uses CFPropertyList 3.0.8 because the later 3.0.9 release
[requires Ruby <3.2](https://rubygems.org/api/v2/rubygems/CFPropertyList/versions/3.0.9.json);
Fastlane/CocoaPods stay at their existing versions, with explicit macOS/Linux
platform variants.

The runners install locked dependencies and build against `https://ops.cashucard.org`.
The iOS runner must have Xcode/iOS SDK 26+; an older runner fails before building.
The Apple identity is imported into an ephemeral keychain; no match write,
automatic profile creation or version increment occurs. IPA checks verify the
signature, app version/build, distribution profile, team and NFC AID/entitlement.
Android checks the upload certificate pin, release signing, SDK and 16KB native
alignment. Build credentials are removed on exit. CI tests use an unrelated
public temporary Android signer, never the upload key.

Publish the reviewed candidate release when its artifact evidence is accepted.
Configure environment `provisioner-store` with protected manual uploads:

- TestFlight: `APP_STORE_CONNECT_KEY_BASE64` (existing API `.p8`),
  `APP_STORE_CONNECT_KEY_ID`, `APP_STORE_CONNECT_ISSUER_ID`.
- Play: `PLAY_SERVICE_ACCOUNT_BASE64` (scoped Play Developer service-account JSON).

Dispatch **Upload versioned provisioner candidate**, select TestFlight or Play,
choose Play `internal` or `beta` explicitly, and repeat the exact tag. The workflow
checks source provenance and checksums and uploads the existing signed artifact;
it does not rebuild. The verifier requires both native artifacts and the CAP,
checks every payload against the manifest, and requires complete checksum
coverage including the manifest itself. TestFlight uploads remain eligible for external review but
do not automatically assign external groups or bypass Beta App Review. Play
uploads use the chosen testing track and preserve listing metadata, images,
screenshots and country configuration. App Store production submission, review
video, tester eligibility and release approval remain separate store steps.

No signing/environment secrets were added or read as part of the repository PR.
Until these environments are configured, the pipeline definitions are ready for
validation but their signed native builds and live deployment are unverified.

## Focused CI

`tools/ci/affected.cjs` compares PR changes from their merge base; main push diffs
compare before/after trees directly, including force-push deletions. Renames keep
both paths. Unknown paths or missing history request the full matrix.

Documentation-only changes run policy checks and the gate. Website-only changes
run website checks (a changed installation guide also checks the CAP). Phone UI
changes run app type/lint/tests and both Metro bundles. Native/build changes also
run Android. Backup copier changes include the actual local WebDAV round trip.
Protocol, firmware, cardkit, ops auth/admission/schema, phone persistence/recovery,
recovery contract tests and workflow policy changes retain the full integration
matrix. Mint integration runs against local simulated mints.

`CI gate` always runs and requires selected jobs to succeed and unselected jobs
to be skipped. A failed detector, missing job, cancelled matrix or selected-but-
skipped job fails the gate. Configure branch protection to require **CI gate**,
replacing old individually required checks that now legitimately skip. The
workflow PR does not change branch protection by itself. Manual CI dispatch and
all release verification run the complete matrix.

The reusable-workflow token permissions follow
[GitHub’s permission inheritance rules](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations).
Fastlane action paths follow its
[documented directory behavior](https://docs.fastlane.tools/advanced/fastlane/);
lanes use the actual `ios/` workspace and never increment committed versions.
