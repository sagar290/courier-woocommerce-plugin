=== Pathao Courier Plugin For WordPress Woocommerce ===
Contributors: Pathao
Tags: courier, pathao, pathao courier, pathao courier plugin, pathao plugin, pathao woocommerce, pathao woocommerce plugin, pathao wordpress, pathao wordpress plugin, pathao wordpress woocommerce
Requires at least: 6.0
Tested up to: 6.4
Requires PHP: 7.0
Stable tag: 1.0.0
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

== Description ==
Pathao Courier Plugin For WordPress Woocommerce is a WordPress plugin which is designed to enhance your website's functionality by providing courier service features.
Whether you need seamless package tracking or a user-friendly way to manage deliveries, our plugin has you covered.

== Features ==
- Easy to implement
- Sync orders to the Pathao Merchant Panel
- Webhook Implementations
- Realtime order status updates
- Bulk Order Creation

== Screenshots ==
1. Installation
2. Settings
3. Add Client ID and Client Secret from Pathao Courier Merchant Panel
4. Save Settings
5. Place Order
6. Go woocommerce orders
7. Click Send with Pathao
8. Add Receiver Name, Receiver Phone Number, Receiver Address, Receiver City and others necessary information
9. Click Send with Pathao Courier
10. Preload City, Zone & Area (Settings)
11. Bulk Order Modal Preload Prompt
12. Bulk Order Modal Grid View

== Changelog ==

= 2.1.3 =
* New: Auto-generate a random 40-character webhook secret on first setup.
* New: Mask Client ID, Client Secret, and Client Webhook Secret fields with show/hide eye icons.
* New: Display toast notifications for all single and bulk order creation errors.
* Improved: Verify webhook `X-Pathao-Signature` using REST request headers and `hash_equals()`.
* Fix: Show Save Settings button when editing Client Webhook Secret.
* Fix: Prevent JS errors during single and bulk order creation when API returns a general error message.
