# Content and Application Architecture — Editorial Explorer

**Status:** Proposed architecture for engineering review  
**Prepared:** 6 December 2026  
**Related requirements:** [Product Requirements](PRODUCT_REQUIREMENTS.md), [Data Model](DATA_MODEL.md), [MVP Scope](MVP_SCOPE.md)

> This document describes a recommended architecture, not existing implementation. The current repository is still a Phase 0 catalog probe. Keep the first release native and local-first; introduce remote infrastructure only when a concrete product or security requirement justifies it.

## 1. Core architectural principle

**Build reusable content templates once; populate them with music items resolved by stable identifiers.**

Editorial Explorer should not implement a separate screen or custom code path for every album, playlist or artist. The app should resolve catalog resources into a canonical application model, obtain the applicable official editorial versions, then render that data through reusable SwiftUI templates.

Separate three concerns:
1. **Content identity and resolution** — what music item is this?
2. **Reusable presentation templates** — how is an album, playlist, artist or editorial rendered?
3. **Content discovery and distribution** — why is this item being shown to this user, and in what order?

Architecture modules below are proposals; they are not claims about code already present in the repository.

## 2. ID-driven content model

Do not treat an Apple Music catalog ID as the app's only identity. A single album may have different catalog IDs across storefronts, and editions may differ (deluxe, clean, remastered, reissue).

Recommended identity layers:

| Identifier | Example | Responsibility |
|---|---|---|
| MusicItemID | album_001 | Stable internal identity for one canonical app music item |
| AppleCatalogID | 123456789 | Apple Music resource ID within a storefront |
| StorefrontID | us, cn, jp | Storefront context |
| EditorialVersionID | internal key | One verified official editorial source/version |
| TranslationKey | source version + target language | Derived translation cache/request identity, only where permitted |

MusicItemID is the canonical identity used by app navigation and Library. A CatalogEdition maps this item to a storefront-specific Apple catalog ID. An EditorialVersion is associated with a verified catalog edition and carries storefront, requested API localization, actual source language (or unknown), editorial coverage and source metadata.

### Resolution rules
- Resolve equivalence conservatively. Title matching alone is insufficient for ambiguous editions.
- Keep storefront and language as separate attributes.
- Do not assume the requested API localization is the language of the returned editorial prose.
- De-duplicate identical editorial copy where reliable comparison is possible, without merging genuinely distinct regional editorial.
- A Library save is one canonical album/playlist item, not a separate save per region or language.
- Store references by default. Persist editorial bodies, translations or artwork copies only when a documented rights basis permits it.

The existing Phase 0 AlbumReference (storefront + Apple album ID + localization) remains useful for regional lookup experiments. It is not the canonical production Library identity.

## 3. Reusable UI template architecture

Build reusable SwiftUI templates and shared components rather than one custom screen per music resource.

| Template / component | Reused for |
|---|---|
| AlbumDetailTemplate | All album detail screens, with navigation context supplied separately |
| PlaylistDetailTemplate | All playlist detail screens |
| ArtistDetailTemplate | Artist profile and release listing |
| EditorialReader | Official editorial reading from Now, Feed, Library, Search/detail and Share Extension |
| EditorialVersionSelector | Verified official editions; language line above region line |
| TranslationPresentation | Translated view, Show Original, loading/error states |
| ArtworkPlayerControl | Explicit Play/Pause action and actual playback state where eligible |
| BottomTabNavigation | Now, Feed, Library, Search |
| EditorialCard | Feed and discovery surfaces |
| Shared state components | Loading, empty, no-editorial, error, retry, authorization unavailable |

The same detail template may be presented in different navigation contexts. For example:
- Search-origin Album Detail keeps Search selected and returns to Search.
- Recognition-origin Album Detail (HF.09.5, P1) has no active bottom tab and Back returns to Recognition Ready (HF.09.1).

Do not encode entry-specific navigation assumptions inside the reusable album content view. Supply navigation context or a router/coordinator from the parent flow.

## 4. Content resolution layer

Recommended service boundaries:

- MusicItemResolver — resolves Apple song/album/playlist/artist resources into canonical MusicItem records.
- CatalogEditionResolver — maps the canonical item to available storefront editions using Apple catalog IDs and evidence.
- EditorialVersionResolver — fetches and validates available official editorial versions and records locale/source-language uncertainty.
- MusicKitService — authorization, subscription capabilities, catalog queries, currently playing item and playback eligibility.
- TranslationService / TranslationProvider — explicit user-triggered translation, supported target languages, request/cancellation, stale-result prevention and market-based provider routing (Seed for China Mainland; Gemini or OpenAI GPT for international markets). Keep vendor APIs behind adapters so providers can change without modifying UI or feature logic.
- LibraryManager — canonical item-level save/remove and local persistence.
- ShareImportService — validates Apple Music URLs and receives Share Extension handoff.
- RecognitionService — P1 ShazamKit integration; keep separate from core catalog resolution.
- FeedEngine — candidate sources, eligibility filtering, de-duplication, ordering, pagination and bounded preloading.
- TemplateRenderer — maps resolved view models into reusable SwiftUI templates. This may be implemented through feature view models rather than a literal renderer type.

Prefer dependency-injected protocols and fixture-backed tests so UI templates can be developed before live Apple Music integration is available.

## 5. Language defaults and translation routing

Treat three concepts independently:
- **App Language:** defaults to supported iOS system language on first launch; Settings override persists until reset to System Default.
- **Official Editorial source language:** chosen from available Apple official versions. For the China Mainland market profile, prefer Simplified Chinese when available. Choosing Japanese or another source displays that original version as-is.
- **Translation Language:** target only when the user explicitly taps Translate. In the China Mainland market profile, default to Simplified Chinese (zh-Hans), editable in Settings. Switching the official source does not auto-translate and does not change this target.

### Provider routing
- China Mainland market: Seed provider.
- International markets: Gemini or OpenAI GPT provider, selected through configuration.
- Implement a provider-neutral TranslationProvider interface and separate adapters/configuration. Do not embed provider names in UI strings or business rules. Exact model IDs, endpoints, secrets and fallback policy are engineering/security decisions.
- Before transmitting Apple editorial text to a third-party provider, validate content-use permission, privacy notice, regional data handling, data retention and provider terms. Do not send text until these checks are approved.

## 6. Personalized Editorial Feed

Use Apple's public MusicKit personal-recommendations capability where available and authorized. The app does **not** receive Apple's private taste-model weights or internal algorithm. It receives recommendation resources that Apple exposes to the app.

Suggested pipeline:

1. Request Apple Music personal recommendations when the user/account/device is eligible and has granted required access.
2. Resolve recommendation resources to catalog items and canonical MusicItemIDs.
3. Resolve relevant album/playlist editorial and verify availability and permitted display.
4. Filter out items that do not meet editorial eligibility.
5. De-duplicate canonical items and duplicate editorial across storefronts.
6. Rank and paginate the remaining eligible editorial items.
7. Render through the same EditorialCard, Album/Playlist templates and EditorialReader used elsewhere.

The product distinction is: **Apple Music recommends music the listener may like; Editorial Explorer selects which of those items have an editorial story worth presenting.**

### Fallback
Personalized recommendations must not be a hard dependency for Feed. When unavailable, fall back to permitted editorial discovery sources such as eligible new releases, charts/catalog discovery and editorial playlists, subject to Apple API availability and terms. Do not present an empty Feed solely because personalization is unavailable.

### Privacy and data minimization
Do not attempt to reconstruct Apple's private taste model. Request only the supported recommendation data needed for the feature. Do not collect or persist extra listening-history data unless a specific approved feature requires it and the user has appropriate notice/controls. Any first-party ranking based on in-app reading or saves is a separate future feature and should be evaluated for privacy and product value.

## 7. Update model: content, configuration and app releases

Separate three update classes:

### A. Content updates
Examples: new releases, new albums, changed catalog metadata, newly available official editorial, changed storefront availability.

