# Trash — WordPress Security Research

Independent WordPress security researcher. I find vulnerabilities by reading
plugin code and proving each finding end to end in an isolated local lab —
no live sites are tested.

Three vulnerabilities found by Trash have been validated by Patchstack. The
writeups below document them.

## Published writeups

- [Paid Member Subscriptions <= 3.1.6 — Unauthenticated Blind Shortcode Execution (CVE-2026-148753)](writeups/2026-12-paid-member-subscriptions-3.1.6.md)
- [MC4WP: Mailchimp for WordPress <= 4.15.0 — Unauthenticated Arbitrary Shortcode Execution via Dynamic Content Tag](writeups/2026-12-mc4wp-4.15.0.md)
- [The Plus Addons for Elementor Lite <= 6.6.4 — Subscriber Display-Name Arbitrary Shortcode Execution](writeups/2026-12-plus-addons-elementor-lite-6.6.4.md)

## Notes

- Findings currently under active vendor disclosure are not published here
  yet. They will be added only after a fix is released.
- Every proof in these writeups was produced in an isolated local lab
  (WordPress 7.1.5, SQLite). No live site was tested.
- Researcher: Trash — GitHub: [IamTrsh](https://github.com/IamTrsh)
