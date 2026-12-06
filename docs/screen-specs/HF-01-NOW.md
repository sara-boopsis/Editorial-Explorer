# Screen Specification — HF.01 Now

**Feature group:** HF.01 — Now  
**Status:** Screen-by-screen engineering draft for review
**Product rules:** v1.15 language and translation defaults
**Product rules:** v1.15 language and translation defaults  
**Prepared:** 6 December 2026  
**Platform:** iPhone / native SwiftUI  
**Design source:** [Interactive Figma Prototype Copy](https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1)  
**Source PRD:** [PRODUCT_REQUIREMENTS.md](../PRODUCT_REQUIREMENTS.md)

> This document records what is visible in the current Figma frames and combines it with the approved product rules in PRD v1.14. It does not claim that the Figma prototype implements working MusicKit, translation or playback behavior. Where the Figma frame and approved product rule need reconciliation, the issue is called out rather than silently decided.

## 1. Scope and screen inventory

HF.01 represents the app's **Now** tab. The inspected Figma frames are 402 × 874 px iPhone designs.

| Frame | Figma node | Appearance / state |
|---|---|---|
| HF.01.1 | `149:9765` | Active Playback / Light |
| HF.01.1 | `149:9923` | Active Playback / Dark |
| HF.01.2 | `155:10530` | Editorial Selector open / Light |
| HF.01.2 | `155:10644` | Editorial Selector open / Dark |
| HF.01.3 | `158:10215` | Translated / Light |
| HF.01.3 | `158:10327` | Translated / Dark |
| HF.01.4 | `160:10829` | No Playback / Light |
| HF.01.4 | `160:10905` | No Playback / Dark |
| HF.01.5 | `160:10981` | No Editorial / Light |
| HF.01.5 | `160:11057` | No Editorial / Dark |

All frames use the same four-tab navigation: **Now, Feed, Library, Search**. Settings and Music Recognition are top-right header actions.

### Out of scope for this screen group
- Search, Feed, Library and Settings implementations (specified in their own HF groups).
- The full Music Recognition flow (HF.09, P1); HF.01 only contains its top-right entry.
- A separate in-app full player, playback queue, progress/timeline, next/previous, volume, shuffle or repeat controls. These are explicitly excluded by PRD v1.14.
- A custom recommendation algorithm.

## 2. Screen anatomy

### 2.1 Persistent app chrome
- iOS status area / Dynamic Island at top.
- Main header begins below status area (Figma header instance is 402 × 60 px, placed at y=62).
- Header title: **Now**, left aligned.
- Header trailing actions, in order: Music Recognition icon, Settings/person icon.
- Floating bottom tab bar: 378 × 64 px at x=12, y=785 in the 402 × 874 frame; safe-area/home indicator remains below it.
- Now is the selected tab in all HF.01 states.
- Light and Dark variants must both be implemented and contrast-checked. Dark Mode uses white primary text and visible secondary/icon states on dark backgrounds; do not reuse black icons/text from Light Mode.

### 2.2 Active playback content
Figma frame: HF.01.1, Light `149:9765`; Dark `149:9923`.

Scrollable content is in a viewport starting at y=122, with a content container named **Continuous content · 20 px margins**. The content width is 362 px within the 402 px device frame.

Top-to-bottom structure:
1. **Current Music · active playback** — horizontal information component, 362 × 120 px, inset 20 px from the screen edges.
   - Album artwork on the left (Figma component: Music / Horizontal Information).
   - Album title and artist to the right of artwork.
   - Secondary album title/year line under artist. In the reference example: “聲音的隱喻 · 2026”.
   - Play/Pause control at the far right.
   - The visible reference state is Playing, so the glyph is Pause. The separate “Playing” text layer is hidden in this design.
2. **Open in Apple Music** — full-width action, 362 × 44 px, below the current-music row.
   - Label and external/open glyph.
   - Opens the corresponding album in Apple Music, subject to URL and platform availability.
3. **Editorial divider** — a thin separator between the album action and editorial area.
4. **Editorial / Content** — shared editorial component, 362 px wide.
   - Heading: “Album Notes”.
   - Source attribution: “Apple Music · Official Editorial Notes”.
   - Control pair: official version selector on the left; translation action on the right. Each control is 176 × 56 px with a 10 px gap in the inspected layout.
   - Content status line, e.g. “Official original · English”.
   - Long-form article body with paragraph breaks. The body scrolls with the page.
5. Artwork ambience fades into a neutral editorial reading surface. Keep editorial reading area neutral and readable rather than carrying a strong artwork tint behind body copy.

### 2.3 No playback state
Figma frame: HF.01.4, Light `160:10829`; Dark `160:10905`.

