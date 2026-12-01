# Testing

What this add-on touches, where it can go wrong without saying so, and how each of those is
checked. For whoever changes it next.

## Surfaces

| type | name |
|---|---|
| API route | `admin-api/error-log/` → `Api\Controller\ErrorLog` |
| API route | `admin-api/add-ons/` → `Api\Controller\AddOns` |
| API route | `admin-api/cron/` → `Api\Controller\Cron` |
| API route | `admin-api/jobs/` → `Api\Controller\Jobs` |
| API route | `admin-api/options/` → `Api\Controller\Options` |
| API route | `admin-api/config/` → `Api\Controller\Config` |
| API route | `admin-api/error-entries/` → `Api\Controller\ErrorEntries` |
| API route | `admin-api/online/` → `Api\Controller\Online` |
| API route | `admin-api/ip-users/` → `Api\Controller\IpUsers` |
| API route | `admin-api/logs/` → `Api\Controller\Logs` |
| API route | `admin-api/user-upgrades/` → `Api\Controller\UserUpgrades` |
| API route | `admin-api/user-upgrade-records/` → `Api\Controller\UserUpgradeRecords` |
| API route | `admin-api/moderators/` → `Api\Controller\Moderators` |
| API route | `admin-api/administrators/` → `Api\Controller\Administrators` |
| API route | `admin-api/approval-queue/` → `Api\Controller\ApprovalQueue` |
| API route | `admin-api/log-entries/` → `Api\Controller\LogEntries` |
| API route | `admin-api/reports/` → `Api\Controller\Reports` |
| API route | `admin-api/activity/` → `Api\Controller\Activity` |
| API route | `admin-api/validate/` → `Api\Controller\Validate` |
| API scope | `hampel_admin_api:error_log`, not usable with OAuth clients |
| API scope | `hampel_admin_api:logs`, not usable with OAuth clients |
| API scope | `hampel_admin_api:add_ons`, not usable with OAuth clients |
| API scope | `hampel_admin_api:jobs`, not usable with OAuth clients; both the cron and the jobs endpoint |
| API scope | `hampel_admin_api:options`, not usable with OAuth clients |
| API scope | `hampel_admin_api:config`, not usable with OAuth clients |
| API scope | `hampel_admin_api:online`, not usable with OAuth clients |
| API scope | `hampel_admin_api:user_upgrades`, not usable with OAuth clients |
| API scope | `hampel_admin_api:approval_queue`, not usable with OAuth clients |
| API scope | `hampel_admin_api:reports`, not usable with OAuth clients |
| API scope | `hampel_admin_api:activity`, not usable with OAuth clients |
| API scope | `hampel_admin_api:validate`, not usable with OAuth clients |
| API scope | `hampel_admin_api:values`, not usable with OAuth clients; values on the options and config endpoints, with either of their scopes |
| API scope | `hampel_admin_api:error_detail`, not usable with OAuth clients; with core's `viewLogs` |
| API scope | `hampel_admin_api:ips`, not usable with OAuth clients; with core's `user` |
| API scope | `hampel_admin_api:upgrade_records`, not usable with OAuth clients; with core's `userUpgrade` |
| API scope | `hampel_admin_api:staff`, not usable with OAuth clients; with core's `user` for the moderators; the administrators need a super administrator instead, as in the control panel |
| API scope | `hampel_admin_api:log_entries`, not usable with OAuth clients; with core's `viewLogs`; the admin log needs a super administrator as well, as in the control panel |
| code event | `hampel_admin_api_redaction` — an add-on declares its secrets |
| code event listener | `hampel_admin_api_redaction` → `Listener::adminApiRedaction`, this add-on's own declaration |
| code event | `hampel_admin_api_validate` — an add-on declares its checks for the validate endpoint |
| code event listener | `hampel_admin_api_validate` → `Listener::adminApiValidate`, this add-on's own checks; the probe is not marked for the API |
| other add-ons' listeners | for both events, restored by `Setup` after an install or a rebuild, from each add-on's release data |
| admin permission | `hampelAdminApi` — *Use the Admin API*, the one permission; a key reads what its selected scopes allow |
| template modification | `hampel_adminapi_api_key_scopes` on admin `api_key_edit` — lists this add-on's scopes apart, counts first and member data after |
| admin log | a row for every member lookup, through core's `logAdminRequest()` |
| phrases | 29 — the seventeen scope descriptions, the permission title, nine errors, two headings for the API key page |

| CLI command | `admin-api:config`, `admin-api:validate` |
| CLI command | `admin-api:fault-arm`, `admin-api:fault-clean`, `admin-api:fault-list` |
| table | `xf_hampel_admin_api_fault` — what the fault commands planted |
| XenForo | 2.2.0 or later; seven 2.3-only features are guarded where they are used |
| config key | `hampelAdminApi.faults`, `hampelAdminApi.redact` and `hampelAdminApi.show` in `config.php` |

No class extensions, code event listeners, template modifications, templates, options, entities,
cron entries, JS or LESS. `Setup.php` creates the one table on install; on uninstall it cleans
every fault batch and drops it. Its post-install, post-upgrade and post-rebuild hooks withhold the
scopes from OAuth clients.

## Fragile points

**Every refusal is a 403, so a test asserting only the status proves nothing.** Three gates and
core's own checks all deny with the same code. Each authorisation test asserts on the message, and
`tests/TestCase.php` grants the acting user permission to view the board — without that grant
core refuses first, with the same message the third gate uses, and the gate's tests pass with the
gate deleted.

**`\XF::apiKey()` is never null.** With no key it is a fallback key of type `guest`; with an OAuth
token it is that same fallback while the visitor is the token's user. The first gate therefore
tests for an access token as well as the key type. Testing `is_super_user` alone lets an
administrator's OAuth token through.

**Core's `assertAdminPermission()` returns early when the request bypasses permissions.** The
third gate does not call it. If it is ever "simplified" to do so, it becomes dependent on the
first gate having run.

**Core lowercases an API scope id.** The scope is spelled in lower case everywhere for that
reason; a mixed-case id imports as a different string from the one the code asks for.

**A test must only ever add rows, and never empty a table to get a known state.** The suite runs
against the forum's real tables inside a transaction. `emptyTable()` is a `TRUNCATE`, which is DDL:
it commits the transaction on the spot, so the table stays empty and everything the test wrote
before it becomes permanent. On 2026-10-07 a job queue test did exactly that and removed a
development forum's two queued jobs, cron's own among them, which then had to be put back by
hand. Queue rows under a class or id no real row uses and assert on those; where a value has to
beat every real row, date it at the start of 1970.

