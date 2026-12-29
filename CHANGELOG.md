# CHANGELOG

## [1.0.1] - 2026-12-29

### Fixed

- Reject a negative base with `ScaleException` when creating a modular scale.
  Previously, `stepOf()` could return zero for an invalid base.
- Reject a ratio of 1 with `ScaleException` before `stepOf()`, `snap()` or the
  linter can divide by zero. Ratios between 0 and 1 still produce descending scales.

### Changed

- Remove the PHP upper bound in Composer. The minimum remains PHP 8.4.

## [1.0.0] - 2026-01-17

- Initial release.

[1.0.1]: https://github.com/altophp/scale/compare/v1.0.0...v1.0.1
