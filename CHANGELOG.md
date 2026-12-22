# Changelog

All notable changes to **Juliet Just Masks** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.1.0 - 2026-12-22

### Added
- **One-Click Cache Purge**: Added a "Clear Cache" toolbar button (`juliet_clear_cache` AJAX endpoint) to purge cached proxy responses and flush rewrite rules instantly.
- **Cache Diagnostic Header**: Emits `X-Juliet-Cache: HIT|MISS|BYPASS` on proxied responses for easier troubleshooting.
- **WordPress 7.2 Compatibility**: Verified headers, PHP 7.4–8.2+ syntax, and updated `Tested up to: 7.2`.

### Changed
- **Admin UI Polish**: Refined the admin dashboard with crisp hairline-bordered cards, flatter controls, clean summary counts, grounded documentation copy, full-width layout, centered search/filters, and Poppins typography matching Romeo Redirect Manager.

### Fixed
- **SSRF-Checked Redirect Handling**: Replaced blind `redirection => 5` with manual hop-by-hop redirect handling (up to 5 hops) that re-validates SSRF on every hop, follows canonical same-origin redirects transparently, and passes third-party redirects (e.g. Stripe, OAuth) back to the browser.
- **Effective Target URL Patching**: Uses the redirect-resolved effective URL as the HTML/CSS patch base so relative assets and links on redirected targets resolve accurately.
- **Cache Poisoning & Invalidation**: Stopped caching `HEAD` and `3xx` responses (only `GET` `2xx` without `Set-Cookie` are cached), replaced `static $memory_cache` with an instance property in `Juliet_Mask_Store::active_map()`, and purged `juliet_resp_*` transients whenever masks are created, updated, toggled, or deleted.
- **Multi-Value Header Safety**: Normalizes array-valued headers (such as multiple `Set-Cookie` headers) to avoid PHP 8 array-to-string warnings.
- **Early Router Edge Cases**: Handles `index.php/slug` front-controller URLs, repeated slashes, percent-encoded slugs, case-insensitive subfolder stripping, trailing slash preservation, and raw query strings during canonical root-slug redirects.
- **HTML Patcher Accuracy**: Fixed `rewrite_srcset()` to use `esc_attr()` instead of `esc_url()`, prevented double-prefixing subdirectory targets when `<base>` injection is enabled, scoped `<base>` stripping to `<head>`, and added rewriting for `<meta http-equiv="refresh">`, `formaction`, `data-bg`, and `data-background`.
- **POST Form Forwarding**: Reconstructs `application/x-www-form-urlencoded` bodies from `$_POST` when `php://input` is empty.
- **SSRF Hardening**: Removed unconditional `WP_DEBUG`/`.internal` bypasses outside local/development environments.
- **Admin UI Fixes**: Fixed JSON import conflict detection selector (`.jjm-card[data-slug]`), wired up the "Done & Refresh" button in the import results modal, and replaced raw `innerHTML` in custom select triggers with `textContent`.

## 1.0.1 - 2026-09-13

### Fixed
- **Domain & `www.` Normalization**: Resolved issue where clicking internal links escaped to remote domains when targets used `www.` or apex domain variations (e.g. `kidzjunction.ca` vs `www.kidzjunction.ca`).
- **Remote Redirect Location Masking**: Remote HTTP redirects (301/302/307/308 `Location:` headers) pointing to the target domain are now rewritten to the local mask URL instead of leaking visitors to the remote server.
- **Trailing Slash Preservation**: Sub-path requests preserve their trailing slash, preventing remote CMS redirect loops.
- **Canonical Root Slug Trailing Slash**: Visiting bare mask root slugs (e.g., `/s`) now 301-redirects to `/s/` to guarantee correct relative URL resolution in visitor browsers.
- **Extended Tag & Protocol-Relative Rewriting**: Added support for protocol-relative links (`//...`), `<area href="...">` image maps, and `<form action="...">` submissions.
- **Remote `<base>` Tag Neutralization**: Strips remote `<base>` tags pointing to external origins when base injection is off.

## 1.0.0 - 2026-08-27

### Added
- **Stealth Routing Engine**: Early sub-millisecond reverse proxy router hooking into `parse_request` with zero query lag.
- **Mask Registry UI**: Modern card and list view dashboard with instant AJAX status toggles, real-time live search, and filtering.
- **Asset Dependency Patcher**: Server-side rewriter for relative and root-relative URLs, stylesheets, scripts, `srcset`, and CSS `url()` assets.
- **SPA & `<base>` Tag Injector**: Automatic `<base href>` injection for Single Page Applications (React, Vue, Vite, Next.js, Angular, Svelte) to isolate dynamic chunk loading and API fetch calls.
- **SSRF Protection & Loop Guard**: Strict protocol validation, DNS loop checking, private IP validation, and `X-Juliet-Proxy` header detection.
- **Live Permalink Conflict Detection**: Real-time validation warning against existing WordPress Pages, Posts, and Romeo Redirect Manager rules.
- **JSON Backup & Safe Import**: Export and conflict-aware import tools with duplicate detection, merge, and overwrite modes.
- **Responsive Mobile Layout**: Fully optimized layout for desktop, tablet, and mobile screens.
