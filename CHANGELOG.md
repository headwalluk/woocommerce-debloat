# Changelog

All notable changes to the patch set are documented here, grouped by WooCommerce version.

---

## 11.4.2 — 2026-12-29

Bump-only. The 11.4.1 patch applied without fuzz or rejects; one hunk (`class-wc-helper.php`) moved 75 lines.
The only content change is the badge, bumped to `&#10003; Patched 2026-12-29`, green style and `PHP_INT_MAX`
unchanged. 27 files, as before.

11.4.2 is a security release: 25 security fixes and 4 bug fixes, covering checkout and order payment locking,
REST API key and customer permissions, anonymised orders, CSV import paths and export escaping, and the
WooCommerce.com connection flow. Nothing adds an outbound call, a cron job, a Tracks event or a REST route.

**Patch targets touched upstream, hunks still effective:**

- `class-experimental-abtest.php`: `request_assignment()` now sends its arguments in the URL. Our early return
  sits above that code.
- `class-wc-helper.php`: the WooCommerce.com connection return step now checks a single-use state value. It is
  well away from our hunk, and still calls `send_tracking_data()`, which we early-return.

**Upstream changes worth knowing about:**

- Pages that include cart data (such as the Cart, Checkout and All Products blocks) are now non-cacheable for
  shoppers with a session, even with an empty cart. Cache hit rates may dip on some stores.
- The database update deletes REST API keys whose user no longer exists, and logs the count to `wc-updater`.
- The `checkout/form-pay.php` template now escapes order totals. Themes that override it need their copy updated.

Drift watchlist: every count at baseline. `FeaturesController.php` and `ComparisonOperation.php` are
byte-identical to 11.4.1. Outbound HTTP callsites are flat against 11.4.1.

Verified against a pristine 11.4.2 extraction in the `patch -p1 --directory=woocommerce` shape `wpatch` uses:
zero rejects, fuzz or offset; `php -l` clean on every changed PHP file. Deployed via `wpatch` to a development
site on 2026-12-29: installed files are identical to the patched build, the database update was scheduled
without error, and the home, shop, basket and account pages load. No test order was placed there. Not yet
validated on a production site.

---

## 11.4.1 — 2026-12-17

Base is the 11.3.2 patch, which applied with offsets but no fuzz or rejects. Two new targets and one repaired;
badge bumped to `&#10003; Patched 2026-12-17`, green style and `PHP_INT_MAX` unchanged. 27 files (was 25).

**Revised the same day** to add the geolocation and checkout pixel changes below, both found by an outside
review. Neither problem is new in 11.4. The first 11.4.1 build has 26 files and the same badge date.

**New: block the AI shopping rules fetch (tier 1, early return).** 11.4.0 adds AI shopping health
(`src/Internal/AgentReadiness/`), with no feature flag, so it is on for every store as WooCommerce >
Settings > AI tools. Before each scan `RemoteRules::refresh()` fetches
`woocommerce.com/wp-json/wccom/agent-readiness/1.0/rules.json`, with the site URL in the user agent. The
patch returns `false` first, so the checks bundled with WooCommerce run instead. Upstream also skips the
fetch when `woocommerce_show_marketplace_suggestions` is `no`, which our options block forces; the early
return means we do not depend on that. It also blocks a custom URL set with the
`woocommerce_agent_readiness_rules_url` filter.
A rules file already stored by an unpatched 11.4.x stays in use, frozen, until the
`woocommerce_agent_readiness_remote_rules` option is deleted.

**New: no external IP lookup when customer geolocation fails (tier 1).** With a "Geolocate" default customer
location and no country from a header, MaxMind or an extension, `wc_get_customer_geolocation()` fell back to
looking up the server's own public IP. That tried up to four third-party services (ipify, ipecho, ident.me,
tnedi.me), each blocking for up to two seconds, once a day per visitor IP. The result was the hosting
country, or nothing without a MaxMind database. The patch passes `false` for the `$fallback` argument in
`includes/wc-core-functions.php`, so the store's configured default location applies instead. Headers, MaxMind
and extension filters still run. A local development site that relied on the fallback now gets the default
location too.

**Repaired: the checkout address autocomplete pixel (tier 1).** The old hunk edited `createStatsdURL()` in
`a8c-address-autocomplete-service.js`, but sites load the `.min.js` copy unless `SCRIPT_DEBUG` is on, so it had
no effect in production. It is replaced by a hunk in
`src/Internal/AddressProvider/AbstractAutomatticAddressProvider.php` that always sends `canTelemetry: false`,
which both scripts obey. Address search and selection are unchanged. Exposure was limited: WooPayments
(checked at 11.3.1) follows `WC_Site_Tracking::is_tracking_enabled()`, which we already force off, so only
another provider that ignores that setting could have sent it.

There is no 11.4.0 patch. 11.4.1 replaced it a day later and differs by one code change, in
`html-order-item-meta.php`: the order item meta edit form now falls back to the stored key or value only
when the formatted one is its decoded copy or is not scalar, and skips values it cannot show as text.

**New upstream, already covered by existing hunks:**

- AI shopping health's `agentic_commerce_ucp_toggled` and `sales_readiness_*` Tracks events and its
  `woocommerce_tracker_data` block go nowhere with tracking severed.
- The bundled jetpack-connection package gains Site Health tests, a daily connection test and a Connectors
  screen card, and WooCommerce now requests its `identity_crisis` feature. All of it starts from
  `init_jetpack_connection_config()`, which we leave unhooked.

**Left alone, worth knowing about:**

- Nothing is scanned until someone opens the AI tools Overview or AI shopping health (or asks through REST or
  an ability). That first visit queues a scan, which then repeats every night: up to 5,000 products in
  batches of 200, plus requests to the store's own pages. It can be turned off on the AI shopping health page
  (`woocommerce_agent_readiness_daily_scan` = `no`).
- "Connect to WordPress.com" on the same tab contacts WordPress.com only when clicked.
- WooCommerce now answers `/llms.txt` when nothing else does (`woocommerce_enable_llms_txt` filter) and adds
  missing Open Graph tags to shop and product pages (`woocommerce_enable_open_graph` filter). Both are on by
  default and local.
- The database update adds an indexed `mpn` column to the product lookup table.

Feature pin still covers 22 options; no `enabled_by_default` or `deprecated_since` changes. Drift watchlist:
every count at baseline. Outbound HTTP: two new WooCommerce callsites, the rules fetch above and the scan's
requests to the store itself.

Verified against a pristine 11.4.1 extraction in the `patch -p1 --directory=woocommerce` shape `wpatch`
uses: zero rejects, fuzz or offset; `php -l` clean on every changed PHP file. Deployed via `wpatch` to a development
site on 2026-12-17 and confirmed good. With customer geolocation on, a visitor with no known country got the
store's base country with no outbound requests, and a country header was still respected. Checkout address
autocomplete was not tested there, because that site has no active address provider. Not yet validated on a
production site.

---

## 11.3.2 — 2026-12-10

Bump-only. The 11.3.1 patch applied cleanly with zero offset; the only content change is the badge,
bumped to `&#10003; Patched 2026-12-10`, green style and `PHP_INT_MAX` unchanged. 25 files, as before.

11.3.2 is a small fix release, 27 files. It adds output escaping to the `wc_error` query-arg notice and
the add-to-cart-with-options out-of-stock message. It also makes Store API checkout reads stop
overwriting a draft order when another request has changed the session, and has the mini-cart register
its error-notice HTML in interactivity state, keyed by message hash. The rest is `@since 11.4.0` →
`11.3.1` docblock corrections. None of the changed files is a patch target, and nothing adds an outbound
call, a cron job, a Tracks event or an admin surface.

Drift watchlist: every count at baseline. The admin `app`/`embed` bundles, `FeaturesController.php`
and `ComparisonOperation.php` are byte-identical to 11.3.1. Outbound HTTP callsites are flat against
11.3.1.

Verified against a pristine 11.3.2 extraction in the `patch -p1 --directory=woocommerce` shape `wpatch`
uses: zero rejects, fuzz or offset; `php -l` clean on every changed PHP file.

---

## 11.3.1 — 2026-11-19

Bump-only. The 11.3.0 patch applied cleanly; the only content change is the badge, bumped to
`&#10003; Patched 2026-11-19`, green style and `PHP_INT_MAX` unchanged. 25 files, as before.

11.3.1 is a security and correctness release: about 70 changed PHP files covering Store API and REST
permission checks, coupon usage counting, held stock, checkout links, PayPal, email verification and
error-log redaction. None of it adds an outbound call, a cron job, a Tracks event or an admin surface.

**Carried forward, re-checked against 11.3.1:**

- `includes/class-woocommerce.php` applied with offset 9 on the last three hunks, from upstream's
  Store API path-decoding and stack-trace redaction changes. The regenerated patch applies with no fuzz
  or offset.
- `includes/wccom-site/class-wc-wccom-site.php`: upstream dropped the `determine_current_user` filter and
  now authenticates WooCommerce.com requests only in `authentication_fallback()` on
  `rest_authentication_errors`. Our early return in `load()` sits above both, so neither is registered and
  the hunk still covers the whole surface.
