# MageSuite_SentryIo

## Overview

- Module: `MageSuite_SentryIo`
- Namespace: `MageSuite\SentryIo`
- Package: `creativestyle/magesuite-sentry-io`
- GitLab repo: `magesuite/sentry-io`
- Project: reusable MageSuite module
- Depends on (not declared in `module.xml`, which has no sequence):
  - `Magento_Theme`: the `head.additional` container the snippet is placed in
  - `Magento_Config`, `Magento_Store`: admin config section and config reading
- Admin config: MageSuite tab, section `sentry_io` (default scope only)
- ACL: `MageSuite_SentryIo::config_sentryio`
- Config reader: `Helper/Configuration.php`

## Summary

Adds the Sentry.io browser SDK (bundled `@sentry/browser` + `@sentry/tracing` 7.34.0) to every storefront page to report JavaScript errors and performance traces to a Sentry project. The DSN, an on/off switch and a custom configuration object that overrides the default `Sentry.init()` options are set in the admin; the release is the Magento version and a list of known browser-extension and third-party errors and URLs is ignored by default.

## Features

### 1. Sentry SDK loader (CAP-130 for the secure renderer)

- Entry: `view/frontend/layout/default.xml`, block `sentry.io` in `head.additional` (`before="-"`), `ifconfig="sentry_io/configuration/is_enabled"`, template `view/frontend/templates/sentry.phtml`, view model `ViewModel/Sentry.php`
- Config: `sentry_io/configuration/is_enabled` (default `0`), `data_source_name` (no default), `custom_configuration` (default `{}`); all `showInDefault` only, read without scope
- Logic:
  - nothing renders while the DSN is empty
  - loads `view/frontend/web/sentry/bundle.tracing.min.js` (vendored file, update by replacing it), then an inline `Sentry.init()` rendered through `$secureRenderer->renderTag()` so it gets the CSP nonce (CAP-130: checkout CSP switched to strict mode)
  - defaults: `tracesSampleRate` and `sampleRate` `1.0`, `release` = Magento version, fixed `ignoreErrors` / `denyUrls` lists; `custom_configuration` is spread over them (`{...defaultConfig, ...custom}`)
  - both script tags carry `data-defer-ignore="true"` so the theme's JS deferral leaves them alone
- Gotchas:
  - `custom_configuration` is inserted as a JS object literal but escaped with `escapeHtml()`, so `"` and `'` become HTML entities inside `<script>`: any string value (e.g. `{"environment": "prod"}`) breaks the script with a syntax error; only unquoted keys with numeric/boolean values work (e.g. `{tracesSampleRate: 0.1}`)
  - an emptied `custom_configuration` field renders `...` with nothing after it and also breaks the script; the `?? '{}'` fallback in the template never applies because the getter always returns a string
  - `tracesSampleRate: 1.0` sends a transaction on every page view; lower it via the custom configuration to save Sentry quota
  - no `csp_whitelist.xml`: the Sentry ingest host is not added to `connect-src`, so on pages with an enforced CSP (e.g. strict checkout) the project must whitelist it
  - the custom configuration is raw JS written by admins with config access (trusted input by design)

## Known inaccuracies

- `etc/changelog.xml` has only the v2.0.0 entry; later changes (secure renderer, coding standards) are not listed
- `Helper/Configuration::XML_PATH_DATA_IS_ENABLED` is unused; the layout `ifconfig` reads the path directly
- The admin comment links the legacy Raven.js configuration docs (`docs.sentry.io/clients/javascript/config/`), not the v7 SDK options

## Tests

- `Test/Integration/ViewModel/SentryTest.php`: view model getters return the configured DSN and custom configuration (docblock annotations)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-sentry-io/Test/` (run as in `mgs-cli`)
- Not covered: the rendered template and the resulting `Sentry.init()` options
