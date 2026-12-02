# Music streaming API specification

**Draft 0.1 · 2 December 2026 · Baseline: Myanmar Music Streaming BRD 0.2**

The API serves the admin portal, listener website, and listener mobile app. The initial listener territory is Myanmar and the beta catalog includes licensed Myanmar and international releases. All paths below are relative to `/v1`, except the identity provider’s authorization endpoints. The formats and status names in this draft are the shared contract for the three clients.

## 1. Request conventions and access

- Use JSON over HTTPS. IDs are opaque UUID strings. Timestamps use UTC ISO 8601. Locale is `my` or `en`, territory uses two-letter country codes, and durations and playback positions use milliseconds.
- Public access means no listener account is required. For the proposed closed beta, registered listeners and guests both need an invite entitlement. `POST /beta/sessions` exchanges an invite code for a beta session. The web transport uses a secure, HttpOnly session cookie and the app uses a beta bearer credential for signed-out requests. An authenticated listener session carries the beta entitlement. A missing, revoked, or expired entitlement returns `403 BETA_ACCESS_REQUIRED`. Exchange retries by the same client reuse the redemption and do not consume another invite. Invite issuance is an operations process for the beta.
- Proposed account flow is email one-time-code sign-in, including signup and account recovery, through a shared identity provider. Website auth uses a server-side session with secure cookies and CSRF protection on mutations. The mobile app uses OAuth authorization code with PKCE in the system browser and stores refresh credentials in platform-protected storage. Staff sign-in requires MFA and separate staff access. Listener and staff sessions cannot substitute for each other.
- Cursor lists accept `limit` (default 20, maximum 50) and `cursor`, and return `items` and `nextCursor` (null at the end). Cursors are opaque and scoped to their filters. Search uses the same contract.
- Use `Idempotency-Key` for create-playlist, add-playlist-item, playback-session creation, support submission, deletion requests, upload initialization, and admin workflow actions. Network retries reuse the original key and payload. A key reused for a different payload returns `409 IDEMPOTENCY_CONFLICT`. The server retains keys for a proposed 24 hours. PUT and DELETE use repeat-safe semantics. Supply an idempotency key for deletes that use If-Match so a response lost after deletion can be replayed.
- Playlist and admin detail responses expose an `ETag`. Send `If-Match` for playlist edits, item operations, and admin updates/actions on existing resources. Return `428 PRECONDITION_REQUIRED` when missing and `412 STALE_VERSION` when stale. After a stale response, fetch the current record before resubmitting. Idempotent retries replay the original response before rechecking its preconditions.
- Success codes are 200 for reads, updates, and synchronous actions, 201 for creates, 202 for queued requests, and 204 for deletes and logout. Return `Retry-After` with throttled requests. Request failures use a stable code the clients translate to Burmese or English.

```json
{
  "error": {
    "code": "TRACK_UNAVAILABLE",
    "message": "This track is unavailable.",
    "requestId": "req_7ad9",
    "details": []
  }
}
```

| Status | Common error codes |
| --- | --- |
| 400 | INVALID_INPUT, INVALID_CURSOR |
| 401 | AUTH_REQUIRED, SESSION_EXPIRED, REAUTH_REQUIRED |
| 403 | FORBIDDEN, BETA_ACCESS_REQUIRED, REGION_RESTRICTED, REGION_UNVERIFIED |
| 404 | NOT_FOUND, including another listener’s private resources |
| 409 | TRACK_UNAVAILABLE, RIGHTS_INCOMPLETE, ASSET_NOT_READY, INVALID_STATE, IDEMPOTENCY_CONFLICT |
| 412 / 428 | STALE_VERSION / PRECONDITION_REQUIRED |
| 429 / 503 | RATE_LIMITED / SERVICE_UNAVAILABLE |

## 2. Listener endpoints

`Beta` means an entitled guest or signed-in listener. `Listener` requires an entitled authenticated listener. Policies and support use public routes so rights owners and signed-out users can reach them.