**XenForo does not record when a cron entry last ran.** `xf_cron_entry` holds `next_run` only. The
cron endpoint therefore reports overdue entries and the last run of the `cron` job, and cannot
answer "did this entry run last night" directly.

**`xf_failed_job` is written only in debug mode.** An empty table on a production forum is not
evidence that no job failed, which is why the response carries `failed.recorded`.

**The job queries name their columns too.** `execute_data`, `unique_key` and a failed job's
`exception` are where member data sits.

**A failed job's exception is one string with the message in the middle**, between the class and
the file. So the file cannot be trusted by shape: a message can end in something that looks like
` in path:line`. A path under the install is believed only if that file exists; one outside it is
reduced to a name that must look like a PHP file's; and the *last* ` in ` on the line is taken,
because a message can contain one. The tests plant forged locations of each kind.

**The name rule is two patterns because case means two things**, and the first version had one.
A single case-sensitive pattern matched `password` and missed `smtpLoginPassword`, `clientSecret`,
`accessToken`, `globalSalt` and `slackWebhookUrl` — every credential word that follows another
word in a camel-case name. Nothing leaked, because each of those was also on the declared list,
which is the layers doing what they are for; but the rule that is supposed to catch an
*undeclared* secret was not working, and only its own unit test showed it. Words are matched in
any case; `Key`, `Dsn` and `Login` keep their case, because there the capital is the word
boundary.

**The name rule has been too eager three times, and each is now a test**: `imageProxyBypass`
(ends in "pass"), `ban_user` (ends in "user"), and `hampelPrivateSiteHomeMessage` (contains
"private"). The fix each time was to narrow that pattern. A false positive only hides a value;
check the list of innocent names in `RedactorTest` before widening anything.

**An empty secret is withheld like a full one, and its redaction says `set: false`.** The first
version did the opposite, on the reasoning that reporting a blank password as redacted reads as a
password being set. A session using the API through a client then read a blank SMTP password
returned as `""` as a secret that had been *shown*. Both readings are wrong, and `set` on the
redaction is what removes them. An untrusted add-on's empty text is withheld the same way.

**No add-on is trusted by being listed, except XenForo's own.** The first version listed every
first-party add-on on the development forum with the secrets read off its option names. The list
came out the same day: it put add-on names in a public file, and each entry was one person's
reading of somebody else's options. A test fails if any id that is not an official add-on's is
added to `Registry::OPTIONS`.

**An add-on named only in an error's message is attributed from it, as a fallback.** Reported
from a forum whose whole log was a missing class extension and a missing autoload file, both
attributed to nobody: XenForo fails on those inside the core, before the add-on runs, so the trace
cannot name it. The fallback applies only to an error raised in the core whose trace names no
add-on, reads the first 500 characters of the message, and keeps the result only if it is an
installed add-on's id. `from_message` and `origin_basis` say when an answer rests on it. On the
development forum's 87 errors it changed nothing, which is the false-positive check available.
Proved from the `1.0.0a4` zip on XenForo 2.2.19 Patch 2 with PHP 7.4, upgrading from `1.0.0a3`
with the two shapes and a third naming nothing installed planted in the log: before the upgrade
all three had no originating add-on; after it the two were attributed from the message, the
third was not, and the summary still carried no message text.

**An error entry returned a Slack webhook URL whole.** Found on a real forum on 2026-10-10: an HTTP
client's exception quotes the URL it called, the add-on returned the message verbatim, and the
same forum's options endpoint withholds that kind of value as a known secret. The webhook was a
dead one. Entries are now scrubbed - the forum's own secret values by exact match, URLs that carry
a credential, and token shapes - and say how much was removed. Run over the development forum's 89
real errors the scrubber changed none, which is the false-positive check available; a forum with
secrets in its log is the check that it removes them, and only the planted cases have shown that.
Proved from the `1.0.0a5` zip on XenForo 2.2.19 Patch 2 with PHP 7.4, upgrading from `1.0.0a4`: an
entry quoting a made-up webhook URL, a URL with a login, a token parameter and a value the forum
held as its Akismet key came back whole before the upgrade and with all of them removed after it,
from the message, the trace and the request; an ordinary entry with a thread URL in its message
came back unchanged.

**A login's username took the site's name out of paths.** Found on a development forum on
2026-11-07 by the MCP test session: its SMTP login was its directory's name, so every path in an
entry came back with `[withheld]` where the site's directory was, and counted as scrubbed. A username is withheld
from the settings as half of a login, and is often the site's own name, as a database user named
for the site is. The scrubber no longer looks for a username; its password is still removed.
`ErrorEntriesTest` and `SecretValuesTest` pin both halves.

**`Seed/ErrorSecretsSeeder` plants those cases on demand**, thirteen kinds of them, each credential
made at run time and beginning `zSEED` and its kind. It needs `Hampel/Seeder`, so it runs in a
2.3 sandbox with the working copy mounted (mode 1), never on a forum where another add-on
forwards the error log:

```bash
php cmd.php seeder:run Hampel/AdminApi:ErrorSecrets --batch=adminapi-secrets -p each=2
php cmd.php seeder:clean adminapi-secrets --force
```

Ask the entries endpoint for each entry and look for `zSEED` in the answer; the class's docblock
lists the kinds and the one that is checked differently. **Its first run, on 2026-10-23, found
eight of the thirteen getting through.** Each kind was built as an unsaved entry and passed
through the endpoint's own `describeEntry()`, so nothing was written. Five kinds were removed
completely: a webhook in a message, a URL with a login, a hostless URL with one, a Slack token
in a trace, and a webhook among the posted fields. Eight got through:

- a token in the query string, which core also records under `_GET`, where its name is not read;
- a client secret posted under a name that says so, for the same reason;
- `Authorization: Bearer` and `Basic` headers quoted in a message;
- `"api_key":"…"` in a JSON body, and `password: …`;
- a private key, of which only the `BEGIN` line was removed;
- a JWT, whose signature segment was left behind.

**All eight were fixed the same day**, each by a narrow rule, and each is pinned in
`TextScrubberTest` or `ErrorEntriesTest`; the new tests fail on the old scrubber. A field in a
request named like a credential is withheld whole, as `Redactor::isSecretName()` judges a name;
`name: value` and `"name": "value"` are read for the names that cannot be ordinary words, with
MySQL's `using password: YES` left alone; an authorisation header's credential, a private key from
its first line to its last, and a JWT's signature all go. The false-positive check was every
entry in four forums' logs on this box, 563 in all: none of the new rules matched any of them.
That is weaker than it sounds for the request rule, since none of those entries had any query
or form fields.

