# Patch Targets

Research notes on what we patch, why, and what we might patch in the future.

Last updated: 2026-12-17

---

## Currently Patched

### Tracking & Telemetry

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `includes/tracks/class-wc-site-tracking.php` | `is_tracking_enabled()` | Early return `false` | Master switch — disables all WC tracking regardless of admin setting |
| `includes/tracks/class-wc-tracks-client.php` | `init()` | Early return | Prevents `tk_ai` identity cookie being set on admin sessions |
| `includes/class-woocommerce.php` | `WC_Site_Tracking::init` hook | Comment out | Stops tracking scripts from loading in admin/REST contexts |
| `includes/class-woocommerce.php` | `add_woocommerce_tracker_send_event_wrapper()` | Early return | Prevents cron-scheduled telemetry send to `tracking.woocommerce.com/v1/` |
| `includes/class-woocommerce.php` | `wcTracks` JS stub | Injected in `admin_footer` | Prevents console errors from scripts that reference `window.wcTracks` |
| `includes/react-admin/class-experimental-abtest.php` | `request_assignment()` | Early return empty variations | Blocks A/B test assignment calls to `public-api.wordpress.com` |
| `src/Internal/AddressProvider/AbstractAutomatticAddressProvider.php` | `load_scripts()` | `canTelemetry` always `false` | **Tier 1.** Blocks the checkout address autocomplete timing pixel to `pixel.wp.com/boom.gif`. From the 11.4.1 revision this replaces an early return in `createStatsdURL()` in `a8c-address-autocomplete-service.js`, which never worked in production because sites load the untouched `.min.js` unless `SCRIPT_DEBUG` is on. WooPayments' provider already follows `is_tracking_enabled()`, so only a provider that ignores it was exposed |
| `includes/class-wc-payment-gateways.php` | `record_gateway_event()` | Early return | Suppresses gateway enable/disable Tracks event **and** fixes a fatal `get_base_country() on null` when a plugin writes a gateway option before `init` priority 0 (e.g. PPCP migration at prio -1) |
| `includes/class-woocommerce.php` | `LegacySelect2UsageTracker::register()` | Comment out | **Tier 1.** New in 11.1.0. Fingerprints which plugins still enqueue the legacy `select2` / `wc-select2` handles — the handles, their dependents, and the **plugin-relative path of every dependent script** — as a weekly-throttled `legacy_select2_usage_detected` event, i.e. an inventory of installed plugins. The admin path is gated on `WC_Site_Tracking::is_tracking_enabled()` which we already sever, but the **frontend path hooks `wp_print_footer_scripts` unconditionally** and routes through `WC_Analytics_Tracking::add_event_to_queue()` (the separate `woocommerce-analytics` plugin), outside our master switch. Unhooking the registration kills both paths |
| `includes/class-wc-tracker.php` | `send_tracking_data()` | Early return | **Tier 1.** Added in 11.2.0, closing a gap that predates it. `WC_Helper::_helper_auth_return()` (the WooCommerce.com connect callback) forces `woocommerce_allow_tracking` to `'yes'` and then calls `WC_Tracker::send_tracking_data( true )` **directly**, so the cron-wrapper early return above never sees it and the method has no consent check of its own. Connecting a store therefore posted the full tracker snapshot to `tracking.woocommerce.com/v1/`: `home_url()`, `admin_email`, store ID, settings, gateways, product/order/user counts, active and inactive plugins, theme and server environment. 11.2.0 made the send blocking with a 10s timeout, inside the connect request. Our forced `woocommerce_allow_tracking = no` resets the option on the next load, but too late to stop the send. This is the single choke point, so it also covers the `TrackingOptIn` inbox note's scheduled send |

