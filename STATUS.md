# Status — RHP Guard / RHP Press

Created by Sebastian Markowski ([@seboszka](https://github.com/seboszka)).

Dated milestones. Only things verified by measurement or test; plans are marked as plans.

Last update: **15 Dec 2026**

## 15 Dec 2026

- New page [PHP in Rust](https://rhpguard.io/php-in-rust): the RHP engine compiles PHP 8.5 to a native Rust program before deployment — no interpreter, no virtual machine on the server.
- Compatibility library: **350,000+** test cases compared with real PHP 8.5.12, including 102,400 regular-expression comparisons on 810 patterns (every WordPress pattern) and 13,923 date and time-zone cases.
- In the lab, beyond the pilot site: WooCommerce, Elementor, Yoast SEO, SEOPress and Contact Form 7 run through the engine.
- RHP Press has its own product card: [rhpguard/rhp-press](https://github.com/rhpguard/rhp-press).

## WordPress vs RHP Press (5 Dec 2026)

The same test site (a service business on WordPress with the Divi builder), the same server, each version limited to 2 CPU cores like a cheap VPS. Load generated on the server itself with `ab` (keep-alive, gzip), 10 s per level.

| What | WordPress (PHP 8.5) | RHP Press |
|---|---|---|
| Preparing one page | about 250 ms | under 1 ms |
| Most pages per second | 7.5 | over 100,000 |
| 64 clients at once: 99% of answers within | 9.1 s | 2 ms |
| 64 clients at once: pages per second | 2.9 | 63,600 |
| Errors during the test | 0 | 0 |
| PHP when a visitor opens a page | yes | none |
| Pages identical to the original | — | 179 of 180, byte for byte (exception: a random captcha) |

Measured without the network and HTTPS; in a browser, network time, images and scripts come on top. WordPress with a caching plugin would do better than here. Login, the dashboard and forms are served for now by our program translated from PHP, also with no PHP on the server.

## Key numbers (November 2026)

| What | Result |
|---|---|
| Pilot on a real business site (WordPress + Divi theme) | **16 of 17** checked URLs byte-identical to PHP 8.5; the 17th differs only by a random captcha |
| Image upload in the dashboard (thumbnails, Divi cache) | **27 of 27** new files byte-identical to PHP |
| Divi Visual Builder: open, save, page after save | identical to PHP |
| WebP images (write and read) | **224/224** lossy files (138 with transparency) and **47/47** lossless files byte-identical to PHP 8.5 |
| JPEG and PNG thumbnails | byte-identical to PHP 8.5 |
| PHP processes on the server after migration | **0** |
| Page served from the program's cache | about **0.4 ms** |

Pages computed live are still slower than in PHP today. We measure speed on your site before the migration decision.

## Log

- **5 Dec 2026** — RHP Press (the new name of RustyPress) serves the visitor pages of the pilot site: all 152 addresses from the site's own traffic counter answer, 147 of them straight from ready pages. Load test against PHP on the same 2 cores: see the table above.

- **29 Nov 2026** — Full WebP support: our own Rust implementation writes files identical to PHP 8.5, with transparency and lossless. Uploading WebP images in WordPress no longer needs conversion to JPEG.
- **28 Nov 2026** — Upload quarantine: a file whose content does not match its extension, or that contains PHP code, never reaches the site — it goes to quarantine with a log entry. Verified on a copy of the pilot site.
- **28 Nov 2026** — Login brute-force brake (wp-login and XML-RPC): after several failed attempts from one address the server answers "too many attempts" without running the site; the block grows with repeated bursts.
- **28 Nov 2026** — Divi Visual Builder works on the migrated site exactly as in PHP.
- **28 Nov 2026** — Editor workflow test on the pilot site (login, new post, media, editing in Divi) compared step by step with PHP.
- **November 2026** — JPEG/PNG thumbnails from our image library identical to PHP; safe data directories: uploaded files are never executed.
- **November 2026** — Read-only audit: every file compared with the official release of WordPress, plugins and themes; accounts, sessions, application passwords, weak passwords, outdated plugins. The report never claims a site is "clean".
- **22 Oct 2026** — Project start, in response to critical flaws in the PHP interpreter itself (CVE-2026-109618, CVE-2026-109619).

## In progress (plans, not promises)

- Live Guard: alerts for a new administrator, key setting changes, injected scripts (pilot).
- Speed of pages computed live.
- More plugins in the vetted catalog.
