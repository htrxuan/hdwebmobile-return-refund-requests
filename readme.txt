=== HDWebmobile Return & Refund Requests ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: returns, refunds, rma, return management, refund request
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers request a return or refund on their own orders from My Account, review each request in the admin, with refund amounts set server-side.

== Description ==

HDWebmobile Return & Refund Requests adds a "Request a Return or Refund" option to a customer's completed orders, within a return window you configure. You review each request and, if you approve it, the plugin issues a real WooCommerce refund for the order's own exact remaining amount.

= Key Features =
* Customers can request a return directly from their order details page, within a configurable return window
* A dedicated "Returns" tab under My Account showing request status
* Approve (issues a real WooCommerce refund and restocks items) or decline, from one admin screen
* Order notes are added automatically at each step for a full audit trail

= Technical & Security Highlights =
* **Customers see only their own requests.** Every request is tied to the logged-in customer and the real order.
* **No file uploads.** A return reason is a dropdown plus a short note.
* **Refund amount calculated on your server** from what is still refundable on the order.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* No photo/file evidence upload in this version -- see "Why this plugin exists" above for why
* Whole-order returns only in this version -- no per-line-item partial returns yet

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-return-refund-requests/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-return-refund-requests/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-return-refund-requests` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Under WooCommerce > HDWebmobile > Return & Refund Requests, set your return window.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Requests are made from My Account after an order is placed, so it works with orders from either Checkout.

= Will it work with my theme? =
It uses WooCommerce's My Account area and order emails, which every WooCommerce-compatible theme supports, classic or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Customer requests a return =
On a completed order's details page (within the return window), the customer picks a reason and submits.

= 2. You review it =
Under WooCommerce > HDWebmobile > Return & Refund Requests, approve (refunds and restocks automatically) or decline.

== Screenshots ==

1. The Return & Refund Requests admin screen.
2. The request form on a customer's order details page.

== Changelog ==

= 1.0.0 =
* Initial release: ownership-scoped requests, no file upload, server-computed refund amounts.
