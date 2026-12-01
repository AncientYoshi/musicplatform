# Myanmar Music Streaming Service

**Business Requirements Document · Version 0.2 · 1 December 2026**  
**Status** Draft for review · **Product name** To be decided · **Initial market** Myanmar

## 1. Product purpose

Build an on-demand music streaming service where listeners in Myanmar can discover Myanmar and international music, search using names they know in Burmese or Latin script, and listen on a limited mobile data plan. Give participating local and international artists, labels, and distributors a way to reach listeners through curated releases and receive usage reports under their agreements.

Validate two business assumptions in a closed beta. Listeners can find enough music they want to return, and the team can acquire and operate a licensed catalog with both Myanmar and international releases at a sustainable cost. The proposed launch uses an original brand and interface with familiar music streaming features.

## 2. Audience and stakeholders

| Group | Primary need |
| --- | --- |
| Myanmar listeners, initially mobile-first | Find a song or artist, play it using manageable data, and save music to revisit. |
| Myanmar and international artists, labels, distributors, and other rightsholders | Accurate artist and release credits, control over agreed usage, and reliable activity reports. |
| Catalog operations and editorial team | Verify rights, publish and correct releases, curate collections, and process removals. |
| Product, engineering, QA, and support | Own scope, delivery, service quality, and issue resolution. |
| Rights/legal and finance | Approve agreements, confirm launch territory and terms, and reconcile any contracted payments. |

## 3. Scope and business model

**MVP.** Proposed listener client is a mobile-first web player, validated on representative Android devices. A staff web console manages the catalog. Invite listeners to a free, ad-free beta for listeners in Myanmar with licensed Myanmar and international music available from day one. Prioritize artist and song search, curated discovery, reliable streaming, personal libraries, and rights operations. Source Myanmar releases through local partners and international releases through labels, distributors, or other authorized rightsholders. Agreements for both catalogs must allow free, ad-free, on-demand streaming to listeners in Myanmar.

**Later, subject to validation.** Native apps, subscriptions priced in MMK, a local payment provider, ads, offline downloads, personalized recommendations, self-service artist uploads, lyrics, podcasts, and diaspora expansion. Test willingness to pay and confirm partner terms, payment-provider support, fees, settlement, and refund workflows before selecting a monetization model. Expand territories only when contractual permissions and service operations cover them.

**Core journeys.** A listener opens a curated collection or searches, plays a track, then signs in to save it or create a playlist. A catalog operator receives a release, records permissions, reviews the assets, schedules publication, and monitors availability. A rights owner can report a concern through support, and authorized staff can record the case, suspend availability, and document resolution.

## 4. MVP functional requirements

All requirements below are required for the proposed beta. Acceptance checks are examples of what QA and business owners should verify before launch.

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| BR-01 | Listeners can browse collections, artist pages, and albums, and play available tracks as guests. An account enables saved music and playlists. | A signed-out tester can find and play a track. A signed-in tester can recover account access and see their saved music after signing in on a second supported browser. |
| BR-02 | Provide Burmese and English interface settings and unified search for Myanmar and international tracks, artists, and albums. Index original titles and approved alternate names when supplied. Store canonical Burmese metadata in Unicode and allow staff to add common Latin-script aliases. Support Zawgyi query fallback where detection is reliable, while preserving the original query for parallel matching. | Approved Unicode, Zawgyi, and registered Latin alias examples find the same expected result where applicable. The test set includes Myanmar and international releases, queries for original titles and aliases, and display checks for Burmese and original-script catalog entries. |
| BR-03 | Provide on-demand play, pause, seek, next and previous track controls, a queue, and a Data Saver option. Handle temporary connection loss with recovery or a clear retry action. | Playback controls work on the agreed device matrix. On the beta network profile, pausing and restoring connectivity resumes the track or presents a working retry. Data Saver is selectable before playback. |
| BR-04 | Signed-in listeners can like and unlike tracks and create, rename, reorder, or delete private playlists and add or remove tracks. | Changes survive reload and a new login. Another account cannot read or modify the playlists. A withdrawn track cannot be started from a saved playlist. |
| BR-05 | Staff can curate home collections such as Myanmar new releases, international discovery, and collections mixing both catalogs. | An editor can publish Myanmar-only, international-only, and mixed collections. Listener views show only tracks currently available to them. |
| BR-06 | Authorized staff can ingest approved audio and artwork and edit titles, credits, aliases, and releases. Keep proof or a reference to the agreement, rightsholder details, territory, dates, permitted use, reporting obligations, and approval history. | A missing or unapproved permission blocks publication. Tests cover future start dates, expiration, territory restrictions, and switching public availability off. |
| BR-07 | Enforce rights restrictions when playback starts, including through direct links and saved playlists. Provide a takedown intake and an auditable unpublish action. | Direct requests and saved links cannot start playback after a block takes effect. Catalog views update and active playback access expires within the approved limit. Authorized region checks cover known in-market, out-of-market, and unknown cases. |
| BR-08 | Record listening activity suitable for business analytics and contracted usage reporting. Provide an export by period, track, and territory for authorized staff. | Controlled playback events reconcile for a local and an international partner, duplicate events are excluded, and definitions and reporting periods match each agreement. |
| BR-09 | Provide a support channel for playback, account, and rights issues. Let users request account deletion and show them how their data is used. | Each request type reaches an assigned queue. A deletion test confirms the account becomes inaccessible and data handling follows the approved retention rules. |

## 5. Service targets and controls

Targets below are proposals for the beta. QA will agree the device matrix, test locations, and measurement plan with product before using them as launch criteria.

