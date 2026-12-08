# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of Bosch (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-06

### Added

- First version: Buderus (Bosch group) boilers and heat pumps through their
  local KM50, KM100 or KM200 gateway (access token and app password): outdoor
  and supply temperatures, system pressure, and for each heating and hot
  water circuit its temperature, setpoint and mode; one Gladys device per
  gateway.
- The modes and the room and hot water setpoints behind one option, off by
  default, within the bounds the gateway gives; room 5 to 30 °C; hot water
  65 °C at most (ceiling 40 to 65 °C, 65 °C by default).
- An "Off" mode of a circuit needs no option and is held by nothing but a
  missing configuration, a mode the circuit does not list or another gateway
  at the address; kept in `/data` and sent again by the reads until the
  gateway answers it.
- Only an answer whose first block does not open with the key counts as
  refused credentials: an answer cut short is a failed read (review r1).
- Refused credentials stop the reads (no automatic retry); HTTP 429/5xx
  pause them; "Test the connection" button. English and French.

[Unreleased]: https://github.com/LM1LC3N7/gladys-bosch-thermostat/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-bosch-thermostat/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-bosch-thermostat/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-bosch-thermostat/releases/tag/v0.1.1
