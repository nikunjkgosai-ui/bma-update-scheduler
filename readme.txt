=== BMA Update Scheduler ===
Tags: updates, scheduled updates, backup, maintenance
Requires at least: 6.3
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.1.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html

Manage manual and scheduled updates with existing-backup checks, update history and post-update health reporting.

== Description ==

BMA Update Scheduler manages installed plugin, theme and WordPress core updates using WordPress's native update APIs.

* Manual and scheduled updates with individual component results.
* Selectable verified UpdraftPlus or externally managed server-backup protection; BMA never creates a backup.
* Existing backups remain eligible regardless of age; age is shown for information only.
* Backup component records and local archive readability/size checks.
* Post-update health checks, history and optional email alerts.
* Update locking, permission checks and protection for BMA and Code Snippets.

All included functionality is available without a license key, subscription, paid unlock, trial period or usage quota. Backup and permission requirements are operational safety checks. The plugin does not automatically reactivate plugins or perform rollback.

The default protection mode requires active UpdraftPlus and a qualifying backup. Administrators whose backups are managed by their host, server, or another external system can explicitly select External / Server Backup. BMA allows updates in that mode but does not claim to verify external backup freshness, completeness, availability, or restorability. UpdraftPlus Premium is not required. This plugin is not affiliated with or endorsed by UpdraftPlus.

= Source and license =

All PHP, CSS and JavaScript source is included in this package. No compiler, external build service or obfuscated code is required. To package it, ZIP the bma-update-scheduler directory with that directory at the archive root. LICENSE.txt contains the GPL version 2 text; the plugin is licensed under GPL version 2 or any later version.

WordPress and UpdraftPlus implementations are not bundled. BMA calls their installed APIs. No third-party fonts, images, libraries or executable assets are shipped or fetched for the dashboard.

= External communication and privacy =

BMA uses WordPress's native update checks and upgraders. These contact WordPress.org and may use update providers registered by installed plugins/themes. BMA also contacts api.github.com to check this plugin's public GitHub releases. The request includes the installed BMA version in its user-agent and does not include a repository credential. Release packages are accepted only from the exact BMA GitHub repository and expected versioned ZIP filename. Other native or provider update requests may transmit the site URL, WordPress/PHP versions, installed component versions and provider credentials already configured by the administrator. These communications are necessary for update functionality; BMA does not add analytics, tracking, advertising, a licensing server or an author-operated service.

This is an independently distributed GitHub edition, not a WordPress.org Plugin Directory submission. It retains vendor-hosted premium plugin and theme updates through WordPress's native updater. Valid vendor licenses or credentials may be required by those installed products; BMA itself adds no paid feature gates. No WordPress.org listing, review approval or SVN publication is claimed.

WordPress.org privacy policy: https://wordpress.org/about/privacy/
WordPress.org terms: https://wordpress.org/about/terms-of-service/
Other update providers are selected by the installed components, not BMA; consult those providers' privacy policies and terms before enabling their updates.

Email alerts are disabled until an administrator saves a notification email address. Alerts contain the site name/URL, operation time, component identifiers and update/health results. Delivery uses the site's configured WordPress mail transport, including any SMTP provider selected by the site owner. Leave the email field blank and save to disable alerts. BMA does not send these reports to its author.

Settings, scheduler owner ID, notification email, update history, health records and mail acceptance status are stored in the site's WordPress database. Notification dismissals use the administrator's browser localStorage. The plugin adds no links, credits, tracking or content to the public-facing site.

== Distribution ==

Download production ZIP files from the public GitHub releases page. No WordPress.org SVN repository or GitHub token is required for this edition. GPLv2-or-later licensing applies to all recipients. WordPress administrators receive future production releases through the native plugin updater.

== Installation ==

1. Wait for any BMA update operation to finish.
2. Disable only the old BMA Update Scheduler snippet. Keep Code Snippets active if other snippets need it.
3. Upload the current bma-update-scheduler-version.zip through Plugins > Add New > Upload Plugin and activate.
4. Open Update Scheduler from the main WordPress admin sidebar. Existing BMA settings and history are reused.
5. Review the backup gate, schedule and email, then Save Schedule as an authorized administrator.