- `src/Admin/API/Options.php`: upstream swapped `Homescreen::is_admin_user()` for
  `current_user_can( 'manage_woocommerce' )` in the default permissions. Our hunk is in `get_options()`
  and is unaffected.
- `includes/class-wc-tracker.php` gains a `customer_application_password_users` count in the tracker
  payload. The payload never leaves the site because `send_tracking_data()` returns early.
- Drift watchlist: every count at baseline. `FeaturesController.php` and `ComparisonOperation.php` are
  unchanged upstream. Outbound HTTP callsites flat at 75.

Verified against a pristine 11.3.1 extraction in the `patch -p1 --directory=woocommerce` shape `wpatch`
uses: zero rejects, fuzz or offset; `php -l` clean on every changed PHP file. Deployed to the fleet via
`wpatch` on 2026-11-19 and confirmed to apply cleanly on a production site with WooCommerce 11.3.1.

---

## 11.3.0 — 2026-11-11

Base is the revised 11.2.2 patch, which applied cleanly. One new target; badge bumped to
`&#10003; Patched 2026-11-11`, green style and `PHP_INT_MAX` unchanged. 25 files (was 24).

**New: suppress the "extensions without a subscription" inbox warning (tier 1, unhooked server-side).**
11.3.0 adds `src/Internal/Admin/Notes/ExtensionsWithoutSubscription.php`, refreshed on `admin_head` of
every WooCommerce admin page. It warns "X doesn't have an active subscription … Subscribe on
WooCommerce.com" and links to My Subscriptions with `utm_campaign=pu_inbox_purchase`. On a store not
connected to WooCommerce.com it treats every active WooCommerce.com extension as unsubscribed, without
checking. Connected stores also fetch their subscription list from WooCommerce.com once a day for it. The
patch comments out `new ExtensionsWithoutSubscription();` in `src/Internal/Admin/FeaturePlugin.php`, so
the note is never created. A note already created by unpatched 11.3.0 stays until it is dismissed.

**Carried forward, re-checked against 11.3.0:**

- `includes/class-woocommerce.php` applied with fuzz 2 because upstream added
  `ProductCustoms\Telemetry::register()` to the trailing context of the `LegacySelect2UsageTracker` hunk.
  That class only adds a snapshot to the `woocommerce_tracker_data` payload, which never leaves the site
  because `send_tracking_data()` returns early. The regenerated patch applies with no fuzz or offset.
- The Remote Inbox poller hunk moved 119 lines. 11.3.0's new withdrawn-alert cleanup depends on a
  snapshot that is only recorded when a feed is fetched, so it does nothing with our empty data sources.
- The feature-default pin now covers 22 options: `ucp` and `extensible_abilities` added, `mcp_integration`
  dropped (now deprecated, `deprecated_value => false`).
