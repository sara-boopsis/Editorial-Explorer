# Editorial Explorer — Product Requirements Document

**Product:** Editorial Explorer  
**PRD version:** v1.15 (engineering sync of Notion v1.13 plus decisions confirmed on 6 December 2026)  
**Platform:** Native iOS | **Status:** Planning / Phase 0 validation | **Release target:** App Store  
**Source PRD:** https://app.notion.com/p/Editorial-Explorer-Product-Requirements-Document-42ca1cfb821c8035ac0ef2efbc5aecf8  
**Figma source:** https://www.figma.com/design/HSuLU7wJkQs9ehJbeuj88Z/Music-Editorial-App-%E2%80%94-UI-UX-v1.0  
**Interactive prototype copy:** https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1

> This version preserves the scope and roadmap in Notion v1.13 while reconciling decisions confirmed during design review on 6 December 2026. Where an older document or code comment conflicts with the decisions below, this v1.15 document is the current product-facing source of truth, subject to technical feasibility and rights validation.

## 1. Product overview

Editorial Explorer is a multilingual native iOS companion for Apple Music. It helps listeners discover albums and playlists, read official Apple Music editorial notes and playlist descriptions, switch between verified official regional editions, and request translations while keeping the original source clear.

**Positioning:** A multilingual music editorial companion for Apple Music.

### Goals and initial success metrics
- Make official editorial content easier to discover and read across supported storefronts.
- Default the app interface language to the iOS system language on first launch, while allowing a persistent user override in Settings.
- Keep interface language, official Editorial source language and translation target language independent.
- Connect currently playing music with its corresponding editorial when Apple Music data permits.
- Provide editorial-first discovery through Now, Feed, Library and Search.
- Initial targets: 1,000 WAU within three months of MVP release; 30% 7-day retention; three editorial reads per active user per week; 30% translation use followed by continued reading.
- Measure performance against real Apple API/device behavior; do not promise fixed response times where upstream availability varies.

## 2. Product principles

1. **Editorial integrity:** use traceable official sources; never invent editorial content.
2. **Preserve the original:** retain source language and original titles when verifiable.
3. **Respect editorial differences:** distinct editorial copy from different regions may be shown as distinct official versions.
4. **Language first, region second:** in the selector, language is primary and storefront/region is secondary.
5. **Translate, don't rewrite:** translations must not add facts or alter editorial intent.
6. **Reading first:** discovery and reading remain available when playback is unavailable.
7. **Privacy first:** minimize personal data and avoid an account system in v1.
8. **No AI-generated stories:** generated prose must never be represented as Apple editorial.
9. **No content is better than false content:** show unavailable states honestly.
10. **Explicit playback:** passive browsing, scrolling, translation, saving and reading must not start audio.

## 3. Information architecture

Primary bottom navigation, in this order: **Now · Feed · Library · Search**.

Settings opens from the upper-right profile/person control; it is not a fifth tab. No independent user account is required in v1. Global components include artwork, navigation, editorial reader, official-version selector, translation control, save/bookmark, Open in Apple Music, loading/empty/error/retry states, and Light/Dark appearances.

## 4. Functional requirements

Priority definitions: **P0** = core v1; **P1** = after core; **P2** = later enhancement.

### FR-001 — Now Playing and One-Tap Start Listening (P0)
- Read the currently playing Apple Music song where MusicKit exposes it; show song, artist, album and artwork.
- Resolve the song to its associated catalog album and retrieve available editorial notes. The current catalog item is not proof of the source playlist.
- In the no-playback state, provide the approved centered **Start Listening** action and supporting copy. Do not put Identify a Song, Open Apple Music or Explore Editorials into this no-playback CTA area.
- Start Listening checks MusicKit authorization and playback eligibility, requests native authorization when required, selects an eligible song using available Apple Music recommendations/charts/catalog candidates, and prefers SystemMusicPlayer.shared.
- Show a concise loading state and prevent duplicate requests. Move to Active Playback only after playback actually starts; then reflect the actual song, artwork, editorial and artwork-derived ambient background where supported.
- Missing editorial notes must not prevent otherwise eligible playback. Never generate substitute editorial.
- When the current album has no official editorial, show the HF.01 No Editorial state. Its **Explore Editorials** action navigates to Feed.
- If full playback is unavailable, offer only an available and permitted preview, clearly labelled and not automatically looped. Keep reading, saving, translation and Feed available after authorization/playback errors.

