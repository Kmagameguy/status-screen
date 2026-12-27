# CHANGELOG

## Unreleased Changes

## 2026-12-26
- Maintenance: Update to ruby 4.1.0
- Maintenance: Update to latest bundler
- Maintenance: Update bundled gems to their latest versions

## 2026-12-15
- Maintenance: Update to latest bundler
- Maintenance: Update bundled gems to their latest versions

## 2026-12-7
- Maintenance: Update bundled gems to their latest versions
- Security: Patch some recently disclosed vulnerabilities in the websocket-driver ruby gem

## 2026-12-1
- Enhancement: **Mobile App** release!
- Maintenance: Update some leftover files with the old name

## 2026-11-30
- Breaking Change: Finalize app name (Status Screen). References to the old app (either the repository or the docker image will need to be updated)
- Maintenance: Update bundled gems to their latest versions
- Maintenance: Update to latest bundler

## 2026-11-29
- Enhancement: Display a banner notification when sync changes arrive while the Web UI is open
- Maintenance: Update bundled gems to their latest versions

## 2026-11-19
- Maintenance: Update to ruby 4.0.10 to resolve some new security advisories
- Maintenance: Update bundled gems to their latest versions

## 2026-11-16
- Enhancement: Mark Sync API as Stable
- Maintenance: Update bundled gems to their latest versions

## 2026-11-14-beta2
- Fix: Fix application version label
- Maintenance: Update bundled gems to their latest versions

## 2026-11-14-beta1
**This is an unstable beta release and should NOT be used in a production environment.**
- Enhancement: Adds an initial synchronization API with per-device tokens.
- Enhancement: Syncable records (food entries, weight entries, etc) are now automatically assigned a UUID. A backfill script will automatically assign UUIDs to your existing entries during this update.

The new API is being developed alongside an experimental / not-yet-released Android native application.  The new API
exposes an interface for generating API tokens from a user's login information.  For example:

```bash
curl -s -X POST http://localhost:3000/api/v1/session \
-H 'Content-Type: application/json' \
-d '{"email_address":"user1@example.com", "password":"user-password", "device_name":"curl"}'
=> {"token":"some-token-value"}
```

## 2026-11-8
- Maintenance: Update to latest bundler
- Maintenance: Update to Rails 8.1.4.1 to resolve security advisories

## 2026-11-1
- Fix: Fix issue with blood pressure counts displayed on reports page
- Fix: Fix typo that broke journal entry inclusion on reports page shortcuts
- Fix: Fix typo in text color class applied to journal entry edit form
- Fix: Fix missing space character in error message displayed on reports page when date range is too large
- Fix: Fix some long-standing timezone related issues due to improper root_path definition & poor user-handling in ApplicationController

## 2026-10-30
- Enhancement: All-new reports page. Use this to generate and export a long-term report of your tracked data
- Fix: Remove leading/trailing whitespace from journal entries
- Maintenance: Update gems

## 2026-10-29
- Enhancement: Create tags and assign them by day. For example, if you'd like to track Migraine occurences just create a "migraine" tag. Then you can toggle it on/off to indicate on which days you experienced a migraine.
- Enhancement: Journaling. Keep whatever notes you'd like along with your entries for the day.
- Fix: Address some minor gaps in test coverage
- Maintenance: Update gems

## 2026-10-28
- Enhancement: Group entries with the same name. Two entries that share a name are now "grouped" inside an expand. The expand itself displays the count of shared entries and the sum of their calories. Expanding the dropdown will let you edit or remove the individual entries.
- Maintenance: Update gems

## 2026-10-26
- Maintenance: Update to ruby 4.0.9
- Maintenance: Update to Bundler 4.0.23
- Maintenance: Update gems

## 2026-09-27
- Maintenance: Update to Rails 8.1.4
- Maintenance: Update to Bundler 4.0.21
- Maintenance: Unpin and Update JSON Gem

## 2026-09-15
- Maintenance: Update to Ruby 4.0.7
- Maintenance: Update to Bundler 4.0.20
- Maintenance: Update gems; pin Json to v2.x until Rails team releases compatibility fix for json v3.0+

## 2026-08-28
- Maintenance: Update to Bundler 4.0.19
- Maintenance: Update dependencies

## 2026-08-11
- Enhancement: Make Sundays the beginning of the week instead of Mondays
- Maintenance: Update gem dependencies

## 2026-08-04
- Fix: Relax content-security-policy globally to fix chart rendering on profile page when navigation is turbo-driven vs a direct navigation.
- Maintenance: Add dotenv Gem to development & test groups to more easily manage ENV vars during development.

