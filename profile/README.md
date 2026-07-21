# ObservationPost — family diagnostic tooling

ObservationPost holds the tools you reach for when a family product misbehaves and its normal
interface can't explain why. It is not a product itself; it is the vantage from which you watch a
running system — the observation post you occupy when something is wrong.

Its tools are **clients of the debug-channel contract**: any family product that exposes a debug
channel (per the [Debugging Doctrine](https://github.com/CommonPractices/design-doctrine) and the
[debug-channel blueprint](https://github.com/CommonPractices/blueprints)) speaks the same
root-privileged, break-glass diagnostic protocol — so one tool debugs them all, the way `adb` talks
to any Android device.

## Repositories

- **[Oscura](https://github.com/ObservationPost/Oscura)** — the debug client: a portable GUI + CLI
  that connects to any family product's debug channel. Source-available (BSL 1.1). *(Scaffold — the
  client is not yet implemented.)*

This index is updated as repositories land.

## How it relates to the family

A product ships no debugger of its own: it exposes a debug channel (off by default, break-glass),
and an ObservationPost tool connects to it. The tools live here, **outside** any product, because a
debugger must stand apart from the thing it inspects — and outside the presentation layer it may be
asked to debug.