**The sandbox run found a ninth, which the probe could not.** On 2026-10-24 the seeder ran
through `seeder:run` on XenForo 2.3.13 with PHP 8.3, the working copy mounted, and the same 26
rows were saved on 2.2.19 Patch 2 with PHP 7.4 from the release zip; each signature was then
asked for over HTTP with `request=1`. Twelve kinds came back clean on both. `password: <value>`
came back as `[withheld]: <value>`: a sandbox's database password is `password`, the forum's own
secrets are looked for first, and that took the name out before the name rule could see it. The
development forum's password is not a word, which is why the probe passed. A forum secret that
reads as a credential's name is now looked for last; after that, 0 of 42 entries returned leaked
on either line, with 48 values scrubbed. The scrubber's patterns were exercised on PHP 7.4 by the
same run, and every file in the zip lints there.

**The URL rule had to learn what a page address looks like.** Its first version cut
`/threads/a-long-thread-title.1234/` down to the host, because a long slug is as varied as a
token. Lower-case words joined by hyphens are now left alone.

**The values sweep is the test to trust.** `ValuesTest` asks for every real option on the forum in
values mode and fails if any declared secret came back, if anything returned is named or shaped
like a credential, or if an untrusted add-on's text was returned, at any depth, other than a
checkbox kept as `"0"` or `"1"`. It runs against whatever the
forum holds, so it is only as good as the forum: on one with few secrets configured it proves
little, and the masked review below is the complement.

**Who is online groups on the address and never returns it.** XenForo keeps one session per guest
address, which is why the size of the largest network is the figure that shows a swarm.

**What an option or a setting discloses in the shape tier is decided in one place, `ValueShape`,
by type — plus one lookup.** Loosening it — showing a string because its name looks harmless, raising the number
ceiling — is how a credential reaches a response. The lookup is `describeChoice()`: a string is
returned when it equals a choice the option's definition lists, compared exactly. The options
test walks every real option on the forum, recomputes each option's choices and declared members
from `xf_option` itself, and fails if a string came back that is not on its own list or a member
that is not declared. The config test fails on any string at all, and searches the response for
the forum's own database password.

**A select option's choices are written `value=label`, sometimes with spaces round the equals
sign.** XenForo's own parser handles both; a hand-written pattern that expects none will call a
correct result wrong, as the test's first version did.

**`value: null` is ambiguous without `disclosed`.** A withheld string and a real null both carry
it. A consumer that reads `value` alone will report every string option as empty.

**Config key names are returned.** A map is followed and its keys become part of the dotted key.
A list is not followed, and that distinction is what stops a list of hostnames becoming keys.

**The summary query names its columns.** `SELECT *`, or one more column added for convenience, is
how a message or a request reaches the response. One test encodes the whole response and searches
it for values planted in the columns that must not appear.

**A helper on a command must not be called `run()`**, which is the command's own public method;
`Validate` renders through `rows()`. And the report trait writes grey through `muted()`, never a
grey tag, which an older XenForo console throws on.

**`validate`'s probe depends on XenForo logging an error raised from the command line**, which
2.3.0 does not do. There the probe is a warning that says so, not a failure: the add-on is not
what is broken.

