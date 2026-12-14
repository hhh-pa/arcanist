# T1345: Port unported upstream Arcanist changes to Rust

Keep the Rust Arcanist port current with upstream behavior without importing
upstream PHP-only history or implementation. The upstream range contains one
change that affects a PHP helper still shipped and invoked by Rust
`arc liberate`: stop requesting `E_STRICT` on PHP 8.4 and newer.

## Part 1 — User / functional specification

### Current situation

The local Rust port and `phacility/arcanist:master` share history through
`e50d1bc4`. Upstream has eight commits after that point. Most address PHP
runtime compatibility in PHP code that is not part of the Rust implementation.
The retained `support/init/init-script.php` is an exception: the Rust
`liberate` workflow shells out to `support/lib/rebuild-map.php`, which requires
this bootstrap, and the bootstrap still unconditionally includes `E_STRICT` in
its error-reporting mask.

PHP 8.4 deprecates use of `E_STRICT`. The upstream fix selects
`E_ALL | E_STRICT` only before PHP 8.4 and `E_ALL` from PHP 8.4 onward. The
Rust port has not yet applied this change to its retained helper.

### User scenarios

1. As a user running Rust `arc liberate` with PHP 8.4 or newer, I want the
   shipped PHP bootstrap to avoid the deprecated `E_STRICT` constant so that
   the helper does not emit a deprecation warning for this setting.
2. As a user on an older PHP version, I want the existing strict error
   reporting preserved.
3. As a maintainer, I want only relevant upstream behavior represented in the
   Rust port, without merging PHP-only commits or changing unrelated Rust
   workflows.

### Functional behavior

```gherkin
Scenario: Bootstrap on PHP before 8.4
  Given the shipped init script runs on PHP earlier than 8.4
  When it configures PHP error reporting
  Then it enables E_ALL and E_STRICT

Scenario: Bootstrap on PHP 8.4 or newer
  Given the shipped init script runs on PHP 8.4 or newer
  When it configures PHP error reporting
  Then it enables E_ALL without referencing E_STRICT in the active setting
```

The Rust CLI and all other behavior remain unchanged. The other upstream-only
changes in this range are PHP-runtime compatibility fixes or suppress PHP
null-key deprecations that do not apply to the Rust parser; Rust represents
optional short aliases with `Option` rather than PHP null array keys.

### Acceptance criteria

- [ ] AC1 (S1, S2): `support/init/init-script.php` selects
  `E_ALL | E_STRICT` only when `phpversion()` is less than `8.4`, and selects
  `E_ALL` otherwise.
- [ ] AC2 (S1, S2): a regression test pins both branches of the shipped
  bootstrap configuration.
- [ ] AC3 (S3): the change does not merge upstream commits or add PHP-only
  implementation to the Rust CLI.

## Part 2 — Technical specification

### Contracts and data shapes

- The PHP bootstrap error-reporting contract is version-dependent:
  - PHP `< 8.4`: `error_reporting(E_ALL | E_STRICT)`.
  - PHP `>= 8.4`: `error_reporting(E_ALL)`.
- No Rust CLI arguments, output, exit codes, or configuration formats change.

### Constraints

- Preserve the existing behavior on PHP versions before 8.4.
- Do not merge `phacility/arcanist:master` into the Rust branch or retain its
  PHP-only commits.
- Do not port PHP-runtime warning handlers, formatter changes, or utility
  functions that have no Rust behavior to represent.
- Do not add a PHP dependency to the Rust test suite; PHP is not guaranteed to
  be installed in CI.

### Implementation slices

- Slice 1: update the retained PHP bootstrap and add a focused source-contract
  regression test in `rust/`; gate with Rust formatting, tests, and clippy.

### TDD plan

- Slice 1: first add a test in `rust/src/liberate_tests.rs` that fails while
  the bootstrap unconditionally uses `E_STRICT` and asserts the PHP-version
  guard plus both error-reporting branches; run `cargo test --locked
  liberate_tests` from `rust`. Then update the bootstrap and rerun that test.
- Run `php -l` on the changed PHP script when PHP is available; CI does not
  require a PHP runtime for this check.

### CI impact

Run the Rust workflow gates applicable to the changed `rust/` code:
`cargo fmt --all --check`, `cargo test --locked`, and
`cargo clippy --all-targets -- -D warnings`, plus the repository quality
gates. No Jenkinsfile, `.arclint`, or GitHub Actions workflow changes are
needed.

## Out of scope

- Porting PHP-only runtime deprecation handling, PHP formatter changes, or
  support utilities with no Rust-side behavior.
- Synchronizing unrelated upstream changes or changing the Rust port's
  established workflow behavior.
- Merging or landing this branch onto `master`.

## Open questions

None.
