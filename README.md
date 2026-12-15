# RHP Guard

**A shield for site owners. A wall for attackers.**

RHP Guard audits and cleans WordPress sites, then moves them to **[RHP Press](https://github.com/rhpguard/rhp-press)**: a compiled Rust program that serves the same site **with no PHP interpreter on the server**. Look, URLs, content and the dashboard stay. The door most break-ins use is gone: an uploaded `.php` file has nothing to run it.

**PHP in Rust — compiled, not interpreted.** The RHP engine turns a site's PHP 8.5 code into one native Rust program before deployment: no PHP, no Zend Engine, no virtual machine on the server. Every URL is compared with real PHP 8.5 before the switch. → [rhpguard.io/php-in-rust](https://rhpguard.io/php-in-rust)

Created by **Sebastian Markowski** ([@seboszka](https://github.com/seboszka)).

The code is closed. This repository is a product card, with no source code.

## Why

Most WordPress break-ins end with an uploaded `.php` file that the server executes. Since October 2026 there are also critical flaws in the PHP interpreter itself (CVE-2026-109618, CVE-2026-109619) that fire before any site code runs. Security plugins live inside PHP, so they cannot stop them. Without PHP on the server, this whole class of attacks has nothing to hit.

## What we do

- **Audit** — read-only review of a copy of the files and the database: every file compared with the official release of WordPress, plugins and themes; accounts, sessions, application passwords, weak passwords, outdated plugins. A report with clear findings — never a promise of "clean".
- **Migration** — your WordPress site as a Rust program, with no PHP and no Zend Engine on the server. Content, media and editing (including the Divi Visual Builder) work as before. New code goes through a check and a rebuild.
- **Guard** — changes caught the moment they are written: a new administrator, key settings changed, an injected script. *(pilot)*
- **Built in:** upload quarantine and a login brute-force brake.

## Measured, not promised

- **350,000+** test cases compared with real PHP 8.5 (regular expressions, dates, JSON, images, compression, cryptography and more).
- Real business site in a pilot (WordPress 7.1.5 with Divi): **16 of 17** checked URLs **byte-identical** to PHP 8.5 (the 17th differs only by a random captcha).
- Editor work: an image upload produces **27 of 27** files identical to PHP; the Divi Visual Builder opens and saves exactly as in PHP.
- Images: WebP, JPEG and PNG files byte-identical to PHP 8.5 (WebP: 224/224 lossy, 47/47 lossless).
- **0** PHP processes on the server.
- Pages served from the program's cache: about **0.4 ms**. Pages computed live are still slower than PHP today — we are working on it and measure your site before you decide.

## What's new

- **15 Dec 2026** — [blog](https://rhpguard.io/blog) with practical guides, starting with [PHP in Rust: three approaches](https://rhpguard.io/blog/php-in-rust-three-approaches) (an interpreter written in Rust, a framework rewritten in Rust, or compiling PHP ahead of time); [partner programme](https://rhpguard.io/partners) for referrals, agencies and hosting companies.
- **15 Dec 2026** — new page: [PHP in Rust](https://rhpguard.io/php-in-rust) — how the RHP engine differs from a PHP interpreter; RHP Press gets its own [product card](https://github.com/rhpguard/rhp-press).
- **5 Dec 2026** — WordPress vs RHP Press on the same server: 2.9 vs 63,600 pages per second with 64 visitors at once.
- **29 Nov 2026** — WebP images byte-identical to PHP 8.5, with transparency and lossless.
- **28 Nov 2026** — upload quarantine; login brute-force brake; Divi Visual Builder parity; image upload 27/27 files identical to PHP.

Full log: **[STATUS.md](STATUS.md)** · Questions: **[FAQ.md](FAQ.md)** · Report a vulnerability: **[SECURITY.md](SECURITY.md)**

## Website

- [rhpguard.io](https://rhpguard.io/) — home
- [Audit](https://rhpguard.io/audit) — what we check and what the report looks like
- [PHP in Rust](https://rhpguard.io/php-in-rust) — the RHP engine: PHP 8.5 compiled to native Rust
- [RHP Press](https://rhpguard.io/rhp-press) — WordPress as a Rust program ([product card](https://github.com/rhpguard/rhp-press))
- [Pricing](https://rhpguard.io/pricing)
- [Blog](https://rhpguard.io/blog) — e.g. [PHP in Rust: three approaches](https://rhpguard.io/blog/php-in-rust-three-approaches), [hacked WordPress: the first hour](https://rhpguard.io/blog/hacked-wordpress-what-to-do), [PHP2Shell](https://rhpguard.io/blog/php2shell-cve-2026-109618)
- [Partner programme](https://rhpguard.io/partners)
- [Demo](https://rhpguard.io/demo)
- [Terms](https://rhpguard.io/terms) · [Privacy](https://rhpguard.io/privacy)

## How to start

1. Go to **[rhpguard.io](https://rhpguard.io/)** and order an audit.
2. Get a report: what we checked, what we found, what can be migrated.
3. Decide on the migration. You approve the switch; the previous version stays available to roll back.

Contact: **help@rhpguard.io**

## Who

RHP Guard and RHP Press are created by **Sebastian Markowski** ([@seboszka](https://github.com/seboszka)) and built by ATRUOS sp. z o.o., Wrocław, Poland.

## License

RHP Guard and RHP Press software is the property of ATRUOS sp. z o.o. All rights reserved. See [LICENSE](LICENSE).