| Area | Proposed target or control |
| --- | --- |
| Time to play | 95% of track starts within 5 seconds from tap to audible playback at 1 Mbps downstream, 150 ms round-trip latency, and 1% packet loss. Record failures separately. |
| Playback reliability | At least 98% of eligible playback attempts produce audible playback under that test profile. Report field results separately by supported device and connection type. |
| Data usage | Data Saver targets at most 25 MB for one hour of continuous audio playback, including audio delivery overhead. Measure artwork and other app traffic separately. |
| Search quality | An expected result appears in the top five for at least 90% of an agreed set of 50 representative queries. Include both catalogs and break down results by catalog and by query type, including Burmese Unicode, tested Zawgyi variants, original-script titles, and registered aliases. |
| Removal | New playback authorization blocks immediately on withdrawal or expiry. Cached catalog visibility and existing playback access expire within 15 minutes of withdrawal or sooner when required by contract. |
| Accessibility | Core search, player, and library flows have accessible labels, visible focus, and usable text enlargement. Verify Burmese text with native readers. |
| Security and recovery | Use encrypted connections, role-based staff access, and audit logs for catalog and rights actions. Test restoration of catalog and account data before launch. Approve retention periods and recovery targets before beta. |

## 6. Rights and catalog operations

Myanmar’s Copyright Law addresses on-demand availability of sound recordings and related performance rights. Before adding a release, a designated rights lead should confirm, with qualified local counsel as needed, that the agreement covers the recording, underlying composition, relevant performer rights, and artwork for the proposed uses. Capture streaming territory, term, fees or royalties, reporting rules, and withdrawal process in writing. Confirm any permission needed for promotional previews or offline use before introducing those features. A free beta still has a rights approval gate. For international releases, confirm that the party supplying the music can grant on-demand streaming rights in Myanmar under the proposed beta model. Track overlapping rights windows, territory restrictions, and partner-specific reporting terms before publishing. [Myanmar Copyright Law, WIPO Lex](https://www.wipo.int/wipolex/en/legislation/details/22939)

Catalog staff preserve original-script titles and credits in Unicode and record approved alternate names. Search testing includes legacy Zawgyi variants for Burmese queries and Latin aliases supplied by artists, partners, or reviewers because spellings can vary. [Unicode Consortium guidance on Myanmar text](https://www.unicode.org/faq/myanmar.html)

## 7. Beta goals and measurement

| Measure | Proposed goal | Definition |
| --- | --- | --- |
| Licensed beta catalog | 200 tracks from at least 20 artists, with an initial planning split of roughly 100 Myanmar and 100 international tracks | Published tracks with documented rights approval and usable artist credits. Report volume by catalog and confirm the final mix with partner commitments and listener demand. |
| Activation | At least 60% | First-time beta visitors who successfully start a track within their first session, divided by all first-time beta visitors. |
| Week-one retention | At least 25% | Listeners who successfully played a track on their first day and play again during days 7–13, divided by first-day listeners whose full return window has elapsed. |
| Search-to-play | At least 60% | Search sessions with playback initiated from a result, divided by all search sessions, including zero-result sessions. Review Myanmar and international demand separately using a tagged sample of queries. |
| Cost per listening hour | Establish baseline in beta | Streaming delivery and hosting costs attributable to the beta, divided by measured listening hours. Track rights and operating costs separately for the business case. |

Use a proposed cohort of 100 invited listeners and review performance weekly. Agree how to count signed-out listeners and exclude staff or automated traffic before interpreting results. Use the beta to inform a public launch decision. The proposed targets are planning assumptions and can be revised after early partner and listener feedback.

## 8. Delivery and launch decisions

| Stage | Expected outcome and owner |
| --- | --- |
| Discovery and partner outreach | Product interviews target listeners. Rights and finance confirm partner access and deal terms for both catalogs, launch territory, and a budget for the beta. |
| MVP build and QA | Engineering and QA validate listener journeys, Burmese search, playback under constrained connections, rights enforcement, reporting, and recovery. Catalog staff prepare the first editorial collections. |
| Closed beta | Product and support onboard the cohort, triage issues, and review activation, search, retention, and operating costs. |
| Public launch decision | Product sponsor, rights lead, and operations owner review rights coverage, performance, support readiness, and funding. Public launch requires explicit approval. |

Before beta, record sign-off from the assigned product sponsor, catalog/rights lead, engineering/QA lead, and support owner. Evidence should include approved rights for every published track, playable releases from both catalogs, a demonstrated takedown, device and connection test results, a reconciled sample report for each catalog, working support intake, and a backup restore test.

## 9. Risks and open decisions

| Item | Response or decision owner |
| --- | --- |
| Catalog too small, or popular titles unavailable | Rights lead pursues Myanmar and international agreements in parallel and confirms any minimum guarantees and reporting costs. Product tests whether the available genres and artists meet listener demand across both catalogs. |
| Data usage or playback delays reduce repeat listening | Engineering validates Data Saver and start times. Product reviews results by device and network. |
| Burmese search misses the spelling listeners use | Catalog team collects real queries and adds verified aliases. QA checks expected results in both scripts. |
| Internet or service disruption affects access | Engineering validates reconnect behavior and restore procedures. Support defines incident communication. |
| Costs exceed sustainable economics | Finance agrees a beta spending cap and models bandwidth, rights fees, support, and payment costs before public launch. |
| Platform, launch cohort, partner roster, and funding | Product sponsor confirms web-first versus native-first after device testing, launch locations, catalog mix and partner commitments, budget, and accountable owners. |
| Public monetization and new territories | Product, rights, and finance decide timing and feasibility after beta evidence. |
