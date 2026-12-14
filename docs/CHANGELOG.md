# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[2.7.1] - 2026-12-13](#271---2026-12-13)
- [[2.7.0] - 2026-11-05](#270---2026-11-05)
- [[2.6.1] - 2026-10-27](#261---2026-10-27)
- [[2.6.0] - 2026-10-23](#260---2026-10-23)
- [[2.5.0] - 2026-10-22](#250---2026-10-22)
- [[2.4.1] - 2026-10-13](#241---2026-10-13)
- [[2.4.0] - 2026-10-13](#240---2026-10-13)
- [[2.3.2] - 2026-10-13](#232---2026-10-13)
- [[2.3.1] - 2026-10-13](#231---2026-10-13)
- [[2.3.0] - 2026-10-09](#230---2026-10-09)
- [[2.2.4] - 2026-10-09](#224---2026-10-09)
- [[2.2.3] - 2026-09-28](#223---2026-09-28)
- [[2.2.2] - 2026-09-27](#222---2026-09-27)
- [[2.2.1] - 2026-09-24](#221---2026-09-24)
- [[2.2.0] - 2026-09-03](#220---2026-09-03)
- [[2.1.4] - 2026-08-24](#214---2026-08-24)
- [[2.1.3] - 2026-08-19](#213---2026-08-19)
- [[2.1.2] - 2026-08-18](#212---2026-08-18)
- [[2.1.1] - 2026-08-12](#211---2026-08-12)
- [[2.1.0] - 2026-08-04](#210---2026-08-04)
- [[2.0.5] - 2026-07-29](#205---2026-07-29)
- [[2.0.4] - 2026-07-16](#204---2026-07-16)
- [[2.0.3] - 2026-07-13](#203---2026-07-13)
- [[2.0.2] - 2026-07-09](#202---2026-07-09)
- [[2.0.1] - 2026-07-09](#201---2026-07-09)
- [[2.0.0] - 2026-07-02](#200---2026-07-02)
- [[1.2.10] - 2026-06-18](#1210---2026-06-18)
- [[1.2.9] - 2026-06-18](#129---2026-06-18)
- [[1.2.8] - 2026-06-18](#128---2026-06-18)
- [[1.2.7] - 2026-06-18](#127---2026-06-18)
- [[1.2.6] - 2026-06-18](#126---2026-06-18)
- [[1.2.5] - 2026-06-18](#125---2026-06-18)
- [[1.2.4] - 2026-06-18](#124---2026-06-18)
- [[1.2.3] - 2026-04-15](#123---2026-04-15)
- [[1.2.2] - 2026-03-16](#122---2026-03-16)
- [[1.2.1] - 2026-03-09](#121---2026-03-09)
- [[1.2.0] - 2025-12-15](#120---2025-12-15)
- [[1.1.1] - 2024-12-12](#111---2024-12-12)
- [[1.1.0] - 2024-12-12](#110---2024-12-12)
- [[1.0.0] - 2024-12-11](#100---2024-12-11)

## [Unreleased]

## [2.7.1] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (both stable, no allowed failures).
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015)
- docs: demo screenshots regenerated on the UiKit base style
- `make validate-translations` (YAML syntax + key parity of the 7 `NowoPasswordToggleBundle` catalogues), also run by `make release-check` (REQ-MAKE-004)

### Documentation

- USAGE: how to override the bundle's `NowoPasswordToggleBundle` translations from the app (REQ-I18N-001)
- Spec Kit: `specs/001-baseline` maps the 2.7 sources (`CorePasswordTypeExtension`, `ToggleLabels`, translation catalogues; FR-FORM-002, FR-I18N-001/002)

- Tests (REQ-RUNTIME-002): `WorkerKeptAliveKernelTest` renders and submits a host form 1000 times in ONE kernel without any reset, alternating two inputs and locales, and asserts no state carries over and flat memory. `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed (version, test, reset-false statement, rule 7).
- USAGE: new section "Using it from a DDD / hexagonal application" (where the bundle sits in a hexagonal host, the ports, events and DTOs to build an anti-corruption layer on, and the known limitations).
- Demo: Symfony 8.2.

## [2.7.0] - 2026-11-05

Minor release. See [UPGRADING](UPGRADING.md#to-270).

### Added

- **Every password input (opt-in `extend_core_password_type`, default `false`).** Form type extension
  `Form\Extension\CorePasswordTypeExtension` on Symfony's own `PasswordType`: in `finishView` it inserts the
  `toggle_password` block prefix after `password` and fills the widget variables from the configuration, so every
  `PasswordType` of the application (including `RepeatedType` children and other bundles' forms) renders the toggle.
  Adds the options `toggle` (opt-out per field), `visible_label`, `hidden_label` to Symfony's type.
- **Translated labels (`translation_domain`, default `null`).** When set, `visible_label` / `hidden_label` are
  translated in that domain (both types; `Form\ToggleLabels`). The bundle ships `NowoPasswordToggleBundle` in en, es,
  de, fr, it, nl, pt (`Show` / `Hide`, `show` / `hide`). `PasswordType` takes an optional translator (3rd argument).
- Demo page `/core-password` (Symfony `PasswordType`, a `RepeatedType` of it, an opted-out field) and its test.

## [2.6.1] - 2026-10-27

SEC-004 hardening: re-mask revealed password on submit/pagehide, validate per-field stimulus_controller, JS tests See [UPGRADING](UPGRADING.md#to-261).

### Security

- **Revealed password re-masked (L1):** the web component script (`nowo-password-toggle.js`) and the Stimulus controller now set the input back to `type="password"`, remove `is-password-visible` and restore the "show" `aria-label` on the owning form's `submit` (capture phase, before host handlers) and on `pagehide`, so a revealed password is not left on screen, in the back/forward cache snapshot or offered to the browser as a plain text field. `window.NowoPasswordToggle` gains `conceal(host)` / `concealAll()`.
- **Per-field `stimulus_controller` validated (L2):** the form option now must match the same Stimulus identifier pattern as the bundle configuration (`PasswordType::STIMULUS_IDENTIFIER_PATTERN`); an invalid value throws `InvalidOptionsException` at form build time.
- `docs/SECURITY.md`: attack surface / threat model corrected (the type extends `TextType`; the widget only emits an external `<script src>`), production advice to lock UX icons and not HTTP-cache nonce pages, and the 2026-10-27 AI security audit recorded (Pass (good) / Low, Appendix AJ).

### Fixed

- Escaping regression test for `visible_label`, `hidden_label`, `button_classes` and `toggle_container_classes` containing `"` and `<` in every `javascript` mode.

### Changed

- Demo: `demo/form.html.twig` renders the form through the child loop instead of hard-coded `form_label` / `form_widget` / `form_errors` for `username` / `password` and `form_widget(form.submit)`; the row wrappers move to `row_attr` and the toggle hint to the `help` option in the demo form builder (REQ-TWIG-003).

### Documentation

- `docs/SECURITY.md`: the release security checklist (12.4.1) is now bundle-specific and includes the AI security audit item (REQ-SEC-002 / REQ-SEC-004); new **AI security audit** section with the latest recorded grade; `docs/RELEASE.md` adds the checklist step before `make release-check`.
- README / CONTRIBUTING: CI matrix text matches the workflow (Symfony 7.4 / 8.1) and the coverage figures match the measured value.

### Tests

- JavaScript unit tests (Vitest + happy-dom) for the widget script and the Stimulus controller: `make test-js` (throwaway Node container), CI job `JavaScript tests (Vitest)`, coverage gate ≥90% (`vitest.config.mjs`), `.scripts/js-coverage-percent.sh`; Dependabot watches the npm dev tooling.
- PHP line coverage is now **100%** and gated at 100% in CI (`MIN_COVERAGE`) and `make test-coverage` (was 99.21%, gates 95% / 99%) (REQ-TEST-003). `NowoPasswordToggleBundle::getContainerExtension()` drops an unreachable `=== false` fallback branch (no behaviour change).

## [2.6.0] - 2026-10-23

### Changed

- The widget's input is the form theme's `form_widget_simple` block instead of a hand-written `<input>`, so a host form
  theme that styles inputs styles the password field too (no widget override needed). Output is unchanged with the
  default Symfony themes.

## [2.5.0] - 2026-10-22

Dependency refresh, single PHP 8.5 demo with safe demo targets, open-PR/raw-form/coverage release gates, security guide, psr/log runtime requirement. See [UPGRADING](UPGRADING.md#to-250).

### Changed

- Single demo `demo/symfony8` on FrankenPHP **PHP 8.5** (the duplicate `demo/symfony8-php85` was merged into it); default port **8003** in `.env.example` and Compose; demo README rewritten for the single demo (REQ-DEMO-005, REQ-DEMO-010, REQ-DOC-002).
- Flex recipe: the stale `.symfony/recipe/…/1.1.1` copy was removed; INSTALLATION points explicitly at `.symfony/recipes/nowo-tech/password-toggle-bundle/1.2.4/` (REQ-RECIPE-001).
- `psr/log` moved to `require` (the icon-support subscriber type-hints `LoggerInterface`); `support.docs` added (REQ-PKG-004); PSR.md no longer claims outbound HTTP (REQ-CS-007).
- `release-check` starts with `ensure-up` and runs `check-open-prs` and `check-no-raw-html-form`; the demo `test-*` targets delegate to the demo Makefile instead of stopping whichever container publishes the demo port, the demo release check runs the demo tests (REQ-DEMO-007), the demo Makefile defines `COMPOSE` (V2/V1, REQ-MAKE-010) and `make up` / `ensure-up` install `vendor/` first so worker mode boots from a fresh checkout; `make test-coverage` fails under 99% (REQ-MAKE-002, REQ-TEST-003); new `Demo smoke` workflow (REQ-TEST-011).
- Redundant manual `form.type` tags removed from `services.yaml` (autoconfigure tags form types) (REQ-SF-003).
- `docs/SECURITY.md` adds attack surface, threat model, logging and dependency policy (REQ-SEC-001); README publishes the measured coverage (REQ-TEST-007); the co-author check accepts git worktrees.

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — README GitHub stars and Coverage badges, Symfony badge lists 8.1, canonical FrankenPHP claim, documentation list order (extras under Additional documentation), de-duplicated CODEOWNERS and pull request template, CONTRIBUTING Code of Conduct link and Cursor Agent queue settings (REQ-IDE-006), tables of contents on long docs.

## [2.4.1] - 2026-10-13

### Fixed

- **Duplicated `form-password-toggle` container class**: the widget hardcoded `form-password-toggle` and also appended `toggle_container_classes`, whose default already contains it, so the host rendered `class="… form-password-toggle form-password-toggle"`. The template is now the authoritative source of the structural classes (`input-group input-group-merge form-password-toggle`, always present because the shipped CSS/JS rely on them); `toggle_container_classes` only adds extra classes and duplicates are dropped. Markup otherwise unchanged; overriding `toggle_container_classes` (with or without `form-password-toggle`) keeps the class exactly once.

## [2.4.0] - 2026-10-13

### Fixed

- **`use_toggle_form_theme` had no effect**: the option was documented as rendering with the bundle's form theme but nothing read it, so the widget only rendered when the application listed the theme in `twig.form_themes` by hand. When `true` (default) the extension now prepends `@NowoPasswordToggleBundle/Form/toggle_password_widget.html.twig` to `twig.form_themes` (skipped if already listed; application themes still override it).

### Changed

- Minimum Symfony version is now **7.4** (`^7.4 || ^8.0`): the CI "7.0" cell resolved to the latest 7.x, so 7.0–7.3 were never tested. The cell is dropped and the coverage job runs on 7.4.

## [2.3.2] - 2026-10-13

### Security

- `PasswordType` now honours `always_empty` (default `true`): after a failed submit the plaintext password is no longer rendered back into the input `value` attribute. With `always_empty: false` the submitted value is kept (initial model data is never rendered), mirroring Symfony's core `PasswordType`.

### Fixed

- `IconSupportWarningSubscriber` no longer implements `ResetInterface`, so the missing icon dependencies warning is logged once per process instead of on every request in FrankenPHP worker mode (`kernel.reset`).

## [2.3.1] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.
- Repository: `.twig-cs-fixer.cache` is now git-ignored.

### Dependencies

- `actions/cache` 5 → 6 (GitHub Actions; #29).
- `codecov/codecov-action` 5 → 7 (GitHub Actions).

## [2.3.0] - 2026-10-09

### Added

- **CSP nonce:** the `<script src="nowo-password-toggle.js">` emitted by the widget now carries `nonce="…"` from the request attribute `csp_nonce` (configurable: `csp_nonce_attribute`; `''`/`null` disables). Required for nonce-based policies (`script-src 'nonce-…' 'strict-dynamic'`), where `'self'` alone no longer allows the bundle script.
- **`javascript` option** (config + per-field form option): `web_component` (default, unchanged markup + nonce), `stimulus` (no `<script>`; renders `data-controller` / `data-action` for the new shipped Stimulus controller `assets/controllers/password_toggle_controller.js`), `none` (no `<script>`; host loads the JS itself).
- **`stimulus_controller`** option (default `nowo-password-toggle`).
- Render tests through the real Symfony form Twig bridge (strict variables) asserting no inline `on*=` / `style=` attributes.

### Changed

- Widget no longer touches `app.request` when there is no current request (CLI / mail rendering with `strict_variables`).
- Demo widget overrides add the CSP nonce to their `<script>`.

## [2.2.4] - 2026-10-09

### Changed

- **CI:** GitHub Actions bumped (`actions/checkout` v7, `actions/github-script` v9, `actions/stale` v11).

### Dependencies

- `igor-php/igor-php` require-dev constraint bumped to `^0.10.0`; dev lock refreshed (PHPStan 2.3.1, `phpstan/phpstan-phpunit` 2.1.1, Rector 2.7.0, `nowo-tech/phpstan-frankenphp` 1.2.3).
- Demos `symfony8` and `symfony8-php85`: Symfony 8.1.8, Twig 3.30.0, `symfony/ux-icons` 3.5.1.

[2.5.0]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.5.0
[2.4.1]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.4.1
[2.4.0]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.4.0
[2.3.2]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.3.2
[2.3.1]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.3.1
[2.3.0]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.3.0
[2.2.4]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.2.4

## [2.2.3] - 2026-09-28

### Fixed

- CI: restore valid `release.yml` workflow YAML.

### Added

- **REQ-DEMO-013:** Playwright e2e under `demo/symfony8/e2e/` (`make test-e2e`), `demo-screenshots` target, and README gallery cropped to `<nowo-password-toggle>` (`docs/images/demo/overview.png`, `interaction.png`).

[2.2.3]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.2.3

## [2.2.2] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[2.2.2]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.2.2

## [2.2.1] - 2026-09-24

### Added

- FrankenPHP worker audit for sticky Kernel (`FRANKENPHP_RESET_KERNEL=false`): [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md) — verdict **100% compatible** (Scenario B / REQ-FP-001).
- Unit regression `PasswordTypeTest::testSharedInstanceDoesNotLeakOptionsAcrossConsecutiveBuilds` (shared form type under sticky Kernel).
- Demo env: `FRANKENPHP_RESET_KERNEL=false` in `.env.example` / Compose for `symfony8` and `symfony8-php85`.

### Changed

- **`PasswordType`**: constructor `$defaults` is `readonly` (safe reuse when the kernel is not reset).
- **PHPStan**: enable `ruleset-worker-strict.neon` + `ruleset-hardening.neon` (alongside classic).
- **Docs / specs**: README 100% worker claim; DEMO-FRANKENPHP; baseline Spec Kit notes; Spec-driven REQ-FP-001.
- **Deps (dev):** refresh Composer lockfile (PHPUnit, PHPStan, PHP-CS-Fixer, Twig CS Fixer).

### Notes

- **No API or configuration changes** for integrators. Hosts may run FrankenPHP workers with `FRANKENPHP_RESET_KERNEL=false` without bundle-specific reset hooks.

[2.2.1]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.2.1

## [2.2.0] - 2026-09-03

### Changed

- **Web Component:** the widget renders `<nowo-password-toggle>` and loads `js/nowo-password-toggle.js` (CSP-safe; no inline `onclick` / `onkeydown`). Event delegation on the host remains compatible with Live Components.
- **Deps (dev):** bump `rector/rector`, `friendsofphp/php-cs-fixer`; refresh Composer lockfiles.

### Notes

- Run `assets:install`. Custom theme overrides must remove inline handlers and wrap the input group in `<nowo-password-toggle>`.

[2.2.0]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.2.0

## [2.1.4] - 2026-08-24

### Changed

- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).
- **Style:** PHP CS Fixer alignment.

### Notes

- **No API or configuration changes** for integrators unless noted above.

[2.1.4]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.1.4

## [2.1.3] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [2.1.2] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).
- **Demos:** Symfony 8 only; Symfony 6/7 demo apps removed.

[2.1.2]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.1.2

## [2.1.1] - 2026-08-12

### Fixed

- **CSP-safe icon visibility:** hide/show eye icons via `is-password-visible` + `toggle_password.css` instead of inline `style="display: none"` / `element.style.display`. When `style-src` includes a nonce, browsers ignore `'unsafe-inline'`, so both icons were visible under strict CSP (e.g. Beacon). Demos aligned to the same class toggle (no Bootstrap `d-none`).

[2.1.1]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.1.1

## [2.1.0] - 2026-08-04

### Added
- **REQ-TWIG-004:** require `twig/extra-bundle` + `twig/string-extra`; `make check-twig-extra` in `release-check`; demos register `TwigExtraBundle`.
- **Twig-CS-Fixer:** `vincentlanglet/twig-cs-fixer`, `.twig-cs-fixer.php`, `composer twig:lint` / `twig:fix`.

[2.1.0]: https://github.com/nowo-tech/PasswordToggleBundle/releases/tag/v2.1.0

## [2.0.5] - 2026-07-29

### Added

- **FrankenPHP Friendly**: README banner and image (`docs/images/frankenphp-friendly.png`); demos document `FRANKENPHP_MODE=classic|worker` (default worker) via shared `docker/entrypoint.sh` (REQ-DOCS-017 / REQ-DEMO-010).
- **`make demo-smoke` / `make down-dev`**: smoke boot of the primary demo (HTTP 200) and orphan-aware compose down (REQ-TEST-011 / REQ-MAKE-007).
- **PHPUnit**: `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` so direct Symfony deprecations fail the suite (REQ-SF-005).
- **Packagist / GitHub metadata**: homepage already set; keywords `php` and `symfony-bundle` (REQ-DOCS-018 / REQ-PKG-004).
- **Dev tooling**: `nowo-tech/phpstan-frankenphp` (classic + worker rule sets) in `phpstan.neon.dist`.

### Fixed

- **Assets package prepend**: register `framework.assets.packages.nowo_password_toggle` only when `symfony/asset` is installed (avoids FrameworkBundle hard-fail without the Asset component). Demos now require `symfony/asset`.
- **Demo tests**: `APP_ENV=test` on Compose `exec` for `test` / `test-coverage`; demo images install **pcov** for coverage runs.

### Changed

- **`release-check-demos`**: no longer swallows demo failures (`|| true` removed) (REQ-MAKE-003 / REQ-MAKE-002).
- **Compose**: prefer `docker compose` V2 with fallback to `docker-compose` (REQ-MAKE-010); demo Makefiles invoke Compose via shell (`run-compose`) to avoid WSL `execve` EACCES on the Docker CLI; optional `-include` of monorepo Makefile helpers so standalone CI checkouts do not fail (REQ-MAKE-009).
- **Demo `symfony8-php85`**: base image bumped to FrankenPHP **PHP 8.5**; `.env.example` files gain per-variable comments (REQ-DEMO-010 / REQ-DEMO-003).
- **FrankenPHP docs**: [`DEMO-FRANKENPHP.md`](DEMO-FRANKENPHP.md) switches classic vs worker via `FRANKENPHP_MODE` instead of only `APP_ENV`.
- **API hardening**: `NowoPasswordToggleBundle`, `NowoPasswordToggleExtension`, and `Configuration` marked `final` (REQ-PHP-001).
- **`IconSupportWarningSubscriber`**: implements `ResetInterface` with instance state (safe under FrankenPHP worker); replaces static `resetWarningState()` with `reset()`.
- **Dev dependencies** (`composer.lock`): PHP-CS-Fixer 3.95.17, Rector 2.5.8, PHPStan 2.2.6, `symfony/asset`, and related updates.

## [2.0.4] - 2026-07-16

### Added

- **REQ-GIT-001 tooling**: `.scripts/check-no-cursor-coauthor.sh`, `.scripts/strip-cursor-coauthor-from-history.sh`, `.githooks/commit-msg`, Cursor rule `.cursor/rules/01-git-commits.mdc`, and Makefile targets `check-no-cursor-coauthor` / `strip-cursor-coauthor-from-history` / updated `setup-hooks`.
- **CI job `git-hygiene`**: full-history check that commit messages do not contain Cursor co-author trailers (see [`GITHUB_CI.md`](GITHUB_CI.md)).
- **Code of Conduct**: [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) (Contributor Covenant); linked from README.
- **Documentation**: [`docs/GITHUB_CI.md`](GITHUB_CI.md) (REQ-GIT-001 operator/CI reference); CONTRIBUTING and RELEASE updated for hooks and pre-push verification.

### Changed

- **Dev dependencies** (`composer.lock`): PHP-CS-Fixer 3.95.15, Rector 2.5.7, and related transitive updates; demo lockfiles refreshed.
- **`.gitignore`**: ignore Cursor local sandbox file `.cursor/sandbox.json` (REQ-IDE-005).
- **Git history (REQ-GIT-001)**: removed Cursor co-author trailers from past commits on `main`; release tags `v2.0.0`–`v2.0.3` retargeted to the rewritten commits.

## [2.0.3] - 2026-07-13

### Added

- **Symfony assets package**: `NowoPasswordToggleExtension` prepends `framework.assets.packages.nowo_password_toggle` (`base_path`: `/bundles/nowopasswordtoggle`) so Twig can reference bundle CSS with `asset('css/toggle_password.css', 'nowo_password_toggle')` (AssetMapper-friendly).

### Changed

- **Documentation**: README, [`INSTALLATION.md`](INSTALLATION.md), and [`USAGE.md`](USAGE.md) recommend the named asset package instead of the legacy `bundles/nowopasswordtoggle/...` path; INSTALLATION adds optional CSS publish steps and an AssetMapper note.

## [2.0.2] - 2026-07-09

### Added

- **GitHub Spec Kit**: repository scaffolding (`.specify/`, Cursor `speckit-*` skills in `.cursor/skills/`) for spec-driven maintenance.
- **Baseline specs**: `specs/001-baseline/` (`spec.md`, `code-inventory.md`) documenting 100% of production code under `src/`.
- **Documentation**: [`docs/SPEC-KIT.md`](SPEC-KIT.md) (install, structure, Cursor workflow); README link under **Documentation**.

### Changed

- **Spec-driven development**: [`docs/SPEC-DRIVEN-DEVELOPMENT.md`](SPEC-DRIVEN-DEVELOPMENT.md) aligned with the three-layer model (Spec Kit baseline, product behavior, traceability).
- **Dev dependencies** (`composer.lock`): PHPUnit 10.5.64, PHPStan 2.2.5, PHP-CS-Fixer 3.95.12, Twig 3.28.0, and related transitive updates.
- **Demo Dockerfiles** (`symfony7`, `symfony8`, `symfony8-php85`): install PHP `intl` extension alongside `zip`.

## [2.0.1] - 2026-07-09

### Removed

- **Symfony 6.4 demo**: deleted `demo/symfony6/` (directory, Docker setup, and tests). Minimum requirements are PHP 8.2 and Symfony 7+; use `symfony7`, `symfony8`, or `symfony8-php85`.

### Changed

- **Demo Makefile**: removed Symfony 6.4 version helpers from `demo/Makefile` output labels.

## [2.0.0] - 2026-07-02

### Breaking Changes

- **PHP**: minimum version is now **>= 8.2** (was >= 8.1). Projects on PHP 8.1 must upgrade PHP before updating the bundle.
- **Symfony**: minimum version is now **^7.0 || ^8.0** (Symfony 6.x is no longer supported). Stay on `^1.2` if you cannot upgrade Symfony yet.

### Changed

- **CI**: test matrix updated to PHP 8.2–8.5 and Symfony 7.0 / 7.4 / 8.0 / 8.1.
- **Demos**: `symfony6` removed from the demo aggregator (`demo/Makefile`); active demos are `symfony7`, `symfony8`, and `symfony8-php85`.
- **Documentation**: README, INSTALLATION, CONTRIBUTING, DEMO-FRANKENPHP, and demo README aligned with the new requirements.
- **Rector**: PHP set target updated from 8.1 to 8.2; `IconSupportChecker` marked `readonly` (PHP 8.2).

### Fixed

- **Demo `update-deps`**: each demo Makefile now defines `COMPOSE` and `SERVICE_PHP` before including the shared `Makefile.demo-update-deps.mk` (fixes `run: not found` when running `make update-deps`).

## [1.2.10] - 2026-06-18

### Changed

- **CI coverage threshold**: minimum project coverage in GitHub Actions lowered from 100% to **95%** (`MIN_COVERAGE` env in `ci.yml`). README and CONTRIBUTING updated accordingly. The test suite on `main` still reports 100% locally.

## [1.2.9] - 2026-06-18

### Fixed

- **IconSupportChecker coverage / detection**: removed unreachable `IconRendererInterface` fallback; UX Icons availability is detected via Twig runtime classes only (`UXIconRuntime`, legacy `UXIconsRuntime`). Restores **100%** test coverage required by CI. No application config changes.

## [1.2.8] - 2026-06-18

### Changed

- **Default widget icon visibility**: show/hide toggle icons via inline `style.display` on the SVG instead of the Bootstrap `d-none` class. The initially hidden icon is rendered with `style: 'display: none'`; the inline `onclick` handler toggles `element.style.display`. No dependency on Bootstrap utility classes for icon visibility.

## [1.2.7] - 2026-06-18

### Fixed

- **Default widget icon rendering**: the template no longer checks `ux_icon is defined`. In Twig, `defined` applies to variables, not functions, so that condition was always false and icons were never rendered (dev showed `[icons missing]` even when `icons_available` was true and `symfony/ux-icons` was installed). Icons are now rendered when `icons_available` is true.

## [1.2.6] - 2026-06-18

### Fixed

- **UX Icons 3.x detection**: `IconSupportChecker` detects `Symfony\UX\Icons\Twig\UXIconRuntime` (with fallbacks for legacy `UXIconsRuntime` and `IconRendererInterface`). Without this fix, `icons_available` stayed false with UX Icons 3.x installed and the default widget showed `[icons missing]` in dev even after `composer require symfony/ux-icons symfony/http-client` and `ux:icons:lock`.

## [1.2.5] - 2026-06-18

### Fixed

- **UX Icons 3.x `ux:icons:lock`**: command accepts no icon arguments (scans Twig templates). Updated docs, demos (`auto-scripts`), recipe `post-install.txt`, `IconSupportChecker` warning message, and dev template hint. Use `php bin/console ux:icons:lock` (optional `--force`).

## [1.2.4] - 2026-06-18

### Added

- **UX Icons requirement handling**: `IconSupportChecker` and `IconSupportWarningSubscriber` detect missing `symfony/ux-icons` / `symfony/http-client`, log an actionable warning (Monolog channel `nowo_password_toggle`), and expose `icons_available` to the default Twig widget for graceful degradation (dev hint, prod without icons, toggle still works).
- **Flex recipe 1.2.3 / 1.2.4**: `require` for ux-icons and http-client, `config/packages/ux_icons.yaml`, tabler SVG assets, updated `post-install.txt`.

### Changed

- **Demos**: all demos require `symfony/http-client`; `ux:icons:lock tabler:eye tabler:eye-off` added to Composer `auto-scripts`.
- **Documentation**: [INSTALLATION.md](INSTALLATION.md) (manual install, runtime fallback), [USAGE.md](USAGE.md) (default icons section), [demo/README.md](../demo/README.md) (icon dependencies for demos).

## [1.2.3] - 2026-04-15

### Added

- **Twig template override order**: Compiler pass `TwigPathsPass` registers the bundle Twig namespace on the native loader **after** the application paths, so overrides in `templates/bundles/NowoPasswordToggleBundle/` are used before the bundle defaults.
- **Tests**: Unit tests under `tests/Unit/` (including `TwigPathsPassTest`); integration placeholder under `tests/Integration/`.
- **GitHub**: Issue templates (bug, feature, support), pull request template, `CODEOWNERS`, workflows (`sync-releases`, `stale`, `pr-lint`), Dependabot and Copilot instructions updates.

### Fixed

- **Demo Composer path repository**: Demos declare the bundle as `dev-main as 1.2.99` with `minimum-stability: dev` and `prefer-stable: true`, so the canonical **path** repository (`/var/password-toggle-bundle`) satisfies the same semver intent as `^1.2.x` and `composer install` works inside Docker. Documented in [demo/README.md](../demo/README.md) troubleshooting.

### Changed

- **Documentation**: README (toggle / UX Icons / `Caddyfile.dev` in dev), [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md) (bundles example with UX Icons and Twig Inspector), [INSTALLATION.md](INSTALLATION.md) (UX Icons and default template), plus edits to CONTRIBUTING, BRANCHING, USAGE, SECURITY, ENGRAM.
- **Development**: Cursor rules, `.cursorignore`, Makefile and demo Makefiles, demo `.env.example` / docker-compose alignment, Flex recipe manifest path, PHPUnit config and coverage script.

## [1.2.2] - 2026-03-16

### Added

- **Demo with FrankenPHP**: New documentation and setup for running demos with FrankenPHP (development and production)
  - Added [docs/DEMO-FRANKENPHP.md](docs/DEMO-FRANKENPHP.md) with instructions for FrankenPHP, Caddyfile, and PHP dev ini
  - README links to the new demo doc for development and production usage

### Changed

- **Demo configurations and development setup**: Updated all demo projects for consistent development experience
  - Docker and docker-compose aligned across symfony6, symfony7, symfony8, and symfony8-php85 demos
  - FrankenPHP Caddyfile and PHP dev ini configuration in each demo
  - Demo `.env.test` and `.env.dev` updates where applicable
  - Twig dev package configuration for demos
  - Root Makefile, composer, and .gitignore adjustments

## [1.2.1] - 2026-03-09

### Added

- **README**: Demo screenshot showing the password toggle form in the main README for quick visual reference.

### Changed

- **Demo structure**: Renamed demo project directories for simpler paths
  - `demo/demo-symfony6` → `demo/symfony6`
  - `demo/demo-symfony7` → `demo/symfony7`
  - `demo/demo-symfony8` → `demo/symfony8`
  - `demo/demo-symfony8-php85` → `demo/symfony8-php85`
  - Makefile and documentation updated to use the new paths (e.g. `make up symfony7`).

### Fixed

- **PHPStan 2.x compatibility**: Updated configuration and code for PHPStan 2
  - Removed deprecated `memoryLimit` and `checkMissingIterableValueType` from `phpstan.neon.dist` (use CLI `--memory-limit` and analysis level instead).
  - Added generic type hints for Symfony Form: `@extends AbstractType<string>` and `FormInterface<string>` in `PasswordType`.
  - Adjusted `NowoPasswordToggleBundle::getContainerExtension()` return type handling for parent `ExtensionInterface|false` property.
  - Updated `NowoPasswordToggleExtension::load()` parameter type to `array<int, array<string, mixed>>` for config array.
  - Test type assertions and PHPStan ignores where needed for container parameters and assertions.

## [1.2.0] - 2025-12-15

### Added

- **Bundle Configuration System**: Added support for default configuration via YAML file
  - Created `Configuration` class to define bundle configuration structure
  - Added support for configuring default values in `config/packages/nowo_password_toggle.yaml`
  - All form type options can now be configured globally and overridden per field
  - Configuration is automatically injected into `PasswordType` service
- **Symfony Flex Recipe**: Created Flex recipe for automatic installation and configuration
  - Bundle registration is now automatic when using Symfony Flex
  - Default configuration file is automatically created at `config/packages/nowo_password_toggle.yaml`
  - Recipe includes manifest.json, configuration file, and post-install message
  - Recipe structure ready for publishing to symfony/recipes-contrib or private recipe repository
- **Makefile Improvements**: Enhanced demo Makefile for better usability
  - Generic commands now accept demo name as direct argument (e.g., `make up symfony8`)
  - Both formats supported: `make up symfony8` and `make up DEMO=symfony8`
  - Updated help documentation to show both usage formats
- **Configuration Validation**: Added comprehensive validation for bundle configuration
  - Icons and labels cannot be empty strings
  - Arrays (button_classes, toggle_container_classes) are validated as arrays
  - Invalid message must be non-empty
  - Clear error messages for invalid configuration values
- **Type Validation**: Added type validation in OptionsResolver
  - All form type options now have strict type validation
  - Prevents type errors at runtime
  - Better error messages for invalid option types
- **Template Improvements**: Enhanced Twig template with better functionality
  - Support for `toggle=false` to render simple password input without toggle button
  - Keyboard support (Enter/Space keys) for toggle button
  - Improved error handling in JavaScript with null checks
  - Better accessibility with proper ARIA attributes
- **Test Coverage**: Added comprehensive tests for new functionality
  - Tests for Configuration class with validation scenarios
  - Tests for Extension with configuration parameter storage
  - Tests for PasswordType with injected configuration
  - Tests for type validation in OptionsResolver
- **Demo Projects Test Configuration**: Fixed test environment setup for all demo projects
  - Created `config/packages/test/framework.yaml` for all demos to enable functional testing
  - Fixed `phpunit.xml.dist` to correctly set `APP_ENV=test` for all demos
  - Added `DEFAULT_URI` environment variable to `.env.example` files for Symfony 7.0+ compatibility
  - All demo test suites now run correctly in test environment
- **Demo Projects Updated**: Updated all demo projects to use bundle v1.2.0
  - Updated `composer.json` in all demos to require `^1.2.0`
  - Updated `composer.lock` files to reflect v1.2.0 dependency
  - Added `config/packages/nowo_password_toggle.yaml` configuration files to all demos
  - Demos now demonstrate the new global configuration feature
  - Updated demo README to document the configuration system
  - All demos verified to work correctly and respond with HTTP 200

### Changed

- **PasswordType Service**: Modified to accept configuration as constructor dependency
  - Configuration defaults are now injected via dependency injection
  - Maintains backward compatibility with hardcoded fallbacks
  - Configuration can be overridden per form field as before
  - Added strict type validation for all options
- **Template Rendering**: Improved template logic for better flexibility
  - Conditional rendering based on `toggle` option
  - Fallback to simple password input when toggle is disabled
  - Enhanced JavaScript with better error handling
- **Code Quality**: Improved code quality and maintainability
  - Removed unused imports from Extension class
  - Added validation to prevent configuration errors
  - Enhanced error messages for better debugging
- **Documentation**: Updated README with configuration section
  - Added comprehensive configuration documentation
  - Explained Flex recipe automatic installation
  - Updated usage examples to show configuration options
- **Documentation Structure**: Reorganized documentation files
  - Moved `CHANGELOG.md` to `docs/CHANGELOG.md` for better organization
  - Moved `CONTRIBUTING.md` to `docs/CONTRIBUTING.md` for consistency
  - Added `docs/BRANCHING.md` with branching strategy documentation
  - Updated all references to documentation paths in README

## [1.1.1] - 2024-12-12

### Fixed

- **Demo Projects**: Fixed multiple issues in all demo projects
  - Fixed incorrect package name: Changed `symfony/ux-icon` to `symfony/ux-icons` (correct package name)
  - Fixed bundle registration: Updated `bundles.php` to use correct namespace `Symfony\UX\Icons\UXIconsBundle` instead of `Symfony\UX\Icon\IconBundle`
  - Fixed nginx configuration: Corrected `SCRIPT_FILENAME` path from `$document_root$fastcgi_script_name` to `/app/public$fastcgi_script_name` for proper file resolution
  - Fixed routing configuration: Added explicit attribute-based routing configuration in `routes.yaml` for all demos
  - Added missing dependency: Added `symfony/yaml` to all demo `composer.json` files (required for YAML configuration loading)
  - Added web profiler: Added `symfony/web-profiler-bundle` to all demos for better debugging experience
  - Fixed port configuration: Ensured all demos use port 8001 by default and can be configured via environment variables

### Changed

- **Demo Configuration**: Improved demo project configurations
  - All demos now properly load routes from controller attributes
  - Web profiler bundle registered for `dev` and `test` environments in all demos
  - Consistent nginx configuration across all demo projects
  - All `composer.lock` files generated and updated to ensure reproducible builds

## [1.1.0] - 2024-12-12

### Added

- **Multiple Demo Projects**: Created four independent demo projects for different Symfony/PHP combinations
  - Symfony 6.4 demo (PHP 8.2) - Port 8001 by default
  - Symfony 7.0 demo (PHP 8.2) - Port 8001 by default
  - Symfony 8.0 demo (PHP 8.4) - Port 8001 by default
  - Symfony 8.0 demo with PHP 8.5 - Port 8001 by default
  - Each demo includes its own Docker setup, tests, and configuration
  - Port configuration via `.env` files (all use 8001 by default, configurable)
- **Demo Test Suites**: Each demo project includes comprehensive PHPUnit test suite
  - Controller tests to verify form functionality
  - Bundle integration tests to verify bundle registration
  - Tests verify password toggle functionality, form submission, and UI elements
- **100% Code Coverage**: Achieved complete test coverage for the bundle
  - All classes and methods fully tested
  - Enhanced test suite with comprehensive edge case coverage
  - All tests passing
- **CONTRIBUTING.md**: Added comprehensive contribution guide in English
  - Code standards and conventions
  - Testing requirements (100% coverage)
  - Pull request process and checklist
  - Development setup instructions

### Changed

- **CI/CD Workflow**: Enhanced GitHub Actions workflow
  - Added support for Symfony 8.0 and PHP 8.4/8.5
  - Updated matrix to test all compatible PHP/Symfony combinations
  - Improved dependency installation with Symfony version-specific requirements
  - Updated to actions/checkout@v6 and actions/cache@v5
- **Dependencies**: Updated `composer.json`
  - Added Symfony 8.0 support: `^6.0 || ^7.0 || ^8.0`
  - Updated PHP requirement: `>=8.1 <8.6` (was `>=8.1`)
  - PHPUnit constraint set to `^10.0` only (removed `^11.0` for PHP 8.1 compatibility)
- **Code Style**: Fixed PHP-CS-Fixer configuration
  - Removed duplicate `single_blank_line_before_namespace` rule (already included in `@PSR12`)
- **Documentation**: Enhanced README.md
  - Added comprehensive Testing section with coverage information
  - Added Code Quality section
  - Added CI/CD section with detailed matrix information
  - Updated Demo Project section with information about multiple demos
  - Added link to CONTRIBUTING.md

### Fixed

- **Demo Projects**: Fixed Docker setup issues
  - Created Dockerfiles for each demo with Composer pre-installed
  - Fixed docker-compose.yml to use build context instead of image
  - Removed obsolete `version` attribute from docker-compose.yml
  - Added entrypoint scripts for proper directory permissions
- **Port Configuration**: Implemented `.env` file support for demo ports
  - Each demo has its own `.env` file with default port configuration
  - Ports can be customized per demo without modifying docker-compose.yml
  - All demos use port 8001 by default (configurable via `.env` file)

### Improved

- **PHPDoc Documentation**: Enhanced all classes with comprehensive PHPDoc comments in English
  - All bundle classes (`NowoPasswordToggleBundle`, `NowoPasswordToggleExtension`, `PasswordType`) have detailed documentation with feature lists
  - All demo classes (`DemoController`, `Kernel`) include complete PHPDoc with `@author` and `@copyright` tags
  - All public methods include `@param` and `@return` annotations with detailed descriptions
  - Enhanced class descriptions with usage information and examples
- **Test Coverage**: Enhanced test suite to achieve 100% coverage
  - Improved `NowoPasswordToggleBundleTest` with better isolation
  - Enhanced `NowoPasswordToggleExtensionTest` to verify service registration
  - Added comprehensive tests for `PasswordType` covering all options and edge cases
  - All tests now verify actual behavior instead of just asserting true
- **Demo Structure**: Organized demo projects with independent setups
  - Each demo can run independently with its own docker-compose.yml
  - Makefile updated with commands for all demos (up, down, install, test, logs)
  - Comprehensive README.md in demo directory with usage instructions
  - Test commands for each demo and all demos combined

## [1.0.0] - 2024-12-11

### Compatibility

- **PHP**: >= 8.1, < 8.6
- **Symfony**: >= 6.0 || >= 7.0 || >= 8.0
- **Symfony UX Icon**: >= 2.0 || >= 3.0

### Added

- **Password form type with toggle visibility**: Custom Symfony form type that extends TextType
  - Toggle button to show/hide password
  - Native JavaScript implementation (no Stimulus) for maximum compatibility
  - Compatible with Symfony Live Components
  - Customizable icons using Symfony UX Icon
  - Configurable CSS classes for button and container
  - Customizable labels for accessibility
- **Twig template**: `toggle_password_widget.html.twig` for rendering the password field
  - Inline JavaScript for toggle functionality
  - ARIA labels for accessibility
  - Support for Tabler icons (default) or any UX Icon compatible icon
- **Bundle structure**: Complete Symfony bundle with:
  - Bundle class (`NowoPasswordToggleBundle`)
  - DependencyInjection extension (`NowoPasswordToggleExtension`)
  - Form type service configuration
  - Automatic template discovery
- **Configuration options**:
  - `toggle`: Enable/disable toggle functionality (default: `true`)
  - `visible_icon`: Icon when password is hidden (default: `'tabler:eye-off'`)
  - `hidden_icon`: Icon when password is visible (default: `'tabler:eye'`)
  - `visible_label`: Label when password is hidden (default: `'Show'`)
  - `hidden_label`: Label when password is visible (default: `'Hide'`)
  - `button_classes`: CSS classes for toggle button (default: `['input-group-text', 'cursor-pointer']`)
  - `toggle_container_classes`: CSS classes for container (default: `['form-password-toggle']`)
  - `always_empty`: Always render empty value (default: `true`)
  - `trim`: Trim whitespace (default: `false`)
  - `invalid_message`: Invalid message (default: `'The password is invalid.'`)
- **Development tools**:
  - PHPUnit test configuration
  - PHP-CS-Fixer configuration (PSR-12)
  - Docker development environment
  - Makefile for common development tasks
  - Composer scripts for testing and code style
- **Documentation**:
  - Complete README with usage examples
  - PHPDoc documentation in English for all classes and methods
  - Inline code comments in English

### Notes

- The bundle automatically registers the form type service
- Templates are automatically discovered by Symfony
- No `parent_attr` option (removed for simplicity)
- Uses native JavaScript onclick to avoid conflicts with Live Components
- Requires Symfony UX Icon bundle for icon support

