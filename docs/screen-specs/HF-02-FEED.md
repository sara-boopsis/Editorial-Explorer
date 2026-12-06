# Screen Specification — HF.02 Feed

**Feature group:** HF.02 — Feed  
**Status:** Screen-by-screen engineering specification draft  
**Prepared:** 6 December 2026  
**Platform:** Native iOS / SwiftUI  
**Design source:** [Interactive Figma Prototype Copy](https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1)  
**Product requirements:** [PRODUCT_REQUIREMENTS.md](../PRODUCT_REQUIREMENTS.md) — v1.15  
**Architecture:** [CONTENT_ARCHITECTURE.md](../CONTENT_ARCHITECTURE.md)

> This document separates what is visibly present in the Figma frames from functional requirements in the approved PRD. The prototype is a visual/navigation reference; the inspected Feed screens do not have working hotspots for most Feed actions. Native behavior must be implemented and tested in SwiftUI.

## 1. Purpose and scope

Feed is the editorial-first discovery surface of Editorial Explorer. It presents one eligible official editorial item at a time in a vertically paged experience. A user can preview the editorial, choose an official source version, explicitly translate it, save the music item, open it in Apple Music, start or pause playback by tapping the artwork, and expand the full editorial inline.

Feed candidates may come from:
- Apple Music personal recommendations, when supported, authorized and available.
- New releases with eligible official editorial.
- Catalog, charts and editorial discovery resources where permitted and available.

Apple Music provides recommendation resources; Editorial Explorer does **not** receive Apple's private taste model, weights or algorithm. Feed must filter for official editorial eligibility and keep working through non-personalized discovery fallbacks.

**P0** — Feed and its explicit playback/reading interactions are in the core v1 requirements.

## 2. Figma screen inventory

All inspected frames are 402 × 874 px iPhone designs. There are 14 frames: seven states, each in Light and Dark.

| State | Light node | Dark node | Purpose |
|---|---:|---:|---|
| HF.02.1 — Idle | `166:10739` | `166:10970` | Collapsed editorial preview, not playing |
| HF.02.2 — Full Song Playing | `170:10936` | `170:11030` | Artwork shows Pause while full-song playback is active |
| HF.02.3 — Preview Playing | `170:11124` | `170:11217` | Artwork shows Pause while preview is active |
| HF.02.4 — Translated | `171:11386` | `171:11412` | Collapsed excerpt displayed in Translation Language |
| HF.02.5 — Editorial Selector | `171:11438` | `171:11464` | Official Editorial versions bottom sheet |
| HF.02.6 — Playlist | `171:11490` | `171:11516` | Playlist editorial card |
| HF.02.7 — Expanded Editorial | `171:11542` | `171:11568` | Full article expanded inline in the current Feed item |

Feed screen uses the shared header and floating bottom tab bar:
- Header title: **Feed**.
- Settings/person control in the upper-right.
- Bottom tabs: Now, Feed, Library, Search. Feed is selected.
- Light and Dark layouts retain the same hierarchy and interaction; Dark uses appropriate high-contrast white/light foregrounds over dark surfaces.

## 3. Collapsed Feed card anatomy

The standard album Feed frame has a viewport of 402 × 752 px beginning at y=122, below the 60 px app header and status region.

Within the collapsed viewport, the inspected component geometry is:

1. **Artwork / playback control**
   - Centered 180 × 180 px artwork, x=111, y=10 relative to the viewport.
   - A circular overlay control, centered on the artwork, shows Play or Pause.
   - Artwork tap is the explicit playback action (see section 7).
2. **Music metadata**
   - Album title at x=20, y=218, width 362 px, height 32 px.
   - Artist and verified release year at x=20, y=252, width 362 px, height 20 px.
   - Use verified catalog data. Apply Original Music Titles only when an authoritative original title is available; never reverse-translate a title.
3. **Open in Apple Music**
   - Centered control, 224 × 44 px at x=89, y=296 in the collapsed reference.
   - Opens the relevant album or playlist in Apple Music using a valid catalog destination.
4. **Editorial divider**
   - 1 px line, x=20 to x=382, y=347 in the collapsed reference.
5. **Editorial content**
   - Left/right content margins: 20 px; content width: 362 px.
   - Heading row: **Album Notes** for albums; **Playlist Notes** for playlists.
   - Bookmark/save control at the right side of the heading.
   - Attribution: **Apple Music · Official Editorial Notes**.
   - Control pair: official version selector (left) and translation action (right).
   - Original/translation content-status line.
   - A short editorial excerpt.
   - **Read Full Editorial** action beneath the excerpt.
