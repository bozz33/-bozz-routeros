# Changelog

All notable changes to this project are documented here.

## [Unreleased]

- complete remaining RC2 real RouterOS certification gates (gate D re-run);
- finalize stable `0.1.0` package metadata and release evidence.

## [0.1.0-rc.3] - 2026-12-20

- fix: the supervisor no longer leaks an unhandled rejection when `stop()` is
  called while the initial connect is still pending;
- fix: the transport now notifies the supervisor on an explicit close, so a
  deliberate shutdown is not mistaken for a lost connection;
- certification: integrate the RC2 CHR reboot gate, the observable reboot
  evidence tooling, and the RC2 errata;
- certification: accept the raw RouterOS HotSpot dead marker `.dead=true`
  alongside `.dead=yes`, without boolean coercion;
- docs: v0.1.0 release surface (API reference, migration guide, security
  policy, support policy, runnable examples).

This is a pre-release. Stable `0.1.0` stays blocked on the documented
24-hour, CHR/reconnect/reboot and physical LAB gates; gate D is still
recorded as incomplete in `certification/STATUS.md`.

## [0.1.0-rc.2] - 2026-08-27

- complete feature-frozen v0 Binary API core;
- add TCP/TLS transport, tagged command multiplexing, strict reply lifecycle, bounded listeners, dual-tag cancellation, ambiguous-write errors, reconnect supervision, and runtime diagnostics;
- pass 47 generic tests and five stress tests;
- pass real TANDA RouterOS 7.24.1 conformance and two-hour listener soak;
- make the synthetic 20k-listener producer deterministic without changing the published runtime artifact.

This entry identifies the internal RC2 candidate. No npm package or stable GitHub release has been published yet.
