# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-12-08

### Added
- Support for PHP 8.0–8.3 and Symfony 6.4 / 7.4.
- GitHub Actions test matrix (PHP 7.4 lowest/highest, 8.1, 8.3), with PHPStan,
  Psalm, PHPCompatibility 7.4–8.3 and `composer audit` on PHP 8.3.
- `make phpcompat-83-src` target.

### Fixed
- Added `array` return type to `SymfonyMessengerEventSubscriber::getSubscribedEvents()`
  and `void` to `MmsIdempotentConsumerSymfonyMessengerExtension::load()`
  (Symfony 6.4/7.4 deprecations).

### Changed
- Explicit version constraints instead of open-ended `>=`:
  `php ^7.4 || ^8.0`, Symfony (`messenger`, `serializer`, `property-access`,
  `dependency-injection`) `^5.4 || ^6.4 || ^7.4`,
  `mrandmrssmith/idempotent-consumer-bundle ^1.0 || ^2.0`.
- Explicit Symfony requirements for the other components the bundle uses
  (`config`, `event-dispatcher`, `http-kernel`): `^5.4 || ^6.4 || ^7.4`.
- Docker dev image and pre-commit hook: PHP 7.4 base image, hook runs on PHP 8.3.

### Removed
- Support for PHP 7.2 and 7.3.
- Support for Symfony 4.4 (EOL; no longer installable with Composer 2.9+
  security blocking).
- `roave/security-advisories` from require-dev (not installable on PHP 7.4);
  use `composer audit` instead.

## [<VERSION NO>] - <DATE>

### Added

### Fixed

### Changed

### Removed