For multisite, disable conflicting BMA snippets on all affected sites before network activation. Settings and history are per site. New sites start with scheduling disabled. The update lock is shared for the installation's database/table prefix. Avoid concurrent schedules for shared plugins on multiple sites.

== Frequently Asked Questions ==

= Does an older backup block updates? =

No. Backup age is displayed for information but does not block an update. Verified UpdraftPlus mode still requires an existing successful backup with all expected components.

= Are remote backups guaranteed to restore? =

No. Remote archives rely on UpdraftPlus completion and component records. Local files are checked for readability and size. An independent restore test is still necessary to establish restorability.

= What happens on deactivation or deletion? =

Deactivation clears BMA scheduled events and obsolete pending backup jobs. Settings, history and all UpdraftPlus backups are retained. Deletion does not purge those records. To return to the TXT snippet, deactivate this plugin, enable the snippet and save its schedule again.

= Can BMA update itself? =

BMA excludes itself and Code Snippets from BMA's scheduled update batches. WordPress's normal Plugins and Updates screens can update BMA from public GitHub releases without a token or wp-config.php change. BMA never enables unattended auto-updates for itself; an administrator controls installation through WordPress.

= What infrastructure is required? =

A consistent MySQL/MariaDB connection supporting advisory locks and WordPress filesystem access. The default verified mode also requires active UpdraftPlus with a qualifying backup; External / Server Backup mode requires an administrator-confirmed independent backup strategy. WP-Cron needs traffic or a server cron trigger. Email delivery depends on the site's mail configuration.

== Changelog ==

= 1.1.1 =
* Sanitize schedule exclusions directly in the nonce-verified save handler.
* Update Tested up to metadata to WordPress 7.2.

= 1.1.0 =
* Add scheduled plugin and theme exclusions and a manual Check for Updates button.
* Record missing or incompatible packages as individual skips while keeping premium update support.
* Warn about missing, overdue, or failed scheduled runs.
* Show backup confirmation only for External / Server Backup and align the update-check button beside the version box.

= 1.0.32 =
* Retry Rank Math SEO PRO once in a fresh WordPress request when its update package is unavailable and Rank Math SEO Free updated successfully in the same manual or scheduled batch.
* Rename the admin sidebar item to Update Center and show the available update count beside it.

= 1.0.31 =
* Exclude the repository's .gitignore file from the installable ZIP.

= 1.0.30 =
* Allow site administrators with plugin or theme update permissions to manage those schedules and the Site Manager Connection on managed WordPress hosts.
* Check update permissions and file modification policy separately for plugins, themes, and WordPress core.

= 1.0.29 =
* Reports WordPress update-data freshness and check times to Site Manager.

= 1.0.28 =
* Prevent shared HTTP caches from storing fresh or cached Site Manager status responses.
* Add regression coverage for Site Manager authentication, credential management, and status caching.

= 1.0.27 =
* Corrected the backup inspection UI so unfinished backups no longer appear fully verified.
* Uses an amber warning state when UpdraftPlus has not recorded successful completion.
* Labels detected component files as Archive found until the complete backup passes verification.
* Keeps the existing safety gate and successful-backup requirements unchanged.

= 1.0.26 =
* Removed the maximum backup age setting and age-based update blocking.
* Allows any existing successful and complete UpdraftPlus backup regardless of age.
* Retained blocking for missing, unsuccessful, future-dated, or incomplete backups.
* Updated dashboard guidance, documentation, and Site Manager reporting.

= 1.0.25 =
* Replaced the external-backup dashboard state with one compact summary.
* Removed inapplicable history, timestamp, age, duplicate status, and UpdraftPlus-specific information from that state.
* Kept the complete verification display unchanged for verified UpdraftPlus mode.