- Fetch from Apple Music APIs when the relevant surface is opened/refreshed or through a bounded cache policy.
- Use resource IDs and freshness metadata to avoid redundant requests.
- Content updates should not require an app binary release.
- Cache only the data and duration permitted by Apple terms and platform rules.

### B. Remote configuration (future, optional)
Potential examples: editorial category ordering, a featured collection, Feed tuning parameters, feature availability/rollout.

- Start with local constants and app-side configuration for v1.
- Add a remote configuration service only when operations needs prove that changes must be made without an App Store release.
- Define a versioned, typed schema, safe defaults, validation, expiry/fallback and rollback.
- Remote config may control supported presentation/configuration values; it must not download and execute arbitrary code or bypass App Store review requirements.
- A full CMS is not a v1 prerequisite.

### C. App software updates
Examples: new UI templates, new interactions, new native capabilities, data model migrations, new MusicKit/ShazamKit integrations.

- These require source-code changes, testing, signing and normally an App Store/TestFlight app update.
- A configuration update cannot create a new native capability that is not present in the installed app.

## 8. Backend recommendation

### Initial release: native and local-first
Keep the first implementation primarily on-device:
- MusicKit / Apple Music API for catalog, eligible playback and supported recommendations.
- SwiftUI for reusable views/templates.
- SwiftData for local Library references and user preferences.
- Apple Translation framework where supported and permitted.
- App Groups for Share Extension handoff.

The inspected repository does not currently demonstrate a need for a general-purpose custom backend.

### Add a backend only for a concrete requirement
Potential future reasons:
- A third-party translation provider requiring a server-held secret.
- Shared/curated content configuration that needs centralized operations.
- Cross-device sync or account functionality if later approved.
- Secure server-side tasks that cannot be safely performed in the client.

Before adding a backend, define ownership, data minimization, security, retention, cost and Apple terms implications. A CMS and remote configuration are separate capabilities; neither should be assumed necessary just because the app has content.

## 9. Suggested implementation sequence

1. **Phase 0 (current):** complete real-device MusicKit/catalog validation, editorial coverage/equivalence checks and rights review.
2. **App foundation:** define canonical MusicItem, catalog-edition mapping, navigation context, service protocols and fixture-backed view models.
3. **Reusable templates:** implement Album, Playlist and shared Editorial Reader templates with Light/Dark and accessibility.
4. **Core data flow:** connect Search/Now/Library to the same resolver and templates; implement canonical item-level saves.
5. **Feed:** implement candidate sources, Apple personal recommendations when eligible, editorial filtering, fallback, de-duplication and pagination.
6. **Share Extension:** route shared items through the same resolver and reader/save services.
7. **P1:** add ShazamKit Recognition as a separate input source that resolves into the same canonical item and templates.
8. **Future operations:** evaluate Remote Config/CMS only after real operating needs emerge.

## 10. Architecture acceptance criteria

- One album template can render different albums from different Apple Catalog IDs without album-specific UI code.
- One playlist template can render different playlists.
- A canonical album/playlist has one Library save across verified official language/storefront versions.
- Search, Now, Feed, Library, Share Extension and Recognition reuse the same resolution and reading services where appropriate.
- Search and Recognition entry contexts preserve their distinct back/tab behavior while sharing album presentation.
- Personal recommendations are used only when supported and authorized; Feed still works through fallback sources.
- App Language, official source language and Translation Language remain independent. Mainland defaults are applied without automatically translating when a user changes official source.
- Translation provider routing can change by market/configuration without changing the reader UI or domain model.
- Content refresh does not require a binary app update, while new native behavior is correctly treated as an app release.
- Rights constraints and cache policy are explicit in service boundaries and tests.

## 11. Open technical questions
- Which Apple recommendation resource types and relationships are returned for target accounts/storefronts, and what proportion resolve to eligible official editorial?
- What stable evidence is available for cross-storefront album equivalence, especially remasters and alternate editions?
- Which editorial fields can be safely displayed, excerpted, translated and cached under applicable terms?
- What API freshness and cache strategy is permitted?
- Which future operational settings, if any, genuinely require remote configuration?
