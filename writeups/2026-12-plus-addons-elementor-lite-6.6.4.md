# The Plus Addons for Elementor Lite <= 6.6.4 — Subscriber Display-Name Arbitrary Shortcode Execution

- **Researcher:** Trash
- **Plugin:** The Plus Addons for Elementor Lite
  (`the-plus-addons-for-elementor-page-builder`), 100,000+ active installations
- **Affected versions:** <= 6.6.4
- **Fixed version:** none released at last check (6.6.4 was still the latest version on 2026-12-11)
- **Severity:** Medium, CVSS 3.1: 5.4 (`AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:N`)
- **CWE:** CWE-94 Improper Control of Generation of Code (Code Injection)
- **Role required:** Subscriber (the shortcode then executes for every unauthenticated visitor of the Subscriber's author archive page)
- **OWASP:** A03 Injection
- **Patchstack report:** 2f4b9e6a-17f4-456a-955d-729344240e5e
- **Patchstack status:** Validated by Patchstack; in vendor disclosure

## Summary

The Plus Addons for Elementor Lite <= 6.6.4 allows a Subscriber to achieve
arbitrary registered-shortcode execution for every unauthenticated visitor
of the Subscriber's author archive page. The Subscriber sets their own
display name (via `/wp-admin/profile.php`) to a shortcode, e.g.
`[my-shortcode]`. Brackets survive profile sanitization. On any site whose
Elementor archive template uses the plugin's Post Title widget
(`archivepage` mode) or Breadcrumbs widget, the display name is rendered
verbatim into `the_content`, where WordPress core `do_shortcode`
(priority 11) executes it.

This is an incomplete fix of CVE-2026-144074 / WPSEC-2026-4758
(Unauthenticated Arbitrary Shortcode Execution via Comments and Search
Query, fixed in 6.6.3). Version 6.6.3 encoded brackets only in the
search-query branch; the author-archive branch was missed, and the carrier
is a Subscriber's display name rather than a search query.

## Root cause

`modules/widgets/tp_post_title.php`, `archivepage` mode, filter on
`get_the_archive_title` (6.6.3):

```php
} elseif ( is_author() ) {
    $title = '<span class="vcard">' . get_the_author() . '</span>';   // NO bracket encoding
} elseif ( is_search() ) {
    $title = str_replace( array( '[', ']' ), array( '&#91;', '&#93;' ), get_search_query() ); // Visitor input: no shortcodes. @since 6.6.3
}
```

The widget then outputs `esc_html( $title )`. `esc_html` does not touch
`[` or `]`, so the shortcode text survives into `the_content` and core
`do_shortcode` executes it.

Same shape in `modules/widgets/tp_breadcrumbs_bar.php:1939`:

```php
$crumbs_output .= $before . sprintf( $text['author'], esc_html( $userdata->display_name ) ) . $after;
```

where `$text['author']` is `"Articles Posted by %s"`.

## Impact

Any Subscriber can plant an arbitrary registered shortcode that executes
for every unauthenticated visitor of their author archive. Impact is
confined to shortcodes registered on the site (e.g. shortcodes from other
installed plugins, forms, galleries, Elementor templates), so severity is
Medium.

Preconditions: the site must use the TPA Post Title widget
(`archivepage` mode) or the TPA Breadcrumbs widget in an Elementor
archive template, and the attacker must hold (or self-register, where
open) a Subscriber account.

## Proof summary (isolated local lab only)

Lab: WordPress 7.1.5, Elementor 4.4.2, TPA Lite 6.6.3 (proof run on
6.6.3; verified still live in 6.6.4 — see below).

1. A harmless marker shortcode `[r19tpa]` was registered; it logs its
   execution and returns `R19TPA_EXECUTED`.
2. A Subscriber account was created and its display name set to
   `[r19tpa]` (via `profile.php`, no capability beyond read). No post is
   required: the author archive returns 200 even for a Subscriber with
   zero posts.
3. The site's Elementor archive template contained the TPA Post Title
   widget in `archivepage` mode (or the TPA Breadcrumbs widget).
4. As an unauthenticated visitor, opening `/author/<subscriber>/`:
   - Post Title widget: the marker shortcode executed; page HTML contained
     `<h3 class="tp-entry-title">&lt;span class=&quot;vcard&quot;&gt;R19TPA_EXECUTED&lt;/span&gt;</h3>`.
   - Breadcrumbs widget: the marker shortcode executed; page HTML contained
     `"Articles Posted by R19TPA_EXECUTED"`.
   - A Subscriber with zero published posts also triggered execution.
5. Controls (all on 6.6.3): a Subscriber with a plain display name did not
   trigger execution; the same page with no TPA widget did not trigger
   execution; the search-query carrier `?s=[r19tpa]` did **not** execute on
   6.6.3 (the published fix holds for that branch).
6. Positive controls on 6.6.2: both the search-query carrier and the
   author-display-name carrier executed, confirming the carrier pre-dates
   the 6.6.3 fix and the fix only closed the search branch.
7. Still live in 6.6.4 (released 2026-12-09): both sink files are
   byte-identical between 6.6.3 and 6.6.4; the four other PHP files that
   changed are unrelated. No end-to-end re-run was done on 6.6.4; the code
   evidence is conclusive.

No live site was tested.

## Fix

No fixed version had been released at the last version check
(2026-12-11); 6.6.4 was still the latest version.

Suggested fix (as reported): apply the same bracket encoding used in the
search branch to every other archive-title branch in `tp_post_title.php`
(author, category, tag, taxonomy, post-type archive), and to the author
branch of `tp_breadcrumbs_bar.php`, or encode brackets in the display
name / title immediately before output. A central fix at the point where
the archive title is assembled would cover all carriers, including the
post-title branch (`get_the_title`), which has the same shape for
Contributor-authored titles.

## Timeline

- 2026-12-09: found in the lab; submitted to Patchstack.
- Validated by Patchstack; in vendor disclosure (exact validation date
  not recorded in the source notes).

## Credit

Found and reported by Trash. Patchstack report
2f4b9e6a-17f4-456a-955d-729344240e5e.
