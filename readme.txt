=== Discount rules : Multi-currency compatibility ===
Contributors: flycart
Tags: discount rules, multi currency, currency switcher, wpml, woocommerce discounts
Requires at least: 7.1
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 3.0.0
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Fixed discounts and money thresholds in Discount Rules follow the shopper's currency when a currency switcher plugin is active.

== Description ==

An add-on for Discount Rules for WooCommerce. Discount Rules stores every amount in your store currency. A currency switcher
converts product prices for the shopper, so percentage discounts are right on their own — but a fixed amount is not: without
this add-on, a 15 INR discount is taken as 15 USD. The add-on converts every fixed amount and threshold into the shopper's
currency at the switcher's rate:

* Fixed discounts, fixed prices, cart fixed discounts and fixed per-product discounts.
* Bulk, bundle and Buy X Get X fixed values, and the discount table's values.
* Money conditions (cart subtotal, category combination subtotal).
* Purchase history conditions (total spent, last order amount): each past order is converted back at the rate saved on it at
  checkout.
* The free shipping rule's subtotal threshold.
* Everything shown — product page price, sale badge, discount bar, "You saved", cart, checkout (classic and block), order and
  emails — in the shopper's currency.

Supported currency switchers:

* WPML with WooCommerce Multilingual (multi-currency)
* CURCY – WooCommerce Multi Currency (VillaTheme), free and Pro
* FOX – Currency Switcher Professional for WooCommerce (RealMag), free and Pro
* Currency Switcher for WooCommerce (WPWham)
* Aelia Currency Switcher
* YITH Multi Currency Switcher for WooCommerce

Other switchers are not supported. Use one switcher at a time.

Requirements: WooCommerce 11.3 or later and Discount Rules 3.0 or later (Free or Pro) running in v3 mode. Purchase history
conditions and the free shipping rule are Discount Rules Pro features.

== Installation ==

1. Install and activate WooCommerce and Discount Rules (3.0 or later), and your currency switcher.
2. Upload the add-on in **Plugins → Add New → Upload Plugin** and activate it.
3. Open **Discount Rules → Add-ons → Multi-currency**. The page lists each active supported switcher.
4. Turn your switcher's row **on** and **Save**. Every row starts off: nothing is converted until you turn it on.

== Frequently Asked Questions ==

= My percentage discounts were already right. Do I need the add-on? =

Only for fixed amounts and money thresholds. A percentage follows the converted price by itself.

= A line total is one cent off. =

The switcher rounds its own prices (rounding rules, pretty prices); the converted discount keeps its fraction, so a line can
differ by the smallest unit from "unit price × quantity".

= The reports add up different currencies. =

Reports add every order as it was charged, in its own currency. Filter a report by currency for real totals.

= Orders placed before the add-on was active. =

Purchase history converts them at today's rate: the rate is saved on an order only from the add-on's activation on.

= Does it work with Discount Rules v2? =

No. It needs Discount Rules 3.0 running in v3 mode; in v2 mode it does nothing (v2 has its own currency handling).

== Changelog ==

= 3.0.0 =
* For Discount Rules v3: fixed discounts, fixed prices, tiers, money conditions, purchase history and the free shipping
  threshold convert at the switcher's rate.
* Supported switchers: WPML / WooCommerce Multilingual, CURCY (free and Pro), FOX (free and Pro), WPWham, Aelia and YITH.
* Runs only when Discount Rules v3 runs (past its minimum requirements, never in v2 mode).
* Requires WordPress 7.1, PHP 8.1, WooCommerce 11.3 and Discount Rules 3.0.