| Method and path | Access | Inputs and result |
| --- | --- | --- |
| POST /beta/sessions | Public | `{inviteCode}` → website session cookie or app beta credential and expiry, according to caller registration. |
| GET /me | Listener | Current account `{id,email,displayName,locale,dataSaver}`. |
| PATCH /me/preferences | Listener | `{locale?,dataSaver?}` → saved preferences. Omitted fields retain their current values. |
| POST /auth/logout | Authenticated | Revoke the current app refresh session or clear the website session. Return 204. |
| GET /home | Beta | Optional `locale` → titled, ordered collections with playable track previews. |
| GET /search | Beta | `q` required (1–100 characters after trimming), optional `type=track,artist,release`, `catalog=myanmar,international`, `locale`, pagination → typed hits. Search original titles, approved alternate names, and Burmese Unicode, with a Zawgyi fallback for applicable queries. |
| GET /artists/{artistId} | Beta | Artist credits and paginated available releases. |
| GET /releases/{releaseId} | Beta | Release metadata and ordered playable tracks. A release may be an album, EP, or single. |
| GET /tracks/{trackId} | Beta | Track metadata. Public detail returns 404 for hidden tracks. |
| GET /collections/{collectionId} | Beta | Curated collection and paginated playable tracks. |
| POST /playback/sessions | Beta | `{trackId,quality,clientPlatform,searchId?}` → short-lived stream authorization. `quality` is `standard` or `data_saver`. |
| POST /playback/sessions/{sessionId}/refresh | Beta | Recheck current entitlement and rights → replacement manifest authorization and expiry. Session must belong to the current caller. |
| POST /playback/events | Beta | `{events:[{eventId,sessionId,type,positionMs,sequence,occurredAt}]}` → `acceptedEventIds`, `duplicateEventIds`, and `rejected:[{eventId,code}]`. Accept up to 25 events per request. |
| GET /me/likes | Listener | Paginated saved tracks. Unavailable entries include their last known display label and status only. |
| PUT /me/likes/{trackId} | Listener | Save an available track → 200 with saved state. |
| DELETE /me/likes/{trackId} | Listener | Remove a like, including an unavailable track. |
| GET /me/playlists | Listener | Paginated private playlist summaries. |
| POST /me/playlists | Listener | `{name}`, trimmed 1–100 characters → playlist with empty entries and ETag. |
| GET /me/playlists/{playlistId} | Listener | Playlist detail and ETag, plus ordered entries with availability. |
| PATCH /me/playlists/{playlistId} | Listener | `{name}` → renamed playlist and new ETag. |
| DELETE /me/playlists/{playlistId} | Listener | Delete playlist. A confirmed retry with the same authorization and operation key can replay the delete response. |
| POST /me/playlists/{playlistId}/items | Listener | `{trackId}` → new entry and updated playlist ETag. A track can appear more than once. |
| DELETE /me/playlists/{playlistId}/items/{itemId} | Listener | Remove the named entry. Return 204 and updated playlist ETag. |
| PUT /me/playlists/{playlistId}/item-order | Listener | `{itemIds:[...]}` must contain all current item IDs exactly once. Return reordered playlist and ETag. |
| GET /policies/{policyKey} | Public | `privacy` or `terms`, optional `locale` → versioned localized text and effective date. |
| POST /support/requests | Public | `{category,message,contactEmail?,resourceId?}`; guest contact email required. Categories are `playback`, `account`, `rights`. Return 201 and case reference. |
| POST /me/deletion-requests | Listener | Requires recent identity verification and `{confirm:true}`. Return 202 and case reference, revoke sessions, and block further account access once accepted. |

### Listener data and playback