- Retains the Now header, top-right Recognition and Settings actions, and bottom navigation.
- Replaces album, player and editorial content with one centered **Start Listening** call to action.
- CTA is a large circular play control.
- Title: **Start Listening**.
- Supporting copy: **Discover the stories behind the music.**
- Light: white/warm neutral background and dark play circle/glyph.
- Dark: black background and light play circle/dark glyph.
- There are no extra “Open Apple Music”, “Identify a Song” or “Explore Editorials” CTAs in this no-playback state.

### 2.4 No editorial state
Figma frame: HF.01.5, Light `160:10981`; Dark `160:11057`.

- Keeps the current music row and playback state.
- Keeps **Open in Apple Music**.
- Keeps the **Album Notes** heading.
- Replaces selector, translation and article body with a centered no-editorial message:
  - “No Editorial Available”
  - “No official album notes were found for this album.”
- The Figma frame also shows an **Explore Editorials** text action beneath the message. Its approved destination is **Feed**. Implement it as navigation to the Feed tab.
- No generated or inferred editorial copy should be used to fill this state.

## 3. Editorial version selector

Figma frame: HF.01.2, Light `155:10530`; Dark `155:10644`.

The selector is a bottom sheet over the active Now content:
- Dimmed scrim over the underlying screen.
- Bottom-aligned sheet with rounded upper corners, drag handle, close icon and system home indicator area.
- Title: **Official Editorials**.
- Description: **Choose a language and available official editorial version.**
- Each option displays language first and region/storefront second.
- Reference options:
  - English / United States (selected in the reference).
  - 简体中文 / China Mainland.
  - 繁體中文 / Taiwan.
- Selected item has a checkmark.
- The sheet should scroll if the number of available official versions exceeds the available height.

Approved product rules:
- Language is the primary selector label; region/storefront is secondary.
- Distinct official editorial texts may remain separate.
- Identical editorial copy should not be repeated solely because the storefront differs.
- Requested API locale is not proof of the editorial's actual language. Track verified source language separately, or show it as unknown.
- Selecting an option changes the official source version; it does not translate the existing version.

## 4. Translated state

Figma frame: HF.01.3, Light `158:10215`; Dark `158:10327`.

- Current Music row, album metadata, Play/Pause and Open in Apple Music remain unchanged.
- Editorial title and source attribution remain.
- Version selector remains available and identifies the selected original official version.
- The translation control changes from **Translate to Chinese** to **Show Original**.
- Changing the selected official Editorial version never automatically starts translation.
- For the China Mainland market profile, prefer Simplified Chinese official Editorial by default when available. If the user selects Japanese official Editorial, show Japanese original text unchanged until Translate is explicitly tapped.
- The default Translation Language for the China Mainland profile is Simplified Chinese (zh-Hans), independently stored from the official source language and editable in Settings.
- Tapping a different official Editorial version does not automatically translate it. Translation occurs only after the user taps Translate.
- For the China Mainland market profile, the default official version is Simplified Chinese when available. The default translation target is also Simplified Chinese (zh-Hans), but these are independent values.
- If the user selects Japanese official Editorial, the Japanese source is displayed as-is. The user must explicitly tap Translate to request Japanese → Simplified Chinese (unless the target was changed in Settings).
- Status label changes from “Official original · English” to a translation attribution, illustrated in the frame as “AI translation · English → 简体中文”.
- Article body is shown in Simplified Chinese and preserves paragraph separation.
- The translated text must be clearly distinguished from Apple official editorial. Do not claim the translation is an Apple-authored version.
- The default target is market-configured, not inferred from the source language. China Mainland defaults to Simplified Chinese; the user can change the target in Settings.
- Translation is user-initiated only. A version-selection event updates the source and clears/invalidates any old translation; it does not invoke a provider.
- Translation provider routing is selected by market profile behind a service abstraction: Seed for China Mainland; Gemini or OpenAI GPT for international markets. Exact model/provider configuration remains an engineering decision. The interface should show source language and target language, not hard-code a provider name.
- Show Original restores the exact source editorial version currently selected.
- If translation fails or is unavailable, preserve the original text and offer a retry/error state; do not replace the original with an empty view.
- When the user changes the official source version, invalidate or refresh the translation so that translated text cannot accidentally remain tied to the previous source.

**Terminology note:** The Figma sample uses “AI translation” in its visible attribution. The implementation should use the approved translation attribution/copy from the product owner; do not introduce a provider or claim a specific translation engine until selected and validated.

## 5. Data requirements

The screen should consume a view model assembled from MusicKit/catalog and editorial services, rather than hard-coded album data.

### Required view-model fields

