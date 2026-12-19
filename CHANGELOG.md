# Changelog

## [NEXT_VERSION] - [UNRELEASED]
* TSK: Update `wp-coding-standards/wpcs` to `^3.4.1`, resolving CVE-2026-45293, a high severity arbitrary code execution advisory affecting every version from 0.14.1 up to 3.4.1.
* TSK: Update `phpcompatibility/phpcompatibility-wp` to `^2.1.8`, required alongside WPCS 3.
* TSK: `phpcs.xml.dist` - Register `manage_woocommerce` as a custom capability, which the new `WordPress.WP.Capabilities` sniff does not recognize.

## [1.0.4] - 2025-09-30
* ENH: Updated readme content.
* ENH: Add screenshots.
* BUG: AJAX response parsing.
* BUG: Fix paste order button styling.

## [1.0.3] - 2025-09-30
* TSK: Test live deploy to WP.org.

## [1.0.2] - 2025-09-30
* BUG: Remove CSS comments.

## [1.0.1] - 2025-09-30
* TSK: Bump version for testing deploy.

## [1.0.0] - 2025-09-30
* Initial release.