## 2026-08-03
- Maintenance: Update gem dependencies
- Fix: De-duplicate food entries by the combination of their name AND calorie count in the typeahead search.  Resolves an issue wherein some legitimate entries could get hidden from the typeahead search.  E.g. "Hot Dogs - 400" and "Hot Dogs - 600" (where maybe one represents a plain hot dog and the other represents a hot dog with extra fixings).

## 2026-08-02
- Enhancement: Run String#squish! against food entry names before save
- Enhancement: Include Rake task to trim whitespace from existing food entry names

## 2026-07-30
- Maintenance: Update Bundler to 4.0.17
- Maintenance: Update to Rails 8.1.3.1

## 2026-07-23
- Enhancement: Define an application-wide content-security policy
- Fix: Prevent duplicate user accounts for the same email address
- Fix: Prevent passwords less than 8 characters
- Fix: Apply rate limiting to registrations
- Maintenance: Remove unused, rails-generated, default files
- Maintenance: Remove unused gems
- Maintenance: Update gems
- Maintenance: Improve code coverage
- Maintenance: Small refactor of some shared controller code

## 2026-07-22
- Maintenance: Update gem dependencies to resolve several low/medium severity security advisories

## 2026-07-14
- Maintenance: Update to latest ruby (4.0.6)
- Maintenance: Update gem dependencies

## 2026-07-06
- Maintenance: Update gems
- Maintenance: Use actions/checkoutv7 and actions/cachev6 in CI/CD pipelines
- Fix: Address a flaky test in CalendarsControllerTest
- Fix: Replace `Time.now` invocations with Rails' timezone-aware `Time.current`

## 2026-06-22
- Enhancement: Add a typeahead search feature to food entry form fields.
A user's past food entries will now be pickable from a popover list during entry.
- Enhancement: Add a "Cancel" option to the food entry editor.

## 2026-06-19.3
- Fix: Increment Release Version

## 2026-06-19.2
- Fix: Fix duplicate "vs last week" messaging in weekly summary

## 2026-06-19
- Enhancement: Replace profile page's "Statistics" section with a "Weekly Summary"
- Enhancement: Add a Blood Pressure Readings Over Time chart to the profile page
- Maintenance: Update Gemfile dependencies

## 2026-06-16.2
- Enhancement: Add a basic footer to the application views
- Enhancement: Allow users to opt-in to the various tracking features. Now you can either track everything or just one thing.  You choose
- Enhancement: Improve checkbox styling on profile page

## 2026-06-16
- Enhacement: Mark some elements as non-selectable to make mobile navigation a bit cleaner.  Helps avoid annoyances like
double-tappimng by accident on day navigation controls.
- Fix: Show date when most recent blood pressure reading was taken (matching behavior of the weight entries field in the day view)

## 2026-06-15
- Fix: Specify read-only permissions for test & lint CI/CD jobs
- Enhancement: Improve confirmation dialogs styling
- Maintenance: Refactor `profiles/show.html.erb`
- Enhancement: Allow users to input blood pressure readings

## 2026-06-10.3
- Fix: Fix a regression introduced by the last update. Editing a food entry now correctly populates its calories field with
the saved calorie value.

## 2026-06-10.2
- Fix: Make calorie input value a true placeholder instead of a real, default value of 0

## 2026-06-10
- Fix: Properly highlight selected day when it occurs in the current month and is not the current day. Previously when
accessing the calendar for the current month, the current date was always highlighted even if the selected day was an earlier
date in the month.
- Enhancement: Close the calendar tray before navigating page to the selected date.
- Enhancement: Improve styling of `passwords#new` and `passwords#edit` pages for consistency.
- Fix: Prevent authenticated users from accessing the Sign-up and Sign-in forms.
- Enhancement: Add a link to the reset password form to user's profile page.
- Fix: Fix inconsistency in header height between /day/* and /profile views.
- Enhancement: Add an Account Management section to the Profile page.
- Maintenance: Update `msgpack` dependency

## 2026-06-09 - Initial Release
Changes up to this point constitute the initial stable (ish), public release of the status-screen code.  All basic features are expected to be working, based on my own personal use during alpha-development for the past week or so.

### Features:
- User account registrations & login
- Personalized daily calorie goals
- Personalized timezone support
- Day-based calorie & weight-tracking
- Personalized profile page for managing preferences and viewing (admittedly lame, for now) stats
- Day-by-day or Calendar-based date navigation