| Field | Purpose | Required behavior |
|---|---|---|
| `musicItemID` | Internal canonical album identity | Stable within Editorial Explorer |
| `appleCatalogID` | Storefront-specific Apple album ID | Keep distinct from internal ID |
| `storefrontID` | Catalog storefront | E.g. US / China Mainland / Taiwan |
| `albumTitle` | Display title | Respect Original Music Titles preference only when verified |
| `artistName` | Artist label | Catalog value |
| `releaseYear` | Secondary metadata | Display when available |
| `artworkURL` | Artwork | Load safely; use placeholder on failure |
| `playbackState` | Actual system/player state | Playing, paused, unavailable/unknown |
| `currentTrackName` | Current song where available | Reflect actual playback item |
| `editorialAvailability` | Editorial state | Full, short-only, absent, unavailable/error |
| `editorialVersionID` | Selected official editorial | Stable internal source-version identity |
| `sourceLanguage` | Actual source language | Verified value or unknown |
| `sourceRegion` | Storefront/region metadata | Display secondary to language |
| `editorialBody` | Official text | Fetch/display only under permitted use |
| `translationTargetLanguage` | User setting | Independent of selected official version |
| `translatedBody` | Derived translation | Clearly labelled and tied to exact source version |
| `isSaved` | Library state | Saved at canonical album level, not per language/region |
| `canOpenInAppleMusic` | External destination readiness | Handle unavailable URL/action safely |

### Important identity rule
The Library save is attached to the canonical album/music item. Switching from English US to Simplified Chinese China Mainland must not create another saved album. Official editorial versions remain source variants under that one saved music item.

### API and data source boundaries
- **MusicKit / Apple Music catalog:** album, artist, catalog IDs, artwork, release metadata and storefront availability, where exposed.
- **MusicKit playback state:** current item and actual play/pause state, subject to authorization and platform capabilities.
- **Editorial resolver:** discovers/fetches available official album notes and source metadata. Availability and access rights must be validated.
- **Translation service/framework:** receives the selected original text and configured target language; translation usage must be permitted and result marked as translated.
- **SwiftData / local persistence:** user preferences and canonical saved-item references. Do not persist full Apple editorial text or translations unless permitted by applicable terms.

## 6. Interaction and navigation requirements

| Control | Expected behavior | Engineering notes |
|---|---|---|
| Recognition icon | Opens HF.09.1 Ready | P1 feature; microphone permission only when identification starts |
| Settings/person icon | Opens HF.07 Settings | No separate Apple Music Access page |
| Now tab | Remains on Now | Selected tab visual state |
| Feed tab | Navigate to Feed | Preserve current playback |
| Library tab | Navigate to Library | Preserve current playback |
| Search tab | Navigate to Search | Preserve current playback |
| Play/Pause | Toggle eligible playback state | Reflect actual MusicKit/player state, not optimistic assumed state |
| Open in Apple Music | Open the corresponding Apple album | External URL / system handoff; handle failure |
| Save/bookmark | Save or remove the canonical album | Same state visible across Now, Feed, Reader, Library and Share Extension |
| Official version selector | Present HF.01.2 sheet; selecting a version updates official source | Language above region; don't confuse with translation |
| Translate | Translate selected official text into Translation Language | Show translated attribution and Show Original |
| Show Original | Restore the selected official source | Do not reset the selected storefront/version |
| Start Listening | Request/perform eligible one-tap start flow | Authorization/eligibility/loading/error handling; see FR-001 |
| Explore Editorials (No Editorial state) | Navigate to Feed | Approved product decision; use the standard Feed tab route |

### Prototype verification notes
In the inspected Prototype Copy:
- HF.01.1 Light/Dark contains prototype reactions for the Recognition header action, Settings header action and Feed/Library/Search tab navigation.
- The inspected HF.01.2 selector, HF.01.3 translated, HF.01.4 no-playback and HF.01.5 no-editorial frames did not expose click reactions in the Figma layer tree.
- Therefore, visible selector/translation/Play/Pause/Start Listening actions are design requirements, not proof that those hotspots are wired in Prototype. Native behavior must be implemented and tested separately.
- Do not use prototype node IDs as production data IDs or as hard-coded routing identifiers.

## 7. State model

Use explicit states rather than deriving the entire screen from loosely related booleans.

### Suggested playback state
- `activePlaying`
- `activePaused`
- `noCurrentItem`
- `authorizationRequired`
- `playbackUnavailable`
- `playbackStarting`
- `playbackFailed`

The UI should reflect the actual player state. Authorization and playback eligibility are not interchangeable.

### Suggested editorial state
- `loading`
- `availableFull`
- `availableShortOnly`
- `notAvailable`
- `fetchFailed`

For available content, model selected official version and translation presentation separately:
- Original selected / translation not requested.
- Translation loading.
- Translation shown.
- Translation unavailable/failed (original remains accessible).

