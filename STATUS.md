# Status — RHP Guard / RustyPress

Dated milestones. Only things verified by measurement or test; plans are marked as plans.

Last update: **29 Nov 2026**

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
