# Changelog

## [NEXT_VERSION] - [UNRELEASED]
* ENH: WooCommerce - Declare compatibility with High-Performance Order Storage (HPOS).
* ENH: Paste order - Add the `copy-paste-order-for-woocommerce/import-order/order-note` filter for the note added to the new order.
* BUG: Orders screen - The copy and paste buttons are shown on the HPOS orders list, the default for new stores. They were shown on the older orders screen only.
* BUG: Order summary - The items of the order are listed before it is copied or pasted.
* BUG: Paste order - The new order opens on the HPOS edit screen when HPOS is in use.
* BUG: Release - The `.git` folder and development files are left out of the WordPress.org release.
* TSK: Tested up to WordPress 7.2 and WooCommerce 11.4.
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