### State precedence
- If no current playback item exists, render HF.01.4 no-playback rather than a blank album shell.
- If an item is playing/paused but notes are absent, render HF.01.5 no-editorial while retaining the music row and Open in Apple Music.
- If editorial fetch fails transiently, do not label it “No Editorial Available”; use an error/retry state. Absence and network failure are different conditions.
- Playback failure must not erase already readable editorial content.

## 8. Loading, empty, error and recovery

The Figma inventory explicitly provides no-playback and no-editorial states. The following runtime states are required by product behavior, although not all are currently represented by separate HF.01 frames:

- **Artwork unavailable:** show a neutral placeholder; keep title/artist and editorial layout usable.
- **Catalog lookup loading:** preserve the current item if known; show a restrained loading state for missing metadata.
- **Editorial loading:** do not flash “No Editorial Available” before the lookup completes.
- **Editorial request error:** show a retry/error state distinct from confirmed absence.
- **Translation loading:** keep original editorial visible until translation is ready.
- **Translation failure/unsupported pair:** retain original; explain failure and allow retry where appropriate.
- **MusicKit authorization denied:** preserve reading and browsing; offer the relevant authorize action in the approved Settings flow.
- **Playback not eligible:** do not show false Playing state; keep editorial accessible and explain the permitted alternative if one exists.
- **Open in Apple Music failure:** keep the user in the app and show a recoverable message.

## 9. Visual and accessibility requirements

- Implement both Light and Dark frames; do not rely solely on automatic color inversion.
- Check contrast for primary text, secondary labels, icons, borders, selected tab state, buttons, sheet and scrim.
- Respect Dynamic Type and avoid clipping long album titles, artist names or editorial text.
- Provide VoiceOver labels for artwork, playback state, Play/Pause, Recognition, Settings, version selector, translation and save controls.
- Ensure hit targets are appropriate for touch and that icon-only controls have accessible names.
- Respect Reduce Motion for ambience transitions and sheet presentation.
- Keep article text scrollable and prevent the floating tab bar from obscuring the final lines. Account for safe areas and home indicator.
- Do not implement the Figma's sample album identity/content as static app data.

## 10. Acceptance criteria

### Active Playback
- [ ] With an eligible current item, Now shows the correct artwork, title, artist and album metadata.
- [ ] The editorial displayed is associated with the current album, not incorrectly inferred from an unrelated playlist.
- [ ] Play/Pause accurately reflects and controls the supported playback session.
- [ ] Open in Apple Music routes to the correct catalog album where a valid destination is available.
- [ ] Editorial source attribution and language/region hierarchy are correct.
- [ ] Switching editorial versions does not create duplicate Library entries.
- [ ] Switching between editorial versions does not inadvertently alter playback.

### Selector and translation
- [ ] Selector shows language above region/storefront and marks the selected official edition.
- [ ] Same editorial content is not duplicated solely because storefront differs.
- [ ] Selecting an official version updates source text and source metadata.
- [ ] Translate targets the saved Translation Language preference, not a hard-coded UI label. Selecting an official version alone never starts translation. For China Mainland, the default target is Simplified Chinese; Japanese official text remains Japanese until the user taps Translate.
- [ ] Show Original restores the exact selected official source.
- [ ] Translation errors do not hide original text or leave stale translations visible.

### Empty and failure states
- [ ] No playback shows the centered Start Listening action and approved support copy.
- [ ] No editorial shows a distinct absence state while retaining current track and Open in Apple Music.
- [ ] A failed fetch is not misreported as confirmed absence.
- [ ] Missing artwork, denied authorization and unavailable playback have usable recovery paths.

### Navigation and quality
- [ ] Recognition and Settings header actions open their respective flows.
- [ ] Bottom tabs navigate to the correct tab and preserve playback.
- [ ] All 10 HF.01 appearances are visually checked on a real iPhone size class.
- [ ] Light/Dark, VoiceOver, Dynamic Type, Reduce Motion and safe-area behavior are tested.

## 11. Open questions for product/engineering review

1. The Explore Editorials destination is Feed; the Figma hotspot may need a prototype connection, but the production route is specified.
2. Confirm the final translated attribution copy. Show source → target language (for example, Japanese → Simplified Chinese) with a generic translated/AI translation label; keep vendor branding out of the UI unless separately approved. The intended routing is Seed for China Mainland and Gemini or OpenAI GPT for international markets.
3. Confirm the permitted Apple Editorial use, translation, excerpt and cache policies before shipping the article body.
4. Confirm how the app chooses a track for One-Tap Start Listening and which MusicKit recommendation/selection behaviors are permitted and available. Do not claim that Apple exposes its private taste algorithm.
5. Confirm whether a short-only editorial should use the same “Official original” content-status treatment or a distinct short-edition label.

