# Changelog

## [2.0.0] - 2026-12-1

### Added

- New option `RequireWsdlSchema` (default `false`). When `true`, WSDL body validation fails if the WSDL contains no inline schema.

### Changed

- [BreakingChange] Corrected the WS-* namespace identifiers and WSDL namespace matching to use the specification-defined HTTP URIs. Integrations that explicitly match the previous HTTPS WS-* URIs may need updating.

## [1.1.0] - 2026-08-19

### Changed

- Updated Copyright field to comply with platform standards.

## [1.0.0] - 2026-05-12

### Added

- Initial implementation
