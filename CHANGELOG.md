# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Cover: the official logo of RESOL (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-28

### Added

- RESOL KM2, DL2, DL2Plus and DL3 read locally (device information, then the
  live data), one Gladys device per VBus packet, read-only.
- Temperatures, pressures and the other values with a unit; lifetime heat
  quantities, operating hours (also from operating seconds) and total
  volumes through a guard (never 0, never a drop nor a jump without the
  two-click "Accept the held counter" action; an accepted value is a floor).
- The class of each counter of the VSF taken from a table built from its
  English, German and French names (the same whatever the language of the
  data logger), searched with the address masks of the VSF as resol-vbus
  does (the 2nd heat quantity module and the next ones too); counters of a
  period and settings stay plain; counters split in Wh / kWh / MWh put back
  together (published apart when a lower piece reads 1000 or more: the same
  counter in two units).
- Refused credentials kept as a final stop; test button; stale VBus packets
  no longer published.

[Unreleased]: https://github.com/LM1LC3N7/gladys-resol/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-resol/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-resol/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-resol/releases/tag/v0.1.1