**A job's class name has to be the right shape even when the class does not exist.** XenForo checks
for a `\Job\` segment before it looks for the class. The first missing-job fault was named
outside that pattern: instead of being skipped as a missing job, it threw out of the queue
runner, abandoned the rest of that run, and was re-queued to do it again every fifteen minutes.
Only a real queue run showed it — the suite plants the row and reads it back as `stalled`, which
worked. The name is now `…\Job\NoSuchJob`, and takes XenForo's own "could not get runner,
skipping" path.

**What a planted job leaves behind is found by a marker, `adminApiFault:<batch>:`**, which is in
the job's unique key and in the data the rejected job chokes on, and so in both error messages.
It ends in a colon so that batch `a` does not match batch `ab`.

**XenForo 2.3.0 drops a job that throws without recording it as failed.** It logs the error and
removes the job. Later versions record a failed job, in debug mode. So the planted jobs exercise
`failed.signatures` only on those versions, and that has not been run.

**A fault page that nobody can view raises nothing, and a new node cannot be viewed.** XenForo
queues the permission rebuild for an administrator to trigger. Running it inside `arm` was not
enough twice over: the node tree it reads is itself rebuilt at the end of the request, and a
permission builder created earlier in the process — saving a member makes one — keeps the tree
from before the node existed. So `arm` plants the page first, settles the tree, discards the
builder and runs the rebuild until it finishes. Each of those was found by the driver being
refused, on a real forum; nothing in the suite would have shown it.

**A template may only call a method whose name starts with an allowed prefix** — `get`, `is`,
`can` and the like. Anything else is refused when the template is saved, so the fault never
reaches a visitor. The fault template calls `getFault()` on a variable nothing sets.

**Saving a template commits the transaction a test is running in.** XenForo compiles it with a
statement that does. So `arm` cannot run inside the suite without leaving a page and members on
the forum the tests run against; the suite covers the guard and the clean-up with planted records,
and `arm` is proved on a disposable forum.

**XenForo prints after a command's own output** when the command left work queued, so the JSON
`fault-arm` prints is followed by lines that are not JSON. The driver reads the first object.

**XenForo stores most error-log filenames already relative to the install**, and a few in full.
A relative path is therefore inside the install, and only an absolute one is tested against the
root. Treating "does not start with the root" as "outside" reports nearly every core error as
outside and loses its add-on — the suite did not catch that until its rows were stored both ways,
because a test that writes only full paths never meets the common case.

**The detail endpoint is the only place content leaves the forum, and four things keep it narrow**:
its own scope, the add-on's permission plus `viewLogs`, entry by `error_id` only, and a cap of 20. Each
has a test. The cap had a bug on the day it was written — a finder asked to fetch none returns
them all, so `limit=1` returned every entry at that place — and only the test for it showed that.

**A trace has to be reduced the same way a filename is.** Stripping the install root from a trace
is not enough: a frame in a file outside the install was returned in full while the summary
returned the same file by name only. Each frame's own path now goes through
`getRelativeFilename()`. Arguments are not touched, and PHP truncates them, so a fragment of a
path can still appear in one.

**A class constant in a test is evaluated while the suite is being built**, before XenForo and the
add-on's classes can load. Naming an add-on class in one stops the whole run.

**Four fields are worked out from columns that are never returned, and each is checked against a
fixed list before it is kept**: `ErrorLog::SEVERITIES`, `ErrorLog::ORIGINS`, the add-on ids in
`xf_addon`, and the template names in `xf_template`. `pending_action` in the add-on inventory is closed the same way, against
`AddOns::PENDING_ACTIONS`. The message, trace and request state are read only in part — 40 characters, 8000 and
7. Returning a matched group without the `in_array()` beside it would let whatever sits in
brackets at the start of a message through. A test walks the forum's real log and fails if any
derived value is outside its list.

**A distinct count cannot be added up.** A file stored relative by one request and in full by
another is two rows of the grouped query and one signature, and a member behind both must be
counted once. Those signatures are recounted with a query of their own. The test for it needs a
member unique to each stored form: with the same members behind both, the first row's count is
already the right answer and the test passes with the recount removed.

**The template is the innermost compiled-template frame, and the name is looked up, not trusted.**
A path ending `templates/l1/s0/public/anything.php` names a template only if the forum has
`public:anything`. The list of templates is loaded the first time such a path is seen, so a log
with no template errors costs no query. A template named only inside an argument — the page a
wrapper was wrapping — is not found.

**`location` only recognises `vendor/`, `tests/` and `Test/` at the top of an add-on.** A directory
of the same name further in is that add-on's own code, and is reported as such.

**The originating add-on is the nearest one, not necessarily the guilty one.** An add-on that
extends a core class every request passes through is on the way to errors it did not cause.

**Whether an error happened in a job is decided by the query, not from the trace as read.** The
job runner sits at the bottom of a trace, past where a truncated read stops.

**`add_on_id` is derived from the path.** It is matched against installed add-on ids, two path
segments first and then one, so an add-on without a vendor is still found. A file under
`src/addons/` belonging to no installed add-on gives `null`, not a guess.

**A release does not carry the scope's `usable_with_oauth_clients` flag.** XenForo exports the
scope id alone, so a forum installing from a zip gets the column default, which is usable. The
gates refuse an access token regardless; `Setup.php` puts the flag back so the scope is not
offered to an OAuth client at all. Only an install from a zip can show whether that worked.

**Every member lookup reaches any add-on that extends core's admin log.** `logAdminRequest()` is
the one way in, so an add-on that forwards the admin log to chat forwards the lookup with what was
asked. A test that deletes its admin log rows after a real request leaves such an add-on a queued
message for a row that has gone.

**A log's breakdown is only as closed as its list.** Content types, admin routes, media sites and
providers are read from the forum, and a moderator action is named only if core has a
`mod_log.<type>_<action>` phrase for it. An add-on that adds an admin route widens the admin
log's list, which is right: it is a route the forum has.

**The IP lookup names its own utility calls the 2.2 way.** `XF\Util\Ip::stringToBinary()` and
`binaryToString()` arrived with 2.3; `convertIpStringToBinary()`, `convertIpBinaryToString()`
and `parseIpRangeString()` are on both lines. Core's own `IpRepository` lookups are not used: they
have no date window for an address and load an entity per member.

**The admin log line takes its path from the request, and a test's request is not a real one.**
A dispatched test request already carries `api/` and a real one does not, so the prefix is added
only when it is missing. A test cannot tell the two apart; the path was read off a real request
on 2026-10-24.

## Automated

```bash
composer install
vendor/bin/phpunit
```

- `tests/Feature/AuthorisationTest.php` dispatches the routes, so `preDispatch()` runs. It covers
  each gate in both directions, including a super user key with the permission bypass on, and a
  key allowing all scopes refused even for a super administrator.
- `tests/Unit/ScopeListTest.php` checks every scope is in exactly one of the health check's groups,
  and that the template modification shows the same member-data scopes apart on the key page.
- `tests/Feature/ErrorLogSummaryTest.php` writes rows inside a transaction, dated in a window no
  real entry occupies, and asserts the counts, the grouping, the limit and the absence of every
  personal and request column, of the install's own path, and of any directory outside it. Its
  rows differ in level, origin and call path, so each derived field is asserted in both its
  per-forum and per-signature form. It also plants errors for a guest, the command line and
  several members, and checks that only members are counted and each only once.
- `tests/Feature/AddOnInventoryTest.php` checks the response against `addon.json`, and plants an
  add-on record in each unfinished state to check what is reported for it.
- `tests/Feature/IpUsersTest.php` logs addresses from the documentation ranges for three new
  members, a guest and an account that has gone, and checks both lookups, the window on both
  sides, a range and IPv6, the limit, every gate before the input, and that a lookup writes one
  admin log row whether or not it finds anyone while a refused or invalid one writes none.
- `tests/Feature/LogsTest.php` reads every declared log in full, so a misspelt table or column
  fails there, and plants admin, moderator, spam trigger and bounce rows quoting `SECRET` in every
  column that is not read, then checks the breakdowns, that a value off its list is counted
  unnamed, and that `SECRET` appears nowhere in the answer.
- `tests/Feature/UserUpgradesTest.php` plants two upgrades, four members, a purchase with two
  payments and an info line, an upgrade given in the control panel, a permanent one, an expired one
  and a payment for something else, with `SECRET` in the provider's details and in a key a
  provider added to `extra`. It checks both endpoints' counts and order, the window both ways,
  that `SECRET` never comes back, and the member endpoint's gates and admin log line.
- `tests/Feature/StaffTest.php` makes a moderator with global and per-content grants, a denial,
  a permission that is not a moderator's and one that does not exist, on a forum and on a
  content type with no handler; an administrator holding two permissions and one no longer
  defined; and a super administrator. It checks what each endpoint lists, that the
  administrators need a super administrator and the moderators core's `user`, the scope, and the
  admin log line.
- `tests/Feature/ApprovalQueueTest.php` queues items under ids no content has, in each age
  bucket and for a type nothing approves, and compares the answer before and after, since the
  queue is the forum's own; and checks its own scope, a member scope refused, and that nothing
  is logged.
- `tests/Feature/ReportsTest.php` adds reports under content ids nothing has, open and assigned,
  in each age bucket, resolved and rejected, and for a type nothing handles, and compares the
  answer before and after; and checks the oldest report apart from the longest without activity,
  that no content is read, its own scope, a member scope refused, and that nothing is logged.
- `tests/Feature/ActivityTest.php` plants members, threads and posts dated in 1970 in each state,
  inside and outside a window nothing real falls in, and checks each count exactly, that no name,
  title, message or address is returned, the default window, the 31-day cap, its own scope, a
  member scope refused, and that nothing is logged.
- `tests/Feature/ResponseClockTest.php` asks every read endpoint and one member endpoint, and
  checks each answer begins with `now`, the forum's clock.
- `tests/Feature/LogEntriesTest.php` reads every declared log, so a misspelt table or column
  fails there, and plants entries in seven of them with `SECRET` in every column that is not
  returned and a documentation IP address in each that has one, then checks each log's fields,
  the filters and their refusal where a log has nothing for one, that a value off its list is
  `null`, the admin log's super administrator gate and scrubbed URL, the limit, every gate
  before the input, and the admin log line. For user change values: none unless asked, none for
  a protected field, a credential scrubbed, a long value cut at a character boundary, and a 400
  for any other log.
- `tests/Feature/CronStateTest.php` adds entries that are due, recently due, overdue, disabled and
  owned by an add-on that is not installed, and checks which are called overdue.
- `tests/Feature/JobStateTest.php` queues jobs under classes no real job uses and checks the
  per-class counts, the failed-job counts and the absence of job data, keys and exception text.
  For failed jobs it also checks the signature of a plain failure and of a chained one, and that
  a location written into a message is not taken for one.
- `tests/Feature/ErrorEntriesTest.php` covers the detail endpoint: what an entry returns, which
  others come with it, the cap, the request data being absent unless asked for, and each of the
  ways in being refused — the wrong scope in both directions, no *Use the Admin API*, a missing
  `viewLogs`, a super user key. And the admin log line: written for `request=1`, found or not;
  none without it, and none for a refusal or a missing `error_id`.
- `tests/Feature/FaultTest.php` covers the three commands loading, the config guard in each
  state, `arm` refusing and planting nothing, batch names, `clean` clearing records whose content
  has gone, one batch leaving another, cleaning with the guard off, and the error log clean-up
  taking its own page's rows and no neighbour's. The job, cron and add-on faults are rows and
  nothing else, so those are planted for real inside the test's transaction, read back through
  each endpoint, cleaned, and the tables compared with how they started. One test hands `clean`
  records naming real rows — this add-on, core, a real cron entry, a real job — and checks it
  deletes none of them.
- `tests/Feature/CommandsTest.php` covers `config` and `validate`: both load; a clean forum exits
  0; nobody able to read is a warning and still 0; `--strict` makes that 2 and changes nothing
  else; the API being off is 1 either way; a check that throws fails its own row and the rest
  still report; a key that can never work is named with its reason; `--unattended` writes nothing;
  the probe leaves nothing behind; `config` describes a key and never shows it, and changes
  nothing. One test scans the source for a logged error without the add-on's prefix.
- `tests/Feature/SetupTest.php` sets every scope's OAuth flag as a release import leaves it and
  checks that the post-install hook clears them.
- `tests/Feature/OptionShapeTest.php` adds options of each type under an add-on id nothing real
  uses, and checks what is returned, the filters and the counts — including a choice on and off
  its list, the same text in a free-text option, and an array with declared, undeclared and
  nested members.
- `tests/Feature/ConfigShapeTest.php` sets config values of each type and checks the same, plus
  the forum's real database credentials by key and by absence.
- `tests/Feature/CommandsTest.php` also loads every command class the add-on ships the way
  XenForo's own runner does, since one that cannot load stops `cmd.php` for the whole forum.
- `tests/Unit/SecretsDeclarationTest.php` covers what this add-on declares about itself, and fails
  when it gains an option or a new reader of its `config.php` key, so the declaration is revisited.
- `tests/Unit/TextScrubberTest.php` covers secrets quoted in free text: a webhook URL, a URL with a
  login or a secret parameter, the forum's own secret values, token shapes, a name and its value
  however written, authorisation headers, a private key, a request array and the fields in it
  named like credentials - and
  ordinary messages, traces and page URLs that must come through untouched.
- `tests/Unit/RedactorTest.php` covers every redaction rule with made-up values: names that are
  credentials and names that only resemble them, values that are tokens and long values that are
  not, URLs, arrays, lists, the untrusted tier, and the forum's overrides in both directions.
- `tests/Feature/ValuesTest.php` covers the gate — the scope, core's `option` permission, the
  values scope alone — then options and `config.php` in values mode, the declaration event, a
  malformed declaration, and the sweep over every real option.
- `tests/Feature/OnlineTest.php` plants a swarm of guests in one network, robots and members, and
  checks the counts, the network figures, and that no address, member or request detail returns.
- `tests/Unit/ValueShapeTest.php` covers the disclosure rule, flattening and comparison.
- `tests/Unit/ErrorLogRepositoryTest.php` covers the path handling and the four derivations,
  including what must not be taken for a level and which trace paths must not be followed.

To confirm the gate tests are real, remove one of the three calls in
`Api\Controller\AbstractController::preDispatchController()` and run `AuthorisationTest`: four
tests fail without the first, four without the second, three without the third. Across the whole
suite it is 11, 30 and 11. Measured 2026-11-07.

**Before a release the suite runs twice, on the development forum and in a bare sandbox.** For
`1.0.0b2`, on 2026-12-01, both ran XenForo 2.3.13 on PHP 8.5: 470 tests and no skips in each,
with 4,517 assertions on the development forum and 3,717 in the sandbox. The gap is the tests that
loop over what the forum has, its options, add-ons and log rows, and a bare forum has fewer.

**Give the sandbox's database a password that is not a word first.** Its default is `password`,
and two tests check that the database password appears nowhere in an answer, where it matches
the key `db.password` and fails. Change it with `SET PASSWORD` in the database and
`$config['db']['password']` in `src/config.override.php`.

## Proved on a clean forum

**Every gate has been seen to hold over HTTP, with real keys**, where XenForo derives the visitor
from the key rather than a test setting both. That was a *Needs a human* item until the sandbox
runs below settled it: a super user key with and without `api_bypass_permissions`, a member's key
and an administrator's allowing all scopes, a key whose user lacks the permission, each scope on
another's endpoint, and a key left over from the earlier access model after an upgrade.

On 2026-10-07 the release zip was installed on a disposable forum that had never had the add-on,
at **XenForo 2.3.0 Patch 2 on PHP 7.4.33** — both declared floors at once — with development mode
off, and then uninstalled.

| checked | result |
|---|---|
| the install took the release's data, not development output | `Importing add-on data`, and no `_output/` appeared |
| every PHP file parses on 7.4 | `php -l` clean |
| what was installed | 2 scopes, 6 admin permissions, 7 routes, 10 phrases with their text |
| **both scopes are withheld from OAuth clients** | `usable_with_oauth_clients` 0 for each — the column default is 1, so `Setup` did this |
| every endpoint, with a user key for an administrator | 200, with real data |
| the read scope on the entries endpoint, and the detail scope on a summary | 403 `missing_scope`, both ways |
| a super user key, with and without `api_bypass_permissions=1` | 403 `hampel_adminapi_user_api_key_required`, on a summary and on the entries endpoint |
| uninstall | no scope, key grant, permission, phrase or route left; no error logged; the forum still renders |

**XenForo 2.3.0 does not log an error raised from the command line.** Its logger converts the
request's IP address unconditionally and that throws for the empty address a CLI run has; the
exception is swallowed and no row is written. Later 2.3 releases guard it. So on 2.3.0 the summary
will show no `cli` origin whatever happens there, and the error rows for this check had to be
planted. Nothing in this add-on can change that.

**At the time, the options endpoint reported options as stored**, and the sandbox showed why that
is wrong: it pins its mail transport to SMTP in config code, and the endpoint reported the stored
`sendmail`. The endpoint now reports the value in force and flags `overridden` when the two
differ.

### Values, the declaration hook and who is online, 2026-10-08

The same two floors — XenForo 2.3.0 Patch 2 on PHP 7.4.33, development off, the release zip
installed by path — plus two scratch add-ons made for the run: one with a text option, a secret
and an empty secret, which answers the redaction event; one with a text option and a switch, which
does not. Each also had a key in `config.php`.

Every check passed over HTTP with a non-super administrator's keys: values mode on options and
`config.php`; the declared add-on's text shown and its secret and its empty secret withheld; the
undeclared add-on's text withheld and its switch shown; the database host and name shown and the
login and salt withheld; a key with the read scope alone given shape and told why; who is online;
and the four older endpoints. `admin-api:config` and `admin-api:validate` ran from the zip,
`validate` exiting 0. Every PHP file in the zip lints under 7.4. The error log stayed empty.

**It found two defects, both fixed before this was written.**

- **XenForo 2.3.0 returns every option as the string it is stored as.** Later releases cast a
  boolean or a number when the option is read; 2.3.0 does not, so 54 of 55 boolean options arrived
  as `"1"` or `"0"`. Judged as text they were withheld for an undeclared add-on, and in the shape
  tier too. The endpoint now casts to the option's declared type itself. **The suite cannot show
  this**, because the forum it runs on already casts; only a 2.3.0 forum does.
- **Uninstalling this add-on deletes every other add-on's listener for its event.** XenForo's
  `CodeEvent` entity deletes all listeners for an event when the event goes. Installed again, the
  add-on found nobody declaring anything, and nothing said why. `Setup` now puts back, after an
  install or a rebuild, any listener for the event that an installed add-on's release data
  registers and that is missing. Seen in the sandbox: listeners gone after the uninstall, both
  back after the reinstall.

**The values permission was proved over HTTP on 2026-10-09**, on the same floors, from the zip
tagged `1.0.0a1`: an administrator holding it got values from both endpoints; one with the values
scope and without the permission got shape from both, and was told which permission was missing;
a super user key was refused with and without the bypass parameter. Every boolean option arrived
as a boolean. Install, uninstall and the error log were clean.

### XenForo 2.2, 2026-10-09

The floor was lowered to 2.2.0 after reading the add-on against 2.2.19's source, and then proved
by installing the release zip on XenForo 2.2.19 Patch 2 with PHP 7.4.33, development off. **The
suite cannot run there** — the test framework needs 2.3 — so this run is the whole of the proof
for 2.2, and a change to any guarded path needs it again.

What was seen, over HTTP with a non-super administrator's keys unless it says otherwise:

- the install imported 3 scopes, 8 permissions, 13 phrases, 8 routes, the event and the listener,
  the forum and its control panel rendered, and all five commands listed;
- every endpoint answered, with values mode on options and `config.php`, each boolean option a
  boolean, the mail login and the database login withheld;
- **every refusal held on the key alone**, which is all 2.2 offers: a super user key with and
  without the bypass parameter, a member's key allowing every scope, an administrator with no
  permissions, the read key on the entries endpoint, the detail key on the summary, the values
  scope without the values permission, and no key at all;
- the job queue reported `retrying: null` and `failed.recorded: false`;
- `admin-api:config` and `admin-api:validate` reported each scope as defined, and `validate` ran
  its probe: logged, read back, removed;
- the fault commands planted a page, three members, one job, a cron entry and an add-on record;
  the driver's eight views were served; the summary showed eight web errors across three members
  under the planted page's template, one job error and the overdue cron entry; `fault-clean`
  left no row behind;
- uninstall removed everything.

**The first upgrade, the same day:** `1.0.0a1` installed from its zip on XenForo 2.3.0 Patch 2,
then upgraded to `1.0.0a2` from its zip. The upgrade took the real import path, the key kept both
its scopes and the scopes stayed withheld from OAuth clients, every endpoint answered before and
after, no error was logged, and `validate --strict` exited 0. No file was dropped between the two.

**Two things 2.2 does that 2.3.0 does not**, both in its favour: it logs an error raised from the
command line, and `xf:run-jobs` is not needed to see a job fail — requesting `job.php` ran it.

**An add-on that listens for the event installs cleanly where nothing defines it**, on 2.3.0 and
on 2.2.19 Patch 2: the listener row is written, the forum and its control panel render, the error
log stays empty, and it uninstalls. That is what lets an add-on declare without requiring this one.

To repeat it: build the release, and install the zip by path on a fresh instance with
`$config['development']['enabled'] = false`.

Proved from the `1.0.0a6` zip on XenForo 2.2.19 Patch 2 with PHP 7.4.33, upgrading from `1.0.0a5`,
on 2026-10-12: the upgrade imported the release's own data, every PHP file linted, the job queue
ran empty and no error was logged. Over HTTP all seven endpoints answered; `option_id` and `key`
each returned exactly what was asked for and listed the made-up name under `not_found`, with the
database password still withheld; a super user key was refused; and the entries endpoint answered
400 with no `error_id`. The remainder entry in `by_action` was not seen there, since a fresh forum
has one action; the suite and the generated-session run cover it.

Proved from a `1.0.0a7` build on XenForo 2.2.19 Patch 2 with PHP 7.4.33, upgrading from `1.0.0a6`,
on 2026-10-23, after the hostless-URL fix and the PHPStan work. The upgrade imported the release's
own data and left no file the release does not ship; every PHP file linted; the job queue ran
empty and no error was logged. Over HTTP all seven summary endpoints answered. A `config.php`
setting holding `redis://user:…@/0` came back as `redis://` with reason `url`, and an error whose
message quoted `redis://:…@/0` came back as `redis:///[withheld]` with `scrubbed: 1`. The four
refusals held: each scope on the other's endpoint, and a super user key with and without the
bypass parameter. `fault-arm` printed its JSON and `fault-clean` removed every row; on 2.2 the
`jobs` fault plants one job, since the second needs a 2.3 class. `validate --strict` exited 2 on
the one warning that faults were enabled, which the run had switched on, and its probe passed.
Uninstall left no add-on row, scope, permission, phrase, route, key grant or table.

