# Release acceptance

This public sandbox tests one question: can a separate ISLAMU caller consume the reviewed Release Engineering Actions and retain its own identity? It is not a product, package source, deployment target or publisher. The producer owns the test suite, tools and recovery drills.

Use synthetic inputs only. Review commit metadata, public signer comments, logs and artifacts for disclosure before pushing. A future signing run can leave a permanent public transparency record even after the workflow artifacts expire.

## What is safe to review

The workflow audit pins the provider at `655e2e7c11e9fe7222114fcc5147422417d0c26b`. Its policy checkout must be built before the caller is checked out as data. The release policy and scope registry under `eng/release/policy/` come from that same revision. The standalone CLI supplies its verified tool lock. No SDK, package feed or application build in this repository is a trust source.

The first input is `0.1.0`, based on the initial caller commit `d74a09ee1206c3bd89258f31673d8e4904d77d76`. It declares no packages, images or contract comparisons. Expect exactly the `files` subject. The input date is a fixture value, not evidence that a release occurred.

**Do not tag this branch.** Follow the [sandbox signer history](eng/release/trust/rotation-history.md) for offline enrollment. Before activation, verify the controls below, attestation support, retention and runner budget. Public visibility alone proves none of them.

## Who can approve

`amirakrari` is the sole human authority for final review, merge, release approval and offline signing. Three AI reviewers independently assess architecture and .NET maintainability, security and supply chain, and testing and operational reliability. Record their findings and CI results for the reviewed revisions. Neither AI nor CI can approve a release.

Require only `amirakrari` as reviewer of the `release` environment. Turn **Prevent self-review** off so the steward can approve a run they initiated. Turn **administrator bypass** off so approval cannot be skipped. Allow only the explicitly authorized tag, never a branch. Verify effective settings and retain the approval event for the run.

## What stays out of release jobs

Keep the organization-wide Codecov integration. This sandbox does not upload coverage. Never request or forward `CODECOV_TOKEN`, export the secrets context or use `secrets: inherit`. Review and protect workflow changes: a future workflow could request an available secret. Confirm there are no production deployment credentials, signing credentials or cloud grants. Never inspect a secret value to prove isolation.

Audit and preparation each get only `contents: read`. Only the protected caller signing job requests `id-token: write` and `attestations: write` alongside `contents: read`. Stop if any grant differs from the reviewed scope.

## Activation is separate from review

Branch pushes and pull requests targeting `main` run the read-only [workflow audit](.github/workflows/workflow-security.yml). They cannot trigger the signing workflow.

Leave `ACCEPTANCE_CALLER_SHA` unset. The [release workflow](.github/workflows/release.yml) accepts only creation of `v0.1.0` in this repository. Both the workflow and event commits must match that independently approved caller SHA. A skipped job is not a pass. Do not spend the test tag on a rehearsal: review the complete protected workflow before authorizing a tag.

Before any authorized run, record the following repository variables outside the release assets. Review who can change them. None is a credential.

| Variable | Required value |
|---|---|
| `RELEASE_ENGINEERING_SHA` | Full producer commit pinned in both workflows |
| `RELEASE_CLI_URL` | Approved, credential-free HTTPS URL for that producer's Linux x64 archive |
| `RELEASE_CLI_ARCHIVE_SHA256` | Independently verified lowercase SHA-256 of the exact `.tar.gz` |
| `RELEASE_CLI_SHA256` | Independently verified lowercase SHA-256 of its single executable `islamu-release` |
| `ACCEPTANCE_CALLER_SHA` | Full reviewed **caller** commit, set last and cleared when the window closes |

After the pinned audit succeeds, `curl` fetches the archive outside the payload and `mkdir` creates a private stage that must not already exist. These are the only launch commands. The provider verifies the CLI before use, checks the signed tag against the remote object and release state, then prepares and verifies the seal against the peeled commit. An unexpected subject list leaves the upload without its required path. Record the original run, attempt, tag object, commit, `["files"]`, artifact ID, digest and actual expiry. The requested seven days are not a guarantee. A seal is not a signature.

## Protected signing

Before creating the test tag, verify that an active rule prevents updates and deletion of `refs/tags/v0.1.0` without bypass. The environment restricts which ref can run, not whether that ref can move. Before approving the first attempt, check the exact workflow revision, signed tag object and peeled commit against the live ref. Compare the original seal ID and transport digest with the downloaded artifact and verify the file inventory. Refuse missing evidence, unexpected subjects or a moved tag. Only approve the matching job in `release` after confirming the independent pins and public disclosure scope.

The signing job has no checkout or build. It downloads that run's seal by ID with digest mismatch treated as failure. The pinned Composite Action checks the caller, tag and inventory, signs and verifies `SHA256SUMS`, and requests GitHub provenance for the listed files and the checksum list itself. The workflow retains `SHA256SUMS.sigstore.json` separately as `bundle-<seal-id>` for up to seven days. Record the bundle's own artifact ID, digest, expiry and the GitHub attestation evidence. Verify before expiry; a successful upload alone does not establish acceptance.

Expect issuer `https://token.actions.githubusercontent.com` and identity `https://github.com/islamu-ngo/release-acceptance/.github/workflows/release.yml@refs/tags/v0.1.0`. Reject the same proof against the provider and a different tag. This workflow does not publish releases, packages or images.

**If interrupted, stop.** A failed attestation or bundle upload may follow an already public signature. Close the approval window. Record the original run, attempt, approval, seal ID and digest, last completed step, available transparency and attestation records, and any missing evidence. Reconcile read-only. Mark unknown outcomes as unknown and hold acceptance without the verified bundle. Never rerun to replace evidence, sign again or recreate the tag.

## Upgrade and evidence

1. Review the provider commit and compare the two policy files with its versions. Pin each provider reference to the full reviewed SHA. Independently approve the Linux x64 CLI origin, exact archive SHA-256, executable SHA-256 and producer revision. Do not use CI rehearsal payloads as releases. Reject a repack unless the new bytes are approved.
2. Verify a fresh checkout contains the release configuration, policy, trust record and versioned inputs. Use the trusted producer's `Release.Build validate` on the caller directory without executing caller build logic. Validate workflow syntax and pins. Keep `artifacts/` and all `*.nupkg` files ignored. For optional local installation, copy only the approved package to a new `artifacts/local-feed/<producer-sha>/<version>/` and use the producer's isolated `consumer-smoke` with `ISLAMU_TOOL_APPROVAL`. Compare both copies before cleanup. Never upload that folder.
3. Keep the provider revision separate from the caller workflow revision, annotated tag object and peeled commit. Obtain separate approval for signing and any public transparency record. Revert unshipped changes through review, never by replacing evidence.