- A track display record has `id,title,artists:[{id,name}],releaseId,durationMs,catalog,artworkUrl,availability`. Artist and release display records expose original titles/names, localized display values when present, and stable IDs. Track `catalog` is an editorial classification, independent of legal territory. A private playlist contains `id,name,updatedAt,items:[{id,trackId,position,availability,track?}]`.
- Search returns `searchId` for attribution, `items:[{type,id,title,subtitle,artworkUrl,catalog}]`, and a cursor. Clients pass the relevant `searchId` only on a play selected from that result set. The backend owns ranking, normalization, eligibility, and catalog filters.
- Playback uses an adaptive audio manifest with standard and data-saver variants. Use a short-lived signed manifest URL with segment access also protected. The server uses a trusted territory determination, with unknown territory denied. Playback requires an approved, effective rights grant that covers the entire proposed use, a published in-window track, ready media, and no active takedown. An unavailable track cannot be enabled by the client.
- On withdrawal, block new authorizations and refreshes immediately. Cap issued media access, downstream cache lifetimes, and playable buffered duration so existing access and stale catalog visibility expire within 15 minutes of withdrawal or sooner where required. Set expiry to the earliest applicable rights/window cutoff or the short token lifetime. Monitor both authorization and cache behavior during takedown tests.
- Event types are `started`, `progress`, `paused`, `ended`, and `failed`. Send `started` once audible playback begins and progress at a proposed 15-second cadence during playback. Deduplicate by `eventId`, validate the session binding, and handle queued events arriving out of order. Build reportable plays using contract-specific rules and server-assigned track, partner, and territory attributes. Keep access tokens, email, and full IP addresses out of analytics payloads. Retention and late-event windows require approval.

```json
{
  "sessionId": "83fcaa83-da7b-4b0f-ac73-056d3d15029d",
  "trackId": "8f04303a-f368-4517-b397-3f4d622d6415",
  "quality": "data_saver",
  "manifestUrl": "https://media.example.test/signed/manifest.m3u8",
  "expiresAt": "2026-12-02T08:05:00Z"
}
```

## 3. Staff endpoints

Every staff endpoint requires staff authentication and a matching permission. These routes never expose rights evidence in listener responses. Resource writes validate inputs server-side and record actor, time, request ID, and relevant changes or action reason.

| Method and path | Permission | Inputs and result |
| --- | --- | --- |
| GET /admin/me | Any staff | Effective staff roles and permissions. |
| GET, POST /admin/artists or /admin/releases or /admin/tracks | `catalog.read` / `catalog.write` | List by status or search. Create using original title/name, aliases and locale, credits, and parent IDs as applicable. A track includes release, catalog, ordering, and asset references. |
| GET, PATCH /admin/artists/{id} or /admin/releases/{id} or /admin/tracks/{id} | `catalog.read` / `catalog.write` | Fetch detail or edit metadata. Track detail contains publication and asset readiness states. |
| POST /admin/assets/uploads | `catalog.write` | `{kind,fileName,contentType,sizeBytes,sha256}` → `{assetId,uploadUrl,uploadHeaders,expiresAt}`. `kind` is `audio` or `artwork`. |
| POST /admin/assets/{id}/complete | `catalog.write` | Confirm transfer and queue validation/transcoding → 202. This action is idempotent and the server verifies the uploaded bytes. |
| GET /admin/assets/{id} | `catalog.read` | Asset state `pending_upload`, `processing`, `ready`, or `failed`, with an actionable error for failure. |
| GET, POST /admin/partners | `rights.read` / `rights.write` | Search or create a rightsholder, label, or distributor record. |
| GET, PATCH /admin/partners/{id} | `rights.read` / `rights.write` | Partner details or updates to partner name, type, and business contact. |
| GET, POST /admin/rights-grants | `rights.read` / `rights.write` | Filter by partner, track, territory, status, or expiry. Create a draft grant. |
| GET, PATCH /admin/rights-grants/{id} | `rights.read` / `rights.write` | Read restricted detail or update a draft. Material changes to approved rights require a reviewed replacement or revocation. |
| POST /admin/rights-grants/{id}/approve or POST /admin/rights-grants/{id}/revoke | `rights.approve` | `{reason}` → audited state change. Revocation triggers eligibility re-evaluation for impacted tracks. |
| POST /admin/tracks/{id}/publish | `catalog.publish` | `{publishAt?,reason}` → scheduled or published track if readiness and rights checks pass. |
| POST /admin/tracks/{id}/unpublish | `catalog.publish` | `{reason}` → immediate removal from playback eligibility. |
| GET, POST /admin/collections | `editorial.read` / `editorial.write` | List or create collections with localized labels, ordered track IDs, and optional order on Home. |
| GET, PATCH /admin/collections/{id} | `editorial.read` / `editorial.write` | View or edit a collection. Parent settings and order updates are atomic. |
| POST /admin/collections/{id}/publish or POST /admin/collections/{id}/unpublish | `editorial.write` | `{publishAt?,reason}` for publish, `{reason}` for unpublish. |
| GET /admin/support-cases, GET /admin/support-cases/{id} | `support.read` | List by queue or state, or view an assigned case. Sensitive records also require scope to that queue. |
| PATCH /admin/support-cases/{id} | `support.write` | Update assignee, state, and note. Rights and deletion queues require the matching scoped permission. |
| GET /admin/takedowns or GET /admin/takedowns/{id} | `rights.read` | List or view takedowns by state, affected track, or support case. Detail exposes ETag. |
| POST /admin/takedowns | `rights.approve` | `{trackIds,caseId?,reason}` atomically blocks the selected tracks and creates an audit record. |
| POST /admin/takedowns/{id}/resolve | `rights.approve` | `{reason}` closes the case. Restoration requires a separate eligibility review and publish action. |
| POST /admin/reports/usage | `reports.export` | `{partnerId,territory,periodStart,periodEnd,timeZone}` → 202 and report ID. Period start is inclusive and end is exclusive. |
| GET /admin/reports/usage/{id} | `reports.export` | Report state `queued`, `running`, `ready`, or `failed`. A ready report provides a short-lived, permission-scoped CSV link. |
| GET /admin/audit-events | `audit.read` | Filter by actor, entity, action, and time. Exclude credentials, signed URLs, and agreement contents. |

