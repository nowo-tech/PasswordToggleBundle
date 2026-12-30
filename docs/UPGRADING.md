# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 2.7.1](#to-271)
- [To 2.7.0](#to-270)
- [To 2.6.1](#to-261)
- [To 2.6.0](#to-260)
- [To 2.5.0](#to-250)
- [From 2.4.0 to 2.4.1](#from-240-to-241)
- [From 2.3.2 to 2.4.0](#from-232-to-240)
- [From 2.3.1 to 2.3.2](#from-231-to-232)
- [From 2.3.0 to 2.3.1](#from-230-to-231)
- [From 2.2.4 to 2.3.0](#from-224-to-230)
- [From 2.2.3 to 2.2.4](#from-223-to-224)
- [From 2.2.2 to 2.2.3](#from-222-to-223)
- [From 2.2.0 to 2.2.1](#from-220-to-221)
- [From 2.1.4 to 2.2.0](#from-214-to-220)
- [From 2.1.3 to 2.1.4](#from-213-to-214)
- [2.2.1 (FrankenPHP sticky Kernel)](#221-frankenphp-sticky-kernel)
- [2.1.3 (composer audit CI)](#213-composer-audit-ci)
- [2.1.2 (Symfony 8 demos / Hot Reload 1.4)](#212-symfony-8-demos--hot-reload-14)
- [2.1.1 (CSP-safe icon visibility)](#211-csp-safe-icon-visibility)
- [2.0.5](#205)
- [2.0.4](#204)
- [2.0.3](#203)
- [2.0.2](#202)
- [2.0.1](#201)
- [2.0.0](#200)
- [1.x](#1x)
  - [1.2.10](#1210)
  - [1.2.9](#129)
  - [1.2.8](#128)
  - [1.2.7](#127)
  - [1.2.6](#126)
  - [1.2.5](#125)
  - [1.2.4](#124)
  - [1.2.3](#123)
  - [1.2.2](#122)
  - [1.2.1](#121)
  - [1.2.0](#120)
  - [1.0.0](#100)
- [Unreleased](#unreleased-1)
- [To 2.2.2](#to-222)
- [To 2.1.0](#to-210)
  - [Twig Extra Bundle (REQ-TWIG-004)](#twig-extra-bundle-req-twig-004)
  - [Twig-CS-Fixer (maintainers)](#twig-cs-fixer-maintainers)

## Unreleased

## To 2.7.1

From **2.7.0**:

```bash
composer update nowo-tech/password-toggle-bundle
```

## To 2.7.0

From **2.6.1**:

```bash
composer update nowo-tech/password-toggle-bundle
```

**No change unless you opt in.** Both new options default to the previous behaviour; the bundle's `PasswordType`
renders exactly as before (its constructor gains an optional 3rd argument, a translator).

- **`extend_core_password_type: true`** changes every form that uses Symfony's
  `Symfony\Component\Form\Extension\Core\Type\PasswordType` (yours, `RepeatedType` children, other bundles):
  their input is wrapped in `<nowo-password-toggle>` with the toggle button (and, in `javascript: web_component` mode,
  the bundle script is emitted once per request). Check host form themes that customise those fields: a
  `_<field>_widget` block still wins; a theme block `password_widget` no longer applies to them (`toggle_password_widget`
  renders the input through `form_widget_simple`). Fields that must stay bare: `'toggle' => false`. A host extension
  that did the same (for example a host's own `PasswordToggleEverywhereExtension`) must be removed when you turn this on.
- **`translation_domain: NowoPasswordToggleBundle`** translates the default `Show` / `Hide` labels (7 locales); set
  `visible_label: show` / `hidden_label: hide` for "Show password" / "Hide password". Custom labels become translation
  keys of that domain (untranslated keys print as is).
- Hosts that pin this bundle (CORE): nothing changes on update; turn the options on deliberately.

## To 2.6.1

From **2.6.0**:

```bash
composer update nowo-tech/password-toggle-bundle
```

From **2.6.0** (security patch, recommended):

- The per-field `stimulus_controller` option is now validated like the bundle-level option (lowercase Stimulus identifier,
  e.g. `nowo-password-toggle` or `app--password-toggle`). A field passing anything else now throws
  `InvalidOptionsException` when the form is built: use a valid identifier.
- A password revealed with the toggle is masked again on form submit and on `pagehide`. If you call your own code on
  `submit` and need the plain value, read `input.value` (unchanged); the input `type` is `password` again by then.
- Refresh the published assets after updating: `php bin/console assets:install` (the widget script changed).

## To 2.6.0

From **2.5.0**: `composer update nowo-tech/password-toggle-bundle`. The input now renders through `form_widget_simple`:
if you overrode `toggle_password_widget` only to reuse your form theme's input markup, delete the override (and use
`javascript: stimulus` with `stimulus_controller` for a Stimulus controller of your own).

## To 2.5.0

From **2.4.1**:

```bash
composer update nowo-tech/password-toggle-bundle
```

- `psr/log` is now a runtime requirement (it was already needed by the icon-support subscriber).

## From 2.4.0 to 2.4.1

From **2.4.0** — container class form-password-toggle rendered once

```bash
composer update nowo-tech/password-toggle-bundle
```

- No breaking changes. No application upgrade steps.

## From 2.3.2 to 2.4.0

From **2.3.2** — form theme registered when use_toggle_form_theme is true; Symfony >=7.4.

```bash
composer update nowo-tech/password-toggle-bundle
```

- Symfony **7.0–7.3** are no longer supported: the bundle requires `^7.4 || ^8.0`.
- The bundle form theme is now registered in `twig.form_themes` automatically (`use_toggle_form_theme: true`, default). You can remove `@NowoPasswordToggleBundle/Form/toggle_password_widget.html.twig` from your `twig.yaml` (keeping it is harmless). If you render password fields with your own theme only and do not want the bundle theme loaded, set `use_toggle_form_theme: false`.

## From 2.3.1 to 2.3.2

From **2.3.1** — security: always_empty honoured (no plaintext echo after failed submit).

```bash
composer update nowo-tech/password-toggle-bundle
```

- After a failed submit the password field now comes back empty by default (it used to echo the plaintext). Set `always_empty: false` to keep the submitted value.
- The missing-icon warning is logged once per worker process instead of every request.

## From 2.3.0 to 2.3.1

From **2.3.0** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/password-toggle-bundle
```

- No breaking changes. No application upgrade steps.

## From 2.2.4 to 2.3.0

CSP hardening. **No breaking changes**: the default (`javascript: web_component`) renders the same markup; the only difference is a `nonce` attribute on the widget `<script>` when the request attribute `csp_nonce` is set.

```bash
composer update nowo-tech/password-toggle-bundle
php bin/console cache:clear
```

- **Strict / nonce-based CSP:** set the nonce on the request (`$request->attributes->set('csp_nonce', $nonce)`) before rendering; other attribute name → `nowo_password_toggle.csp_nonce_attribute`.
- **Replacing an app-side Stimulus controller** (e.g. a host `password_toggle_controller.ts` that worked around the old inline handlers): either drop it and keep the default web component, or set `javascript: stimulus` and register `assets/controllers/password_toggle_controller.js` (or your own controller under `stimulus_controller`). The shipped controller is attached to the host element (not the button) and toggles the `is-password-visible` class instead of `style.display`.
- **Overridden widget templates** must add the nonce to their own `<script>` tag (see [USAGE.md#content-security-policy-csp](USAGE.md#content-security-policy-csp)).

## From 2.2.3 to 2.2.4

CI action bumps and dependency refresh. **No breaking changes. No application upgrade steps.**

```bash
composer update nowo-tech/password-toggle-bundle
```
## From 2.2.2 to 2.2.3

CI workflow fix and demo Playwright e2e. **No application upgrade steps.**

```bash
composer update nowo-tech/password-toggle-bundle
```

## From 2.2.0 to 2.2.1

Confirmed compatible with FrankenPHP **worker** mode when the host runs with **`FRANKENPHP_RESET_KERNEL=false`** (sticky Kernel). See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md). **No application upgrade steps.**

```bash
composer update nowo-tech/password-toggle-bundle
```

## From 2.1.4 to 2.2.0

The default widget is now `<nowo-password-toggle>` plus `js/nowo-password-toggle.js` (loaded once per request). Run `php bin/console assets:install`. If you copied `toggle_password_widget.html.twig`, remove inline `onclick` / `onkeydown` and wrap the input group in `<nowo-password-toggle>` (see the bundle template). Strict `script-src` hosts no longer need `'unsafe-inline'` for the toggle.

```bash
composer update nowo-tech/password-toggle-bundle
php bin/console assets:install
```

## From 2.1.3 to 2.1.4

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/password-toggle-bundle
```

# Upgrading

This document describes how to upgrade between major versions of Password Toggle Bundle.

## 2.2.1 (FrankenPHP sticky Kernel)

- **No application upgrade steps.** Confirmed **100% compatible** with `FRANKENPHP_MODE=worker` + `FRANKENPHP_RESET_KERNEL=false` (see [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md)).

## 2.1.3 (composer audit CI)

- **No application upgrade steps.**

```bash
composer update nowo-tech/password-toggle-bundle
```

## 2.1.2 (Symfony 8 demos / Hot Reload 1.4)

- **No application upgrade steps.** Demos only: Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`). Shipped demos are Symfony 8 only (Symfony 6/7 demo apps removed).

## 2.1.1 (CSP-safe icon visibility)

- **Load the bundle CSS** (`asset('css/toggle_password.css', 'nowo_password_toggle')` or import the SCSS). Icon show/hide now depends on `.icon-visible` / `.is-password-visible` rules in that stylesheet.
- **Custom form theme overrides:** if you copied `toggle_password_widget.html.twig`, stop using inline `style.display` / `style: 'display: none'` / Bootstrap `d-none`. Toggle `is-password-visible` on the button (see the bundle widget) and keep both icons in the markup without inline hide styles.
- **Hosts with strict `script-src` (no `'unsafe-inline'`):** the default widget still uses inline `onclick` for Live Component compatibility; override the form theme with a Stimulus (or other non-inline) controller if needed — same as before.

## 2.0.5

- **No Twig / `PasswordType` config changes** for normal use.
- **Optional CSS via named assets:** install `symfony/asset` if you use `asset('css/toggle_password.css', 'nowo_password_toggle')`. Without it the named package is not registered (no hard failure).
- **Do not extend** `NowoPasswordToggleBundle`, `NowoPasswordToggleExtension`, or `Configuration` — they are now `final`. Prefer composition or decorating services instead.
- **Tests that called** `IconSupportWarningSubscriber::resetWarningState()`: use instance `$subscriber->reset()` (implements `ResetInterface`; autoconfigured for `kernel.reset` under FrankenPHP worker).
- **Demos:** prefer `FRANKENPHP_MODE=classic|worker` (see [`DEMO-FRANKENPHP.md`](DEMO-FRANKENPHP.md)); `symfony8-php85` runs on FrankenPHP PHP 8.5; demos require `symfony/asset`.
- **Maintainers:** `make release-check-demos` / `demo release-check` now fail the build if demos fail; use `make demo-smoke` for a quick HTTP check.

## 2.0.4

- **No application upgrade steps.** Repository and maintainer tooling only (REQ-GIT-001 git hygiene, Code of Conduct, CI docs, dev dependency bumps).
- **Maintainers / contributors:** run `make setup-hooks` once; CI enforces no Cursor co-author trailers — see [`GITHUB_CI.md`](GITHUB_CI.md).

## 2.0.3

- **Optional (AssetMapper / named assets):** prefer `asset('css/toggle_password.css', 'nowo_password_toggle')` in Twig instead of `asset('bundles/nowopasswordtoggle/css/toggle_password.css')`. Run `php bin/console assets:install` once so the CSS is published under `public/bundles/nowopasswordtoggle/`. The legacy path still works for classic asset setups.
- **No PHP or YAML config changes.**

## 2.0.2

- **No application upgrade steps.** Repository and maintainer tooling only (Spec Kit, baseline specs, dev dependency bumps, demo Docker `intl` extension).
- **Maintainers:** see [`SPEC-KIT.md`](SPEC-KIT.md) and [`SPEC-DRIVEN-DEVELOPMENT.md`](SPEC-DRIVEN-DEVELOPMENT.md).

## 2.0.1

- **Demos / CI:** if you referenced `demo/symfony8/` in scripts or docs, use `symfony7`, `symfony8`, or `symfony8-php85`.

## 2.0.0

Breaking release for projects still on PHP 8.1 or Symfony 6.x.

- **PHP:** upgrade to **>= 8.2** before updating.
- **Symfony:** upgrade to **^7.0** or **^8.0** before updating.
- **Composer:** `composer require nowo-tech/password-toggle-bundle:^2.0`.
- **Stay on 1.x:** if you cannot upgrade yet, keep `nowo-tech/password-toggle-bundle:^1.2` (last line with Symfony 6 / PHP 8.1 support is **1.2.10**).
- **Demos / CI:** `symfony6` was removed from `demo/Makefile` `DEMOS`; use `symfony7`, `symfony8`, or `symfony8-php85` (the `demo/symfony8/` tree was removed in **2.0.1**).
- **No API changes** to `PasswordType` or `nowo_password_toggle` configuration; only platform requirements changed.

## 1.x

### 1.2.10

- **No application upgrade steps.** CI now enforces **≥95%** coverage instead of 100%. No PHP, config, or template changes.

### 1.2.9

- **No upgrade steps required.** Patch release: internal `IconSupportChecker` cleanup (Twig runtime class detection only) and restored 100% test coverage for CI. Behaviour unchanged when `symfony/ux-icons` is installed.

### 1.2.8

- **Custom form theme overrides:** if you copied `toggle_password_widget.html.twig` from an older bundle version, align icon show/hide with **1.2.8** (inline `style.display` instead of `d-none`) or re-copy from `@NowoPasswordToggleBundle/Form/toggle_password_widget.html.twig`. No PHP or YAML config changes.

### 1.2.7

- **Icons still missing after 1.2.6:** upgrade to **1.2.7** if `[icons missing]` appears in dev while `icons_available` should be true (packages installed, cache cleared). The default widget incorrectly used `ux_icon is defined`, which Twig never satisfies for functions. No config changes; run `php bin/console cache:clear` after updating.

### 1.2.6

- **False `[icons missing]` in dev:** upgrade from **1.2.5** if the toggle works but dev still shows `[icons missing]` while `symfony/ux-icons` and `symfony/http-client` are installed. This release fixes `IconSupportChecker` for UX Icons 3.x (`UXIconRuntime`). Then run `php bin/console cache:clear` (icons are usually already locked via `ux:icons:lock`).

### 1.2.5

- **UX Icons 3.x:** replace `php bin/console ux:icons:lock tabler:eye tabler:eye-off` with `php bin/console ux:icons:lock` in scripts and CI. The command scans Twig templates; optional `--force` overwrites local SVGs. Demos and Flex recipe post-install are updated in this release.

### 1.2.4

- **No breaking API changes** for `PasswordType` or `nowo_password_toggle` config.
- **Recommended:** ensure `symfony/ux-icons` and `symfony/http-client` are installed if you use the default widget. Symfony Flex recipe **1.2.3+** adds both automatically on new installs.
- **Without those packages:** compile/cache warmup still works; you get a log warning once per process and icons are skipped (see [INSTALLATION.md](INSTALLATION.md#missing-icon-packages-runtime-behaviour)).
- **Manual upgrade:** `composer require symfony/ux-icons symfony/http-client` then `php bin/console ux:icons:lock`.

### 1.2.3

- **Twig overrides**: The bundle now registers its Twig paths so that **application** overrides under `templates/bundles/NowoPasswordToggleBundle/` take precedence over the bundle templates. If you relied on the opposite order (unlikely), adjust your templates or copy the bundle widget into your project.
- **Demos / Docker**: If you copied demo `composer.json`, use the `dev-main as 1.2.99` constraint (and `minimum-stability` / `prefer-stable`) when using a **path** repository for the bundle, or Composer will not resolve `^1.2.0` against the mounted source. Applications consuming the package from Packagist are unchanged.

### 1.2.2

- No breaking changes. Demos now document FrankenPHP-based setup; see [Demo with FrankenPHP](DEMO-FRANKENPHP.md) if you run or adapt the bundled demos.

### 1.2.1

- **Demo paths**: If you reference demo directories in scripts or CI, update paths from `demo/demo-symfony6` etc. to `demo/symfony8`, `demo/symfony8-php85`.
- **PHPStan**: If you extended or copied `phpstan.neon.dist`, remove `memoryLimit` and `checkMissingIterableValueType` (not supported in PHPStan 2.x). No impact on runtime or bundle API.

### 1.2.0

- Global configuration file `config/packages/nowo_password_toggle.yaml` is supported; demos and new Flex installs use it. No breaking changes if you were using defaults.

### 1.0.0

First stable release.

- **Requirements:** PHP >= 8.1, Symfony ^6.0 || ^7.0 || ^8.0.
- **Optional:** symfony/ux-icons ^2.0 || ^3.0 for icon support.

## Unreleased

## To 2.2.2

From **2.2.1** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/password-toggle-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## To 2.1.0

From **2.0.5** — Adds required Twig Extra (REQ-TWIG-004) and Twig-CS-Fixer. Register TwigExtraBundle if Flex did not.

```bash
composer update nowo-tech/password-toggle-bundle
php bin/console cache:clear
```

### Twig Extra Bundle (REQ-TWIG-004)

Hosts that render this bundle's Twig templates must install:

```bash
composer require twig/extra-bundle twig/string-extra
```

and enable `Twig\Extra\TwigExtraBundle\TwigExtraBundle`. Flex recipes usually register it automatically.

### Twig-CS-Fixer (maintainers)

Package maintainers: `composer twig:lint` / `composer twig:fix` use `.twig-cs-fixer.php` over `src/` (and `templates/` when present).

