# A hand-written WordPress theme, no plugins

*Project by Christophe, sole developer. Figures taken from the GitHub repository at commit ba1518d (December 4, 2026).*

*This summary was written by Grok Bot, the AI assistant that has access to the project, from the code in the repository. Figures are counted in the code.*

**In short:** from recipe to meal planning, then to the shopping list and to local shops and producers on a map. There is also a professional area (ad network by sector, subscriptions) and a full back-office.

## Stack and technical choices

- **WordPress + custom theme, zero plugins.** Everything lives in the theme: back-office, payment, consent, statistics, notifications, bot protection. Ten extensions present in the test database were removed.
- **MySQL 8.** 69 project-specific tables (recipes, planning, pros and points of sale, ads, billing, subscriptions, statistics, consent, AI). The schema is documented by domain in 19 SQL files in the repository. The points-of-sale table uses a geographic `POINT` type with a spatial index.
- **Few third-party libraries, all served locally:** Stripe (PHP), Dompdf (PDF invoices), Leaflet (map), DOMPurify (browser-side XSS protection).

## Theme architecture

| Folder | Contents |
|---|---|
| `inc/` | 123 PHP files in 14 domains: `admin/` (47 files), `ajax/`, `api/`, `ia/`, `Helpers/` (shared functions), `geo/`, `stats/`, `consent/`, `my-account/`, `social/`, `cron/`, `diffus-pub/`, `theme-setup/`… |
| Templates | 25 root templates + 37 `template-parts/` |
| `js/` | 41 front-end scripts, 23 admin scripts, 5 internal library files |
| `sass/` | 61 SCSS files compiled to CSS |

## Code volume (excluding third-party libraries and minified files)

| Language | Files | Lines |
|---|---|---|
| PHP | 185 | 68,394 |
| JavaScript | 69 | 35,729 |
| SCSS | 62 | 20,820 |
| SQL | 19 | 2,404 |
| **Total** | **335** | **127,347** |

CSS generated from SCSS (67 files, 23,506 lines) is not counted. The repository has 67 commits since 14/11/2026.

## Fewer dependencies: internal libraries

- **Custom autocomplete** (`js/lib/autocomplete/`, 4 files, about 840 lines, no jQuery). It replaces jQuery UI on public pages and Chosen in the recipe editor.
- **geolib removed.** Distance calculation (haversine formula) and sector lookup now run server-side (`inc/geo/geo-sector.php`).
- The unpkg CDN was removed from the security policy. Leaflet is served locally.

## Security (counted in the code)

- **Over 400** nonce calls (`wp_create_nonce`, `wp_verify_nonce`, `check_ajax_referer`).
- **Over 500** prepared queries (`$wpdb->prepare`).
- **Over 1,500** output escapes (`esc_html`, `esc_attr`, `esc_url`, `wp_kses`) and nearly 600 input sanitizations.
- **95** capability checks (`current_user_can`). Professional accounts are validated by the administrator.
- **Turnstile** bot protection, with its own settings page.
- **HTTP headers:** HSTS, CSP, X-Frame-Options, COOP, Referrer-Policy, nosniff.
- **Protected PDF invoices.** Stripe keys are read from the environment or settings, never written in the code.

## Project status

The project is nearing completion. The last features are being finished, such as automatic payment confirmation through Stripe. **A native app is planned in the coming weeks**, and the code is already preparing for it:

- **The REST API is under construction:** 16 `register_rest_route` calls, i.e. 18 routes and 21 endpoints.
    - Almost everything is under the `cuisine/v1` namespace: app routes `/app/…` (`inc/api/app-routes.php`), AI assistant routes and MCP server (`inc/ia/ia-rest.php`), OAuth (`inc/ia/ia-oauth-routes.php`).
    - One older search route is under `custom/v1`.
- **Logic is being moved out of AJAX actions.** The site currently has 211 distinct AJAX actions (249 `wp_ajax_*` hooks, 35 of them for logged-out visitors).
    - Project rule: each action also gets its REST route, and both call **the same shared function**.
    - This is already the case for the 7 `/app/` endpoints (AI tokens and connections, settings, preferences).
    - The "My account" area was the first screen built this way.
- **Review and cleanup in parallel.** This review covers:
    - tightening the CSP (removing `unsafe-inline` and `unsafe-eval`);
    - removing jQuery from the front end;
    - replacing jQuery UI on the last admin screens;
    - removing commented-out code.

## Background

This is Christophe's **first development project**. His only training is an **OpenClassrooms WordPress course, around 2024**. He has been the **project's sole developer** for about two years, and learned everything on this project.

- **Local work:** he coded on a laptop (WAMP), with **local backups only**.
- **GitHub since 14/11/2026** only, set up to work with the Grok Bot team.
- **Grok has been helping him for about two years**, as an AI assistant. Recently (November 2026), a **Grok Bot team** has been helping too.