6. **Feed paging hint**
   - “Swipe up for next editorial” appears below the collapsed content as a subtle hint.
7. **Bottom navigation**
   - Floating tab bar with Feed selected. It remains fixed while the Feed content scrolls/pages.

The collapsed content is designed to fit within one viewport while exposing the next-item swipe hint. Ensure text truncation and safe-area behavior do not cover controls or the tab bar.

## 4. Album and playlist card variants

### 4.1 Album item (HF.02.1–02.5, 02.7)
Show:
- Album artwork.
- Album title.
- Artist and verified release year.
- Open in Apple Music.
- Album Notes heading and official attribution.
- Official version selector.
- Translate / Show Original.
- Original/translation status.
- Editorial excerpt or full body.
- Save/bookmark.
- Read Full Editorial in collapsed mode.

### 4.2 Playlist item (HF.02.6)
The playlist frame reuses the same overall Feed layout but changes the content model:
- Playlist artwork.
- Playlist title.
- Secondary metadata shown in the frame as **Apple Music · 50 Songs**.
- Open in Apple Music.
- Heading becomes **Playlist Notes**.
- Official Playlist Description uses the same version selector / translation controls / excerpt / Read Full Editorial pattern.
- Save action saves the playlist as a whole.
- The actual track played from a playlist must be shown/known when playback starts; use the track-selection rule in section 7.

Do not force album-only metadata such as album artist/release year into playlist cards. Use only available playlist metadata and verified counts.

## 5. Official Editorial version selector

HF.02.5 uses the same **Official Editorials** bottom sheet pattern as Now:
- Dimmed scrim.
- Bottom sheet with rounded upper corners, drag handle and close control.
- Title: **Official Editorials**.
- Helper copy: “Choose a language and available official editorial version.”
- Options show **language on the first line and region/storefront on the second**.
- Selected official version has a checkmark.
- The list can scroll when there are more available official versions than fit in the sheet.

Apply the current v1.15 language rules:
- App interface language is separate from official Editorial language.
- For the China Mainland market profile, prefer Simplified Chinese official Editorial by default when one is available.
- The user may choose Japanese or another available official source; show that source in its original language.
- Changing the official source never automatically translates it and never changes Translation Language.
- Identical editorial content should not be listed repeatedly merely because storefront differs. Distinct official texts remain distinct.
- Do not infer actual prose language solely from the API request locale.

## 6. Translation behavior in Feed

HF.02.4 shows the translated state:
- The official source selector remains visible and identifies the selected original version.
- The action changes from **Translate to Chinese** to **Show Original**.
- Attribution shows source-to-target languages, illustrated as “AI translation · English → 简体中文”.
- The excerpt is replaced by translated text while preserving paragraph structure.

Current approved product behavior:
1. Translation is **explicitly user-triggered** by tapping Translate.
2. Selecting a new official version never auto-translates.
3. For China Mainland, default Translation Language is Simplified Chinese (zh-Hans); it can be changed in Settings.
4. If the selected official source is Japanese, keep Japanese visible until the user taps Translate. Then translate Japanese → the configured target (Simplified Chinese by default for China Mainland).
5. Show Original restores the exact selected official source.
6. When the official source changes, discard or invalidate any translation associated with the previous source. Do not show stale translation.
7. Provider routing is behind a provider-neutral TranslationProvider: Seed for China Mainland; Gemini or OpenAI GPT for international markets. Model IDs, endpoints, fallback and secrets are engineering/configuration decisions, not UI logic.
8. Do not send Apple Editorial text to a third-party provider until rights, privacy, regional processing and provider terms are approved. Translation failure must leave original text readable.

## 7. Feed playback behavior

### 7.1 Explicit artwork tap only
- Artwork tap starts eligible playback; tapping again toggles to pause.
- Scrolling, vertical paging, expanding the article, translating, changing official version, saving, reading or opening selector must not start or replace audio.
- Cold launch with confirmed active Apple Music playback routes to Now; cold launch with no active playback, paused playback or unavailable/denied playback routes to Feed. Feed browsing never auto-starts audio.

### 7.2 Full-song playback
- Use MusicKit for full catalog playback when user authorization, subscription/access eligibility and item availability permit.
- Show the actual Play/Pause state from the player, not an optimistic state.
- On active full-song playback, the artwork overlay displays Pause. When paused, it displays Play.
- Associate the playback item with the Feed album/playlist only when a reliable catalog/track relationship is established.