= 1.0.24 =
* Replaced the hard UpdraftPlus dependency with selectable backup-protection modes.
* Retained verified UpdraftPlus protection as the safe default for existing installations.
* Added an explicitly confirmed External / Server Backup mode for hosting and infrastructure backups BMA cannot inspect.
* Reported external protection honestly without claiming backup freshness, completeness, or restorability verification.
* Updated Site Manager monitoring so external protection is treated as configured rather than as a backup warning.

= 1.0.23 =
* Removed the background fill behind warning, danger, and neutral text in the Backup Safety statistic.
* Retained warning colors and the existing status badge and explanatory safety-message styling.

= 1.0.22 =
* Corrected the Site Manager backup status so protection requires UpdraftPlus to be active.
* Added backup-provider installation and activation state to the authenticated read-only response.
* Allowed authenticated manual Site Manager refreshes to bypass the short status cache.
* Preserved automatic polling cache behavior and all update, backup-gate, locking, and reporting logic.

= 1.0.21 =
* Moved the scheduler to a top-level admin menu directly below Dashboard.
* Shortened only the sidebar label to Update Scheduler while retaining the full plugin name elsewhere.
* Corrected direct-access and read-only notice-analysis warnings.
* Removed a development-only hidden file from the production package.
* Preserved the secure private GitHub updater used by this independently distributed edition.

= 1.0.20 =
* Adds staged Site Manager credential rotation without interrupting the active connection.
* Accepts the current and staged credentials only during the verification window.
* Reports the read-only agent API version for connection diagnostics.

= 1.0.19 =
* Expanded the authenticated read-only Site Manager response with pending update names and versions, backup component verification, recent update history, and detailed post-update health checks.
* Kept the connection bounded and read-only; no update, backup, schedule, credential, or user-management actions were added.

= 1.0.18 =
* Added an opt-in, read-only BMA Site Manager connection.
* Added encrypted shared-secret storage and one-time credential display.
* Added timestamped, nonce-protected HMAC authentication and rate limiting.
* Added a read-only REST status endpoint for updates, backups, schedules, health and last-check data.
* Preserved update execution, backup protection, locking, scheduling, health checks and reporting behavior.

= 1.0.17 =
* Added a visible Last Check status for manual and scheduled update checks.
* Added the installed plugin version beside the dashboard timezone.
* Scheduled checks with no eligible updates now report Up to Date without adding empty component-history rows.
* Avoided misleading skipped core runs when WordPress core is already current.
* Corrected release automation version handling and production-package exclusions.

= 1.0.16 =
* Hardened manual GitHub update-check notices with short-lived, user-specific state.
* Normalized scheduling regression-test line endings.
* Production release packages exclude development-only tests.
* Preserved scheduling, backup protection, locking, updates, health checks and reporting behavior.

= 1.0.15 =
* Replaced fragile Unicode interface glyphs with encoding-safe HTML entities.
* Corrected corrupted check, cross, status-dot, dash and navigation-arrow symbols.
* Kept scheduling, backup protection, locking, update execution and reporting behavior unchanged.

= 1.0.14 =
* Fixed schedule replacement for time adjustments within WordPress's ten-minute duplicate-event window.
* Preserved the previous cron event when WordPress rejects a replacement event.
* Cleared matching stale events during successful schedule replacement to prevent duplicates.
* Added focused regression tests for unchanged, adjusted, disabled and failed schedules.

= 1.0.13 =
* Added compact dashboard shortcuts for Scheduled Updates, Manual Updates and Update History.
* Made the dashboard summary cards accessible links with hover and keyboard-focus states.
* Added the available core-update count to the WordPress summary card.
* Reduced dashboard card, table, section and scheduler spacing.
* Refreshed the responsive top-card layout without changing update behavior.

= 1.0.12 =
* Added WordPress core to the manual update selection form.
* Core-only updates now display the Update Selected Now controls.
* Manual core selections use the existing backup gate, locking, updater and health checks.
* Modernized the Scheduled Updates interface without changing its saved settings or execution path.
* Added independent Select all controls for scheduled plugin and theme selections.