- Drift watchlist: every count at baseline except `deprecated_since`, 4 → 5 (`mcp_integration`, forced
  off, no action). Outbound HTTP callsites +1 (a SiteHealth loopback to the site's own uploads URL),
  shipped-JS tracking domains flat, no new Tracks event names.

**Reviewed, no patch needed:**

- `src/Internal/Abilities/AbilitiesTracking.php` sends a Tracks event for every WooCommerce ability call
  over MCP, REST or WP-CLI, including which AI client called it. It requires
  `woocommerce_allow_tracking === 'yes'` and `WC_Site_Tracking::is_tracking_enabled()`, both already off
  under the patch, and checks again before it queues an event, multisite included.
- Universal Commerce Protocol (`src/Internal/Ucp/`, `wc/ucp/v1` Store API routes) is experimental and off
  by default; routes and discovery register only when `UcpUtils::is_enabled()`.
- Push notification step logging writes to local WC logs only, and push notifications need a WordPress.com
  remote proxy that our Jetpack hunks leave unavailable.

Verified against a pristine 11.3.0 extraction in the `patch -p1 --directory=woocommerce` shape `wpatch`
uses: zero rejects, fuzz or offset; `php -l` clean on every changed PHP file. Applied via `wpatch` and
confirmed good on production sites on 2026-11-11.

---

## 11.2.2 (revised) — 2026-11-05

Same WooCommerce version, one new target, badge bumped to `&#10003; Patched 2026-11-05`. The badge keeps
the green wpatcher style and `PHP_INT_MAX`. The file count stays at 24.

**New: pin scheduled Analytics import where unset (tier 1, server-side option write).** In
`WooCommerce::init()` (`includes/class-woocommerce.php`), after the feature-default pin, the patch writes
`woocommerce_analytics_scheduled_import` = `yes` only when it and the legacy
`woocommerce_analytics_immediate_import` are both absent. It writes once and never forces: an explicit
`yes` or `no` is left alone. Upstream has defaulted new installs to `yes` ("Scheduled (recommended)")
since 10.5.0, so this only reaches pre-10.5 stores whose owners never chose a mode.

- *Why:* in immediate mode, every order create, update, refund, trash and untrash queues an Action
  Scheduler job that syncs the order into the analytics lookup tables. Scheduled mode replaces those jobs
  with one recurring batch job every 12 hours (upstream's default interval, unchanged), working through
  orders 100 at a time. The saving grows with order volume.
- *Gated on the watcher:* the write only happens while `OrdersScheduler`'s
  `add_option_woocommerce_analytics_scheduled_import` hook is registered. That handler sets the batch
  cursor to one minute before the switch and schedules the recurring job straight away. The hook only
  exists when Analytics is enabled, so stores with Analytics off are skipped.
- *Inbox note:* the `ScheduledUpdatesPromotion` note ("Analytics now supports scheduled updates") is
  deleted in the same branch. Upstream stops adding it once the option exists but never deletes one
  already in the inbox. A failure to delete it is logged to the `wpatcher` WC log source.
- *Effect for merchants:* Analytics, the home screen "Store performance" panel and the mobile app's
  "My Store" stats can lag by up to 12 hours. In scheduled mode, Analytics settings gains an "import now"
  control. Orders, emails, stock and payments are unaffected. A merchant who wants live figures sets
  Analytics > Settings > Updates to "Immediately", and the patch respects that.

Verified against a pristine 11.2.2 extraction in the `patch -p1 --directory=woocommerce` shape `wpatch`
uses: zero rejects, fuzz or offset; round-trip byte-identical; `php -l` clean on both changed files.
Validated on a dev site via `wpatch`, then rolled out to the fleet on 2026-11-05 and confirmed on a
production site (option switched to scheduled as expected).

---

## 11.2.2 — 2026-11-04

Bump-only. 11.2.2 is an unscheduled security release, five days before the expected 11.3. The 11.2.1
patch applied cleanly against it with no offset or fuzz. Every changed line, hunk headers included, is
byte-identical to 11.2.1 apart from the badge line, which also switches from the bold purple
`PATCHED : YYYY-MM-DD` span to the green wpatcher pill (`&#10003; Patched 2026-11-04`, with a tooltip),
matching wpatcher's `docs/authoring-patches.md`. `PHP_INT_MAX` and its comment are unchanged. 11.2.2 is the
first patch with the green badge; earlier patches keep the purple one. The file count stays at 24.

**What 11.2.2 changes.** Eleven fixes, all filed as "Fix" but mostly security hardening:

- REST API key authentication is restricted to REST API requests (#70649).
- The Jetpack connection endpoints used by onboarding (`OnboardingPlugins.php`, `Plugins.php`) now require
  a logged-in admin browser session with a valid `wp_rest` nonce, via the new
  `src/Internal/RestApi/InteractiveSessionCheck.php` (#70656).
- The payments NOX profile option and user meta are no longer passed through a second
  `maybe_unserialize()`; non-array values are discarded instead (#70642). Upstream changed
  `Payments.php` and `PaymentsProviders.php`, both files we patch, but away from our hunks.
- The product CSV importer validates its column mapping (#70646).
- Store API checkout: each request starts with its own order and payment data (#70637); checkout stops
  if the order could not be saved, and phone numbers over 100 characters are rejected (#70639); cart item
  quantity updates are validated (#70657).
- A chosen shipping method is used only when its rate was calculated for the cart (#70648).
- Add-to-cart ignores attributes the product does not use (#70651).
- PayPal Standard shipping updates recalculate shipping and tax (#70653).
- Custom default attribute values survive a global attribute term slug rename (#70641).

**Analysis: no new phone-home targets.** The two new hooks in the delta (a `rest_authentication_errors`
fallback and a `woocommerce_cart_calculate_fees` re-add) make no outbound calls. Full-tree counts are
identical between clean 11.2.1 and clean 11.2.2: `wp_(safe_)remote_*` 225, `WC_Tracks::record_event` 60.
`FeaturesController.php` and every watchlist anchor file are unchanged.

Verified against a pristine 11.2.2 extraction in the exact `patch -p1 --directory=woocommerce` shape
`wpatch` uses: zero rejects, fuzz or offset; round-trip byte-identical to the built tree; `php -l` clean
on all 23 PHP files and `node --check` clean on the JS file. Both `WCAdminAssets.php` inline scripts keep
their leading `;`. Not yet validated on a live site.

---

## 11.2.1 — 2026-10-09

Bump-only. 11.2.1 is an emergency point release, two days after 11.2.0. The 11.2.0 patch applied cleanly
against it with no offset or fuzz. Every changed line, hunk headers included, is byte-identical to 11.2.0
apart from the `PATCHED` badge, bumped to `2026-10-09`. The file count stays at 24.

**What 11.2.1 changes.** Two checkout regressions from 11.2.0 are reverted, and neither touches a file we
patch. The classic checkout's `update_order_review`, `apply_coupon` and `remove_coupon` requests go back to
passing a data object to `$.ajax()` instead of a pre-serialised `encodeApostrophes( $.param( data ) )`
string (#69649, reverting #68365). The string form sent fields removed via `woocommerce_billing_fields` as
empty values, blanking the session customer's country, state and postcode: orders failed with "Please
enter an address to continue." and shipping options disappeared. It also handed third-party
`ajaxPrefilter` callbacks a string where they expected an object. Separately, the Checkout block's
`postcode-validator` package is pinned back from 3.10.22 to 3.9.2, which had made four-digit Argentine
postcodes invalid (#69662). Only `assets/js/frontend/checkout(.min).js`, the two compiled cart/checkout
block bundles and `i18n/postcode-validation-rules.json` changed, plus version strings.

**Analysis: no new phone-home targets.** No PHP changed beyond version strings. Full-tree counts are
identical between clean 11.2.0 and clean 11.2.1: `wp_(safe_)remote_*` 225, `WC_Tracks::record_event` 60.
`FeaturesController.php` and every watchlist anchor file are unchanged.

Verified against a pristine 11.2.1 extraction in the exact `patch -p1 --directory=woocommerce` shape
`wpatch` uses: zero rejects, fuzz or offset; round-trip byte-identical to the built tree; `php -l` clean
on all 23 PHP files and `node --check` clean on the JS file. Both `WCAdminAssets.php` inline scripts keep
their leading `;`. Not yet validated on a live site.

---

## 11.2.0 — 2026-10-07

Not bump-only: one hunk pair retired, one new target added. The 11.1.2 patch applied cleanly against 11.2.0,
with offsets only. The `PATCHED` badge is bumped to `2026-10-07`. The file count stays at 24: 24 − 1 (`Package.php`) + 1
(`class-wc-tracker.php`).

**New target: `includes/class-wc-tracker.php::send_tracking_data()` → early return. Tier 1.** This gap is
older than 11.2.0. When a store connects to WooCommerce.com, `WC_Helper::_helper_auth_return()` forces
`woocommerce_allow_tracking` to `'yes'` and calls `WC_Tracker::send_tracking_data( true )` directly. That skips
the `add_woocommerce_tracker_send_event_wrapper()` early return, and the method has no consent check of its own.
So connecting for extension updates silently opted the store in and posted the full tracker snapshot to
`tracking.woocommerce.com/v1/`: site URL, admin email, store ID, settings, gateways, product/order/user counts,
active and inactive plugins, theme and server environment. Our forced `woocommerce_allow_tracking = no` put the
option back on the next load, after the data had gone. 11.2.0 makes it worse: the send is now blocking, with a
10 second timeout and retries, inside the connect request. The early return sits on the method every sender
funnels through, so it also covers the `TrackingOptIn` inbox note's scheduled send.

**Retired: both `src/Internal/VariationGallery/Package.php` hunks**, by the standing decision recorded at
11.1.0. On upgrade the product gallery UI switches on for every store and `maybe_schedule_migration()` queues
the Additional Variation Images data migration. That is expected, not a regression. The `is_in_canary_cohort()`
watchlist row retires with them. `woocommerce_remote_variant_assignment` stays forced to `0`, because it
defeats other cohorts too.

**Analysis: nothing else new needs a patch.**
- Drift watchlist: every anchor is at baseline against clean 11.2.0, including the bundle class names,
  `isJetpackConnected`, the cohort option and the both-bounded `range` rule. There are still 4 deprecated
  features. The watchlist row naming them was wrong: the 10.9.2 deprecation is `push_notifications`, not
  `dual_code_graphql_api`. Corrected.
- Counts: `wp_(safe_)remote_*`, `pixel.wp.com`, `tracking.woocommerce.com`, `public-api.wordpress.com`,
  `DataSourcePoller` and `stats.wp.com` are flat. `WC_Tracks::record_event` goes 59 → 60 with the new
  `products_sorting_view` event, which our master switch already blocks.
- Removed upstream: the GraphQL API (`src/Api`, `dual_code_graphql_api`), agentic checkout, abandoned cart
  recovery and the daily `PTKPatternsStore` cron. The feature-default pin drops from 23 to 21 options.
- New `vendor/automattic/tracks-shared-utils`: a URL sanitiser for Tracks referrer and location props. It
  improves privacy and is inert behind the tracking master switch.
- Back in Stock notifications are now the registered feature `customer_stock_notifications`, experimental
  and off, so the pin covers them. Their new `Telemetry.php` only adds data to `woocommerce_tracker_data`.
- Push notifications moved their gate into `DriverAvailabilityService`, but it still needs a Jetpack blog
  connection, which we sever. The new status REST route is read-only and authenticated.
- `WC_Helper` gained WooCommerce.com rate-limit backoff and subscription auto-update management. That is
  licence and update functionality, so it is out of scope.

Verified against a pristine 11.2.0 extraction in the `patch -p1 --directory=woocommerce` shape `wpatch` uses:
zero rejects, round-trip byte-identical to the built tree, `php -l` clean on all 23 PHP files and
`node --check` clean on the JS file. Both `WCAdminAssets.php` inline scripts keep their leading `;`. Not yet
validated on a live site.

---

## 11.1.2 — 2026-09-22

Bump-only. 11.1.2 is a second security point release, four days after 11.1.1. The 11.1.1 patch applied
cleanly against it with no offset or fuzz. Every changed line is byte-identical to 11.1.1 apart from the
`PATCHED` badge, bumped to `2026-09-22`. The file count stays at 24.

**What 11.1.2 changes.** Two fixes, neither in a file we patch. Order review submissions
(`src/Internal/OrderReviews/SubmissionHandler.php`) now go through `wp_new_comment()` and
`wp_check_comment_data()` instead of a raw `wp_insert_comment()`, so they get core's kses, disallowed-keys,
moderation and spam filtering. The v1 product reviews REST controller does the same via
`wp_filter_comment()` (#68961). Separately, `wc_render_product_image_template_for_image_ids()` gains a
re-entrancy guard against recursive variation gallery renders (#68965). That function only runs on the
variation gallery swap path, which our `VariationGallery/Package.php` hunks keep switched off, so the fix
has nothing to interact with.

**Analysis: no new phone-home targets.** No compiled asset changed. Full-tree counts are identical
between clean 11.1.1 and clean 11.1.2: `wp_(safe_)remote_*` 227, `WC_Tracks::record_event` 59.
`FeaturesController.php` did not change. No watchlist anchor file changed.

Verified against a pristine 11.1.2 extraction in the exact `patch -p1 --directory=woocommerce` shape
`wpatch` uses: zero rejects, fuzz or offset; round-trip byte-identical to the built tree; `php -l` clean
on all 23 PHP files and `node --check` clean on the JS file. Both `WCAdminAssets.php` inline scripts keep
their leading `;`. Not yet validated on a live site.

---

## 11.1.1 — 2026-09-18

Bump-only. 11.1.1 is a security point release shipped fifteen days after 11.1.0. The 11.1.0 patch (the
2026-09-04 revision) applied cleanly against it, with a single −14 line offset in
`src/Admin/API/Options.php`, and the per-version patch was regenerated so it applies with no offset on a
fresh extraction. Every changed line is byte-identical to the 11.1.0 revision apart from the `PATCHED`
badge, bumped to `2026-09-18`. The file count stays at 24.

**This carries the 2026-09-04 revision forward.** Any store still on the original 11.1.0 build picks up the
WooPayments incentives block and the `PHP_INT_MAX` badge priority with this upgrade.

**What 11.1.1 changes.** Twelve PHP/text files outside the compiled blocks assets, all hardening: REST API
key authentication now trusts a `rest_route` query parameter only once `wp_is_rest_endpoint()` confirms
genuine REST dispatch (#68827); the session handler drops its legacy `wp_fast_hash()` cookie fallback;
the mobile-app QR login endpoints require a real `logged_in` cookie plus a `wp_rest` nonce; and the
deprecated legacy Options API refuses all non-allowlisted updates and drops `blogname`, `date_format`,
`time_format` and the theme options from its read allowlist (#68862). The remaining change is a Mini Cart
stylesheet fix (#68790).

**Our `Options.php` hunk is unaffected.** Upstream's edits are to `get_default_option_permissions()` and the
allowlist above our target; `woocommerce_remote_variant_assignment` is still allowlisted and still
blanked before it reaches the client.

**Analysis — no new phone-home targets.** None of the changed files adds an outbound call, a Tracks event
or an Automattic endpoint. Full-tree counts are identical between clean 11.1.0 and clean 11.1.1:
`wp_(safe_)remote_*` 227 occurrences (a wider regex than the 185 quoted under 11.1.0, measured the same
way on both trees), `WC_Tracks::record_event` 59, and four features carrying `deprecated_since`. Neither
admin bundle, `FeaturesController.php`, `ComparisonOperation.php`, `class-wc-payment-gateways.php`,
`VariationGallery/Package.php` nor the address-autocomplete JS changed, so every drift watchlist anchor is
at its 11.1.0 baseline; the bundle anchors were re-counted to confirm.

Verified against a pristine 11.1.1 extraction in the exact `patch -p1 --directory=woocommerce` shape
`wpatch` uses: zero rejects, fuzz or offset; round-trip byte-identical to the built tree; `php -l` clean
on all 23 PHP files and `node --check` clean on the JS file. Both `WCAdminAssets.php` inline scripts keep
their leading `;`. Not yet validated on a live site.

---

## 11.1.0 — 2026-09-03

### Revision 2026-09-04 — badge priority, and the WooPayments incentives API call

Two changes to the shipped 11.1.0 patch. The badge date moves to `2026-09-04` so a site carrying the
revision is distinguishable from one carrying the original build. File count goes 23 → 24.

**New target — the WooPayments incentives API call (`src/Internal/Admin/Suggestions/Incentives/Incentive.php`). Tier 1.**
Caught on a live admin dashboard, which fired:

```
https://public-api.wordpress.com/wpcom/v2/wcpay/incentives?country=GB&locale=en_GB&active_for=109986860&has_orders=1&has_payments=1
```

That is the store's country, locale, **age in seconds since wc-admin was installed**, whether it has
orders, and whether it has enabled payment gateways — handed to Automattic in a query string, with the
site URL in the `User-Agent` header on top. It is fired from `admin_menu`, so it is on the path of
**every admin page load**, not just the Payments screens: `PaymentsController::add_menu()` calls
`store_has_providers_with_incentive()` to decide whether to hang a notice badge off the Payments menu
item, and that walks the whole provider list down to `WooPayments::get_incentives()`.

The cut goes in `Incentive::get_all()`, the abstract base method, which is the single choke point:
`get_by_id()`, `get_by_promo_id()` and `PaymentsExtensionSuggestionIncentives::get_incentives()` all
call it, and the concrete `get_incentives()` fetcher that does the `wp_remote_get()` has no other
caller in the tree. Early-returning an empty array there is the ordinary "no incentive available"
path that every caller already handles, so nothing needs a second hunk: the Payments menu badge stops
rendering, the `_incentive` key stops being attached to suggestions, and `WcPayWelcomePage::has_incentive()`
goes false so the WooPayments welcome page stops appearing. No CSS, no stub route, no fatal risk.

**Why the existing `PaymentsProviders::get_extension_suggestions()` early-return did not already cover it.**
That hunk kills the *suggestions list*. This call arrives by a different route —
`enhance_payment_gateway_details()` → `get_extension_suggestion_by_plugin_slug()` →
`PaymentsExtensionSuggestions::get_by_plugin_slug()` → `get_country_extensions()` →
`get_extension_incentive()` — which enhances the *already-installed* gateways rather than suggesting new
ones, and never passes through the early-returned method. Worth remembering: severing a list-builder
does not sever the per-item enhancers that hang off the same subsystem.

**`plugin_row_meta` badge filter now registers at `PHP_INT_MAX` instead of `10` (`woocommerce.php`).**
At priority 10 the badge sits mid-chain and anything registering later that rebuilds or truncates
`$links` drops it, which makes the patch look unapplied on the Plugins screen. Running last means the
badge is added after every other contributor has had its turn.

**Reproducing it.** The call is masked in normal use by two caches — a per-request memo and the
`woocommerce_admin_pes_incentive_woopayments_cache` transient — so a page reload usually shows
nothing. `wp cache flush` followed by an admin page load fires it reliably, which is how the fix was
confirmed. Note also the hour-long `woocommerce_admin_settings_payments_has_providers_with_incentive`
transient: a site holding a stale `yes` keeps rendering the Payments menu badge after the patch lands,
with no outbound call behind it. It expires on its own — don't read it as the patch having missed.

**On what actually leaks.** The `User-Agent` on this request is *not* the browser's. It is set
server-side by `WooPayments::get_incentives()` to `'WooCommerce/' . WC()->version . '; ' . get_bloginfo( 'url' )`
— so it carries the **site URL and WooCommerce version**, not a browser fingerprint. Still a leak, and
still one the store never consented to, but it is a `wp_remote_get()` from PHP: the visiting browser is
not party to it and no client IP reaches Automattic. Worth being precise about, because it changes who
is exposed — the store, not the person looking at the dashboard.

Both changes verified against a pristine 11.1.0 extraction: zero rejects, zero fuzz, zero offset, no
`.orig`/`.rej` left behind, and `php -l` clean on both touched files. Then deployed via `wpatch` and
**confirmed live on `devx.headwall.tech` on 2026-09-04**: with the object cache flushed and the admin
page reloaded — the sequence that reliably fires the call on an unpatched store — no request to
`public-api.wordpress.com/wpcom/v2/wcpay/incentives` is made, and the admin pages render normally.


Not bump-only. The file count stays at **23**, but that hides a swap: the 11.0.0 variation gallery canary hunk is retired and replaced by two different hunks in the same file, and two new targets are added.

Analysed on 2026-09-01 against `11.1.0-rc.1` and re-verified against the final build on release day. WooCommerce shipped an `rc.2` on 2026-09-03 at 09:03 UTC and tagged the final some four hours later, so the "RC is byte-identical to final" precedent from 11.0.0 was **not** assumed this time. Diffing clean rc.1 against clean 11.1.0 finds 22 changed files out of 5862, and exactly two of them are files we patch: `woocommerce.php` and `includes/class-woocommerce.php`, both **version string only**. The candidate patch built against rc.1 therefore applied to the final tree with zero rejects, zero offsets and zero fuzz. The wp.org and GitHub builds of 11.1.0 were compared and are byte-identical across all 5862 files, so there is one source of truth regardless of which the fleet pulls from.

**The variation gallery graduated to 100%, and our canary hunk went dead (`src/Internal/VariationGallery/Package.php`). Tier 1.** 11.1.0 turns `Package::is_enabled()` into a hardcoded `return true`, deletes the `is_enabled()` guard from `init()`, deprecates `is_in_canary_cohort()` into a proxy that just calls `is_enabled()`, and sets the feature definition to `enabled_by_default => true`, `is_experimental => false`, `disable_ui => true`, `deprecated_since => '11.1.0'`, `deprecated_value => true`. Between them there is **no option, filter or Settings toggle left that can hold it back**: `FeaturesController::feature_is_enabled()` returns `deprecated_value` before it ever reads the option, and nothing calls `is_enabled()` any more. The drift watchlist is what caught it — the `is_in_canary_cohort` count dropped from 2 to 1, which is exactly the "hunk still fits but no longer does anything" failure the watchlist exists to detect.

Held back by explicit decision, preserving merchant opt-in, with two hunks. `is_enabled()` is rewritten to `return 'yes' === get_option( self::ENABLE_OPTION_NAME, '' )`, restoring the 10.9.x/11.0.x contract where an explicit `yes` opts in and anything else stays off. The `if ( ! self::is_enabled() ) { return; }` guard is restored at the top of `init()` — **without that second hunk the first one achieves nothing operationally**, because the admin hooks still register and `maybe_schedule_migration()` still queues the Additional Variation Images data migration regardless of whether the feature is on. The old `is_in_canary_cohort()` early-return hunk is retired: the method is now a deprecated proxy that nothing consults.

This is a one-release reprieve, not a permanent fork. **11.1.0 is the last release that holds the variation gallery back** — the hunks retire at 11.2, the gallery UI switches on across the fleet at that upgrade, and the AVI migration queues then. The feature is local first-party functionality with no phone-home; upstream has shipped it at 100%; permanently diverging from core product UI is not what this patch set is for. Holding it for one cycle gives clients warning.

**New target — `LegacySelect2UsageTracker` (`includes/class-woocommerce.php`). Tier 1.** New in 11.1.0 at `src/Internal/LegacyAssets/LegacySelect2UsageTracker.php`, registered from `WooCommerce::init()`. It fingerprints which plugins on the store still enqueue the legacy `select2` / `wc-select2` script handles — the handles, their dependents, and the **plugin-relative path of every dependent script** — and ships that as a `legacy_select2_usage_detected` event, transient-throttled to weekly per distinct payload. That is an inventory of the store's installed plugins, which is precisely the kind of fingerprinting this patch set exists to stop. The admin path is gated on `WC_Site_Tracking::is_tracking_enabled()`, which we already sever, but **the frontend path hooks `wp_print_footer_scripts` unconditionally** and routes through `WC_Analytics_Tracking::add_event_to_queue()` — the separate `woocommerce-analytics` plugin — so it sits outside our master switch. Commenting out the `->register()` call kills both paths at once, in a file we already patch, for one line. This is the `+1` behind `WC_Tracks::record_event` going from 58 to 59 between 11.0.1 and 11.1.0.

**New target — pin the shipped `off` default of every feature that currently ships off (`includes/class-woocommerce.php`). Tier 1.** Raised across the 11.0.0 and 11.0.1 cycles and built here. The block sits in `WooCommerce::init()` immediately after the `woocommerce_remote_variant_assignment` force — placement matters, because `init()` opens by calling `register_additional_features()`, so the feature definitions are fully populated by the time it runs. It iterates `FeaturesController::get_features( true, false )` and, for each feature that is not already `enabled_by_default` and is not `deprecated_since`, reads the option with a `'__wpatcher_absent__'` sentinel default and writes `'no'` **only when the option is genuinely absent**.

This is write-once materialisation of the current default, **not a force**: a merchant who later enables something keeps it enabled. The point is narrow — features graduate over time, and a release that flips an `enabled_by_default` from `false` to `true` would otherwise switch that feature on for every store that had never touched the toggle. Materialising the default now means the option exists, so the new default is never consulted. 23 options are pinned as of 11.1.0. Option names come from the public `FeaturesController::feature_enable_option_name()` rather than being built by hand, because several features carry an `option_key` override (`analytics`, both HPOS options, `wc-visual-attribute`, `cart_save_for_later`, `product_wishlist`, `ProductMediaGallery`, `BlockEditorUnifiedAssets`) and guessing `woocommerce_feature_<slug>_enabled` would write orphan options that nothing reads. The sentinel matters for the same reason a falsy test would not do: `absent` has to be distinguishable from an explicit `no`, or the option gets rewritten on every load. There is upstream precedent for the shape — `wc_update_1050_enable_autoload_options()` materialises four feature options with the same absent-check-then-write pattern.

**The caveat, learned the same day it was built:** this defends against an `enabled_by_default` flip and nothing else. It **cannot** hold back a feature that upstream hardcodes on and marks deprecated, because `feature_is_enabled()` short-circuits on `deprecated_value` before it reads the option at all. That is exactly what 11.1.0 did to the variation gallery, and why that one needed its own hunk. When a feature you care about comes on anyway, check *which* mechanism turned it on before assuming the pin failed.

**One hunk re-rolled for cosmetic drift (`src/Internal/Admin/Settings/Payments.php`).** Upstream hoisted `if ( current_user_can( 'install_plugins' ) )` into a `$can_install_plugins` variable a few lines above our target, which shifted the context enough to reject. Our target line is untouched; the hunk was re-rolled by hand against the new context. `Payments.php` line 237 (`get_payment_extension_suggestions()`) remains deliberately unpatched — its callee `PaymentsProviders::get_extension_suggestions()` is already early-returned.

**Analysis — no other new phone-home targets.** Full-tree pattern counts (occurrences across all `*.php`) are flat between 11.0.1 and 11.1.0 apart from the Select2 tracker: `wp_remote_*` 185, `pixel.wp.com` 4, `tracking.woocommerce.com` 1, `public-api.wordpress.com` 12, `DataSourcePoller` 122, `stats.wp.com` 2, and `WC_Tracks::record_event` 58 → 59. That single increment is the Select2 tracker: comparing the files carrying `record_event` between the two releases, the only addition is `LegacySelect2UsageTracker.php`. The one other movement is a refactor, not new telemetry — the `local_pickup_save_changes` event moved out of `Blocks/Shipping/ShippingController.php` into a new `PickupLocationsRestController.php`, unchanged and still severed by the master switch. Counted again between clean rc.1 and clean final, every one of them is unchanged. Three net-new features all ship `enabled_by_default => false` and are therefore inert: `order_withdrawal` (a public `/my-account/withdraw-order/` page for EU withdrawal requests — not experimental, so it is UI-visible in Settings → Advanced → Features), `product_media_gallery` (gallery videos) and `BlockEditorUnifiedAssets`. `src/Internal/VariationGallery/Telemetry.php` is **not** new — it was present in 11.0.1 — and is inert regardless, since it only filters `woocommerce_tracker_data` and the tracker send is already severed.

The rc.1 → final changes are all local hardening with no outbound calls: GraphQL query complexity and depth rules, a new `OrderLineMetaValidator`, REST authentication and order-controller fixes, and a type-safety fix in `WooPaymentsService::get_nox_profile()`. `src/Admin/Features/Features.php` gained a private `is_analytics_enabled()` that reads the analytics option directly instead of going through `FeaturesController`; it does not interact with the feature pin, because `analytics` is `enabled_by_default => true` and the pin skips it.

**Drift watchlist — all anchors at baseline against clean 11.1.0**, despite the admin bundle having been rebuilt between 11.0.1 and this release: marketplace banner 3 (plus 9 CSS), footer 4 (plus 7 CSS), `wc_featuredBannerDismissed` 2, `isJetpackConnected` 3, `woocommerce_remote_variant_assignment` 1 app + 1 embed, `order_attribution_install_banner_dismissed` 2 + 2, `createStatsdURL` 2, `case 'range'` still bounded at both ends, `record_gateway_event()` present and unchanged. The only movement is `is_in_canary_cohort` 2 → 1, explained above.

**Two forced options are now dead weight, and neither has a working replacement.** Recorded here rather than silently carried:

- `woocommerce_feature_point_of_sale_enabled` — `point_of_sale` has been `deprecated_since => '11.0.0'` with `deprecated_value => true` since 11.0.0, so `feature_is_enabled()` returns `true` without ever reading the option. Our forced `'no'` has done nothing since then. There is no option, filter or hook that can turn it off. In practice this costs nothing: no PHP in the tree gates behaviour on the flag — the only references outside `FeaturesController` are the one-time update function that writes it and its registration — and the feature description is explicit that it enables POS "in the WooCommerce mobile apps".
- `woocommerce_feature_reactify-classic-payments-settings_enabled` — the slug no longer exists in `FeaturesController::get_feature_definitions()` at all. The only surviving reference anywhere in the tree is `wc_update_985_enable_new_payments_settings_page_feature()`, which writes it to `'yes'`; nothing reads it. The reactified payments settings UI is no longer gated on it.

Both are left in the `$options_to_no` list for now. The loop is guarded — it writes only when the current value is truthy — so a dead entry costs one autoloaded `get_option()` per request and no DB write. Retiring them is a separate decision, not something to fold into a release patch.

**Verification.** Candidate applied to a pristine final 11.1.0 extraction with zero rejects, zero fuzz and zero offset; `php -l` clean across all 22 patched PHP files and `node --check` clean on the one patched JS file; round-trip verified, meaning the patch re-applied to a clean tree reproduces the built tree byte for byte. Both `WCAdminAssets.php` inline scripts still carry the load-bearing leading `;`. The `PATCHED` badge is bumped to `2026-09-03`.

---

## 11.0.1 — 2026-08-11

**Revised 2026-08-11** to add one new target (below). The WooCommerce-source analysis in the following paragraphs is unchanged, as is the "bump-only" description of how the patch was derived from 11.0.0. The file count goes from 22 to 23.

**New target — the order attribution install banner, and a self-inflicted cohort bug (`src/Admin/API/Options.php`).** Analytics → Overview was showing a card headed "Discover what drives your sales" with **Try it now** and **Dismiss** buttons (`.woocommerce-order-attribution-install-banner`). It is an upsell for the `woocommerce-analytics` plugin: clicking through installs and activates it, and the banner fires `order_attribution_install_banner_viewed`, `_clicked` and `_dismissed` Tracks events.

**The 11.0.0 patch is what put the store in the bucket that shows it.** The banner is gated client-side on `woocommerce_remote_variant_assignment`, the same 1–120 rollout bucket that patch forces to `0`. Every server-side `range` rule is bounded at both ends (`>= min && <= max`), so `0` correctly matches nothing. The wc-admin client is not so careful: the banner's check is `parseInt( value ) <= threshold`, upper bound only, and the threshold defaults to 12. So `0` passes, and the banner appears on a store that would have seen it only 10% of the time unpatched. Forcing the bucket to `0` is still right for the PHP side, and the two other client-side surfaces we suppress are unaffected, but the general hazard is worth recording: **a sentinel chosen to sit below every server-side range will pass any client-side check that only tests an upper bound.**

Fixed by blanking the option in the wc-admin options REST response, in `Options::get_options()`. `false` reaches the client as `NaN` through `parseInt()`, which fails an upper-bound test and a lower-bound one alike, so no present or future client-side cohort check can match. That is strictly better than swapping `0` for a large sentinel, which would only move the problem to the other bound. This is the only client-side consumer of the option in either admin bundle (`app` and `embed`), nothing in the browser has a legitimate use for a server-side rollout bucket, and the stored value is untouched, so `Package::is_in_canary_cohort()` and the Remote Spec Engine rules still see `0`.

Blanking it inside the loop rather than dropping it from the `$legacy_whitelisted_options` allowlist above is deliberate. `get_item_permissions_check()` rejects the **whole** request if any single requested option is not permitted, so removing it there would 403 every batch that asks for it alongside options the client does need. Note also that `woocommerce_remote_variant_assignment` is not in any `woocommerce_admin_preload_options` list, so the REST controller is the only path by which the client can obtain it. Patching the compiled bundle was rejected for the usual reason: `assets/client/admin/app/index.js` is minified onto a single 248 KB line, so the hunk would embed that line twice.

Verified with a dry-run against a pristine 11.0.1 extraction: zero rejects, zero fuzz, zero offset, and `php -l` clean. Then deployed via `wpatch` and **confirmed on `devx.headwall.tech`**: the banner is gone from Analytics → Overview. That validates the full 23-file patch on a live site, not just this hunk.

Bump-only. 11.0.1 is a security and maintenance point release shipped six days after 11.0.0. The 11.0.0 patch applied cleanly against it with zero rejects, and the per-version patch was regenerated so it applies with no offset on a fresh extraction. All 185 changed lines are byte-identical to the 11.0.0 patch apart from the `PATCHED` badge, which is bumped to `2026-08-11`. The file count stays at 22.

**Only two patched files were touched upstream, and neither collides.** `woocommerce.php` changed the version string only, well clear of the badge block appended at the end. `includes/class-woocommerce.php` took three changes: the version string, a new `OrderLogsCleanupHelper` container registration, and the fix behind "Fixed admin settings initialization" ([#67532](https://github.com/woocommerce/woocommerce/pull/67532)) — `register_wp_admin_settings()` is now hooked to `admin_init` as well as `rest_api_init`, with a re-entrancy guard inside the method. That landed a few lines below our `WC_Site_Tracking` hunk and shifted our five hunks by 1 to 13 lines, but no hunk overlaps it. Both files were re-checked after applying: the upstream additions and our changes are all present in the patched tree.

**Analysis — no new phone-home targets.** Full-tree pattern counts are identical between clean 11.0.0 and clean 11.0.1: `wp_remote_*` (47 files), `pixel.wp.com` (3), `tracking.woocommerce.com` (1), `public-api.wordpress.com` (10), `WC_Tracks::` (22), `DataSourcePoller` (20). None of the changed files adds an outbound call, a Tracks event, or an Automattic endpoint. The changelog is mostly hardening: authorization checks on the Marketplace subscription activate endpoint and the review-order shortcode, Store API cart-token resolution, session cookie hashing, and Analytics argument validation. The marketplace fix is in `includes/admin/helper/class-wc-helper-subscriptions-api.php`, which we do not patch; `class-wc-helper.php`, which we do, is unchanged from 11.0.0.

**Noted, not actioned — per-order place-order debug logging.** `wc_log_order_step()` (`includes/wc-order-step-logger-functions.php`) writes a DEBUG log entry with a `debug_backtrace()` for each checkout step, stamps `_debug_log_source` meta on the order, and on a clean run schedules the file for deletion. It has been there since 9.9.0, and it is on by default: the logging `level_threshold` default is `none`, which `WC_Log_Levels::get_level_severity()` maps to severity `0`, so `should_handle()` passes every level including DEBUG. 11.0.1 adds a supported off switch, `woocommerce_order_step_logging_enabled` (default `true`), and bounds the cleanup so the daily job reschedules until the backlog drains instead of stopping at 100 files ([#67410](https://github.com/woocommerce/woocommerce/pull/67410)). This is local disk churn on the checkout critical path, not telemetry, so it sits outside what this patch set targets and is left alone. Worth revisiting as a one-line `add_filter( 'woocommerce_order_step_logging_enabled', '__return_false' )` if log volume becomes a problem on a busy store.

Verified with a dry-run against a pristine 11.0.1 extraction: zero rejects, zero fuzz, zero offset, and `php -l` clean across all 21 patched PHP files. Both inline-script blocks in `WCAdminAssets.php` still carry the load-bearing leading `;`. Not yet validated on a live site.

---

## 11.0.0 — 2026-08-04

**Revised 2026-08-10** to add one new target (below). The WooCommerce-source analysis in the following paragraphs is unchanged.

**New target — Marketplace upsell surfaces (`src/Internal/Admin/WCAdminAssets.php`).** The Extensions screen (`admin.php?page=wc-admin&path=/extensions`) carries the same woocommerce.com advert twice. At the top, a four-slide rotating carousel (`.woocommerce-marketplace__banner`): "30-day money-back guarantee", "Get help when you need it", "Products you can trust", "Support the ecosystem". At the bottom, a footer (`.woocommerce-marketplace__footer`) headed "Hundreds of vetted products and services. Unlimited potential." repeating those four with longer blurbs. The first three link out to woocommerce.com in both places, firing `marketplace_banner_link_click` / `marketplace_footer_link_click` Tracks events; dismissing the carousel fires `marketplace_features_banner_dismissed`.

Confirmed pure upsell, not an admin notification surface. Both are hardcoded in the compiled `assets/client/admin/app/index.js` bundle — the carousel as a `const` array of static titles plus inline base64 SVG icons, the footer as a static component in the same webpack module — with no `apiFetch`, no remote spec, no `DataSourcePoller`, no PHP hook and no filter feeding either (`grep` for `featuredBanner` / `marketplace_features_banner` across all PHP returns nothing). The carousel renders only when the route path contains `/extensions`, and both sit outside the notices/store-alerts subtree, so there is no code path by which a store notice or admin alert could ever appear in them.

There is nothing to unhook server-side — both live entirely in the app bundle, which is minified onto a single 248 KB line and so is not practically patchable as a diff. Suppressed on the client instead: an inline style on `WC_ADMIN_APP` hides both classes, and an inline script (`before`) additionally seeds `localStorage.wc_featuredBannerDismissed = 'true'` — the carousel's own dismissal flag — so it returns `null` and emits no DOM at all, the CSS merely covering the flash before that effect runs. Equivalent to the merchant having clicked the built-in X, minus the Tracks event. Each class has exactly one use in the bundle and one rule block in the stylesheet, so the CSS cannot catch anything else. Note the flag persists in the browser: if the patch is later removed, clear the `wc_featuredBannerDismissed` localStorage key to bring the carousel back. The `PATCHED` badge is bumped to `2026-08-10`. Re-verified with a dry-run and a real apply against a fresh 11.0.0 extraction: zero rejects, zero fuzz, `php -l` clean, and confirmed on a live 11.0.0 dev site.

**Both inline snippets open with a leading `;`, and it is load-bearing.** WordPress concatenates every `before` (and every `after`) inline script for a handle with newlines, and `src/Admin/Features/Features.php:275` emits `'window.wcAdminFeatures = ' . wp_json_encode( … )` with **no trailing semicolon**. Automatic semicolon insertion does not break that statement: `{…}` followed by a newline and `(` parses as a call expression with the object literal as the callee. The first revision of this patch omitted the `;` and took the whole Extensions screen down with `Uncaught TypeError: ({'activity-panels':true, …}) is not a function` — `window.wcAdminFeatures` never got assigned, so wc-admin died on first property access and rendered "Oops, something went wrong". Fixed the same day. The same guard was added to the 10.9.4 Jetpack `apiFetch` interceptor, which shares the failure mode but had not been hit because nothing else registers an `after` script on `wp-api-fetch`. Do not strip either semicolon.

Not bump-only, but close: **two hunks retired, two new ones added**, and no new phone-home targets in a major release that ships a lot of new code.

**Two hunks dropped — Automattic fixed this upstream (`src/Internal/Admin/Settings.php`, `src/Internal/Admin/Loader.php`).** Both files carried a single hunk commenting out `$preload_data_endpoints['jetpackStatus'] = '/jetpack/v4/connection'`. 11.0.0 removes that REST preload and replaces it with a direct in-process call to `REST_Connector::connection_status( false )`, citing the same performance problem we were patching around ([#41092](https://github.com/woocommerce/woocommerce/pull/41092)). The replacement reads local options only — no HTTP — so the target no longer exists and both files drop out of the patch (23 files → 21, before the additions below). The client-side interceptor added in 10.9.4 is **still required**: the wc-admin `isJetpackConnected` resolver is unchanged and still calls `apiFetch` for that path, building it from a `"/jetpack/v4"` constant rather than a literal, so the regex in `WCAdminAssets.php` still matches.

**New target — variation gallery canary rollout (`src/Internal/VariationGallery/Package.php`).** 11.0.0 changed the `variation_gallery` feature's `enabled_by_default` from a plain `false` to `Package::is_in_canary_cohort()`, which returns true for variant buckets 1–6 of 120 — so roughly **5% of stores silently switch their product gallery UI on upgrade, with no merchant action and no notice**. Patched with an early `return false` in `is_in_canary_cohort()`, which restores the 10.9.x default in three places at once: the `is_enabled()` fallback, the `FeaturesController` `enabled_by_default` value, and the telemetry cohort label. Deliberately patched there rather than in `is_enabled()` — an explicit `yes` on `wc_feature_woocommerce_additional_variation_images_enabled` still wins, so a merchant who opts in via Settings → Advanced → Features keeps the feature. `Package::init()` early-returns when disabled, so the Additional Variation Images DB migration never fires either.

**New target — `woocommerce_remote_variant_assignment` forced to `0`.** This option is the sticky random 1–120 bucket assigned by `add_woocommerce_remote_variant()` (hooked to `woocommerce_installed` **and** `woocommerce_updated`) that Remote Spec Engines test with a numeric `range` rule to roll things out to a percentage of stores. Despite the name nothing about the value is fetched remotely — it is a local `wp_rand( 1, 120 )`; what is remote is the spec that tests it. `0` sits below every range core defines, so the store matches no cohort: the gallery canary (1–6), the MailPoet/Klaviyo recommendation split (1–84 / 85–120) and the TikTok/Pinterest split (1–60 / 61–120) all stop matching. Note this is a slightly wider blast radius than the gallery fix alone — previously one of each recommendation pair would show, now neither does, which is consistent with what the rest of the patch set does to marketplace suggestions. Added as its own block rather than to the `$options_to_no` loop, whose `FILTER_VALIDATE_BOOLEAN` guard would read `"42"` as false and skip it. The guard writes when the option is **absent** as well as when it is non-zero: `add_woocommerce_remote_variant()` only rolls when `get_option()` returns `false`, so storing `'0'` pre-empts the roll permanently instead of letting every update re-roll it. The string comparison keeps it idempotent — no write on every page load.

**Analysis — no new phone-home targets.** 11.0.0 adds a lot of new code (`src/Internal/AbandonedCartRecovery`, `POS`, `CustomerEmailVerification`, `Tax`, `ShopperLists/Privacy`, `ProductFeed/Mapping`, `Caches`, `CLI/Migrator/Platforms/Webflow`). None contains a single `wp_remote_*`, Tracks call, or Automattic endpoint. Feature gating confirms the rest: abandoned cart recovery is `is_experimental => true` / `enabled_by_default => false`; Point of Sale was already enabled by default in 10.9.4 and 11.0.0 only hides its UI (`disable_ui => true`) and marks it `deprecated_since => 11.0.0`. Full-tree delta sweeps found no new `DataSourcePoller` classes, no new tracking-pixel domains, and no remote-logging changes. Only two files gained outbound HTTP, neither a target:
- `src/Internal/Admin/SiteHealth.php` — a loopback `wp_safe_remote_get` against the store's *own* uploads directory to check it is protected, transient-cached for a day. This is a **net win**: WooCommerce moved a batch of admin notices into Site Health tests (hence 14 deleted `html-notice-*.php` views and `includes/admin/class-wc-admin-notices.php` losing its outbound HTTP entirely), so the check moved off every admin page load onto the Site Health screen.
- `src/Internal/CLI/Migrator/Platforms/Webflow/WebflowClient.php` — WP-CLI migrator, fires only on explicit user command.

`src/Internal/Admin/TaxSettingsRecommendations.php` registers a new REST route but it is a local dismissal endpoint with no outbound call; left alone.

The load-bearing `record_gateway_event()` fatal-fix carried forward intact and was verified applied. The `PATCHED` badge is bumped to `2026-08-04`. Patch verified with a dry-run **and** a real apply against a fresh 11.0.0 extraction: zero rejects, and `php -l` clean across all 21 patched PHP files.

---

## 10.9.4 — 2026-07-15

**Revised 2026-07-15** to add one new target (below). The original 2026-07-08 patch was bump-only; the WooCommerce-source analysis in the following paragraphs is unchanged.

**New target — client-side Jetpack connection interceptor (`src/Internal/Admin/WCAdminAssets.php`).** Because our patch disables Jetpack connection init (`init_jetpack_connection_config` commented out), the `jetpack/v4/connection` REST route is never registered. But the wc-admin `isJetpackConnected` resolver calls `apiFetch( '/jetpack/v4/connection' )` **unconditionally on every wc-admin page load** (Analytics, etc.) — so that call returned a **404** on every visit: access-log noise, and a needless full WordPress/PHP boot to answer a request whose route we deliberately removed. Note this is a *local* endpoint (`/wp-json/…` is served by the site itself); it is not a phone-home to Jetpack/wp.com.

The fix adds an `@wordpress/api-fetch` middleware (via `wp_add_inline_script( 'wp-api-fetch', … )` in `enqueue_assets()`) that short-circuits **only** the exact `/jetpack/v4/connection` path to a static "not connected" object matching core's `REST_Connector::connection_status()` shape; every other path falls through to `next()` unchanged. The request never leaves the browser — no network round-trip, no PHP, no 404. A stub REST route was considered and rejected: any `/wp-json/` route still boots the full WP stack before the handler runs, so killing the request client-side is strictly better on every axis. Verified on a live 10.9.4 install — the `jetpack/v4/connection` hit count in the access log stays flat across repeated Analytics reloads (no new requests logged). The `PATCHED` badge is bumped to `2026-07-15`.

---

Bump-only (WooCommerce source). Automattic's changelog lists a single fix (VAT-exempt not applied during block checkout for logged-in users, [#66342](https://github.com/woocommerce/woocommerce/pull/66342)). The 10.9.3 patch applied cleanly against 10.9.4 with zero rejects and zero fuzz/offset; the per-version patch was regenerated so it applies with no offset on a fresh extraction. The load-bearing `record_gateway_event()` fatal-fix carried forward intact — `includes/class-wc-payment-gateways.php` is unchanged from 10.9.3, so its line numbers are identical.

A full clean-tree diff (10.9.3 → 10.9.4) confirmed the change is confined to non-target code: only two source files carry real changes — `includes/class-wc-customer.php` (the VAT fix — removes the `save()` no-op-change guard added in 10.9.0) and `includes/class-woocommerce.php` (version string only, not inside any hunk). The remaining diffs are the version bump (`woocommerce.php`), regenerated i18n `.pot`, and Composer/Jetpack autoload maps. No new outbound-HTTP, tracking, or telemetry targets. No review action needed beyond the bump.

## 10.9.3 — 2026-07-04

Bump-only release. Automattic skipped 10.9.2 as a public build (its only trace is a `10.9.2` DB migration entry). The 10.9.1 patch applied cleanly against 10.9.3 with zero rejects and zero fuzz; the per-version patch was regenerated so it applies with no offset on a fresh extraction. The load-bearing `record_gateway_event()` fatal-fix carried forward intact — `includes/class-wc-payment-gateways.php` is unchanged from 10.9.1, so its line numbers are identical.

Review of the 10.9.1 → 10.9.3 changes found no new patch targets active on a default install. The full-tree phone-home pattern counts (`wp_remote_*`, `pixel.wp.com`, `tracking.woocommerce.com`) are identical between the two versions. The meaningful diffs:
- `src/Internal/PushNotifications/PushNotifications.php` + `FeaturesController.php` — the `push_notifications` feature flag was deprecated in 10.9.2 and the feature is now "always enabled" (no longer gated by the experimental flag). **Still not a target:** `should_be_enabled()` now gates purely on `JetpackConnectionManager->is_connected()`, and our patch already severs Jetpack connection init (`init_jetpack_connection_config` commented out, `Users_Connection_Admin` disabled), so the dispatcher stays inert. A new `woocommerce_enhanced_push_notifications_disabled` filter also lets a store force it off. The `wc_update_10902_remove_deprecated_push_notifications_option()` migration just deletes the now-unused option.
- `src/Admin/API/Settings.php` (new file) — a deliberate 30-line no-op compatibility stub (`register_routes()` is empty); it exists only so a stale in-memory 10.8 controller list doesn't fatal on the deleted class during an update. Registers nothing.
- `src/Internal/Admin/Settings.php` — defensive `try/catch` + `class_exists` guard around `SettingsUIRequestContext::get_current()`; does not touch our `jetpackStatus` preload hunk.
- Remaining diffs (`class-wc-settings-page.php`, `class-wc-settings-payment-gateways.php`, `class-wc-email.php`, `WCAdminAssets.php`, `SettingsUIRequestContext.php`, version string, `.pot`/composer autoloads) carry no phone-home behaviour.

---

## 10.9.1 — 2026-06-24

Bump-only release. The 10.8.1 patch applied cleanly against both 10.9.0 and 10.9.1 with no rejects (line offsets only). Per-version patches were regenerated so each applies with zero fuzz/offset on a fresh extraction. The load-bearing `record_gateway_event()` fatal-fix carried forward intact.

Automattic shipped 10.9.0 and 10.9.1 back-to-back on the same day; **10.9.1 is functionally identical to 10.9.0** — the only source change is the version string (`10.9.0` → `10.9.1`) plus a no-op docblock move on the `ProductFeed` `get_entry_count()` interface method. There is effectively one release to review here, not two.

Review of the 10.8.1 → 10.9.x changes found no new patch targets active on a default install. The minor introduced several large new subsystems, but each is gated behind an experimental feature flag that defaults to off (`enabled_by_default => false`, `is_experimental => true`):
- `src/Api/` + `src/Internal/Api/` — code-first GraphQL API, gated by `dual_code_graphql_api`.
- `mcp_integration` (WooCommerce MCP) and `agentic_checkout` (Agentic Checkout API for AI agents, e.g. ChatGPT) — both off by default.
- `src/Internal/ShopperLists/` + StoreApi `ShopperList*` routes — wishlist feature gated by `product_wishlist`; `cart_save_for_later` similarly off.
- `rest_api_caching` — off by default.
- Expanded `src/Internal/PushNotifications/` (StockNotification, NotificationPreferences) — the WPCOM dispatcher only fires through an active Jetpack connection and registered mobile push tokens; our patch already disables Jetpack connection init.

Other apparent targets reviewed and cleared:
- `src/Internal/StockNotifications/Utilities/UtmHelper.php` — appends `utm_source`/`utm_medium` to the merchant's *own* back-in-stock notification email links (first-party order attribution), not a phone-home.
- `src/Internal/Admin/WCPayPromotion/WCPayPromotionDataSourcePoller.php` — pre-existing (not new in 10.9); already neutralised transitively because it short-circuits to local `DefaultPromotions` when `woocommerce_show_marketplace_suggestions` is `no`, which our options-enforcement block forces.

A patch for 10.9.0 (`patches/woocommerce-10.9.0.patch`) is also published for sites pinned to that build.

---

## 10.8.1 — 2026-06-24

Added one hunk: an early return in `record_gateway_event()`
(`includes/class-wc-payment-gateways.php`). This method, added around WC 10.7, sends a Tracks
telemetry event on every payment-gateway enable/disable and builds it with
`WC()->countries->get_base_country()`. `WC()->countries` is `null` until `WooCommerce::init()` runs
(WP `init` priority 0), so any plugin that writes a payment-gateway option *before* that point hits a
fatal `Call to a member function get_base_country() on null`. Observed in the wild on a 10.8.1 site
where WooCommerce PayPal Payments dispatches its settings migration on `init` priority -1
(example.com). The method's only terminal effect is `wc_admin_record_tracks_event()`, so the
early return both removes the phone-home (on-brand for this repo) and eliminates the crash for any
plugin that triggers it. PPCP is merely the trigger; the null-deref is WooCommerce's defect, which is
why the fix lives here rather than in PPCP.

### 10.8.1 — 2026-05-28 (initial)

Bump-only release. The 10.8.0 patch applied cleanly against 10.8.1 with no rejects.

10.8.1 is a hotfix: the only meaningful source change versus 10.8.0 is a defensive `require_once` in `includes/admin/settings/class-wc-settings-general.php` that pre-loads `src/Enums/DefaultCustomerAddress.php` to avoid a "Class not found" fatal during a same-request in-place upgrade ([woocommerce#54657](https://github.com/woocommerce/woocommerce/issues/54657)). It introduces no tracking or outbound HTTP and is not a patch target. Remaining diffs are version-string bumps (`woocommerce.php`, `class-woocommerce.php`) and translation/composer-metadata churn. No new packages or classes.

---

## 10.8.0 — 2026-05-26

Patch carried forward from 10.7.0 with line-number adjustments. The 10.7.0 patch applied cleanly against 10.8.0 with no rejects.

Review of 10.8.0 changes found no new patch targets active on a default install. Several large new subsystems were added but all are gated behind experimental feature flags that default to off:
- `src/Internal/PushNotifications/` — new WPCOM push dispatcher gated by the `push_notifications` feature flag (off by default) and an active Jetpack connection (already disabled by our patch).
- `src/Internal/Api/` + `src/Api/` — new GraphQL API gated by the `dual_code_graphql_api` feature flag (off by default).
- `src/Internal/OrderReviews/` + `includes/emails/class-wc-email-customer-review-request.php` — new customer review request feature gated by the `customer_review_request` feature flag (off by default). Local-only; no outbound HTTP.
- `src/Internal/EmailEditor/WCTransactionalEmails/` — local template housekeeping; no outbound HTTP.

`class-wc-tracker.php`, `class-wc-helper.php`, `class-wc-tracks-client.php`, `class-wc-site-tracking.php`, and the `a8c-address-autocomplete-service.js` frontend file are byte-identical to 10.7.0.

---

## 10.7.0 — 2026-04-14

Patch carried forward from 10.6.2 with minor line-number adjustments in `includes/class-woocommerce.php`.

Review of 10.7.0 changes found no new patch targets:
- New `src/Internal/PushNotifications/Dispatchers/WpcomNotificationDispatcher` (Woo Mobile app push via WPCOM) is gated on an active Jetpack connection, which our patch already disables — the feature is inert on patched installs.
- `src/Admin/Features/Fulfillments` moved from `src/Internal/Fulfillments` but contains no outbound HTTP.
- No new `DataSourcePoller`, tracks, or `wccom-site` endpoints.

---

## 10.6.2 — 2026-03-31

Patch carried forward from 10.6.1 with line-number adjustments.

---

## 10.6.1 — 2026-03-30

**New patches (identified via Claude Code Opus analysis):**
- `Experimental_Abtest::request_assignment()` — early return with empty variations to block A/B test assignment calls to `public-api.wordpress.com`
- `ShippingPartnerSuggestionsDataSourcePoller::get_data_sources()` — early return `[]` to block shipping partner suggestion fetches from `woocommerce.com`
- `MarketingRecommendationsDataSourcePoller::get_data_sources()` — early return `[]` to block marketing tab recommendation fetches
- `MiscRecommendationsDataSourcePoller::get_data_sources()` — early return `[]` to block misc marketing recommendation fetches
- `RemoteInboxNotificationsDataSourcePoller::get_data_sources()` — early return `[]` to block promotional inbox notification fetches (daily cron)
- `a8c-address-autocomplete-service.js` `createStatsdURL()` — early return `''` to block frontend tracking pixel to `pixel.wp.com/boom.gif` on checkout
- Jetpack status preload removed from `Settings.php` and `Loader.php` — eliminates wasted internal REST call to unregistered `/jetpack/v4/connection` route

**Previous 10.6.1 patches (2026-03-19):**
- `WC_Tracks_Client::init()` — early return to prevent identity cookie hooks
- `WC_WCCOM_Site::load()` — early return to disable remote product installation REST endpoints
- `add_woocommerce_tracker_send_event_wrapper()` — early return to guard against cron-based tracker initialisation

**Existing patches carried forward:**
- `WC_Site_Tracking::is_tracking_enabled()` unconditional `false`
- Marketplace suggestions and payment provider recommendations disabled
- Jetpack connection config and `Users_Connection_Admin` disabled
- Marketplace updater and promotions includes commented out
- Options enforcement block (7 options forced to `no`)
- `wcTracks` JavaScript stub
- PATCHED badge in plugin list

---

## Project changes — 2026-03-30

- Added `scripts/prepare-analysis.sh` — automated download, extraction, version detection, and patch application for new WooCommerce releases
- Added `scripts/analyse-woocommerce.md` — 11-phase analysis runbook for Claude Code Opus to systematically identify new patch targets (outbound HTTP calls, cron tasks, JS tracking, AJAX handlers, option defaults, remote logging, REST endpoints)
- Added `docs/patch-targets.md` — research notes documenting all current patch targets, future candidates, and external domains contacted by unpatched WooCommerce
- Added `CLAUDE.md` for Claude Code context
- Added `.gitignore` for `work/` directory

---

## 10.6.0 — 2026-03-05

Patch carried forward from 10.5.3 with line-number adjustments.

---

## 10.5.x (10.5.0 – 10.5.3)

- Added patch for `WC_Tracks_Client` batched pixel requests (introduced in 10.5.0) — new `send_batched_pixels()` shutdown hook identified and neutered
- Added `PaymentsProviders::get_extension_suggestions()` early return
- Added `Payments.php` payment suggestions disable

---

## 10.4.x (10.4.0 – 10.4.3)

- Added options enforcement block, force-setting tracking and feature flags to `no` on every load
- Added `wcTracks` JavaScript stub to prevent admin console errors after tracking disable
- Expanded marketplace suggestion patching to cover `class-wc-admin-marketplace-promotions.php`

---

## 10.3.x (10.3.0 – 10.3.6)

- Added patch for `src/Internal/Admin/Settings/PaymentsProviders.php` — hardcoded payment extension suggestions map
- Added Jetpack vendor patch (`class-plugin.php` — `Users_Connection_Admin` disabled)

---

## 10.2.x (10.2.1 – 10.2.2)

- Added patch for `WC_Marketplace_Suggestions::allow_suggestions()` — unconditional `false`
- Added patch for `class-wc-marketplace-updater.php` include removal

---

## 10.1.x (10.1.0 – 10.1.2)

- Added patch for `class-wc-admin-marketplace-promotions.php` include removal
- Carried forward tracking and helper patches

---

## 10.0.x (10.0.2 – 10.0.4)

- First 10.x series patches
- Structural changes in WooCommerce 10.x required rebase of several hunks
- Core patches: `WC_Site_Tracking`, `WC_Helper::get_product_usage_notice_rules()`, Jetpack connection action

---

## 9.x series (9.3.3 – 9.9.5)

Initial patch series. Core targets:
- `WC_Helper::get_product_usage_notice_rules()` — early return to stop calls to WooCommerce.com
- `WC_Site_Tracking::is_tracking_enabled()` — unconditional `false`
- Jetpack connection init action commented out
- PATCHED badge added to plugin list meta

Patches maintained across: 9.3.3, 9.4.1–9.4.3, 9.5.1–9.5.2, 9.6.0–9.6.2, 9.7.0–9.7.1, 9.8.1–9.8.5, 9.9.3–9.9.5