Proved from a `1.0.0a8` build on XenForo 2.2.19 Patch 2 with PHP 7.4.33, development off, on
2026-10-24, for the member tier and the endpoints added that day. The upgrade from the archived
`1.0.0a7` zip imported the release's own data, and every PHP file linted. **`admin-api:validate`
then failed its reader check**: the moderators endpoint selected `notify_report` and
`notify_approval`, which `xf_moderator` has only from 2.3. Guarded, rebuilt, and installed fresh
over the uninstalled add-on; `validate --strict` then warned only that no key existed yet.

With a non-super administrator holding every permission, a key per scope and a super
administrator's keys, over HTTP:

| checked | result |
|---|---|
| `ip-users/` for a member | the one other member on a shared documentation address |
| `user-upgrades/`, `user-upgrade-records/` | the upgrade's counts and its payment; the record with its provider, price and transaction id, `is_cancelled` `null` |
| `moderators/` | the member's global and per-forum grants, the forum's title, both notification settings `null` |
| `administrators/` | refused for the non-super key with core's super administrator phrase; listed for the super administrator, `permissions` `null` for them |
| `approval-queue/` | the planted registration, and `cached_total` 0 beside `total` 1, since the row was written without core's rebuild |
| `log-entries/` | each of the eight logs; the admin log refused for the non-super key; a filter a log lacks and an unknown log refused with 400 |
| scopes | the read, staff and entries scopes each refused on another's endpoint |
| `SECRET` planted in every withheld column | in no response |
| the admin log | one line per lookup, with what was asked; none for a 400 or 403 |
| the error log | nothing from the run |

