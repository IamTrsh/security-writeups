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

## Advanced Form Integration <= 2.13.1 — Missing Authorization class (fixed in 2.13.2)

Eight findings in one missing-authorization class, all proven end to end
in the lab and reported privately to the vendor in December 2026. AFI
dispatched public Contact Form 7 submissions with no auth check, so a
visitor could run an admin-configured provider action against any
existing account. The vendor confirmed the class, fixed all of it in
AFI 2.13.2, and credited Trash in the changelog.

- [PMPro — Unauthenticated Free Paid Membership](writeups/2026-12-afi-2.13.1-pmpro-add-member.md)
- [GamiPress — Unauthenticated Points and Achievement Manipulation](writeups/2026-12-afi-2.13.1-gamipress-points-achievements.md)
- [LifterLMS — Unauthenticated Free Paid Course Enrollment](writeups/2026-12-afi-2.13.1-lifterlms-enroll-course.md)
- [SureMembers — Unauthenticated Free Paid-Content Access](writeups/2026-12-afi-2.13.1-suremembers-add-to-group.md)
- [MasterStudy LMS — Unauthenticated Free Paid Course Enrollment](writeups/2026-12-afi-2.13.1-masterstudy-enroll-course.md)
- [Academy LMS — Unauthenticated Free Paid Course Enrollment and Victim Unenrollment](writeups/2026-12-afi-2.13.1-academy-enroll-unenroll.md)
- [SliceWP — Unauthenticated Active Affiliate Creation and Commission Diversion](writeups/2026-12-afi-2.13.1-slicewp-add-affiliate.md)
- [WooCommerce — Unauthenticated Free Paid Order, Free Download, and $0.01 Total Override](writeups/2026-12-afi-2.13.1-woocommerce-create-order.md)

Vendor determination, which scopes every writeup above: the vulnerability
is acting on an **existing** account that does not belong to the
submitter. Granting admin-chosen access to a **new** account created by
the form is intended behaviour (a site-owner decision), not a
vulnerability.

Fix, as confirmed by the vendor: one authorization rule now covers every
local AFI action that changes WordPress data. An action targeting an
existing account, record or author runs only on behalf of the logged-in
user who submitted the form, unless that user already holds a matching
WordPress capability. Actions always run during the submission request,
so the check cannot be bypassed through a background queue. The same
review also fixed actions this research never reported and never
lab-proven — The Events Calendar (Update/Delete Event now needs
permission to edit or delete that event), Gravity Forms (Update
Entry/Add Note now needs entry ownership or entries capability), and
bbPress (posting on behalf of another member is blocked) — so they are
noted here only as class-wide impact and have no separate writeups.

## Notes

- Findings currently under active vendor disclosure are not published here
  yet. They will be added only after a fix is released.
- Every proof in these writeups was produced in an isolated local lab
  (WordPress 7.1.5, SQLite). No live site was tested.
- Researcher: Trash — GitHub: [IamTrsh](https://github.com/IamTrsh)