### Marketplace & Upsells

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `includes/admin/marketplace-suggestions/class-wc-marketplace-suggestions.php` | `allow_suggestions()` | Early return `false` | Disables marketplace suggestions system |
| `includes/class-woocommerce.php` | Marketplace updater include | Comment out | Prevents `class-wc-marketplace-updater.php` from loading (fetches from `woocommerce.com`) |
| `includes/class-woocommerce.php` | Marketplace promotions include | Comment out | Prevents `class-wc-admin-marketplace-promotions.php` from loading |
| `src/Admin/Features/PaymentGatewaySuggestions/PaymentGatewaySuggestionsDataSourcePoller.php` | `get_data_sources()` | Early return `[]` | Blocks payment gateway suggestion fetches from `woocommerce.com` |
| `src/Internal/Admin/RemoteFreeExtensions/RemoteFreeExtensionsDataSourcePoller.php` | `get_data_sources()` | Early return `[]` | Blocks free extension suggestion fetches from `woocommerce.com` |
| `src/Admin/Features/ShippingPartnerSuggestions/ShippingPartnerSuggestionsDataSourcePoller.php` | `get_data_sources()` | Early return `[]` | Blocks shipping partner suggestion fetches from `woocommerce.com` |
| `src/Admin/Features/MarketingRecommendations/MarketingRecommendationsDataSourcePoller.php` | `get_data_sources()` | Early return `[]` | Blocks marketing tab recommendation fetches from `woocommerce.com` |
| `src/Admin/Features/MarketingRecommendations/MiscRecommendationsDataSourcePoller.php` | `get_data_sources()` | Early return `[]` | Blocks misc marketing recommendation fetches from `woocommerce.com` |
| `src/Admin/RemoteInboxNotifications/RemoteInboxNotificationsDataSourcePoller.php` | `get_data_sources()` | Early return `[]` | Blocks promotional inbox notification fetches (daily cron) from `woocommerce.com`. 11.3.0 added withdrawn-alert cleanup (`RemoteInboxNotificationsEngine::hide_withdrawn_alerts()`), driven by a published-slug snapshot the poller records per fetch. With no data sources the snapshot is never recorded, so `get_published_snapshot()` returns `null` and the cleanup is a no-op |
| `src/Internal/AgentReadiness/RemoteRules.php` | `refresh()` | Early return `false` | **Tier 1.** Added in 11.4.0. Blocks the AI shopping health rules fetch from `woocommerce.com/wp-json/wccom/agent-readiness/1.0/rules.json`, made before every scan with the site URL in the user agent. The bundled checks run instead. Upstream also skips it when `woocommerce_show_marketplace_suggestions` is `no`, which we force; the early return removes the dependency on that option. A URL set with the `woocommerce_agent_readiness_rules_url` filter is blocked too |
| `src/Internal/Admin/FeaturePlugin.php` | `new ExtensionsWithoutSubscription()` | Comment out | **Tier 1.** Added in 11.3.0. An inbox warning refreshed on `admin_head` of every WC admin page: "X doesn't have an active subscription … Subscribe on WooCommerce.com", linking to My Subscriptions with `utm_campaign=pu_inbox_purchase`. On a store **not** connected to WooCommerce.com, `WC_Helper_Updater::get_plugins_without_subscription()` returns every active WooCommerce.com extension without checking anything, so the warning appears for every one, whether or not a subscription exists. Connected stores also fetch the subscription list from WooCommerce.com once a day to feed it. Notes already created by unpatched 11.3.0 stay in the inbox until dismissed. `WooSubscriptionsNotes` (connected stores' expiry notes) is left alone |
| `src/Internal/Admin/Settings/Payments.php` | `get_extension_suggestions` call | Comment out | Prevents extension suggestions appearing on Payments settings page |
| `src/Internal/Admin/Settings/PaymentsProviders.php` | `get_extension_suggestions()` | Early return empty structure | Prevents extension suggestion lookups |
| `src/Internal/Admin/Suggestions/Incentives/Incentive.php` | `get_all()` | Early return `[]` | Blocks the WooPayments incentives fetch to `public-api.wordpress.com/wpcom/v2/wcpay/incentives`, which sends store country, locale, age in seconds, whether the store has orders and whether it has enabled gateways — fired from `admin_menu` on **every** admin page load via `PaymentsController::store_has_providers_with_incentive()`. `get_all()` is the abstract base method every incentive lookup funnels through (`get_by_id()`, `get_by_promo_id()`, `PaymentsExtensionSuggestionIncentives::get_incentives()`), and the concrete fetcher has no other caller. Also stops the Payments menu notice badge and the WooPayments welcome page. Note this arrives by a different route than the `get_extension_suggestions()` row above — via `enhance_payment_gateway_details()`, which enhances already-installed gateways rather than suggesting new ones |
| `src/Internal/Admin/WCAdminAssets.php` | `enqueue_assets()` | Inline style + inline script injected | Suppresses the two Marketplace upsell surfaces on the Extensions screen: `.woocommerce-marketplace__banner` (4-slide woocommerce.com carousel, top) and `.woocommerce-marketplace__footer` (same 4 messages, bottom). Both are hardcoded in the compiled `assets/client/admin/app/index.js` with no PHP hook or filter to unhook, and the bundle is a single 248 KB minified line so it cannot be diffed. The script seeds `localStorage.wc_featuredBannerDismissed = 'true'` — the carousel's own dismiss flag — so it renders `null` and emits no DOM; the CSS only covers the flash before that effect runs, and is the sole surviving exception to the no-CSS-masking rule. Note the flag outlives the patch: clear that localStorage key to restore the carousel. **Both inline snippets must keep their leading `;`** — see the drift watchlist |

### WooCommerce.com Remote Access

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `includes/wccom-site/class-wc-wccom-site.php` | `load()` | Early return | Disables REST endpoints that allow Automattic to remotely install plugins, and stops the WooCommerce.com request-authentication hook registering (`determine_current_user` through 11.3.0, the `rest_authentication_errors` fallback from 11.3.1) |
| `includes/admin/helper/class-wc-helper.php` | `get_product_usage_notice_rules()` | Early return `[]` | Prevents outbound call to fetch product usage notice rules |

### Jetpack Connection

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `includes/class-woocommerce.php` | `init_jetpack_connection_config` hook | Comment out | Prevents Jetpack connection configuration from initialising |
| `vendor/automattic/jetpack-connection/src/class-plugin.php` | `Users_Connection_Admin` instantiation | Comment out | Prevents Jetpack user connection admin UI from loading |
| `src/Internal/Admin/WCAdminAssets.php` | `enqueue_assets()` | `wp-api-fetch` middleware injected | Short-circuits the wc-admin `isJetpackConnected` resolver's `apiFetch( '/jetpack/v4/connection' )` in the browser, returning a static "not connected" object. The route is unregistered by the hunks above, so the call would otherwise 404 on every wc-admin page load and boot the full WP stack to answer it. Only that exact path is intercepted; everything else falls through to `next()` |

**Retired in WC 11.0.0:** `src/Internal/Admin/Settings.php` and `src/Internal/Admin/Loader.php` each carried a hunk commenting out the `$preload_data_endpoints['jetpackStatus'] = '/jetpack/v4/connection'` server-side preload. 11.0.0 removed that preload upstream in favour of a direct in-process `REST_Connector::connection_status( false )` call, which reads local options only. The target no longer exists, so both hunks were dropped from the 11.0.0 patch. They remain in the ≤10.9.4 patches.

### Feature Rollouts & Cohorts

WooCommerce stages some feature and recommendation rollouts to a percentage of stores using a locally-assigned random bucket, with no merchant action or notice.

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `includes/class-woocommerce.php` | `woocommerce_remote_variant_assignment` option | Force to `0` | See Options Enforcement below |
| `src/Admin/API/Options.php` | `get_options()` | Blank `woocommerce_remote_variant_assignment` in the response | Stops the wc-admin client ever seeing the rollout bucket. Added in the 11.0.1 revision to kill the order attribution install banner on Analytics → Overview (`.woocommerce-order-attribution-install-banner`, "Discover what drives your sales" / **Try it now**), an upsell for the `woocommerce-analytics` plugin that also fires `order_attribution_install_banner_viewed` / `_clicked` / `_dismissed` Tracks events. **Our own `0` is what switched it on** — see the trap below. Returning `false` reaches the client as `NaN` through `parseInt()`, which fails an upper-bound and a lower-bound test alike, so no present or future client-side cohort check can match. The stored value is untouched, so `is_in_canary_cohort()` and the Remote Spec rules still see `0`. Blanked inside the loop rather than dropped from `$legacy_whitelisted_options`, because `get_item_permissions_check()` rejects the **whole** request if any single requested option is unpermitted, which would 403 every batch that includes it |

**Retired in WC 11.2.0:** the two paired `src/Internal/VariationGallery/Package.php` hunks (`is_enabled()` rewritten to read the opt-in option, and the restored `init()` guard) that held the variation gallery back after 11.1.0 hardcoded it on. Retired by standing decision: the gallery is local first-party functionality with no phone-home, and upstream ships it to every store. On upgrade the product gallery UI switches on and `maybe_schedule_migration()` queues the Additional Variation Images data migration. The `is_in_canary_cohort()` drift watchlist row retired with them. `woocommerce_remote_variant_assignment` stays forced to `0`, because the gallery canary was only one of the cohorts it defeats. The hunks remain in the 11.1.x patches.

**The cohort-sentinel trap — read this before adding any similar hunk.** Every server-side `range` rule is bounded at both ends (`ComparisonOperation.php`: `$left >= $right[0] && $left <= $right[1]`), which is why `0` is the correct sentinel for PHP. The wc-admin client is not so careful. The order attribution banner's check is `parseInt( value ) <= threshold`, **upper bound only**, threshold 12 by default, so `0` read as in-cohort and the banner appeared on patched stores that would otherwise have seen it 10% of the time. **A sentinel chosen to sit below every server-side range will pass any client-side check that tests only an upper bound.** When auditing a cohort-gated surface, check both bound directions, and prefer making the value non-numeric at the client boundary over picking a different number — a different number only moves the problem to the other bound.

### Options Enforcement

Forced to `'no'` on every load in `includes/class-woocommerce.php` `init_hooks()`:

| Option | Why |
|--------|-----|
| `woocommerce_allow_tracking` | Master tracking toggle — prevents silent re-enablement by updates |
| `marketplace_suggestions` | Marketplace suggestions toggle |
| `woocommerce_show_marketplace_suggestions` | UI toggle for marketplace suggestions |
| `woocommerce_feature_remote_logging_enabled` | Sends error logs to `public-api.wordpress.com/rest/v1.1/logstash` |
| `woocommerce_feature_blueprint_enabled` | Bulk import/export — attack surface with no clear benefit for most stores |
| `woocommerce_feature_point_of_sale_enabled` | ⚠️ **DEAD since 11.0.0 — no working replacement.** `point_of_sale` is `deprecated_since => '11.0.0'` with `deprecated_value => true`, so `feature_is_enabled()` returns `true` without ever reading the option. Harmless in practice: no PHP in the tree gates behaviour on the flag (the only references outside `FeaturesController` are the one-time update function that writes it and its registration), and the feature only enables POS in the WooCommerce mobile apps. Left in the list because the loop is guarded, so it costs one autoloaded `get_option()` and no write. Retiring it is a separate decision |
| `woocommerce_feature_reactify-classic-payments-settings_enabled` | ⚠️ **DEAD as of 11.1.0 — the slug no longer exists** in `FeaturesController::get_feature_definitions()`. The only surviving reference in the tree is `wc_update_985_enable_new_payments_settings_page_feature()`, which writes it to `'yes'`; nothing reads it. The reactified payments settings UI is no longer gated on it. Same guarded-loop reasoning as the POS row above |

Forced to `0` in the same block (separate from the loop above, whose `FILTER_VALIDATE_BOOLEAN` guard would read a value like `"42"` as false and skip it):

| Option | Why |
|--------|-----|
| `woocommerce_remote_variant_assignment` | Sticky random 1–120 bucket assigned by `add_woocommerce_remote_variant()` (hooked to `woocommerce_installed` **and** `woocommerce_updated`). Remote Spec Engines test it with a numeric `range` rule to target a percentage of stores. Despite the name the value is *not* fetched remotely — it is a local `wp_rand( 1, 120 )`; what is remote is the spec that tests it. `0` sits below every range core defines, so the store matches no cohort: the variation gallery canary (1–6), the MailPoet/Klaviyo recommendation split (1–84 / 85–120) and the TikTok/Pinterest split (1–60 / 61–120) all stop matching. The guard writes when the option is **absent** as well as non-zero — `add_woocommerce_remote_variant()` only rolls when `get_option()` returns `false`, so storing `'0'` pre-empts the roll instead of letting every update re-roll it |

### Feature Default Pin

Added in 11.1.0, in `includes/class-woocommerce.php` `init()`, immediately after the `woocommerce_remote_variant_assignment` force. Placement matters: `init()` opens by calling `register_additional_features()`, so the feature definitions are fully populated by the time the block runs.

**Tier 1.** Iterates `FeaturesController::get_features( true, false )` and, for every feature that is **not** already `enabled_by_default` and **not** `deprecated_since`, reads the option with a `'__wpatcher_absent__'` sentinel default and writes `'no'` only when the option is genuinely absent. 22 options are pinned as of 11.3.0 (23 through 11.1.x; 11.2.0 removed `abandoned_cart_recovery`, `agentic_checkout` and `dual_code_graphql_api` and registered `customer_stock_notifications`, giving 21; 11.3.0 deprecated `mcp_integration` and registered `ucp` and `extensible_abilities`, giving 22).

This is write-once materialisation of the current default, **not a force** — a merchant who later enables something keeps it. The purpose is narrow: a release that flips an `enabled_by_default` from `false` to `true` would otherwise switch that feature on for every store that never touched the toggle. Once the option exists, the new default is never consulted.

| Design point | Why it is that way |
|--------------|--------------------|
| Names come from `FeaturesController::feature_enable_option_name()` | Several features carry an `option_key` override (`analytics`, both HPOS options, `wc-visual-attribute`, `cart_save_for_later`, `product_wishlist`, `ProductMediaGallery`, `BlockEditorUnifiedAssets`). Hand-building `woocommerce_feature_<slug>_enabled` would write orphan options nothing reads |
| Sentinel default rather than a falsy test | `absent` must be distinguishable from an explicit `no`, or the option is rewritten on every load |
| Skips `deprecated_since` features | They never consult their option — `feature_is_enabled()` returns `deprecated_value` first — so a write would be misleading dead weight |
| Skips `enabled_by_default` features | On-by-default is upstream's call and is left alone. Anything we actively want off goes in the forced list above instead |
| Precedent | Core does the same thing: `wc_update_1050_enable_autoload_options()` materialises four feature options with the same absent-check-then-write shape |

**The caveat that matters.** This defends against an `enabled_by_default` flip and **nothing else**. It cannot hold back a feature upstream hardcodes on and marks deprecated, because `feature_is_enabled()` short-circuits on `deprecated_value` before reading the option. That is exactly what 11.1.0 did to the variation gallery, which is why that one needs its own hunk. When a feature comes on anyway, check *which* mechanism enabled it before assuming the pin failed.

It does **not** block `WC_Install::enable_email_improvements_for_existing_merchants()`, which calls `change_feature_enable()` — an unconditional write that overrides a pinned value. Deliberate: that is a guarded migration with its own opt-out conditions, not a silent default flip.

### Server Resources

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `includes/wc-core-functions.php` | `wc_get_customer_geolocation()` | `$fallback` argument `true` → `false` | **Tier 1.** Added in the 11.4.1 revision; the behaviour is older. On stores using a "Geolocate" default customer location, a visitor whose country cannot be found locally made the server look up its own public IP from up to four third-party services, two seconds each, once a day per visitor IP. The answer is the hosting country, or nothing without a MaxMind database. Country headers, MaxMind and extension filters are untouched, and a miss now uses the configured default. The fallback only helps localhost |

### Visual Indicator

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `woocommerce.php` | `plugin_row_meta` filter | Appended at `PHP_INT_MAX` | Adds a green "✓ Patched YYYY-MM-DD" badge with a tooltip to the plugin list for at-a-glance verification (11.2.1 and earlier: bold purple "PATCHED : YYYY-MM-DD"). Registered at `PHP_INT_MAX` rather than the default `10` so it runs after every other contributor — at 10 anything registering later that rebuilds or truncates `$links` drops the badge, making the patch look unapplied |

### Cosmetic

| File | Target | Patch | Why |
|------|--------|-------|-----|
| `src/Blocks/DependencyDetection.php` | Comment referencing webpack path | Updated | Removes reference to `client/blocks/bin/webpack-helpers.js` that doesn't exist in release builds |

---

## Drift Watchlist

A clean apply proves a hunk still *fits*. It does not prove the hunk still *does* anything. These are the targets that can go silently dead on a WooCommerce upgrade, with the anchor to check and the baseline count as of clean 11.2.0 (every count unchanged from 11.1.0 through 11.4.1, except the `deprecated_since` row, which rose to 5 in 11.3.0). Nothing in `patch`, `php -l` or the apply log will flag any of them.

Run from the **clean** extraction, not the patched one — and against the **final** build, not an RC: the admin bundle can be rebuilt between the two.

> **Grep the class name without a leading dot.** The compiled bundle stores these as className *strings*, so `grep -o '\.woocommerce-marketplace__banner'` returns **0** against `app/index.js` and looks exactly like the selector has died. The stylesheet does carry the dot. Every bundle baseline below is counted **without** it.

| Anchor | Check | 11.2.0 baseline | Fails silently if |
|--------|-------|-----------------|-------------------|
| `woocommerce-marketplace__banner` | `grep -o` in `assets/client/admin/app/index.js` (no leading dot) | 3 (plus 9 in `app/style.css`) | Class renamed in a rebuilt bundle. CSS hides nothing, carousel returns |
| `woocommerce-marketplace__footer` | same | 4 (plus 7 in `app/style.css`) | As above |
| `wc_featuredBannerDismissed` | same | 2 | Dismissal flag renamed or moved off `localStorage`. Banner then relies on the CSS alone, so it still emits DOM |
| `isJetpackConnected` | same | 3 | Resolver renamed. **Grepping for the literal `jetpack/v4/connection` is a false negative** — the resolver builds the path from a `"/jetpack/v4"` constant, so the literal never appears in the bundle |
| `woocommerce_remote_variant_assignment` | `grep -o` in `app/index.js` **and** `embed/index.js` | 1 + 1 | A second client-side consumer appears (count rises), or the banner moves to a different gate (count drops to 0, making the `Options.php` hunk dead weight) |
| `order_attribution_install_banner_dismissed` | same | 2 + 2 | Banner reworked. Re-check which bound its cohort test uses |
| `case 'range'` in `RemoteSpecs/RuleProcessors/ComparisonOperation.php` | Confirm it is still `>= $right[0] && <= $right[1]` | both-bounded | Upstream adds a one-sided operator. `0` would then start *matching* cohorts instead of avoiding them |
| `record_gateway_event()` in `includes/class-wc-payment-gateways.php` | Method still exists, signature unchanged | 1 | **Load-bearing.** This one also guards a fatal, so losing it is worse than losing a telemetry strip |
| `send_tracking_data` callers | `grep -rn send_tracking_data --include='*.php'` outside `tests/` | 3: the definition, the `woocommerce_tracker_send_event` hook in `WC_Tracker::init()`, and the direct call in `WC_Helper::_helper_auth_return()` | Upstream adds a second sender (a new `WC_Tracker` method, or a direct `wp_safe_remote_post` to `tracking.woocommerce.com`) that does not go through this method. Also re-check `tracking.woocommerce.com` occurrences, baseline 1 |
| `canTelemetry` in **both** `assets/js/frontend/a8c-address-autocomplete-service.js` and `.min.js` | `grep -o canTelemetry` in each | 1 + 1 | The scripts stop checking the flag, so the `false` we send from `AbstractAutomatticAddressProvider::load_scripts()` no longer stops the pixel. Always check the `.min.js`: it is the one production loads |
| Forced feature options | Each slug still in `FeaturesController::get_feature_definitions()` **without** an `option_key` override, **and without `deprecated_since`** | `remote_logging` and `blueprint` present, unoverridden, not deprecated. `point_of_sale` present but **deprecated-on since 11.0.0** and `reactify-classic-payments-settings` **gone entirely** — both forces are dead, see Options Enforcement | A feature gaining an `option_key` orphans our forced `woocommerce_feature_<slug>_enabled` write. Note the literal option name does **not** appear in source — it is built by `sprintf( 'woocommerce_feature_%s_enabled', $slug )` at `FeaturesController.php:706`, so grepping for the full option name returns 0 hits and proves nothing |
| New `deprecated_since` + `deprecated_value => true` on any feature | `grep -n 'deprecated_since' src/Internal/Features/FeaturesController.php` | 5: `marketplace` (10.5.0), `push_notifications` (10.9.2), `point_of_sale` (11.0.0), `variation_gallery` (11.1.0), `mcp_integration` (11.3.0, **`deprecated_value => false`**: the WooCommerce MCP endpoint was removed, so this one is forced *off* and needs nothing). Earlier revisions of this row named `dual_code_graphql_api` for 10.9.2; that was wrong, it was never deprecated and 11.2.0 removed it outright | **This is the mechanism that defeats the feature-default pin.** `feature_is_enabled()` returns `deprecated_value` before it reads the option, so a feature that gains these two keys is forced on and neither the pin nor a forced `'no'` can stop it — it needs its own hunk, as the variation gallery did. A count above 5 means a new feature has been deprecated: check its `deprecated_value` before acting |
| Leading `;` on both `WCAdminAssets.php` inline scripts | Read the hunk | present | Not drift, but the highest-consequence regression in the set. `Features.php` emits `window.wcAdminFeatures = {…}` with no trailing semicolon, so ASI does not break the statement and the next `(` parses as a call on the object. This has taken the whole Extensions screen down once |

## Future Candidates

Targets identified during analysis that are not yet patched, either because they need more investigation or the fix is non-trivial.

### ~~Jetpack connection REST call (browser-initiated)~~ — RESOLVED in 10.9.4

Kept for the correction. The original note guessed the caller was one of the minified bundles in `vendor/automattic/jetpack-connection/dist/` and concluded patching it would be too fragile. That diagnosis was **wrong**: the caller is wc-admin's own `isJetpackConnected` resolver, which builds the path from a `"/jetpack/v4"` constant (so the literal string never appears in the bundle, which is why grepping for it found only the vendor dist files). The fix was a `wp-api-fetch` middleware rather than any JS patching — see the `WCAdminAssets.php` row under Jetpack Connection above. Re-verified against 11.0.0: the resolver is unchanged and the interceptor is still required.

**Remaining gap:** the `getJetpackConnectionData` resolver fetches `/jetpack/v4/connection/data`, which the interceptor's `connection$` anchor deliberately does not match. Pre-existing, not a regression, and only fires on surfaces that select that data. Widen the regex if it shows up in access logs.

### AI shopping health (nightly catalogue scan)

- **File:** `src/Internal/AgentReadiness/ScheduledScan.php`, registered in `includes/class-woocommerce.php`
- **What it does:** New in 11.4.0, no feature flag. The first visit to the AI tools Overview or AI shopping health queues a scan that repeats nightly: up to 5,000 products, plus requests to the store's own pages.
- **Why not patched yet:** Local work, nothing leaves the site (the rules fetch is blocked, see Marketplace & Upsells), and it never starts on a store where nobody opens the page. If it proves costly, force `woocommerce_agent_readiness_daily_scan` to `no`, which keeps the on-demand check.

### WC_Admin_Addons (Addons page fetches)

- **File:** `includes/admin/class-wc-admin-addons.php`
- **What it does:** Multiple methods (`fetch_featured`, `get_sections`, `fetch_product_preview`) make `wp_safe_remote_get` calls to `woocommerce.com` to populate the Extensions/Addons admin page.
- **Why not patched yet:** These only fire when a user visits the Addons page. Since the page is specifically for browsing extensions, disabling the fetches would leave a broken/empty page. Consider patching only if the page is loading data proactively (e.g. via cron or preload) without the user visiting it.

### Marketing Knowledge Base

- **File:** `src/Internal/Admin/Marketing/MarketingSpecs.php`
- **What it does:** Fetches marketing articles from `woocommerce.com/wp-json/wccom/marketing-knowledgebase/v1/posts/` when the Marketing tab is viewed.
- **Why not patched yet:** Only fires when visiting the Marketing tab. Similar reasoning to Addons page — the tab exists to show this content.

### Jetpack Tracks AJAX handler

- **File:** `vendor/automattic/jetpack-connection/src/class-tracking.php`
- **What it does:** Registers `wp_ajax_jetpack_tracks` which sends events to `pixel.wp.com/t.gif`.
- **Why not patched yet:** With `WC_Site_Tracking` disabled and the `wcTracks` stub in place, this handler likely never fires. Needs confirmation via server-side logging before patching.

### Jetpack Error Handler

- **File:** `vendor/automattic/jetpack-connection/src/class-error-handler.php`
- **What it does:** Sends encrypted error reports to `public-api.wordpress.com/wpcom/v2/sites/{blog_id}/jetpack-report-error/`.
- **Why not patched yet:** Only fires on Jetpack connection errors. With Jetpack connection disabled, this should be inert. Low priority.

### Onboarding Products

- **File:** `src/Internal/Admin/Onboarding/OnboardingProducts.php`
- **What it does:** Fetches product data from `woocommerce.com/wp-json/wccom-extensions/1.0/search` during onboarding wizard. Cached daily.
- **Why not patched yet:** Only relevant during initial store setup. Most production stores have completed onboarding.

---

## Domains Contacted by Unpatched WooCommerce

For reference, these are the external domains that WooCommerce contacts:

| Domain | Purpose |
|--------|---------|
| `tracking.woocommerce.com` | Store telemetry (weekly cron) |
| `pixel.wp.com` | Event tracking pixels (admin actions, checkout autocomplete) |
| `stats.wp.com` | Tracking JavaScript library |
| `woocommerce.com` | Marketplace suggestions, extension recommendations, inbox notifications, promotions, onboarding |
| `public-api.wordpress.com` | A/B test assignments, remote logging, Jetpack error reports, WooPayments incentive eligibility (`/wpcom/v2/wcpay/incentives`) |
| `download.maxmind.com` | GeoIP database updates (requires licence key — legitimate functionality) |