### FR-002 — Official Editorial Versions (P0)
- Retrieve Apple Music album editorial notes and playlist descriptions where available.
- Discover verified regional/storefront editions and display their source language and region.
- The selector presents **language on the first line** and **region/storefront on the second line**.
- Distinct official editorial texts remain distinct; identical copy should not be duplicated merely because storefronts differ.
- Requested API localization is not necessarily the actual language of returned prose. Record source language as unknown unless verified.
- Do not invent unavailable versions or label machine translations as official.
- Availability and display are subject to Apple API behavior and applicable content-use rights.

### FR-003 — Editorial Translator (P0)
- Translation is always an explicit user action. Selecting or switching an official Editorial version must **not** automatically trigger translation.
- Translate the currently selected official editorial into the user's configured Translation Language only after the user taps Translate.
- For the China Mainland market profile, the default Translation Language is **Simplified Chinese (zh-Hans)**. Users can change the target language in Settings.
- In the China Mainland market profile, prefer the Simplified Chinese official Editorial version by default when available. If the user selects another official source (e.g. Japanese), show that original version without translating it until the user taps Translate.
- In other market profiles, use the product-approved market default; do not infer the target from the currently selected official Editorial version. The exact non-China default is a product/configuration decision if not otherwise specified.
- Clearly distinguish original Apple editorial from translated text. Show source and target languages in the translation attribution.
- Provide Show Original; preserve source paragraphs and basic formatting.
- Handle unsupported pairs, provider/network errors, cancellation and translation-service unavailability without hiding the original.
- Discard or invalidate a translation when the selected official source version changes. A new translation requires another explicit user action.
- Provider routing: China Mainland market uses the Seed translation provider; international market uses a configurable Gemini or OpenAI GPT provider. Keep provider choice behind a TranslationProvider abstraction, not in screen/UI logic. Exact model IDs, API products and routing/fallback configuration require engineering/security validation.
- Do not send editorial text to a third-party provider until the product has verified that the proposed translation/display use is permitted and the privacy/data-handling approach is approved.
- Translation must not add facts or alter editorial intent. Confirm that the proposed display/translation use is permitted before release.

### FR-004 — Original Music Titles (P0; data availability to be verified)
- Use a verified original title when available from an authoritative catalog field.
- Apply the Original Music Titles preference consistently in Now, Feed, Search and song details.
- If localized and original official titles differ, show the preferred primary title and expose the other verified title in details. If identical, show once.
- Never infer an original title by reverse-translating a localized title. If the original cannot be verified, show the available official title and do not claim it is original.

### FR-005 — Search (P0)
- Search songs, albums, artists and playlists in the Apple Music catalog.
- Provide result filters by type and navigate to the appropriate detail. A song result can route to its catalog album.
- Search is independent of full-song playback eligibility, subject to catalog access and content permissions.
- Results prioritize the reading/detail experience and may offer Open in Apple Music.
- Manual Apple Music URL paste, its dedicated input flow and its error screen are not part of the current Search UI; Apple Music sharing is handled through Share Extension (FR-013).
- Search history is not required for v1 unless separately approved.

### FR-006 — Apple Music Playback Companion (P0)
- Reflect actual Apple Music playback state and current item.
- App controls are limited to **Play / Pause**, actual playback status, current track name and Open in Apple Music where applicable.
- Track skipping, timeline/progress scrubbing, elapsed time, volume, shuffle, repeat and queue management belong to Apple Music and iOS system controls. Do not build a separate full-screen player or duplicate those controls.
- Opening an editorial reader must not stop current playback. The app must not distribute or host music files.

