# Changelog

All notable changes to the ElevenLabs integration for Gladys Assistant.

## [Unreleased]

## [1.1.3] - 2027-01-01

### Security

- The `ws` WebSocket library is updated to 8.23.4, which fixes two denial of
  service vulnerabilities (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr).

## [1.1.2] - 2026-12-18

### Security

- The Docker image is now based on Alpine 3.25, which fixes the BusyBox and
  OpenSSL vulnerabilities of the previous base image.
- The `ws` WebSocket library is updated to 8.23, which fixes a memory-exhaustion
  denial of service (GHSA-37g9-w4hg-h9qr).
- BusyBox is upgraded in the Docker image, which fixes a heap buffer overflow
  in `wget` (CVE-2026-124747).

## [1.1.1] - 2026-11-30

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.0] - 2026-10-26

### Added

- The v4 and v4 Turbo models of ElevenLabs can be chosen in the configuration.

## [1.0.0] - 2026-10-26

### Added

- First version: ElevenLabs becomes a voice of Gladys (Gladys 5.3 or later).
  Select it on the Artificial Intelligence page, and the "Talk on a speaker"
  scene action speaks with the ElevenLabs voice of your choice. The
  administrator enters the API key, the voice (name or id, with a "List my
  voices" button), the model, the speed and the stability. A sentence already
  spoken is reused without using credits, and the connection status shows the
  credits left.
