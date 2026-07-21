# Contributing to ObservationPost

ObservationPost holds diagnostic tooling — debuggers that connect to a family product's
root-privileged, break-glass debug channel. Because these tools carry that much authority, the bar
is high: correctness and safety over features.

## Before you propose

- **Know the contract.** The tools are clients of the debug-channel protocol, defined by the
  [Debugging Doctrine](https://github.com/CommonPractices/design-doctrine) (principle) and the
  [debug-channel blueprint](https://github.com/CommonPractices/blueprints) (shape). A change that
  diverges from that contract must argue *why*, and surface it as a finding — not work around it
  silently.
- **Security is the North Star here.** A debug tool sees internals and can reveal secrets. Anything
  that weakens gating, leaks a revealed secret, or relaxes the redaction floor is a defect, not a
  convenience.
- **Accessibility is not optional.** A tool with a GUI is built to be operable by screen-reader and
  keyboard-only users from the start, not retrofitted.

## How

1. Open an issue describing the change.
2. Drafts land in `docs/_working/`; **nothing self-promotes** — the owner cuts and promotes.
3. Provenance and status are explicit: mark what is verified, documented, or assumed.

## Licensing

Under the repository's stated license.