= 1.0.11 =
* Removed the GitHub token and wp-config.php requirement for BMA updates.
* Restricted public update packages to the exact BMA repository, release tag and versioned ZIP filename.
* Updated public-distribution, privacy and security documentation.

= 1.0.10 =
* Added a Check for updates action beside Deactivate on the Plugins screen.
* The action securely refreshes private GitHub metadata without installing an update.
* Added success, current-version and connection-error notices after a manual check.

= 1.0.9 =
* Added a bundled icon for private update rows and plugin information.
* Added private plugin-information support so version details no longer depend on WordPress.org.
* Displays authenticated GitHub release notes in the version-details changelog.

= 1.0.8 =
* Added Daily, Weekly, Selected weekdays and Monthly scheduling controls.
* Added monthly dates 1 through 31 plus an explicit Last day of month option.
* Added a live next-three-runs preview using the WordPress timezone.
* Added calendar-based DST handling and monthly fallback to the final valid day.

= 1.0.7 =
* Reports compatibility through WordPress 7.1.3 in the private update response.
* Clears the private GitHub release cache when WordPress performs a fresh plugin-update check.
* Removed the background fill behind the Protected text in the Backup Safety statistic.

= 1.0.6 =
* Rebuilt the installable archive with ZIP-standard forward-slash paths for reliable extraction on WordPress servers.
* No scheduler, backup gate, updater or health-check behavior was changed.

= 1.0.5 =
* Test release for validating authenticated private updates from version 1.0.4.
* No scheduler, backup gate, updater or health-check behavior was changed.

= 1.0.4 =
* Added authenticated private GitHub release checks through WordPress's Update URI API.
* Added repository- and path-scoped release asset validation.
* Kept GitHub credentials in wp-config.php rather than plugin files or database options.
* Prevented the authorization header from being forwarded to redirected package hosts.
* Kept automatic self-updates disabled; WordPress administrators retain installation control.

= 1.0.3 =
* Removed the private Update URI header for compatibility with WordPress Plugin Check.
* Premium plugin and theme update support is unchanged.

= 1.0.2 =
* Explicit sanitization of submitted email and component selections.
* User-bound nonce verification for redirected administrator notices.
* Documented necessary uncached database-lock query exceptions.
* Added Tested up to: 7.1 for the owner-reported deployment.
* Retained the private Update URI intentionally; WordPress.org-only Plugin Check rules do not apply to this distribution.

= 1.0.1 =
* Added GPLv2-or-later declarations and the complete GPLv2 license text.
* Expanded source formatting for human review.
* Added dependency, source, privacy and external communication documentation.
* No changes to update behavior.

= 1.0.0 =
* Initial standalone package of the BMA Update Scheduler snippet.

== Upgrade Notice ==

= 1.0.15 =
Corrects interface icons and symbols that could display as corrupted text.

= 1.0.14 =
Safely replaces scheduled cron events, including time changes smaller than ten minutes.

= 1.0.13 =
Compact dashboard navigation, clickable summary cards and reduced interface spacing.

= 1.0.12 =
Restores manual WordPress core update selection and execution.

= 1.0.11 =
Moves BMA updates to the public GitHub release feed; no token or wp-config.php change is required.

= 1.0.10 =
Adds an administrator-controlled Check for updates action on the Plugins screen.

= 1.0.9 =
Adds the BMA icon and private version-details support for future update offers.

= 1.0.8 =
Adds flexible calendar scheduling and a live preview of the next three planned runs.

= 1.0.7 =
Refreshes private-release checks, reports WordPress 7.1.3 compatibility and refines the Backup Safety display.

= 1.0.6 =
Corrects the installable ZIP path format so WordPress preserves the expected plugin directory and main-file path.

= 1.0.5 =
Validates the private GitHub update path. No scheduler behavior changes.

= 1.0.4 =
Adds opt-in authenticated updates from the private GitHub release repository. Configure BMA_US_GITHUB_TOKEN in wp-config.php after installing this version.

= 1.0.1 =
Licensing, documentation and source-formatting update. Existing settings/history are retained.

