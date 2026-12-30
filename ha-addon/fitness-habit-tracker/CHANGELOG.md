# Changelog

## v3.3.3

Updates Next.js to 16.5.3 and React to 19.3.1. Refreshes Alpine runtime packages, browser test tooling, and transitive dependencies. Includes React page-state fixes and updated Home Assistant Marketplace guidance. No database migration is required.

## v3.3.2

- Dependencies: update Next.js, React, React DOM, Tailwind CSS tooling, Autoprefixer, and related minor/patch packages.
- Development: update Node.js type definitions to 26.5.1 without changing the Node.js 24 LTS application runtime.
- Security: retain a clean production dependency audit and passing high/critical container vulnerability scans.

## v3.3.1

- Family Hub: restore Nginx rewriting for JavaScript responses so direct nested tracker pages load Next.js runtime assets and hydrate correctly.
- Compatibility: target the Chromium 85 feature set to avoid newer JavaScript syntax unsupported by the Family Hub browser.
- Testing: run the complete browser suite through the Home Assistant Nginx wrapper and add regressions for JavaScript asset rewriting and browser syntax compatibility.

## v3.3.0

- Dependencies: update Next.js and its build-time dependency tree to patched releases.
- Data integrity: shift weekly weight dates together with daily entries when a round start date changes.
- API: enforce round/category ownership, round date bounds, strict calendar dates, explicit entry modes, bounded weights and names, and integer days-off settings.
- Testing: expand the API smoke suite with invalid-input and DST-crossing round-shift regressions, and run it in normal CI.
- Security: stop returning the resolved Home Assistant ingress path in a response header.
- Add-on: add Supervisor documentation and icon metadata assets.
- Add-on: publish both amd64 and aarch64 container images.
- Startup: remove redundant Prisma client generation and sensitive configuration logging.
- Containers: normalize shell script line endings so images built from Windows checkouts start on Linux.
- Nginx: remove the duplicate `text/html` MIME declaration that caused a startup warning.
- Runtime: stop the add-on if either Nginx or Next.js exits so Supervisor can recover it.
- Caching: limit ingress body rewriting to HTML, disable API caching, require HTML revalidation, and cache hashed Next.js assets as immutable.
- Ingress: preserve the external ingress prefix on redirects without leaking the add-on's internal origin.
- Backups: request cold backups so SQLite is quiesced before Supervisor snapshots `/data`.
- Reliability: make first-use settings creation safe when simultaneous requests arrive.
- Accessibility: improve text/button contrast and give administrative selectors accessible names.
- Testing: add migration upgrade, rollback, concurrency, cold backup/restore, ingress navigation, redirect, asset, process-failure, accessibility, and mobile viewport coverage.
- Project: add an MIT license, support and security policies, generated-release-note configuration, and full release notes.
- Automation: add weekly Dependabot updates for npm, GitHub Actions, and Docker dependencies.
- Security: make production dependency auditing and high/critical container vulnerability scans release-blocking.
- Runtime: use Node.js 24 with production-only dependencies and remove npm tooling from published runtime images.
- CI/CD: update JavaScript-based GitHub Actions to their Node.js 24 releases.

## v3.2.2

- Weights: fixed week assignment when saving entries across daylight saving time boundaries, preventing later-week edits from being stored against the prior week.

## v3.2.1

- Round history (mobile): replaced compressed table rendering with a readable card layout for completed rounds.
- Historical round modal: fixed vertical scrolling behavior so full round content is scrollable on smaller viewports.
- Historical round modal: restored normal round wheel sizing to prevent unintended overflow introduced by the prior modal wrapper.

## v3.2.0

- Help: added a centralized in-app Help system with a dedicated `/help` page and shared help content source.
- Help UX: added Help navigation links on Home, People, Person, and Admin pages for quick access.
- Home: revised layout to show People first, followed by Admin/Help actions, then a cleaner Quick Start section.
- Home copy: updated setup guidance to explicitly include tracker setup (people, trackers, categories).
- Help formatting: simplified content into readable lists (less card/button-like visual treatment).
- Categories: added admin controls to enable/disable `Treat` and `Sick` per category (default on).
- Entry behavior: status cycling now respects category settings and skips disabled statuses.
- Admin UX: replaced tracker type rename JS prompt with a proper modal.
- Admin UX: compacted and clarified tracker-type creation controls and section labels.
- Person UX: added derived context label showing week start day (for example, "Weeks start on Monday.").

## v3.1.0

- Quality: resolved lint blockers and warnings so `npm run lint` is clean.
- Person UI: tracker controls refined; `Add another tracker` is now an inline right-aligned button and visual clarity improved.
- CI/CD: added normal development CI workflow for `main`/PRs (`lint`, `typecheck`, `build`) separate from tag-based publish workflow.
- Testing: added lightweight API smoke test command (`npm run test:smoke`) covering create/update/delete flow for person/tracker type/tracker/round.
- Data integrity: added DB-level guard to enforce `Round.personId` matches selected `Tracker.personId`.
- Health/ops: added liveness endpoint (`/api/health`) and readiness endpoint (`/api/ready` with DB ping).
- Containers: added Docker `HEALTHCHECK` using `/api/health`.
- Home Assistant: added add-on `watchdog` URL to monitor `/api/health`.
- Documentation: refactored docs to be add-on-first in root README; moved Docker install and development runbook details into `docs/`.

## v3.0.1

- Person UI: prevent brief tracker-selector flash while loading the initial active tracker/round state.

## v3.0.0

