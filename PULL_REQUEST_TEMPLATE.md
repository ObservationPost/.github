## What & why

<!-- What does this change, and why? Link the issue. -->

## Debug-channel contract

- [ ] This conforms to the debug-channel protocol (Debugging Doctrine + blueprint); any divergence
      is surfaced as a finding, not worked around silently

## Safety

- [ ] Does not weaken the two-gate posture, the credential/allowlist, or the redaction floor
- [ ] Any secret-reveal path stays explicit, per-secret, and audited — never a wholesale off-switch

## Accessibility (if it touches a GUI)

- [ ] Operable by screen-reader and keyboard-only users

## Record

- [ ] Status and provenance are explicit; nothing self-promotes