The forum rendered, the job queue held only core's own jobs after a run, and uninstall left no
add-on row, scope, permission, phrase, route, permission grant or table.

Proved from a `1.0.0a10` build on XenForo 2.2.19 Patch 2 with PHP 7.4.33, development off, on
2026-11-06, for the reports and activity endpoints, `now` and the logs overview. The upgrade from
the archived `1.0.0a9` zip imported the release's own data and brought both permissions, both
routes and the new error phrase; no `_output/` appeared, and every PHP file linted. Rows were
planted straight into the tables: five reports in four states, and members, a thread and posts
dated in 1970 in each state. Over HTTP with a non-super administrator's read key:

| checked | result |
|---|---|
| every read endpoint, twelve | 200, each answer opening with `now` |
| `logs/` | 18 rows of `log`, `total`, `log_oldest_date` and `log_newest_date`; `log_total` only with `log=admin` |
| `reports/` | 3 waiting, 2 open and 1 assigned, one in each of three age buckets, by type as planted; resolved and rejected not counted |
| `activity/` | the planted members, thread and posts, each in its state, and no other row in the window |
| `activity/?since=0` | 400, code `hampel_adminapi_window_too_long`, params `{"days": 31}` |
| a key whose user holds only the logs permission | 403 `do_not_have_permission` on both new endpoints (from `1.0.0a13` the code is `hampel_adminapi_admin_permission_required`) |
| the admin log | no line from any of it |
| the error log | one row, from the setup script's first attempt |

