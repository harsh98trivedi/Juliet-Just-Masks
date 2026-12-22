=== Juliet Just Masks ===
Contributors: harsh98trivedi
Tags: url-masking, mask-manager, reverse-proxy, url-masker, stealth-routing
Donate link: https://buymeacoffee.com/harshtrivedi
Requires at least: 6.2
Tested up to: 7.2
Stable tag: 1.1.0
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

High-performance URL masking and stealth routing mask manager. Reverse proxy remote apps and landing pages on your own domain without iframes.

== Description ==

**Juliet Just Masks** is a high-performance URL masking and reverse proxy **mask manager** for WordPress. While Romeo Redirect Manager handles open redirects, Juliet provides seamless **stealth routing** and **URL masking**.

As a lightweight, native **URL masker**, Juliet lets WordPress act as a stealth reverse proxy. It intercepts specific incoming paths, keeps the visitor's address bar unchanged, and fetches/renders dynamic HTML, React/Vue SPAs, or external landing pages behind the scenes.

= Why use Juliet Mask Manager? =

* **Native URL Masking** — Serve remote applications, microservices, and landing pages on your own custom domain without iframes or server configuration.
* **Smart Mask Manager** — Dashboard to create, manage, sort, search, and toggle active/inactive URL masks.
* **Fast Path Reverse Proxy** — Early route matching hooks before `WP_Query` to proxy matched paths directly.
* **SPA & `<base>` Tag Injector** — Keeps relative script chunks, assets, and API requests routed through the proxy.
* **Asset & Link Patcher** — Rewrites root-relative URLs, internal CSS `url()` assets, and same-origin navigation links into your local mask namespace.
* **SSRF Protection & Security** — IP and protocol validation blocks private and reserved targets on outbound requests and redirect hops.
* **Companion to Romeo Redirect Manager** — The complete routing suite: Romeo for redirection, Juliet for masking.

= Features =

* **Stealth Routing Engine** — Bypasses WP_Query to serve remote HTML without triggering a 404, supporting unlimited sub-paths.
* **Mask Manager Dashboard** — Intuitive card and list views with live search, custom dropdown filtering, and instant AJAX toggles.
* **URL Masker & Link Masking** — Automatically rewrites remote URLs and same-origin links into your local slug namespace.
* **Asset Dependency Patcher** — Rewrites root-relative asset paths (`/css/style.css`, `srcset`, inline `url()`, data-src) on the fly.
* **Proxy Header Passthrough** — Forwards visitor IP (`X-Forwarded-For`), User-Agent, language, and protocol for accurate analytics.
* **SSRF Protection** — Validates protocols, credentials, and DNS against private IP ranges.
* **DOM `<base>` Injector** — Smart `<base href>` injection tailored for complex JavaScript/AJAX-heavy SPAs.
* **Asset Caching & MIME Typing** — Built-in static asset caching headers and strict MIME type detection for scripts and styles.
* **Graceful Failsafe** — Theme-native 404 fallback if a remote server is unreachable.
* **Method Pass-Through** — Supports GET, POST, PUT, PATCH, DELETE, and CORS OPTIONS preflight requests.

= Example =

1. Go to **Juliet Just Masks** in wp-admin.
2. Click **Create New Mask**.
3. Enter the Local Path: `marketing-hub`.
4. Enter the Remote Target URL: `https://external-landing-page.com/promo-1`.
5. Save.

Visiting `yoursite.com/marketing-hub` now renders the remote landing page while the address bar still shows `yoursite.com/marketing-hub`. Deeper paths work too: `yoursite.com/marketing-hub/pricing` proxies the remote app's `/pricing` route.

= Known limitations =

* **CORS** — if the remote server sends strict CORS headers for its assets, browsers may block cross-origin subresources. The remote must allow your domain (or serve assets with permissive CORS).
* **Remote sessions** — `Set-Cookie` responses are not forwarded (cookies would be scoped incorrectly). Authenticated remote applications need additional cookie handling; forwarding the visitor's cookies upstream is available via the `juliet_forward_cookies` filter but leaks this site's auth cookies, so only enable it for trusted targets.
* **DNS rebinding** — SSRF validation resolves DNS separately from the fetch. A hostile target could rotate DNS between check and fetch. Only mask targets you control or trust.
* **Lazy-loaded assets** — attributes such as `data-src` set by JavaScript after load cannot be patched server-side; enable `<base>` injection for those apps.

== Screenshots ==

1. Main Dashboard (Card View) — Overview of active and inactive URL masks with toggles, copy actions, search, and status filtering.
2. Create & Edit Mask Interface — Clean configuration form with custom local path prefixing, target URL routing, and dynamic <base> tag injection.
3. Interactive <base> Tag & SPA Guide Modal — Educational popup guide explaining Single Page Applications (React, Vue, Vite, Next.js, Angular, Svelte) and chunk proxy isolation.
4. One-Click Backup & JSON Import — Safe migration modal with automated duplicate slug conflict detection and smart merge options.
5. Fully Responsive Mobile Interface — Optimized layout and touch-friendly controls across smartphones, tablets, and desktop devices.
6. Live Permalink Conflict Detection — Warning alert preventing collisions with existing WordPress Pages, Posts, and Romeo 301 redirects before saving.

