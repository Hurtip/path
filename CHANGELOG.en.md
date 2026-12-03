# Changelog

[Português](CHANGELOG.md) | **English**

All notable changes to the Path library will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versioning follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Initial structure of the Path library.
- `filename()` — extracts the filename.
- `extension()` — extracts the file extension.
- `stem()` — extracts the filename without its extension.
- `parent()` — identifies the parent directory.
- `join()` — combines paths.
- `hasExtension()` — checks file extensions.
- `isAbsolute()` — identifies absolute paths.
- Support for textual manipulation of POSIX-style paths.
- Initial test suite with 78 manually verified test cases.
- Documentation describing the current development status.

### Changed

- Refactored `join()` to reuse `isAbsolute()`, reducing code duplication.

### Pending

- Implementation of `normalize()`.
- Automated testing.
- Continuous integration configuration.
- Complete API documentation.
- Usage examples.
- Publication of the first experimental release.

### Development

Development has been temporarily paused to prioritize improvements to array manipulation capabilities in Hurtip, particularly the `push()` and `pop()` methods.

More information is available in the [development documentation](docs/development-status.md).
