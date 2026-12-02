# Admin portal specification

**Draft 0.1 · 2 December 2026 · Baseline: Myanmar Music Streaming BRD 0.2**  
**Companion contract:** [API_Specification.md](API_Specification.md)

A staff-only website for managing Myanmar and international releases, publishing editorial collections, handling takedowns and support, and exporting contracted usage reports. Access is determined by server permissions. Operators can work on desktop layouts with keyboard navigation, readable Burmese and international names, and clear status and error messages.

## 1. Roles and permissions

Roles below are proposed assignments of the API permissions. The API enforces each permission and queue scope. A staff member can hold multiple roles if approved.

| Role | Typical access |
| --- | --- |
| Catalog operator | Catalog lists and metadata, asset upload and processing status. Can request review through the operating workflow. |
| Publisher | Catalog view plus track scheduling, publishing, and unpublishing. |
| Rights officer | Partner records, agreement evidence, grants, approval or revocation, and takedown. Evidence is visible only to authorized staff. |
| Editor | Catalog read and curated collection creation, scheduling, and publication. |
| Support agent | Scoped account and playback queues. Assign rights and deletion queues only to approved staff. |
| Finance or reporting operator | Partner-scoped usage report generation and export. |
| Auditor | Read-only audit activity with sensitive fields excluded. |

Staff authentication and MFA are provided through the chosen identity provider. Staff provisioning and role assignment use an approved operations process for beta. A permission change takes effect at the API, even with an open browser tab.

## 2. Screens

| Route | Screen requirements | API and BRD |
| --- | --- | --- |
| /login | Staff sign-in, expired-session recovery, and access denied screen. | Staff identity flow and `GET /admin/me` |
| /catalog, /catalog/tracks/{id} | Search or filter artists, releases and tracks. Edit credits, original titles, approved aliases, catalog origin, and album order. Show upload readiness, publish state, and current blockers. | Admin artist, release, track and asset endpoints · BR-06 |
| /rights, /rights/grants/{id} | Filter by partner, title, territory, status and expiry. Manage partner details and review grant terms and approval history. Highlight upcoming expirations and tracks covered. | Admin partner and rights-grant endpoints · BR-06, BR-07 |
| /collections, /collections/{id} | Edit Burmese and English labels, arrange tracks, order Home sections, preview Myanmar-only, international-only or mixed collections, and schedule publication. | Admin collection endpoints · BR-05 |
| /support, /support/cases/{id} | Lists by assigned queue, status and assignee. Show case reference, requester contact when authorized, history, actions, and related track IDs. | Admin support-case endpoints · BR-07, BR-09 |
| /rights/takedowns | Start an emergency takedown from a case or track, show the affected track set and capture a reason. Show the recorded outcome and allow authorized resolution. | Admin takedown endpoints · BR-07 |
| /reports/usage | Select partner, territory, time zone, and reporting interval. Show queued/running/ready/failed and download approved CSV. | Admin usage report endpoints · BR-08 |
| /audit | Filter by time, actor, action, or resource. Show who changed what and why, with request ID for support. | Admin audit endpoint · BR-06, BR-07 |

Default the authorized post-login view to the first available work area. Use Yangon time for schedule display by default and show the selected time zone explicitly. Submit normalized UTC timestamps. Label report periods with both the reporting timezone and the effective start/end boundary.

## 3. Operating workflows

**Ingest and prepare.** Create or match the artist and release, create the track, and enter credits and original titles. Upload audio and artwork, show progress and cancel or retry locally, then confirm transfer. Poll asset status with backoff. Display a useful failure message and allow a replacement upload. The track remains a draft until media and rights checks pass.

**Approve and publish.** Record the rightsholder, agreement reference, track scope, Myanmar territory and use, dates, and reporting rule. An authorized reviewer approves the grant. The publisher sees readiness, enters a reason, and publishes immediately or schedules a time. Show scheduled activation failures so an operator can correct the record. Draft metadata edits on an already published track are subject to server validation. A material change to approved rights follows the replacement or revocation flow.

**Withdraw and reconcile.** An authorized rights officer reviews the affected tracks, supplies the reason, and submits a takedown. Success shows the case or action reference and the playback block time. New authorization stops immediately, and current access and cached visibility expire within the BRD window. Closing a case records the resolution. Restoration requires clearing the applicable block through that resolution and passing the publish checks again. The reporting operator can independently request a report for a Myanmar and an international partner and reconcile it against a controlled period.

**Support and deletion.** Queue categories are playback, account, rights, and account deletion. Support records triage, assignee, notes and resolution. For deletion, use the approved fulfillment process and record completion in the scoped case after the requested data handling is performed.

## 4. Interface states and acceptance

- Show waiting, empty, ready, stale version, blocked, and failed states with a next action. Preserve unsaved field values on validation and stale-version errors. Show server changes before staff choose to reapply.
- Confirm rights revocation, withdrawal, and takedown with track count and reason. Disable repeated submissions in flight and reuse operation identifiers after an ambiguous network response.
- Verify a catalog operator cannot approve a grant, a denied endpoint remains denied when called directly, and scoped support staff cannot access another queue.
- Verify incomplete rights and unprocessed assets block publication. Verify the effective date, rights expiry, rights revocation, and takedown behavior on the website and app.
- Publish and play an eligible Myanmar track and international track. Validate mixed collections and reconcile a report for one partner in each catalog.
- Test keyboard focus, accessible form errors, Burmese text display, audit records, and expired sessions before beta.
