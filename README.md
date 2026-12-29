# WooCommerce Debloat

**Performance and privacy patches for WooCommerce.**

WooCommerce ships with a substantial amount of code that serves Automattic's interests rather than yours: admin-area tracking that runs even when usage tracking is disabled, outbound HTTP calls to WooCommerce.com on every page load, a remote product installation endpoint that lets Automattic push plugins to your site, and marketplace recommendation systems that prioritise their own commercial partners.

This project provides surgical patches to remove that behaviour. Nothing you actually need gets broken. Plugin update checking, subscription management, and all core ecommerce functionality remain fully intact.

**Important**: This is NOT an attempt to nullify commercial plugins or extensions. I created this patch to improve my clients' WooCommerce admin area performance and to stop unnecessary data being sent to third parties without meaningful consent. If you're looking for something that lets you use commercial WooCommerce extensions without paying, you're looking in the wrong place.

---

## What the patch does

Each patch targets a specific version of WooCommerce. The changes are conservative and commented. Here's what they cover:

**Tracking & telemetry**
- Disables `WC_Site_Tracking` unconditionally, regardless of the admin setting
- Neuters `WC_Tracks_Client::init()` to prevent identity cookies being set on admin sessions
- Stops `WC_Tracker` from initialising via the cron wrapper, even if the `woocommerce_allow_tracking` option is somehow re-enabled
- Stops `WC_Tracker` sending its snapshot at all (WC 11.2.0+). Connecting your store to WooCommerce.com silently switched usage tracking on and immediately posted the full tracker report to `tracking.woocommerce.com`: your site URL, admin email address, store ID, settings, product, order and user counts, and active plugins. It called the sender directly, so the cron-wrapper block above never saw it
- Injects a `wcTracks` JavaScript stub so the admin UI doesn't generate console errors

**Marketplace & upsells**
- Disables marketplace suggestions and payment provider recommendations
- Removes payment extension suggestions from the Payments settings page
- Blocks the WooPayments incentive lookup, which called `public-api.wordpress.com/wpcom/v2/wcpay/incentives` on **every admin page load** — not just the Payments screens — sending your store's country, locale, age in seconds, whether it has orders and whether it has enabled payment gateways, with the site URL and WooCommerce version in the request's `User-Agent`. Also removes the notice badge it hung off the Payments menu item and the WooPayments welcome page
- Comments out the marketplace updater and promotions includes
- Hides the two woocommerce.com upsell surfaces on the Extensions screen: the rotating "Marketplace features" carousel at the top, and the marketplace footer repeating the same four messages at the bottom. Both are hardcoded adverts — money-back guarantee, support, product quality, ecosystem. No store notice or admin alert can appear in either

**WooCommerce.com remote access**
- Disables `WC_WCCOM_Site::load()`, which registers REST endpoints that allow Automattic to remotely install plugins on your site and hooks into `determine_current_user` on every request
- Disables the Jetpack `Users_Connection_Admin` initialisation

**Checkout & geolocation**
- Stops the checkout address autocomplete script sending timing data to `pixel.wp.com`. Address lookup itself is unaffected
- On stores that geolocate customers, stops WooCommerce looking up your server's own IP address through third-party services when a visitor's country can't be found (WC 11.4.1+). That could hold up a page for several seconds, and it gave the visitor your server's country

**Options enforcement**
- Force-sets the following options to `no` on every load, preventing them from being silently re-enabled by an update:
  - `woocommerce_allow_tracking`
  - `marketplace_suggestions`
  - `woocommerce_show_marketplace_suggestions`
  - `woocommerce_feature_remote_logging_enabled`
  - `woocommerce_feature_blueprint_enabled`
  - `woocommerce_feature_point_of_sale_enabled` — **no longer effective as of WC 11.0.0.** WooCommerce marked this feature deprecated with a hardcoded `true`, so it is reported as enabled whatever the option says. Nothing in WooCommerce's PHP acts on the flag (it enables Point of Sale in the WooCommerce mobile apps), so there is nothing left to switch off
- Force-sets `woocommerce_remote_variant_assignment` to `0`. This is the sticky random 1–120 bucket WooCommerce assigns at install, which its Remote Spec Engines test against to roll features and plugin recommendations out to a percentage of stores without asking. `0` matches no cohort, so your store is opted out of these staged rollouts

**Silent feature rollouts**
- Held back the variation gallery through WC 11.1.x. **The hold-back is retired as of WC 11.2.0**: the gallery is local, first-party functionality with no phone-home, and upstream has shipped it to every store. On upgrade to the 11.2.0 patch the product gallery UI switches on and the Additional Variation Images data migration runs
- Pins the shipped `off` default of every WooCommerce feature that currently ships off (WC 11.1.0+). Write-once, and only where the option is absent, so anything you have enabled yourself stays enabled — it just stops a future WooCommerce release silently switching a feature on for stores that never touched the toggle
- Disables the legacy Select2 usage tracker (WC 11.1.0+), which reports which of your plugins still enqueue the legacy `select2` handles, including the file path of each dependent script

