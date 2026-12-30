# Fitness Habit Tracker

A lightweight, self-hosted habit tracker built with Next.js and Prisma using a local SQLite database. Runs as a Home Assistant app (formerly an add-on) with ingress or as a standard Docker container.

## What it does

- Track habits by person with one or more active trackers
- Define global tracker types (for example, `Default`, `Kids Tracker`, `Nutrition`)
- Manage categories per tracker type (same category workflows, now scoped by type)
- Organize tracking into 4-week or 8-week rounds per tracker
- Preserve historical rounds when a tracker is removed from a person
- Visual Round Wheel for fast daily checkoffs

## Install in Home Assistant (Ingress)

1. In Home Assistant OS, go to Settings -> Apps -> Install app.
2. Open the menu (top right) -> Repositories -> add:
   `https://github.com/rellerton/fitness-habit-tracker/`
3. Find "Fitness Habit Tracker" in the app store and click Install.
4. Start the app.
5. Open it from the app page or the sidebar (Ingress).

Data is stored under `/data` in Home Assistant. The default database is:
- `database_url`: `file:/data/dev.db`

### Direct access (optional)

The app exposes a port for direct access:
- `http://<HA_HOST>:3000/`

This is useful for iframe dashboards where ingress tokens change.

## How to use

1. Open **Admin** to add people.
2. In **Tracker Types & Categories**, create tracker types and their categories.
3. Go to **People**, open a person, and add one or more trackers.
4. Select a tracker and start a new round to begin tracking.

### Existing installs (upgrade behavior)

When upgrading to `v3.0.0`, existing data is migrated into a `Default` tracker type model:

- Existing categories are moved under the `Default` tracker type.
- Each person gets a `Default` tracker.
- Existing rounds are linked to that person's `Default` tracker.

### Dashboard-friendly view

To show just a person's current round without the control header, open the person page and add `?controls=0`:

```
http://<host>/people/<personId>?controls=0
```

## Updating

- Home Assistant: update the app from Settings -> Apps.

## Additional Docs

- Docker install guide: [`docs/docker-install.md`](docs/docker-install.md)
- Development runbook (DB backup/switching + API smoke tests): [`docs/development.md`](docs/development.md)
- Home Assistant app distribution and proposed Marketplace companion:
  [`docs/home-assistant-distribution.md`](docs/home-assistant-distribution.md)
- Support: [`SUPPORT.md`](SUPPORT.md)
- Security policy: [`SECURITY.md`](SECURITY.md)
- Draft next-release notes: [`docs/release-notes-next.md`](docs/release-notes-next.md)

## License

Fitness Habit Tracker is available under the [MIT License](LICENSE).

## Tech stack

- Next.js (App Router)
- Prisma ORM
- SQLite
- Docker / GHCR image publishing via GitHub Actions