### FR-007 — Playlist Detail (P0)
- Show playlist artwork, name, curator, available official playlist description, tracklist, official version selector, translation, save/bookmark and Open in Apple Music.
- Route to a shared editorial reader for full reading where available.
- Highlight a currently playing track only when a reliable playlist-to-track match is confirmed.
- Playlist playback is initiated through an explicit user action and subject to account, catalog, region and rights eligibility.

### FR-008 — Search Browse and Genre Discovery (P1)
- Search home has a search field and custom two-column Genre Bricks when idle; typing transitions to results; clearing returns to browse.
- Browse categories include Pop, R&B/Soul, Hip-Hop, Alternative, Rock, Jazz, Classical, Electronic and cross-cultural categories such as Mandopop, Cantopop, J-Pop, K-Pop, Latin and African Music, subject to catalog support.
- Genre Detail may include essential playlists, albums worth reading, featured editorial content and other markets.
- Editorial-first discovery; do not generate fictional content. Exact coverage depends on available APIs.

### FR-009 — Music Recognition / ShazamKit (P1)
- Identify ambient music only after microphone permission.
- Display a recognition result and link it to the corresponding song/album and available official editorial.
- Provide a retry state on failure. Basic identification should not require an Apple Music subscription, subject to ShazamKit capabilities.
- Recognition is P1 and is not a blocker for core v1.
- Navigation: Now -> Ready -> Listening -> Result -> Recognition-origin Album Detail. Recognition-origin detail has no active bottom tab; its back action returns to Recognition Ready. It must not reuse Search-origin detail navigation.

### FR-010 — Library and Saving (P0)
- Library is a local-first collection of saved albums and playlists with available official editorial access.
- **The saved entity is the album or playlist, not an individual language/storefront version.** Saving an item saves the item as a whole. Do not create separate Library rows for US English, UK English or other language editions of the same album/playlist.
- On opening a saved item, make all verified official versions available through the selector.
- Save/remove is idempotent and synchronized across Now, Feed, Reader, Library and Share Extension.
- A single scrollable saved list and sorting are in scope.
- Read Later, reading history, read-completion tracking, downloads and segmented reading progress are out of scope unless separately approved.
- Store catalog references by default. Persist editorial bodies/translations or enable offline reading only when an independently documented rights basis exists.

### FR-011 — Language and Title Settings (P0)
Approved settings:
1. **App Language** — on first launch, default to the iOS system language when supported. v1 supports English and Simplified Chinese; if the system language is unsupported, fall back to English. The user may override this in Settings. A saved user override takes precedence over later system-language changes until the user resets it to System Default.
2. **Translation Language** — target language used only after the user explicitly taps Translate. For the China Mainland market profile, default to Simplified Chinese (zh-Hans); users can change the target in Settings. Other markets use an explicitly configured market default, not the selected source Editorial language.
3. **Original Music Titles** — display preference for verified original titles.

The following are independent and are not interchangeable:
- **App Language** controls interface labels, navigation, Settings and system-facing app copy.
- **Official Editorial source language** is selected from available Apple-supplied editorial versions. For the China Mainland market profile, prefer the Simplified Chinese official version by default when available. If the user selects Japanese, display the Japanese original as-is.
- **Translation Language** controls the target only when Translate is tapped. Switching official Editorial versions never automatically translates and never changes the Translation Language. In the China Mainland market profile, the initial target remains Simplified Chinese unless the user changes it in Settings.
- An internal **Market Profile** may apply defaults and provider routing. Do not add a user-facing Default Editorial Region / Preferred Editorial Storefront setting. Engineering must confirm the approved market signal; do not infer market solely from device language.

Changing App Language must not automatically change the selected official Editorial version or Translation Language. Changing Translation Language must not change the original official Editorial. Original Music Titles is independent of both.

