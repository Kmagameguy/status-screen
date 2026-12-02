# Status Screen
A personal tracking app for logging daily calorie intake, weight, and blood pressure.
The app intends to:
- First, and foremost, be a _personal_ project. I use this app myself and intend for its featureset to serve my wants/desires _above all else_.
- Easily track calorie intake and weight changes over time
- Be simple, private, and easy to self-host

Built with [Ruby on Rails][rails] and [Hotwire][hotwire] for a fast, [SPA-like][spa] experience
without the complexity of a separate frontend framework.

A native, offline-first [Android companion app][android] syncs with the server so you can log away from your home network. See [Mobile app](#mobile-app).

## Disclaimer
This software is a personal data collection tool ONLY. It is not a medical or health advice tool, is not intended to diagnose, treat, or prevent any condition, and should not be used as a substitute for professional medical advice. Always consult a qualified healthcare provider before making changes to your diet or health routine.

## Features
Each feature below is available by default, but can be selectively disabled from your profile page. Customize the app to the features you want:
- **Daily Food Entry:** Log meals by name and calorie count, and easily browse by day
- **Calorie Tracking:** See calories consumed vs. your configurable daily goal 
- **Weight Tracking:** Record your weigh-ins on whatever schedule you like, and track progress over time
- **Blood Pressure Tracking:** Record your blood pressure on whatever schedule you like, and track changes over time
- **Journaling:** Record notes alongside your daily check-ins.
- **Tagging:** Create custom tags and assign them by-day. For example, if you want to track days when you experienced a migraine.
- **Reports:** Create long-term views of your daily check-ins, and export them to PDF format for easy storage/shareability.
- **Mobile sync:** an authenticated API lets the [Android companion app][android] work offline and sync later. Changes are handled by an event log with conflict resolution built-in. Note: This currently works best with ONE satellite device - multiple mobile devices attached to the same account may produce incorrect results if the same record is edited on multiple devices while they are all offline.

## Mobile App

The [Android companion app][android] stores everything locally and syncs with this server. To connect a device:

1. Create your account on the web sign-up page
1. Make sure the phone can reach the server (same Wi-Fi, a VPN, or a tunnel you trust)
1. In the app, enter the server address, plus your email and password

Each sign-in creates a per-device token. See and revoke connected devices under **Profile -> Connected devices**. Tokens will expire after 60 days of no-use, or after an absolute limit of 1 year since issuance.  A password reset will automatically revoke all tokens.

### Security notes

- The server runs in HTTP mode unless YOU put TLS in front of it. If a mobile device will connect over any network you do not control, use something like a TLS-terminating reverse proxy
- **Registration is open** to anyone who can reach the server

## Tech Stack
- [Ruby][ruby] & [Ruby on Rails][rails]. See `.ruby-version` and `Gemfile.lock` for current versions. This project aims to stay on the bleeding-edge
- [Hotwire][hotwire] (Turbo + Stimulus) for interactivity and SPA-like experience
- [TailwindCSS][tailwind] for styling
- [Sqlite][sqlite] as a simple database engine

## App Screenshots
<img src="docs/assets/app_example.png" alt="main app view" width="600">
<img src="docs/assets/app_example2.png" alt="profile app view" width="600">
<img src="docs/assets/app_example3.png" alt="reports app view" width="600">

## Setup & Installation
### Prerequisites for a Docker-Based Deployment (Recommended)
- [Git][git]
- [Docker][docker]
- (Optional) [Docker Compose][docker-compose]

### Installation Steps
1. `git clone git@github.com:Kmagameguy/status-screen.git`
1. `cd status-screen`
1. `cp .env.example .env`
1. Update the values in `.env` as needed. The `SECRET_KEY_BASE` can be any random value, such as what's generated from `bin/rails secret`
1. `docker compose up -d`

This will build a new docker image, set up the database, and automatically run the puma webserver in production mode.
Your application will be available at `http://localhost:11232` by default and your SQLite database will be persisted in a `rails_storage` volume by default.
You can change any of these settings to your liking by altering the included `docker-compose.yml` file in the project's root directory.

## Development Setup
### Prerequisites
- [Git][git]
- [Ruby][ruby] (see `.ruby-version` for minimum version)
- [Bundler][bundler]
- [Sqlite][sqlite]
- (Optional) A Ruby version manager, such as [rbenv][rbenv] (recommended)

### Installation
1. `git clone git@github.com:Kmagameguy/status-screen.git`
1. `cd status-screen`
1. `bundle install`
1. `bin/rails db:setup`
1. `bin/dev`

The app will be available at `http://localhost:3000`

### Creating an Account
Visit `http://localhost:3000` and use the **Sign Up** link/page to create a personal account. Each user's data is fully isolated.

*Note: Email integration (e.g. smtp) is not functional at this time. You'll have to manually manage user data*

### Running Tests
Just run the included `bin/test` convenience script. This will run the entire test suite. The test suite uses Minitest with the Spec-style DSL.

### Project Structure
The app is organized around a few simple resources:
- **DaysController:** This is the primary view, which renders a full day's food and weight data via a `DayPresenter` object
- **FoodEntriesController:** CRUD for food entries, responds with Turbo Streams to manage inline updates
- **WeightEntriesController:** CRUD for weight entries on the Day page
- **BloodPressureReadingsController:** CRUD for blood pressure readings on the Day page
- **TagsController and DayTagsController:** CRUD for curating and applying custom tags on the Day page
- **JournalEntriesController:** CRUD for adding free-form notes on the Day page
- **ProfilesController:** Personal dashboard/stats page for the signed-in user
- **ReportsController:** Personal, long-term, exportable stats page for the signed-in user
- **Api::V1 controllers:** `SessionsController` (login and logout for tokens) and `SyncController` (the sync endpoint)
- **SyncService:** applies a device's queued changes and returns anything missing
- **Syncable and SyncRegistry:** Used to opt a model into the Sync system
- **ApiTokensController:** Revoke tokens from the user's profile page

## Sync API

JSON over HTTP under `/api/v1`, authenticated with a bearer token.

| Request | Purpose |
| --- | --- |
| `POST /api/v1/session` | Body `{email_address, password, device_name}`. Returns `201 {token}` |
| `DELETE /api/v1/session` | Revokes the auth token. Returns `204` |
| `POST /api/v1/sync` | Body `{cursor, changes: [...]}`. Returns `{cursor, changes, rejected, user}` |

```bash
curl -s -X POST http://localhost:3000/api/v1/session \
  -H 'Content-Type: application/json' \
  -d '{"email_address":"you@example.com","password":"your-password","device_name":"Pixel"}'
```

### Errors:

- `401` bad or expired token
- `209` cursor_reset (the device's accounting doesn't match the server's. Resync the device from scratch)
- `413` too many changes (limit 1,000)
- `422` malformed request
- `429` too many login attempts

Individual changes that are rejected are stuffed into the `rejected` return parameter with an explanation `code`. One blocking record won't hold up the rest of the payload from being processed.

### Adding a synced model

1. Create the table with a `uuid` string column (`null: false`) and a unique index on it
1. `include Syncable` in the model and declare what attributes will pass through the Sync API (e.g. `syncs :name, :date, unique_by: :date`)
1. If the table has no `user_id`, define `self.owned_by(user)` and `sync_owner_id`. All data flowing through the API MUST be scoped to a user.
1. Add a fixture owned by `users(:one)`
1. Run `bin/rails test`: there are guard tests in `test/services/sync_registry_test.rb` that will help you make sure you completed the previous steps correctly

Use `bin/rails sync:reemit` to force every device to redownload their server data.  This is useful if you updated data from the command line in a way that prevented callbacks (e.g. `update_all`)

## Roadmap
Items below represent desired features. They are listed in no specific order, and without specific promises towards their development.
- [x] Pre-built docker image via ghcr
- [x] Native Android app with offline sync ([status-screen-andoird][android])
- [ ] Improve bare-metal production deployment configuration
- [ ] Configurable `weight` units (currently only Imperial pounds [lbs] supported)
- [ ] Additional chart & trend visualizations for weight & calories over time
- [ ] Documented HTTPS setup behind a reverse proxy
- [ ] Safer handling of multiple devices editing offline at once

## License
This project is licensed under the GNU GPLv3. See [LICENSE.md](LICENSE.md) for more details.

## Contributing
Contributions are welcome. There's no formal policy in place yet, so if you're interested please try to follow this process:
1. Open a new issue with your feedback/suggestion
1. If you receive a thumbs-up, feel free to open a pull request
1. If approved, I'll merge the changes

If I don't feel like your request fits the project, for one reason or another, you're free to fork the project and maintain the feature inside your own fork.
The project is licensed with the GNU GPLv3 license, after all.

### AI Contribution Policy
This project has a _soft_ stance against contributions aided by generative AI. Basically, if you open a pull request I should NOT be able to tell that the PR description, commits, or code were aided (partially, or in full) by a generative AI Model.  Be sure you fully understand the code changes in your pull request before you open it. Otherwise, your PR will be rejected outright - regardless of how "good" the generated code may be. I deal with enough AI bullshit in my day job and I'd like to avoid encountering it in my personal projects.

[rails]:https://rubyonrails.org/
[hotwire]:https://hotwired.dev/
[spa]:https://en.wikipedia.org/wiki/Single-page_application
[ruby]:https://www.ruby-lang.org/en/
[tailwind]:https://tailwindcss.com/
[sqlite]:https://sqlite.org/index.html
[git]:https://git-scm.com/
[docker]:https://www.docker.com/
[docker-compose]:https://docs.docker.com/compose/
[bundler]:https://bundler.io/
[rbenv]:https://rbenv.org/
[mise]:https://mise.jdx.dev/installing-mise.html
[android]:https://github.com/Kmagameguy/status-screen-andoird