== Installation ==

1. Upload the `juliet-just-masks` folder to `/wp-content/plugins/`, or install via the Plugins screen.
2. Activate **Juliet Just Masks** through the **Plugins** menu (the registry table is created automatically).
3. Navigate to **Juliet Just Masks** in the admin menu and create your first mask.

If routes return 404s after manual database edits, visit **Settings → Permalinks** once to flush rewrite rules.

== Frequently Asked Questions ==

= Does this change my .htaccess or Nginx config? =

No. Juliet uses WordPress rewrite rules and `template_redirect`, so it works on managed hosting where server configs are off-limits.

= What happens when I save or delete a mask? =

Rewrite rules are flushed automatically, so new routes go live instantly.

= Can a mask hide an existing page? =

Masks register at top priority. If you pick a path already used by a page, the mask wins and the admin will warn you about the conflict on save.

= How do I disable caching? =

`add_filter( 'juliet_cache_ttl', '__return_zero' );`

== Filters (developer reference) ==

* `juliet_target_url` — filter the final outbound URL (args: `$url`, `$mask`, `$subpath`).
* `juliet_timeout` — remote fetch timeout in seconds (default 15).
* `juliet_cache_ttl` — response cache TTL in seconds (default 300, 0 disables).
* `juliet_max_cache_bytes` — max cacheable body size (default 2 MB).
* `juliet_proxy_headers` — outbound proxy headers (args: `$headers`, `$mask`, `$url`).
* `juliet_forward_cookies` — forward the visitor's Cookie header upstream (default false).
* `juliet_allow_private_targets` — allow private/internal network targets (default false).
* `juliet_apply_link_masking` — rewrite same-origin remote links into the slug namespace (default true).
* `juliet_reserved_slugs` — slugs that may never be registered as masks.
* `juliet_request_args` — full `wp_remote_request()` argument override.
* `juliet_honor_loop_guard` — block requests that already carry the proxy signature (default true).

== Changelog ==

= 1.1.0 =
* Added: One-click "Clear Cache" button in the admin toolbar to purge cached proxy responses and flush rewrite rules.
* Added: `X-Juliet-Cache` response header (`HIT`, `MISS`, `BYPASS`) for faster mask diagnostics.
* Added: WordPress 7.2 compatibility.
* Changed: Refined the admin dashboard with hairline-bordered cards, flatter controls, clean summary counts, full-width layout, centered search/filters, and Poppins typography matching Romeo Redirect Manager.
* Fix: Manual SSRF-checked redirect following (up to 5 hops) so external third-party redirects (e.g. OAuth, Stripe) go directly to the browser while canonical same-origin hops stay masked.
* Fix: Use the redirect-resolved effective URL as the patch base so relative links and assets on redirected pages resolve reliably.
* Fix: Never cache `HEAD` or `3xx` responses (prevents empty-body cache poisoning on subsequent `GET` requests) and automatically purge response cache transients when masks change.
* Fix: Handle array-valued remote headers (e.g. multiple `Set-Cookie` headers) cleanly on PHP 8+.
* Fix: Handle `index.php/slug`, repeated slashes, percent-encoded slugs, subfolder installs, and raw query strings in early route matching.
* Fix: Reset in-memory active mask cache whenever masks are invalidated in the same request.
* Fix: Fix `rewrite_srcset()` encoding commas/spaces with `esc_url()` instead of `esc_attr()`.
* Fix: Prevent double-prefixing root-relative asset URLs when `<base>` injection is enabled for subdirectory targets.
* Fix: Rewrite `<meta http-equiv="refresh">`, `formaction`, `data-bg`, and `data-background` URLs into the local mask namespace.
* Fix: Restrict `<base>` tag stripping to `<head>...</head>` so inline scripts remain untouched.
* Fix: Tighten SSRF local-environment bypass so production sites never bypass private-IP checks by hostname alone.
* Fix: Support `application/x-www-form-urlencoded` POST body forwarding when `php://input` is empty.
* Fix: Repair JSON import conflict detection selector (`.jjm-card[data-slug]`), wire up the "Done & Refresh" button, and avoid raw `innerHTML` in custom select triggers.

= 1.0.1 =
* Fix: Prevent navigation escaping when remote links use 'www.' or apex domain variations.
* Fix: Rewrite remote HTTP redirect (Location) headers back into the local mask slug instead of sending visitors to the external domain.
* Fix: Normalize sub-paths with trailing slashes to prevent unnecessary remote canonical redirects.
* Fix: Add canonical trailing slash redirect for bare mask root requests (/slug -> /slug/) so browser relative URLs resolve within the mask folder.
* Fix: Directly rewrite root-relative links in <a>, <area>, and <form action> to the local mask namespace.
* Fix: Neutralize remote <base> tags that point to external origins.

= 1.0.0 =
* Initial release: Stealth Routing Engine, Mask Registry UI, Asset Dependency Patcher, link masking, header passthrough, SSRF protection, base-tag injection, response caching and native 404 fallback.
