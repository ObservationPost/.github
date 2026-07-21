# Security Policy

ObservationPost tools are **debuggers** — they connect to a family product's root-privileged,
break-glass debug channel. That makes them unusually security-sensitive: a debug tool sees internal
state, can reveal secrets (through an explicit, audited action), and can drive a product with
root-level authority. A flaw that weakens the gating, leaks a revealed secret, or lets an
unauthorized client reach a debug channel is treated as **high-impact**.

## Reporting a vulnerability

Do not open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/ObservationPost) on the affected repo, or by email to
**jason.schwefel78@gmail.com**.

Especially wanted: anything that defeats the two-gate posture (local → network), the credential or
host/network allowlist, or the redaction floor and its audited-reveal carve-out.