A rights grant contains `partnerId,trackIds,territories,startsAt,endsAt,allowedUses,agreementRef,reportingRuleRef,status`. Grant windows are start-inclusive and end-exclusive. Proposed grant states are `draft`, `approved`, and `revoked`. Track states are `draft`, `scheduled`, `published`, and `unpublished`, with eligibility calculated separately from state. Revalidate at scheduled activation as well as when playback starts. Export track identifiers, territory, eligible plays, rule/version, and window for reconciliation.

### Staff write fields and lifecycle

| Resource | Draft request fields |
| --- | --- |
| Artist | `name,aliases[]`. Each alias carries `value` and optional `locale`. |
| Release | `title,aliases[],artistIds[],type,releaseDate?,artworkAssetId?`. Type is `album`, `ep`, or `single`. |
| Track | `title,aliases[],artistIds[],releaseId,catalog,discNumber,trackNumber,audioAssetId?,artworkAssetId?`. Catalog is `myanmar` or `international`. Duration is derived from validated audio. |
| Partner | `name,type,businessContact?`. Type is `artist`, `label`, `distributor`, or `other`. |
| Collection | `titleByLocale,descriptionByLocale?,trackIds[],homeOrder?`. Burmese and English titles are required at publication. |
| Case update | `assigneeId?,status?,note?`. States are `open`, `in_progress`, and `resolved`. Queue and case category are server-controlled. |

Partial updates keep omitted fields. A duplicate release position, unknown reference, or invalid transition returns a field or state error. Upload URLs are short-lived and bound to the approved object. Staff list endpoints use the common pagination contract. Track detail exposes structured blockers and the last scheduling failure, including the failed check and time. Use partner-level access on both report generation and download. Rights revocation only removes playback eligibility when remaining approved grants do not cover the use, or when a separate takedown applies.

## 4. Verification and delivery decisions

Traceability covers BR-01 to BR-09. Contract tests cover guest entitlement, Unicode and Zawgyi matches, cross-account isolation, concurrent playlist edits, duplicate retries, both catalog types, rights expiry, unknown territory, takedowns during active playback, and two partner report reconciliations. Before freezing the contract, confirm the identity provider, beta invite issuance, territory policy, media format compatibility, supported variants, analytics retention, and agreement-specific reporting rules.
