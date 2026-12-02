# Listener mobile app specification

**Draft 0.1 · 2 December 2026 · Baseline: Myanmar Music Streaming BRD 0.2**  
**Companion contract:** [API_Specification.md](API_Specification.md)

A native listener app for discovering Myanmar and international tracks from the same beta catalog as the website. This specification covers the requested app. The BRD currently places native apps after the web beta. The proposed mobile pilot starts on Android, with iOS and any simultaneous launch subject to a release decision. The framework remains open.

## 1. Screens and navigation

| Screen | User behavior | API and BRD |
| --- | --- | --- |
| Welcome and beta access | Redeem an invite and continue as a guest. Show sign-in entry and access or network errors separately. | `POST /beta/sessions` · BR-01 |
| Home | Browse Myanmar, international and mixed staff-curated collections. Open a collection, release or artist. | `GET /home`, catalog details · BR-01, BR-05 |
| Search | Search tracks, artists and albums with optional type and catalog filters. Show loading, zero results and retry states. | `GET /search` · BR-02 |
| Collection, artist, release and track | Show catalog credits and ordered available music. A confirmed external link opens the corresponding screen after required access steps. | Catalog detail endpoints · BR-01, BR-07 |
| Mini-player and Now Playing | Show track, artist, progress and playback state. Full player includes seek, next/previous and queue. Data Saver is discoverable before playback. | Playback sessions, refresh and events · BR-03 |
| Library | Present likes and private playlists. Prompt guests to sign in. Support playlist management, with an accessible way to reorder tracks. | Likes and playlist endpoints · BR-04 |
| Settings | Choose Burmese/English, Data Saver, privacy, terms, account deletion and sign-out. | Preferences, policies, logout, deletion · BR-02, BR-03, BR-09 |
| Help | Submit playback, account or rights issues. Present the returned case reference. | `POST /support/requests` · BR-09 |

Use Home, Search, and Library as top-level destinations. On sign-in, continue from the triggering screen after the identity provider returns. On launch from a shared link, check entitlement, fetch the current resource, and ask for a play action. An unavailable resource shows a recovery path to Home or Search.

## 2. Mobile playback and data

- Maintain one active playback queue per app instance. Keep streaming when the app moves to the background or the screen locks, with system media controls and notification metadata. Integrate with system audio focus, pause for interruptions where required, and handle output changes such as headphones disconnecting. Resume after an interruption only when platform behavior and the listener’s prior intent permit it.
- Use on-demand streaming with a Data Saver variant. Signed-out preferences are local. Signed-in preferences and saved music use the shared account. Once chosen, apply Data Saver to the next start and make the active audio quality visible in the player settings.
- On a connection drop, hold the queue and playback position and show a reconnecting state. When online, reauthorize if needed and resume or offer Retry. A denied refresh removes playback access and shows the appropriate message. Spotify-style offline downloads remain outside this native pilot.
- Retain only transient stream data needed for playback. Never persist signed stream URLs or usable audio as an offline feature. Keep protected account credentials in platform secure storage. On logout, revoke the associated session and clear private account state from the device, including any cached playlist data.
- Use server-provided availability and version checks. An unavailable playlist item remains removable. A stale edit refreshes the list and asks the listener to retry the operation. Retry queued telemetry with the same event IDs, using a bounded queue and the approved retention policy.

## 3. Acceptance and release checks

| Check | Expected outcome |
| --- | --- |
| Guest, account and shared library | An entitled guest plays either catalog. Account state synchronizes through the shared backend. A playlist created in the app appears on the web after sign-in and refresh. Another account cannot view it. |
| Background player | Playback continues on lock or background. Media controls pause and resume as expected. Test phone-call or competing-audio interruptions, Bluetooth switching, and headphone disconnects. |
| Network and performance | Test representative Android phones on BRD network conditions, switching between Wi-Fi and mobile data, temporary offline, and authorization expiry. Meet proposed start time, reliability and Data Saver targets from the BRD. |
| Language and accessibility | Test Unicode Burmese, Zawgyi query variants, Latin aliases and original-title searches using both catalogs. Confirm accessible names, screen-reader order, larger text, contrast, and reorder controls. |
| Rights and privacy | Takedowns block new playback and existing access within the approved window. Deep links cannot bypass entitlement or availability. Deletion requests reach the support queue and revoke access. |
| Pilot rollout | Validate credentials and links in a release build, app signing and distribution, crash and playback monitoring, and an internal tester rollout before inviting listeners. |

Confirm Android device and OS coverage, app-link domains, release distribution, iOS timing, playback framework, and approved crash-report data. If iOS ships, repeat the same functionality checks against its release build, media controls, audio routing and accessibility behavior.