### 7.3 Preview playback
- If full-song playback is unavailable, offer a preview only when a preview is actually available and use is permitted.
- Preview must be clearly distinguishable from full-song playback.
- Use the returned preview duration/metadata; do not assume a fixed duration or automatically loop.
- When preview ends, update the player state to stopped/ended and return the control to Play. Do not falsely show Playing.
- For albums, choose a representative track only when there is a defensible/evidenced choice.
- For playlists, choose the first eligible track and search forward when necessary; always display the **actual selected track**.
- Advanced player controls (skip, queue, scrubber, volume, shuffle, repeat) remain in Apple Music/iOS and are not added to Feed.

**Visual-spec gap to resolve:** HF.02.2 Full Song Playing and HF.02.3 Preview Playing both show a Pause overlay and do not visibly expose an explicit “Full Song” vs “Preview” label in the inspected card. PRD v1.15 requires status to be clear. Engineering should confirm the final label placement/copy with Product Design before release; do not invent a new badge or disturb the visual hierarchy without approval.

## 8. Collapsed and expanded editorial reading

### 8.1 Collapsed state
- Show a bounded excerpt and Read Full Editorial action.
- The excerpt must be derived from the selected official Editorial version, not generated content.
- Keep source attribution and current original/translated status visible.
- The “Swipe up for next editorial” hint is subordinate to the Read Full Editorial action.

### 8.2 Expand full editorial (HF.02.7)
- Tapping **Read Full Editorial** expands the full official editorial **inline within the current Feed item**. It does not open a separate Reader page.
- Keep artwork, title, artist/year, Open in Apple Music, Notes heading, version selector, translation and source attribution within the expanded card.
- Replace the excerpt/Read Full control with the full article body, preserving paragraph breaks and readable typography.
- Expanded content is a tall vertically scrollable surface; the inspected Light frame's content container is approximately 2,590 px high.
- While the full editorial is being read, Feed paging is paused. Vertical movement scrolls the article, not the next card.
- At the end of the article, remain on the current item. **Only a separate, deliberate upward swipe after the article has reached its end** advances to the next Feed item, which appears collapsed/previewed.
- Do not auto-advance when the article reaches the end.
- Avoid a gesture conflict between article scrolling and page-paging. The page gesture becomes eligible only at the article's true end and after a distinct user gesture.
- Respect Reduce Motion. On a completed page change, use one subtle haptic where supported; no haptic on cancelled snaps or ordinary article scrolling.

## 9. Personalization and candidate-generation pipeline

Use Apple Music personal recommendations when available and authorized. The app receives recommendation resources, not Apple's private taste-model weights or algorithm.

Recommended Feed pipeline:
1. Request Apple Music personal recommendations where supported and eligible.
2. Resolve returned resources to catalog items and canonical internal MusicItem IDs.
3. Resolve album/playlist editorial versions for those items.
4. Filter for available and permitted official editorial. Do not insert a resource into the editorial feed if it has no eligible official editorial unless a separately approved non-editorial card type is later designed.
5. Deduplicate canonical items and identical editorial copy across storefront versions where reliable.
6. Rank eligible results and paginate with bounded preloading.
7. Render the item using the common Album/Playlist Feed template.

### Fallback sources
When recommendations are unavailable (authorization denied, account not eligible, request fails, API returns no usable candidates, or personalization is not supported), use permitted alternatives such as:
- New releases with available official editorial.
- Editorial playlists and collections.
- Catalog/charts/editorial discovery sources where supported.

Do not show an empty Feed solely because personalized recommendations are unavailable. Distinguish an empty eligible content set from a transient API/network error. Respect retry and rate-limiting behavior.

### Privacy
- Do not attempt to reconstruct Apple's private taste profile.
- Request only the supported recommendation data needed to populate Feed.
- Do not collect or persist extra listening-history data unless a specific approved feature requires it and the user is appropriately informed.
- Any first-party ranking from saves or in-app reading is a separate future feature, not part of the first implementation.

## 10. Data requirements

Recommended Feed item view model fields:

