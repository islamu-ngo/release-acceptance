# Sandbox signer history

No signing key has been enrolled for `islamu-ngo/release-acceptance`. Only an active public entry in [allowed-signers](allowed-signers) can authorize a signature. This history grants no access.

## Enrollment and withdrawal

1. The operator creates a dedicated passphrase-protected Ed25519 or hardware-backed FIDO2 key offline. Never reuse a login or producer key. Keep private material outside Git and CI.
2. The reviewer confirms the operator's principal and compares the SHA-256 fingerprint of the public key with the operator's independent record. Require exactly `namespaces="git,islamu.release-acceptance.release-checksums"` for signed Git tags and offline checksum signatures.
3. Review the public entry and history together. Record the principal, key type, verified fingerprint, effective date, reviewer and reason here. A new key requires a new entry. Enrollment does not authorize a tag or hosted run.
4. On withdrawal, remove the public entry from `allowed-signers` and append the effective date, fingerprint and reason here. Preserve prior history and never move or recreate a tag.