### FR-012 — Apple Music Authorization and Status (P1)
- Settings may show authorization/connection status, playback eligibility/subscription status and an **Authorize Apple Music** action.
- Status rows are read-only indicators. Do not show a chevron or imply that users can manually toggle a state to Connected.
- Authorization refreshes displayed status; it is not a manual setting for playback eligibility.
- Do not create a separate Apple Music Access page without a confirmed navigation need.

### FR-013 — Share Extension (P0)
- Receive Apple Music shared links through the native iOS Share Extension; the normal flow must not depend on reading the clipboard.
- Validate URL host/resource type, parse item ID and storefront, resolve available editorial, and provide loading, no-editorial and error/retry states.
- Preview includes an official version selector (language above region) and a separate Translate control using Translation Language.
- **Read Now** opens the main app's reader; **Save Editorial** saves the album/playlist as a whole, regardless of selected editorial language.
- Saved Confirmation must not say that only a specific language/storefront edition was saved.
- Directly launching the containing app from the extension is subject to iOS capability testing; otherwise hand off the link and route on next app foreground entry.

### FR-014 — Widget (P2)
Potential quick access to currently playing music, saved items and editorial discovery. Not part of core v1.

### FR-015 — Immersive Editorial Feed (P0)
- One editorial item per vertically paged screen.
- Sources: Apple Music personalized recommendations (when authorized/available), new releases with editorial, and catalog/charts/editorial discovery. Use Apple's supplied recommendations; do not build a custom recommendation model for v1.
- If personalized recommendations are unavailable, fall back to eligible new releases and discovery.
- Filter for available and permitted official editorial before presenting; deduplicate and paginate with bounded preloading.
- Show artwork, title, artist/curator, relevant track and release year where available, official editorial excerpt/source and controls for official version, translation, bookmark, Read Full Editorial and Open in Apple Music.
- Read Full Editorial expands the full text **inline in the current Feed item**. While the full article is being read, Feed paging is paused. At the end of the text, remain on that article. Only a separate, deliberate upward swipe after reaching the end advances to the next item, which appears in preview state.
- Artwork can initiate playback only when the user explicitly taps it (FR-017). Scrolling, paging, expanding, translating, saving and reading do not start or replace audio.
- Use native paging/spring behavior and a single subtle haptic on a completed page change where supported. No haptic on cancelled snaps or body scrolling; respect Reduce Motion and accessibility.

### FR-016 — Context-Aware Cold Launch (P0)
- Cold launch with confirmed active Apple Music playback -> Now.
- No active playback, paused playback, denied/unavailable authorization or unavailable playback state -> Feed (paused audio remains paused).
- Do not auto-start audio on launch.
- Once the user navigates, track changes or late callbacks must not force a tab switch. On foreground re-entry, preserve selected tab and reading position.
- Users can always manually switch the four tabs.

### FR-017 — Feed Music Playback (P0)
- Album/playlist artwork shows Play/Pause and the actual track being played; show Full Song or Preview status.
- With subscription, authorization and item eligibility, use MusicKit for full catalog playback.
- Without full-playback eligibility, offer a preview only if an allowed and available preview exists; clearly label it.
- Preview duration and behavior must use actual returned metadata; do not assume a fixed duration or loop automatically.
- For albums choose an evidenced representative track where possible; for playlists choose the first eligible track and search forward when necessary. Always display the actual selected track.
- Playback begins only on explicit artwork tap. Changing editorial source, translating, showing original, saving, reading or paging does not change playback.
- In-app controls remain Play/Pause and actual state; advanced controls remain in Apple Music/iOS.

### FR-018 — Continuous Listening
Research note only; out of current UI and release scope. No automatic playback when paging to the next Feed item. Validate system/player and terms constraints before any future proposal.

## 5. Settings and display decisions
- Light Mode and Dark Mode must both be implemented and contrast-checked.
- App Language and Translation Language are separate.
- Version selector hierarchy: language on top, region/storefront below.
- Do not duplicate identical official text across storefronts.
- Settings opens from the upper-right profile/person control.
- Apple Music status rows are informational, not navigable subpages.

## 6. Screen inventory and design references