- Major feature: add global `Tracker Types` and person-level `Trackers` (one or more active trackers per person).
- Categories now belong to a tracker type (same category workflows, now scoped per tracker type).
- Backward-compatible data migration: existing data is backfilled into a `Default` tracker type/tracker structure.
- Rounds now run within a selected tracker, while preserving existing round behavior.
- Round numbering now scopes by tracker type per person (for example, first round in a new tracker type is `Round 1`).
- Person UI: active tracker selection/creation flow cleaned up for common single-tracker use, with multi-tracker support.
- Admin UI: tracker-type management, per-type category management, tracker visibility/removal controls, and clearer rounds-by-tracker context.
- Confirmation prompts updated for clarity on destructive actions (person + tracker + round context where relevant).

## v2.1.5

- Summary: cap per-week category scoring to avoid over-crediting missed days.
- Summary: refresh layout styling and spacing for active-round summary.

## v2.1.4

- Active round: add completed-weeks summary panel with cleaner layout.
- RoundWheel: improve global click-to-dismiss for week progress.

## v2.1.3

- RoundWheel: clicking anywhere dismisses the week progress popup.
- RoundWheel: improve weight icon target size and add weight actions in the mobile week overlay.
- Weights: refine mobile week overlay actions and weight icon hit target.

## v2.1.2

- RoundWheel: improve weight icon click target.

## v2.1.1

- Build: fix weight API type check for production build.

## v2.1.0

- Weights: add weekly weight tracking per round with editable per-week entries.
- Weights: show weight value in week headers and tooltips, plus in the mobile week overlay.
- Weights: new compact weight-by-week chart with goal line support (active + history).
- Rounds: add optional goal weight when starting or editing a round.
- Settings: add App Settings for weight units (Lbs/Kg) and use the selected unit in charts and labels.

## v2.0.4

- UI: remove “copy sidebar URL” actions (ingress links were unreliable).
- Categories: delete modal can remove category data from active rounds.

## v2.0.3

- RoundWheel: slightly reduce glyph size in thinner rings (better at 5 categories).
- UI: add “copy sidebar URL” action per person on Home and People pages.

## v2.0.2

- Categories: add “apply to latest rounds” option for new categories and name edits.

## v2.0.1

- People: edit and delete persons (delete cascades all their rounds and entries).
- Rounds: unify the start-round modal so 4/8-week selection appears for new and existing people.
- UI: dark-theme the start-round date picker.

## v2.0.0

- Rounds: choose 4-week or 8-week length when starting a new round (default 8).
- Person page: add “Edit Start Date” modal to shift all entries in the active round.
- Categories: enforce max 5 active categories (UI + API) and show messaging when at limit.
- Categories: add edit (rename) modal and soft-delete (inactive) behavior; re-adding a name reactivates it.
- Categories: new `allowDaysOffPerWeek` setting (0–5) with admin UI + API validation.
- Database: new Category column `allowDaysOffPerWeek` with default 0 via migration.
- History table: % complete now accounts for allowed days off per week and caps at 100%.
- RoundWheel: per-week progress dashes for all weeks, plus week label hover/tap tooltip with per-category mini bars.
- Admin UI: dark-themed select styling for days-off dropdowns.
- UI: align modal/admin/roundwheel surfaces with Home Assistant dark background.

## v1.1.19

- Person page: add "Edit Start Date" modal that shifts all entries in the active round.
- Add-on: custom store icon (`logo.png`) replaces the default puzzle piece.

## v1.1.18

- Mobile round wheel: tap to open a week overlay with all categories and weekday labels.
- Overlay now centers on screen and scrolls within a capped height for phones.

## v1.1.17

- Add conditional `./_next` rewrite for direct access without affecting ingress.

## v1.1.16

- Revert to the v1.1.8 ingress-stable configuration and remove base href injection.

## v1.1.15

- Fix layout header access for Next async headers API.

## v1.1.14

- Force dynamic rendering for layout to allow ingress header inspection.

## v1.1.13

- Add base href derived from ingress header to fix direct access asset paths.
- Forward ingress path header from nginx for server-side base URL detection.

## v1.1.12

- Revert asset prefix removal to restore ingress stability.

## v1.1.11

- Remove `NEXT_PUBLIC_ASSET_PREFIX` so direct access uses absolute `/_next` assets.
- Keep ingress rewrites intact to preserve sidebar/Open Web UI routing.

## v1.1.10

- Revert Previous Changes

## v1.1.9

- Limit ingress sub_filter rewrites to HTML to avoid client-side routing issues.
- Rewrite relative `./_next` URLs in HTML so direct access loads assets correctly.

## v1.1.8

- Detect ingress prefix for HA sidebar and `/hassio/ingress` URL formats.
- Keep nested `/_next` normalization while removing the problematic `./_next` rewrite.

## v1.1.7

- Fix ingress asset routing for nested pages by normalizing `/_next` requests.
- Rewrite relative `./_next` asset URLs to the ingress prefix to prevent chunk 404s.

## v1.1.6

- Fix ingress prefix initialization so links/rendered routes are correct on first paint.
- Home links now force full navigation with trailing slash to avoid 404s in ingress.

## v1.1.5

- Ingress detection updated to support HA sidebar URL format and reduce route flakiness.
- Initial ingress prefix resolves earlier to avoid mismatched links/requests on first render.

## v1.1.4

- Round wheel: add label slice and centered person + round text for clarity.
- UI: update background to match Home Assistant dark dashboards.
- Home page: list people for direct navigation (removed separate People button).
- Add-on: expose direct access port and improve iframe compatibility.
