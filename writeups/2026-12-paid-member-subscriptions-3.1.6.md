# Paid Member Subscriptions <= 3.1.6 — Unauthenticated Blind Shortcode Execution

- **Researcher:** Trash
- **Plugin:** Paid Member Subscriptions (`paid-member-subscriptions`)
- **Affected versions:** <= 3.1.6
- **Fixed version:** 3.1.7 (changelog credits Trash for the fix)
- **CVE:** CVE-2026-148753
- **Severity:** Medium (blind primitive; see Impact)
- **Role required:** Unauthenticated
- **OWASP:** A03 Injection
- **Patchstack status:** Validated by Patchstack; passed to the vendor for disclosure

## Summary

Paid Member Subscriptions 3.1.6 incompletely fixed the vendor-acknowledged
"login and success messages are no longer read from the URL"
shortcode-execution issue. The token-based fix for the `login_error` and
`pmsscsmsg` message values is sound, but two other URL-controlled values
still reached block-rendered form HTML unencoded, and WordPress core
re-scanned that HTML for shortcodes. An unauthenticated visitor could get
arbitrary registered-shortcode callbacks executed by visiting a crafted
link. No victim click and no login were needed.

## Root cause

The 3.1.6 fix moved `login_error` and `pmsscsmsg` to a server-side
token/transient lookup (`pms_get_redirect_message()`), so those sinks were
closed. Two reflections were missed:

**Vector 1 — `redirect_to` into the login form hidden field.**
`includes/class-shortcodes.php:435-436`:

```php
if( !empty( $_GET['redirect_to'] ) ) { $args['redirect'] = esc_url_raw( $_GET['redirect_to'] ); }
```

rendered at line 565 as a hidden input value. `esc_url_raw` / `esc_url`
keep a bare `[shortcode]` value (it becomes `http://[shortcode]`) and do
not encode brackets.

**Vector 2 — `discount_code` POST into the discount input value.**
`includes/features/discount-codes/index.php:176,193`:

```php
$discount_code_value = !empty( $_POST['discount_code'] ) ? sanitize_text_field( $_POST['discount_code'] ) : '';
```

`sanitize_text_field` and `esc_attr` both keep `[`, `]`, spaces and single
quotes, so full shortcode syntax survives. This vector needs one paid plan
and one active discount code so the discount box renders.

**Why the shortcode executes:** a PMS Gutenberg block renders during
`do_blocks` (priority 9 on `the_content`) by calling `do_shortcode()` inside
its render callback. The rendered form HTML becomes part of the post
content, and WordPress core `do_shortcode` runs at priority 11 and
re-scans it. Classic `[pms-login]` / `[pms-register]` shortcode pages do
not re-scan, so they are not affected.

**Why it is blind:** inside `do_shortcode`, `do_shortcodes_in_html_tags()`
executes the callback found in the quoted `value="..."` attribute, then
passes the result through `wp_kses_one_attr()`. For an `<input>` element
that returns empty, so the callback runs server-side but its output is
discarded. The attacker cannot see output; impact comes from callback
side effects.

## Impact

Unauthenticated arbitrary shortcode execution, blind. The reachable
callback set is every shortcode registered on the site (109 in the lab).
Concrete side effects proven end to end in the lab:

- `[xyz-ips snippet=NAME]` executes stored PHP (Insert PHP Code Snippet
  plugin, with an active snippet).
- `[su_feed url=http://attacker/feed]` forces the site server to GET an
  attacker-chosen public URL and writes a cache entry to the database
  (Shortcodes Ultimate).
- Bare `[newsletters_subscribe]` writes a transient to the database.
- `[um_loggedout][inner][/um_loggedout]` chains an enclosed shortcode.

Vector 1 cannot carry attributes (a space becomes `%20`, breaking the
tag); vector 2 carries attributes and enclosed content. The 3.1.5 sinks
this fix replaced rendered into text nodes, so their output was visible;
these two are blind, which is weaker and is stated as such.

## Proof summary (isolated local lab only)

Lab: WordPress 7.1.5, SQLite, isolated copy on `127.0.0.1:8084`. Marker
shortcode `[r8marker]` wrote a line to a file on execution and returned
`R8MARKER_EXECUTED`.

- Vector 1: `GET /login-block/?redirect_to=[r8marker]` — 1 execution.
  Same URL on the classic `[pms-login]` page — 0 executions (control).
  `?redirect_to=[r8marker]` on the Account block (logged-out view) — 1
  execution. URLs with a scheme, host or path had their brackets
  percent-encoded (`%5B`/`%5D`) and did not execute.
- Vector 2: `POST /register-block/` with `discount_code=[r8marker]` — 1
  execution. With attributes (`[r8marker foo='bar']`) and enclosing
  content (`[r8marker]INNER[/r8marker]`) — 1 execution each. Classic
  `[pms-register]` page — 0 executions (control).
- 3.1.5 baseline: the old `login_error` / `pmsscsmsg` payloads executed on
  block pages and not on classic pages, proving the mechanism. On 3.1.6
  all six pages with the old payloads showed 0 executions, and a genuine
  token control showed only the fixed error text.
- Logged-in Subscriber and admin on the login/account blocks — 0
  executions (the form is hidden when logged in). No victim click is
  needed; the attacker triggers the callback themselves.

No live site was tested.

## Fix

Fixed in 3.1.7. The vendor changelog credits Trash for the
CVE-2026-148753 fix. The fix was retested in the lab and holds, with no
residual found.

Suggested fix (as reported): apply the same bracket encoding the vendor
already uses for messages (`pms_encode_shortcode_brackets()`) to
`$args['redirect']` in `login_form()` and to `$discount_code_value` in the
discount box before output; better still for `redirect_to`, only accept
values that parse as a real URL with an allowed host/scheme.

## Timeline

- 2026-12-08: found in the lab; reported to Patchstack.
- 2026-12-08: Patchstack validated the report and passed it to the vendor
  for disclosure.
- 2026-12-10: fixed in 3.1.7 (changelog credits Trash).
- 2026-12-11: fix retested in the lab; fix holds, no residual.

## Credit

Found and reported by Trash. CVE-2026-148753.
