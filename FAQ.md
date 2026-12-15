# FAQ — RHP Guard

**How is this different from a security plugin?**
A plugin runs inside PHP and protects against what it knows. After migration to RHP Press there is no PHP interpreter on the server: an uploaded `.php` file has nothing to run it, and flaws in the interpreter itself (such as CVE-2026-109618/109619) no longer apply to the site.

**Will my site look and work the same?**
That is the goal, and we measure it: we compare the site's responses byte by byte with PHP. In the pilot, 16 of 17 URLs were identical (the 17th differed only by a random captcha). Before migrating you get a report of what works and what we do not migrate yet.

**Can I keep writing posts, uploading images and editing in Divi?**
Yes. The dashboard, media library and Divi Visual Builder work as before.

**What about new plugins and updates?**
New code does not go onto the server directly: it is checked and the program is rebuilt. Nothing foreign gets in through the back door.

**What hosting do I need?**
Ideally your own VPS. Some shared hosting plans can run the program; we check your specific plan.

**Do you promise 100% security?**
No. No honest vendor does. We remove a whole class of attacks (PHP code execution), the audit shows what migration does not fix (for example weak passwords or outdated plugins), and the login brake and upload quarantine work from day one.

**Is the code open?**
No. This repository is a product card.

**Where do I start?**
With an audit: [rhpguard.io/en-audit](https://rhpguard.io/en-audit). Contact: help@rhpguard.io

**Who makes it?**
RHP Guard and RHP Press were created by Sebastian Markowski ([@seboszka](https://github.com/seboszka)) and are developed by ATRUOS sp. z o.o., Wroclaw, Poland.
