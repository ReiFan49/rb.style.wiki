## [Unreleased]

### Added

- `project` Adoption of CHANGELOG file.

## [0.0.2] - 2026-10-02

### Added

- `cop` Config Injection system to allow the configuration adapts dynamically with the RuboCop even the future version of it.
- `cop-config` Add Rubocop version-gated configurations for `diff_comma` over `consistent_comma`.
- `development` Some default `bin` folder copied through other on-going project of mine.

### Changed

- `project` **Repository content are split based on upstream target.**
- `gem` Required Ruby Version is `2.5`.
- `gem` Required Rubocop Version is `~> 1.0`.
- `development` Rake default task now applies Rubocop as well.
- `development` Tell RuboCop to stop suggesting extensions *locally* for the repository.

### Deprecated

- `config-structure` Consider Rails config (`rails.yml`) for removal, for now.

### Removed

- `cop` Configurations are not loaded through `inherit_from`/`inherit_gem` functionality anymore.

## [0.0.1.1]

### Fixed

- `cop-config` Unused scoped/method arguments priority lowered.
- `cop-config` Multiline Comma definition should not restricted to one-per-line, while retaining the comma is a must.

## [0.0.1.0] - 2026-08-18

### Added

- Initial release of the gem.
- `config-structure` RuboCop configurations (`general.yml`, `rails.yml`) to use through `inherit_from`/`inherit_gem` top-level keys.
- `config-structure` Rails RuboCop configuration (`rails.yml`) temporarily, in-case there'll be a use in the future...

[unreleased]: https://github.com/ReiFan49/rb.style/compare/v0.0.2...HEAD
[0.0.2.0]: https://github.com/ReiFan49/rb.style/compare/v0.0.1...v0.0.2
[0.0.1.1]: https://github.com/ReiFan49/rb.style/compare/v0.0.0...v0.0.1
[0.0.1.0]: https://github.com/ReiFan49/rb.style/release/tag/v0.0.0
