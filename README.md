# WordPress Plugin Security Scanner

**Free scanner for WordPress plugin code — find XSS, SQL injection, unescaped output, missing nonces, and CVE-known vulnerabilities in any plugin zip.**

[![Run the scanner](https://img.shields.io/badge/Run%20Scanner-royalplugins.com-blue?style=for-the-badge)](https://royalplugins.com/tools/wordpress-plugin-security-scanner/)

## About

The WordPress Plugin Security Scanner is a free static-analysis tool that audits WordPress plugin code for security issues. Upload any plugin zip or point it at a WordPress.org plugin slug and get a categorized report covering the vulnerability classes that actually affect WordPress sites — cross-site scripting from unescaped output, SQL injection from raw `$wpdb` queries, missing nonce verification on admin actions, capability-check gaps, and matches against the WPScan vulnerability database.

The scanner runs entirely in the browser-hosted tool on royalplugins.com. No plugin source leaves the server beyond the scan itself, no account required, no tracking. Useful before installing a plugin on a production site, during plugin review for your own code, or as a quick audit of a plugin you inherited from a previous developer.

Findings are tagged by severity (Critical / High / Medium / Low / Info) with CWE references and file:line citations. Every finding includes a short fix recommendation so the report reads as an actionable punch list rather than a wall of warnings.

## What it catches

- Cross-site scripting (XSS) — unescaped output in templates and admin pages
- SQL injection — raw `$wpdb->query()` and `$wpdb->get_*` with variable interpolation
- Missing nonce verification on `wp_ajax_*` and `admin-post.php` handlers
- Missing capability checks on state-changing actions
- File inclusion vulnerabilities — dynamic `include`/`require` with user input
- Hardcoded secrets — API keys, tokens, and credentials committed to source
- Insecure cryptography — `md5()` for integrity, `==` for signature comparison, missing `hash_equals()`
- CVE-known vulnerabilities — matched against the WPScan plugin vulnerability database
- WordPress coding-standard security rules (subset of PHPCS WordPress Security sniffs)

## More Free WordPress Tools

- [WordPress Security Scanner](https://royalplugins.com/tools/wordpress-security-scanner/) — Scan any live WordPress site
- [SSL Checker](https://royalplugins.com/tools/ssl-checker/) — Check SSL certificate status
- [HTTP Headers Checker](https://royalplugins.com/tools/http-headers-checker/) — Inspect HTTP response headers
- [Schema Validator](https://royalplugins.com/tools/schema-validator/) — Validate structured data markup

## Royal Plugins

- [GuardPress](https://royalplugins.com/guardpress/) — WordPress security hardening
- [SiteVault](https://royalplugins.com/sitevault/) — WordPress backups and migration
- [ForgeCache](https://royalplugins.com/forgecache/) — Caching and performance
- [SEObolt](https://royalplugins.com/seobolt/) — SEO toolkit for WordPress

## Disclaimer

The Plugin Security Scanner uses static analysis and known-vulnerability matching. Static analysis catches a large portion of common flaws but cannot detect all runtime or logic vulnerabilities. A clean scan is not a guarantee of security — use alongside manual review, penetration testing where appropriate, and defence-in-depth at the WordPress, server, and network layers.

---
<p align="center">
  <strong>Built by <a href="https://royalplugins.com">Royal Plugins</a></strong><br/>
  Lightweight, security-first WordPress plugins.<br/>
  © 2026 Royal Plugins. All rights reserved.
</p>
