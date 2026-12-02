# Listener website specification

**Draft 0.1 · 2 December 2026 · Baseline: Myanmar Music Streaming BRD 0.2**  
**Companion contract:** [API_Specification.md](API_Specification.md)

A responsive music website for listeners in Myanmar. Entitled guests can browse and stream the Myanmar and international beta catalogs. Signing in enables likes and private playlists. Use an original visual identity and prioritize mobile browsing, search and playback. Desktop browser support extends the same journeys.

## 1. Pages and navigation

| Route | Page and behavior | API and BRD |
| --- | --- | --- |
| /join | Enter the beta invite code. Show accepted, invalid, expired, and retry states. Enter Home as an entitled guest after acceptance. | `POST /beta/sessions` · BR-01 |
| / | Home with staff-curated Myanmar, international, and mixed collections. Show ordered section previews and link to full collections. | `GET /home` · BR-01, BR-05 |
| /search?q=… | Unified track, artist, and album results, with optional type and catalog filters. Put query and filters in the URL. Preserve search text on return. | `GET /search` · BR-02 |
| /artists/{id}, /releases/{id}, /tracks/{id} | Display artwork, credits, and available music. Use album terminology in the interface where appropriate. Provide explicit play controls. | Catalog detail endpoints · BR-01 |
| /collections/{id} | Show ordered collection tracks and allow playback from an item or the start. | `GET /collections/{id}` · BR-05 |
| /library, /library/playlists/{id} | Sign-in gate, liked tracks, and playlist views. Create, rename, reorder, add, remove and delete. Mark unavailable saved entries and allow removal. | `/me/likes`, `/me/playlists` · BR-04 |
| /sign-in | Shared account flow with email code. Return to the initiating page and let the user complete the action after sign-in. | Shared identity flow and `GET /me` · BR-01 |
| /settings | Burmese/English, Data Saver, privacy, terms, sign-out, and deletion request. | Preferences, policies, logout, deletion · BR-02, BR-03, BR-09 |
| /help | Playback, account and rights support form. Return a case reference on submission. | `POST /support/requests` · BR-09 |

Primary navigation is Home, Search, and Library. Use a compact player on small screens and a persistent player on larger screens. The player shows the selected track, start/pause, position, previous/next, and a way to inspect the queue and find Data Saver. Make navigation, player controls, and playlist reordering usable by keyboard.

## 2. Listening and saved music

- Start playback only after a user action. Preserve the queue and playback across internal route changes. Start each queued track through the playback authorization endpoint. Show the selected track and state after refresh, then request playback again when the listener chooses to resume. Saved queue or position on the current browser is optional and must be cleared on sign-out if tied to an account.
- Make Data Saver selectable before first playback. Signed-out preferences are local to the browser. For signed-in users, load saved preferences from the account. Apply a change on the next track start or after the listener chooses to restart the current track in the selected quality.
- Keep the current track and position after temporary network loss. On reconnect, refresh authorization if it has expired. Offer Retry if recovery fails. A rights restriction or withdrawal shows a distinct unavailable state. Skip unavailable queue entries when advancing and report that an item was skipped.
- Display search, player, library, and support states in Burmese or English. Render original artwork credits and titles where provided. Preserve typed search text, use the shared server search, and render recent search input locally only if approved for retention.
- Protect private library state on sign-out. Avoid caching private responses or signed media links in browser storage. With a playlist version conflict, refresh and show the new order before the listener tries again. If login is required when a guest presses Like or Add, return them to that item and preserve the intended action for completion.

## 3. Test and release criteria

| Check | Expected outcome |
| --- | --- |
| Guest and account access | Valid invite enables guest playback. Invalid invite explains the problem. Account sign-in enables saving. A second browser login shows the same likes and playlists. |
| Unified search | Unicode Burmese, approved Zawgyi variants, Latin aliases and original title examples find expected Myanmar and international tracks. Empty and zero-result states give clear next actions. |
| Playback | Test play, pause, seek and queue on the agreed Chrome, Safari and Firefox matrix, including mobile browsers selected by QA. Test navigation, connection drops, expired authorization, and withdrawn tracks reached by deep links or playlists. |
| Performance | On the agreed network profile, at least 95% of successful starts begin within five seconds and at least 98% of eligible attempts start. Measure Data Saver against 25 MB per hour of audio delivery. |
| Access and usability | Verify keyboard focus, text resizing, readable Burmese glyphs and line heights, and player announcement of important errors. Validate representative narrow, tablet, and desktop widths. |
| Support and account privacy | Signed-out rights owners can submit an issue. A deletion request reaches its queue, ends account access, and displays the submitted case reference. |

Confirm supported browser/OS versions, font choice, and localized UI copy before release. The BRD network test profile is 1 Mbps downstream, 150 ms round-trip latency, and 1% packet loss.