| Field | Purpose |
|---|---|
| `musicItemID` | Stable internal album/playlist identity |
| `resourceType` | Album or playlist |
| `appleCatalogID` | Storefront-specific catalog ID |
| `storefrontID` | Relevant storefront/region |
| `title` | Verified display title |
| `artistOrCurator` | Artist or playlist curator if available |
| `releaseYear` | Album release year if verified |
| `artworkURL` | Artwork reference |
| `trackCount` | Playlist track count when available |
| `candidateSource` | Personalized recommendation / new release / discovery fallback |
| `editorialVersionID` | Selected official source identity |
| `sourceLanguage` | Verified source language or unknown |
| `sourceRegion` | Storefront metadata |
| `editorialCoverage` | Full / short-only / absent / unavailable |
| `excerpt` | Official excerpt for collapsed card |
| `fullBody` | Official text for expanded view, only where permitted |
| `translationLanguage` | User-configured Translation Language |
| `translatedExcerpt` | Translation of the current excerpt |
| `translatedBody` | Translation of full body when requested and permitted |
| `playbackState` | Actual player state |
| `playbackKind` | Full song / preview / none |
| `actualTrackID` | Track actually selected for playback |
| `previewDuration` | Actual returned preview duration, if any |
| `isSaved` | Canonical album/playlist saved state |
| `openInAppleMusicURL` | Valid external destination |

Do not conflate candidate source, official Editorial source version and playback track. A recommended playlist is not itself proof that the current playing song belongs to that playlist.

## 11. State model

Suggested independent state dimensions (avoid a combinatorial set of boolean flags):

### Feed loading/content
- Initial loading.
- Loaded with eligible items.
- Loading next page / bounded prefetch.
- No eligible editorial items (fallback exhausted).
- Transient fetch failure with retry.
- Offline/unavailable.

### Playback
- Not playing.
- Starting.
- Full song playing.
- Full song paused.
- Preview playing.
- Preview paused.
- Preview ended.
- Playback unavailable / authorization needed / failed.

### Editorial presentation
- Collapsed original.
- Collapsed translated.
- Expanded original.
- Expanded translated.
- Official-version selector presented.
- Translation loading.
- Translation failed/unavailable (original remains visible).

The content item remains the same when a user switches original/translation, expands the article or toggles playback. Advancing to the next item changes the current Feed item only after an eligible deliberate page gesture.

## 12. Loading, empty and failure handling

The inspected HF.02 Figma inventory has Light/Dark frames for the seven states above, but no dedicated Feed loading, empty, error or authorization-denied frames. These runtime states still need implementation:
- Recommendations unavailable -> use discovery fallback.
- No eligible editorial from personalized candidates -> continue to fallback sources.
- All sources empty -> show a clear Feed empty state with a retry/alternate discovery route; do not display invented editorial.
- Network/API failure -> retryable error state, not “No Editorial Available” on each item.
- Editorial missing -> filter item out of editorial Feed or follow a future explicitly approved non-editorial card rule.
- Artwork load failure -> neutral placeholder; keep metadata and editorial usable.
- Translation provider unavailable -> preserve original and allow retry.
- Playback permission/subscription unavailable -> preview only if available and permitted; otherwise keep reading available.
- Preview ends -> reflect ended state and allow explicit replay if supported.
- App enters background/returns foreground -> preserve selected tab, Feed item, reading position and actual playback state. Do not reset the Feed or switch tabs because of a late track callback.

## 13. Interaction and navigation table

| Element | Expected behavior |
|---|---|
| Settings/person icon | Open HF.07 Settings |
| Now tab | Navigate to Now; preserve playback state |
| Feed tab | Remain in Feed |
| Library tab | Navigate to Library |
| Search tab | Navigate to Search |
| Artwork Play/Pause | Explicitly start/pause full song or eligible preview; actual state reflected |
| Album/Playlist title | Display metadata; any separate detail navigation must follow approved product route |
| Open in Apple Music | Open the current album/playlist in Apple Music |
| Bookmark | Save/remove canonical album/playlist, independent of Editorial language/storefront |
| Official version selector | Open Editorial Versions sheet; selecting an option changes original source only |
| Translate | Explicitly translate the current source to the saved Translation Language |
| Show Original | Restore the selected official source text |
| Read Full Editorial | Expand article inline in current Feed item |
| Swipe up in collapsed Feed | Advance exactly one item after deliberate gesture |
| Swipe while expanded article not at end | Scroll article; do not page to another item |
| Swipe up after expanded article end | A separate deliberate gesture advances one item |
| Swipe hint | Informational hint only |

### Prototype hotspot inspection
In the inspected Figma Prototype Copy:
- HF.02.1 Light/Dark has hotspots for the Settings control and Now/Library/Search tab navigation.
- The Feed artwork playback control, bookmark, Open in Apple Music, selector, Translate, Read Full Editorial and paging gestures have no detected prototype reactions in the inspected layers.
- The other HF.02 states likewise have no detected prototype reactions.
- Therefore, visible controls and gestures in Figma are product/design requirements, not evidence of implemented prototype behavior. Build and verify them in native code.