`validate --strict` exited 0 and read both new endpoints.

Proved from a `1.0.0a11` build on XenForo 2.2.19 Patch 2 with PHP 7.4.33, development off, on
2026-11-07, for one admin permission with a scope per endpoint, the API key page's grouping, and
windows that exclude their end. Before the upgrade, a non-super administrator held every
`1.0.0a10` permission and a key held the read and values scopes, and that key read the inventory.
The upgrade from the archived `1.0.0a10` zip took the real import path, and left:

- one admin permission and 17 scopes, the read scope gone and stripped from the key, which kept
  `values`;
- every old permission's grants gone with it, and core's still held;
- the template modification applied to `api_key_edit` with status `ok`, 29 phrases, no
  `_output/`, and every PHP file linted.

The key page's template, rendered through the control panel's templater, listed core's 21 scopes,
then the 12 counts-and-settings scopes under their heading, then the five member-data scopes
under theirs, each once. Over HTTP:

| checked | result |
|---|---|
| the `1.0.0a10` key, its user given *Use the Admin API* | 403 `missing_scope` |
| a key allowing all scopes | 403 `hampel_adminapi_scope_must_be_selected`, naming the scope |
| a key whose user lacks the permission | 403 `do_not_have_permission` (from `1.0.0a13`, `hampel_adminapi_admin_permission_required`) |
| a super user key with the bypass parameter | 403 |
| a counts key on a member endpoint, and the reverse | 403 `missing_scope` |
| the twelve counts endpoints | 200, values mode on options |
| the member endpoints | 200, or 400 for no input, and the administrators refused for a non-super administrator |
| a row on each boundary, in activity, both logs views, the error log and log entries | counted by the window starting there and not by the one ending there |
| `until` left out | `now` + 1, and the window 86400 seconds long |
| activity over exactly 31 days, and one second more | answered, and 400 |

`validate --strict` exited 2 on two warnings, each a key set up wrongly on purpose, and its probe
passed. Uninstall left no add-on row, scope, key grant, permission, grant, phrase, route,
modification or table. The error log held five rows: one planted for the window check, and four
from setup scripts of mine that stopped part-way.

### The fault commands, the same day and the same way

On the same kind of forum — the release zip, XenForo 2.3.0 Patch 2, PHP 7.4.33 — with
`hampelAdminApi.faults` on:

| checked | result |
|---|---|
| `fault-arm`, then the driver straight away | every view served: a guest and each member, logged in through the login form |
| what the views logged | one error per view, each with its request and the member who made it |
| the summary over HTTP | all `web` origin, the members counted, `E_USER_WARNING`, the page's template named |
| the entries endpoint with `request=1` | the message, the member's id, the address and the page's URL |
| `fault-clean` | the page, its template, the members, their address rows and every error it raised: all gone, and nothing else |
| a run that stopped half-way | `fault-clean` removed the three members and the page it had recorded |
| uninstalling with a batch still planted | the batch was cleaned and the table dropped |
| the same batch name twice | refused |
| the `jobs` fault, before the queue ran | both jobs `stalled` |
| the `jobs` fault, after `job.php` ran the queue | an error each with `job` origin, both jobs gone, and the rest of the queue run as normal |
| the `cron` fault | `overdue`; no longer overdue once cron had run |
| the `add-on` fault | `pending_action: upgrade`, not processing, and errors still being logged |
| `fault-clean` after all four | every planted row and all eight errors gone; the forum's 19 cron entries and 2 add-ons untouched |