High Fidelity groups:
- HF.01 Now
- HF.02 Feed
- HF.03 Editorial Reader
- HF.04 Library
- HF.05 Search
- HF.06 Music Detail
- HF.07 Settings
- HF.08 Share Extension
- HF.09 Music Recognition (P1)

HF.09.5 adds separate Recognition-origin Album Detail screens for Light and Dark. Search-origin Album Detail and Recognition-origin Album Detail have different navigation behavior.

See [Figma Design](https://www.figma.com/design/HSuLU7wJkQs9ehJbeuj88Z/Music-Editorial-App-%E2%80%94-UI-UX-v1.0) and [Interactive Prototype Copy](https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1).

## 7. Non-functional requirements
- Native Swift / SwiftUI, MVVM-oriented architecture and testable service boundaries.
- Current repository package targets iOS 18 and macOS 13; confirm final minimum iOS against physical device validation.
- English and Simplified Chinese UI/localization for v1.
- Support VoiceOver, Dynamic Type, Reduce Motion and Light/Dark modes.
- Graceful loading, no-results, no-editorial, authorization-denied, offline/unavailable and retry states.
- Minimize personal data; no mandatory custom user account for v1.
- Keep secrets, developer tokens and signing credentials out of Git.

## 8. Technical direction and Phase 0 validation

Current direction is native/local-first:
- Swift, SwiftUI, Xcode, MusicKit / Apple Music API, SwiftData, Apple Translation framework, Share Extension and App Groups.
- ShazamKit is a P1 integration.
- Add a custom backend only if a demonstrated dependency requires it (for example, a permitted third-party translation service requiring a server-held secret). The current repository does not yet demonstrate a need for a custom backend.

Before production implementation, verify on physical devices and relevant Apple Music accounts:
- current-track access and catalog album resolution;
- editorial full/short/missing coverage;
- storefront equivalence and ambiguity handling;
- actual editorial language versus API request locale;
- playback authorization, subscription and item eligibility;
- personalized recommendations and Feed candidate coverage;
- translation availability, model downloads and cancellation;
- Share Extension URL delivery with the containing app closed;
- legal/terms permissions for display, excerpting, translation, caching, offline storage, artwork and preview use.

An API response is not proof of rights to independently display, transform, cache or redistribute Apple editorial content. Record evidence and product decisions for every validation.

## 9. Roadmap
- **Phase 0 — Feasibility:** catalog probe, real-device MusicKit, editorial coverage/equivalence, rights review, playback and Share Extension experiments.
- **Phase 1 — Core app shell:** four-tab navigation, Settings, shared components, localization, Light/Dark and state handling.
- **Phase 2 — Core reading:** Now, Album Detail, shared Reader, official version selector, translation and canonical item saving.
- **Phase 3 — Discovery:** Search, Library, Feed, genre browsing and controlled playback.
- **Phase 4 — Supporting:** Share Extension, settings status, empty/error/retry states and integration.
- **Phase 5 — P1 and release:** Music Recognition, physical-device testing, accessibility, TestFlight and App Store compliance.

## 10. Out of scope for v1
- AI-generated editorial stories.
- Social network, comments, public posts or user account system.
- Custom streaming server or downloadable music files.
- Independent full-screen player, queue, timeline, skip, volume, shuffle or repeat controls.
- Automatic playback while browsing or Continuous Listening.
- Android or web app.
- Advanced custom recommendation model.
- Offline or permanent storage of full Apple editorial text unless rights have been confirmed.

## 11. Change log
- **v1.13 (5 Dec 2026):** source Notion PRD; included One-Tap Start Listening, immersive Feed with inline continuous reading, explicit playback, Share Extension and current launch behavior.
- **v1.15 (6 Dec 2026):** English engineering sync. Reconciled later approved design decisions: canonical album/playlist saving rather than per-version saves; removed Preferred Reading Language and Default Editorial Region; language-first selector; Share Extension Translate control; read-only Apple Music status rows; and separate Recognition-origin Album Detail navigation.
