# Changelog

## 1.0.0 Beta 2 (2026-12-01)

- the add-on now links to its support thread on xenforo.com from the add-on list in the control
  panel
- the README says more plainly what the fault commands create, and that they are for a test
  forum only

## 1.0.0 Beta 1 (2026-11-30)

- first public release: read-only REST API endpoints for a forum's operational state, behind a
  scope for each capability, a user API key and the *Use the Admin API* admin permission
- the aggregate endpoints: the error log summary, the forum's other logs, add-ons and their own
  checks, cron entries, the job queue, who is online, the approval queue, reports, registrations
  and content by state, user upgrades, and options and `config.php` by shape, or by value with
  secrets withheld
- the member endpoints, each behind a scope and XenForo's own permission and each written to the
  admin log: error log entries, log entries, members by IP address, user upgrade records,
  moderators and administrators
- the `hampel_admin_api_validate` and `hampel_admin_api_redaction` code events, through which
  another add-on declares its own checks and its secrets
- `admin-api:config` and `admin-api:validate`, and the `admin-api:fault-*` commands for testing
  against a forum with something to report
- XenForo 2.2.0 or later, PHP 7.4 or later