**What the patch deliberately leaves alone**
- WooCommerce.com subscription checking and licence validation
- Plugin update data fetching (via `WC_Helper_Updater`)
- All core ecommerce functionality: orders, products, payments, shipping, checkout
- The WooCommerce REST API

---

## Compatibility

Patches are provided per WooCommerce version. Check the `patches/` directory for your version.

| WooCommerce | Patch file |
|---|---|
| 11.4.2 | `patches/woocommerce-11.4.2.patch` |
| 11.4.1 | `patches/woocommerce-11.4.1.patch` |
| 11.3.2 | `patches/woocommerce-11.3.2.patch` |
| 11.3.1 | `patches/woocommerce-11.3.1.patch` |
| 11.3.0 | `patches/woocommerce-11.3.0.patch` |
| 11.2.2 | `patches/woocommerce-11.2.2.patch` |
| 11.2.1 | `patches/woocommerce-11.2.1.patch` |
| 11.2.0 | `patches/woocommerce-11.2.0.patch` |
| 11.1.2 | `patches/woocommerce-11.1.2.patch` |
| 11.1.1 | `patches/woocommerce-11.1.1.patch` |
| 11.1.0 | `patches/woocommerce-11.1.0.patch` |
| 11.0.1 | `patches/woocommerce-11.0.1.patch` |
| 11.0.0 | `patches/woocommerce-11.0.0.patch` |
| 10.9.4 | `patches/woocommerce-10.9.4.patch` |
| 10.9.3 | `patches/woocommerce-10.9.3.patch` |
| 10.9.1 | `patches/woocommerce-10.9.1.patch` |
| 10.9.0 | `patches/woocommerce-10.9.0.patch` |
| 10.8.1 | `patches/woocommerce-10.8.1.patch` |
| Older versions | See `patches/` directory |

Patches are maintained on a best-effort basis, typically updated within a few days of a new WooCommerce release.

---

## How to apply

You'll need the original WooCommerce plugin files and `patch` available on your system.

```bash
# From your WordPress plugins directory
cd /path/to/wp-content/plugins

# Apply the patch
patch -p1 --directory=woocommerce < /path/to/woocommerce-10.9.1.patch

# Verify no rejects
ls woocommerce/**/*.rej 2>/dev/null && echo "Check rejects!" || echo "Clean apply"
```

> **Note:** Always test on a staging environment before applying to production. After applying, check your error log and verify the WooCommerce admin loads correctly.

### Using a deployment workflow

If you manage WooCommerce updates via Composer, Git, or a custom deployment script, the patch can be applied as a post-install step. The `patches/` directory structure makes it straightforward to select the correct patch per version.

---

## After applying

You should see a small green **✓ Patched YYYY-MM-DD** badge on the WooCommerce entry in your plugins list (`wp-admin/plugins.php`), showing the date the patch was built; hover it for a short explanation. Patches for WooCommerce 11.2.1 and earlier show the older bold purple **PATCHED : YYYY-MM-DD** badge instead, which means the same thing.

To verify the patch is working as expected, you can check that:
- `get_option('woocommerce_allow_tracking')` returns `no`
- `WC_WCCOM_Site::authenticate_wccom` is not registered on the `determine_current_user` filter
- No outbound requests to `tracking.woocommerce.com` or `pixel.wp.com` appear in your server logs

---

## Background

This project started from a real incident: a WooCommerce site with moderate traffic and multiple staff using the admin area simultaneously was grinding to a halt. PHP-FPM workers were exhausted, and frontend response times had climbed to 1–5 seconds. The culprit wasn't server capacity. It was WooCommerce making outbound HTTP calls to Automattic's servers on every admin page load and AJAX heartbeat.

Even with usage tracking disabled in the WooCommerce settings, tracking infrastructure continued to load. The admin area telemetry, the marketplace recommendation fetcher, and the remote site connector all ran regardless of the toggle in the UI.

The patches in this repository are the result of working through the WooCommerce source to identify and remove that behaviour, while preserving everything that legitimate ecommerce operations depend on.

A detailed write-up of the investigation is available at [headwall-hosting.com](https://headwall-hosting.com/blog/woocommerce-debloat-guide/).

---

## Contributing

Found something that should be patched? Open an issue with the file, line number, and what it does. PRs welcome. Please include the WooCommerce version and a brief explanation of what the change removes and why it's safe.

---

## Licence

GPL v2, the same licence as WooCommerce itself.