## 14. Visual and accessibility requirements

- Implement all 14 frame states with Light/Dark parity.
- Match the 402 × 874 layout hierarchy; adapt responsively to supported iPhone sizes.
- Keep central artwork proportions, metadata hierarchy, editorial controls, bottom tab and safe areas consistent.
- Dark Mode must use readable foregrounds and visible separators/buttons/icons; do not reuse dark glyphs where the background makes them invisible.
- Maintain editorial body readability, sufficient line spacing and paragraph separation.
- Support Dynamic Type without clipping title, controls or body content.
- Provide VoiceOver labels for artwork playback, bookmark, version selector, Translate/Show Original, Read Full Editorial, Open in Apple Music and bottom tabs.
- Respect Reduce Motion for page transitions and ambience changes.
- Use one subtle haptic on successful page advance only where supported; none on cancelled snaps or body scrolling.
- Ensure the floating tab bar and home indicator never obscure the last line or critical action.

## 15. Acceptance criteria

### Candidate generation and editorial eligibility
- [ ] Personal recommendations are requested only when supported, authorized and eligible.
- [ ] Feed resolves recommendation resources to canonical album/playlist items and official editorial versions.
- [ ] Items without available/permitted official editorial are filtered from the editorial Feed.
- [ ] Identical official editorial is not duplicated solely due to storefront differences.
- [ ] Feed falls back to eligible new releases/discovery when personal recommendations are unavailable.
- [ ] A transient error is distinct from confirmed absence of eligible content.
- [ ] Pagination uses bounded preloading and does not request an unbounded catalog.

### Reading and navigation
- [ ] Exactly one editorial item is presented per vertical Feed page.
- [ ] Collapsed card shows excerpt and Read Full Editorial.
- [ ] Read Full expands inline, not a separate Reader route.
- [ ] Feed paging is paused while the expanded article has not reached its end.
- [ ] At article end, no automatic advance occurs; only a separate deliberate upward gesture advances.
- [ ] The next item appears collapsed/previewed.
- [ ] Feed tab remains selected; other tabs navigate correctly.

### Playback
- [ ] Playback starts only on explicit artwork tap.
- [ ] Scrolling/paging/reading/translation/version selection/save never starts or changes audio.
- [ ] Play/Pause glyph follows the actual player state.
- [ ] Full-song and preview modes are distinguishable in the shipped UI.
- [ ] Preview uses actual duration metadata and does not auto-loop.
- [ ] Playlist playback shows the actual selected track.
- [ ] Advanced player controls are not duplicated in Feed.

### Editorial source and translation
- [ ] Language is displayed above region/storefront.
- [ ] Mainland market defaults to Simplified Chinese official Editorial when available.
- [ ] Selecting Japanese or another official source displays it unchanged until Translate is tapped.
- [ ] Translation target defaults to Simplified Chinese for China Mainland and is editable in Settings.
- [ ] Translation provider selection is market-routed behind an abstraction; no provider is hard-coded in view code.
- [ ] Show Original restores exact selected official source.
- [ ] Source-version change invalidates stale translation.
- [ ] Rights and privacy approvals exist before third-party translation requests.

### Quality
- [ ] Album and Playlist cards use the same reusable structure with appropriate metadata differences.
- [ ] All 14 Light/Dark visual states are verified on real iPhone devices.
- [ ] Loading, empty, network error, translation failure and playback-unavailable states are implemented.
- [ ] VoiceOver, Dynamic Type, Reduce Motion and safe-area behavior are tested.

## 16. Open questions / design review items

1. **Full Song vs Preview label:** PRD requires this status to be explicit, but the two current Figma playing-state frames mainly show the same Pause overlay and do not visibly show a clear Full Song / Preview label. Confirm exact copy and placement with Product Design before final visual implementation.
2. **Playlist metadata:** the Figma sample displays “Apple Music · 50 Songs”. Confirm which catalog fields/curator metadata are consistently available and what fallback copy to use.
3. **Feed empty state:** no dedicated HF.02 empty/error/loading frames are present in the inspected state inventory. Decide whether to reuse a shared empty-state component or design dedicated Feed empty/error screens.
4. **Recommendation coverage:** determine which returned MusicKit recommendation resource types can be resolved to eligible album/playlist editorial at useful coverage; no guaranteed recommendation-to-editorial coverage is assumed.
5. **Editorial display and third-party translation:** verify Apple content terms, provider terms, privacy and regional data handling before enabling text transmission or persistent caching.