### At volume, with generated rows, 2026-10-11

On the development forum, with rows written by a generator and every one removed afterwards. The
suite plants a handful of rows; this is what showed the caps and the cost.

- **The error log summary at 2,000 and at 21,000 entries.** Every derived field came out as the
  generator had made it: origin, severity, the originating add-on from the trace and from the
  message, the template and the member counts. At 2,000 it answered in 185 ms. At 21,000 the cap
  held - 20,000 rows examined, `complete: false`, and the totals still counting every row - in
  about a second.
- **Who is online**, recorded under *Needs a human* below. Run with 40 controller and action
  pairs, it found that `by_action` dropped everything past the busiest 25 without saying so -
  2,075 of 20,692 sessions. It now ends with an entry whose controller and action are null, as
  `by_robot` does, and the suite pins it.
- **Failed jobs at 2,000, on 2026-10-23**, with 30 queue rows dated years ahead. The 2,000 spread
  over three weeks and fourteen job classes, raised in core, `src/vendor`, an add-on's own code, an
  add-on's `vendor/`, outside the install, and with no file and line at all; one in ten quoted a
  made-up credential in its message - a URL with a login, a hostless `redis://` URL with one, a
  webhook, an `api_key=` parameter, a Slack token, a JWT, a long hex key. The endpoint's state came
  back in 76 ms: 417 signatures whose counts added up to every failure, each location present, the
  49 with no file given a null location, `examined.complete` true, and **none of the credentials,
  nor `example.com`, nor the path outside the install, anywhere in the answer**. The queue rows
  counted as 5 manual and 5 retrying, with nothing due or stalled.

### Against seeded content, 2026-10-25

On XenForo 2.3.13 with PHP 8.3.36, the working copy mounted and `Hampel/Seeder` `1.0.0b10` from
its zip, nothing else installed. Seeded: members with IP logs, changes, renames, rejections,
bans and moderated registrations, six of them through the registration service; three upgrades
held by 16 members; 201 moderator log and 300 admin log entries; 20 threads, some awaiting
approval; 12 warnings; 60 failed jobs; 300 server errors and `Seed/ErrorSecretsSeeder`'s 26; who
is online. Every endpoint was asked over HTTP by a non-super administrator holding every
permission, and by a super administrator.

| checked | result |
|---|---|
| every count | agreed with the tables: 18 waiting in four content types, 8 and 8 upgrade records, 9 administrators, each log's total |
| `log-entries/` | each of the eight logs, with `complete: false` past 200; `values=1` on the user change log |
| `ip-users/` | an address, a member and a `/24`, each matching the members the IP log holds |
| the 26 secret entries, with `request=1` | no `zSEED` in any answer; 32 values withheld |
| refusals | the administrators and the admin log for the non-super key; a member's key with every scope |
| the admin log | one line per member lookup, none for a refusal |

**Seeder made nothing for three logs and no moderator record.** The spam trigger, spam cleaner
and email bounce logs stayed empty, and the moderators it makes carry `is_moderator` with no row
in `xf_moderator`, so `moderators/` listed only the installer's own.

**At 2.7 million IP log rows the overview answered in 0.4 s; the IP log's own view did not.** The
rows were Seeder's 21,000 copied onto themselves seven times, for timing only. `log=ip` took 1.0 s
for the default day and 14.3 s with `since=0`: its summary, day series and content-type
breakdown each read the whole table. A `/24` in `ip-users/` took 2.3 s, a single address 58 ms.
Decided the same day: no cap on how far back `since` may reach. The README says a long window on
the IP log is slow, and a client should not send `since=0` for it.

**The overview no longer counts whole tables**, decided 2026-11-06. It gave every log a
`log_total`, a `COUNT(*)` of each of the 18 tables on every call, and monitoring is to poll it
every few minutes on forums whose IP log is far larger than the 2.7 million above. `log_total`
stays in the answer for one log. What is left in the overview is a count over an indexed date
range and the oldest and newest dates, both read from an index on every table but the sitemap and
upgrade logs, which hold a handful of rows.

## Needs a human

- **An install or upgrade that has really stopped part-way.** `pending_action` is tested with
  planted records, not with an add-on whose setup step failed.
- **A stopped queue.** `stalled` and `overdue` are tested with planted rows. Whether they read
  correctly on a forum whose cron trigger has really stopped has not been seen.
- **A masked review of values mode on a forum with real secrets configured.** Ask for options and
  config in values mode and, for every string returned, look at its length and first few
  characters only. Done on a development forum on 2026-10-08, where it found three names the
  rules hid needlessly and nothing they let through; a production forum has more secrets set and
  is the review that matters.
- **Who is online, on a forum under real load.** Run at volume on 2026-10-11 with generated
  sessions on a development forum: 75,000 rows, 80% of 60,000 robots in one /16, answered in
  about 400 ms with counts that agreed with XenForo's own, and 40,000 guests spread evenly over
  128 networks in about 220 ms. Generated rows prove the arithmetic and the cost; what real
  traffic looks like through it has still not been seen.
- **`admin-api:validate` with its probe on a forum that logs it and has alerting attached.** The
  probe was run once on a development forum: logged, read back, removed. What an alert on the
  server error log makes of a row that exists for a moment has not been looked at.
- **An upgrade across a change to `Setup`.** `1.0.0a1` to `1.0.0a2` was run on 2026-10-09 and is
  recorded above; `Setup` has no upgrade steps yet, so that run could not have failed where an
  install passes. The first release that adds one needs the run again.
- **A member lookup on a forum whose admin log is forwarded elsewhere**, such as by a Slack
  add-on. Each lookup writes an admin log line holding what was asked - an IP address, a member's
  id - and such an add-on posts it on. What reaches the channel, and whether that is wanted, has
  not been looked at; the lookups were only ever run where nothing forwards the log.
- **The member endpoints against a production forum's data.** Proved with planted rows in the
  suite and in a 2.2 sandbox; a forum with real staff, upgrades and logs has not been asked.
- **A key whose user XenForo refuses, on a real forum.** `admin-api:validate`'s warning for a user
  without *View* is tested with a user in the *Administrative* group alone; a forum that grants
  *View* to guests only, as an archive may, has not been run, nor has
  `hampel_adminapi_admin_permission_required` been seen by a client over HTTP.
- **The admin control panel pages themselves.** The phrases are checked in the database after an
  install; nobody has looked at the administrator edit page, the API key page or the OAuth client
  page in a browser.
