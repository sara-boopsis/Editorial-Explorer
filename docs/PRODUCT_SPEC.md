# Editorial Explorer — Product Specification

**Status:** Design handoff draft, 6 December 2026. This document describes the product decisions agreed in design review; it is not a claim that the features are implemented.

## Product
A native iPhone application for discovering and reading **official Apple Music editorial notes** about albums and curated playlists, with original-version selection, user-requested translation, music discovery, and Apple Music integration. Never fabricate or present AI-generated prose as official editorial.

## Primary navigation
Four tabs: **Now, Feed, Library, Search**. Settings is accessed from the upper-right profile/settings control. Maintain Light and Dark appearances. Distinguish unavailable editorial, no playback, authorization denial, empty results, and transient failures.

## Core rules approved in design
1. **Save the music item, not one language's notes.** One saved album or playlist includes access to all available verified official editorial versions. Repeated saves are idempotent. Do not create separate saved-library entries for US-English versus UK-English versions of the same item.
2. **Language before region.** Show language as the primary version-selector label and storefront/region as secondary. Distinct storefronts may have identical editorial copy; avoid duplicating identical content. Do not assume the requested API localization equals the prose's actual language.
3. **Official version selection and translation are separate.** The former chooses an Apple-supplied version; the latter translates the currently selected text to the Translation Language preference. Always permit Show Original. Label translations clearly.
4. **Settings:** keep Translation Language, App Language, Original Music Titles, Apple Music authorization and read-only Connection Status and Playback Eligibility. Do not introduce Preferred Reading Language, Default Editorial Region, or a separate Apple Music Access detail page. Connection and eligibility rows are not manually selectable.
5. **Album Detail depends on entry context.** Search-origin detail has Search selected and returns to Search. Recognition-origin detail has no active bottom tab; its back action returns to Recognition Ready (HF.09.1).
6. **Share Extension:** Editorial Preview supports official version selection, Translate, Read Now (opens the main app), and Save Editorial. Saving an item is independent of the selected version. No Editorial and Error/Retry are separate states.
7. **Recognition** is P1, not a prerequisite for the core v1. Its prototype is illustrative; no recognition engine is implied by the Figma frames.

## Technical and rights gates
Apple Music catalog results and MusicKit permissions must be verified on real devices and eligible accounts. Availability of notes, equivalences, previews and playback varies. Legal/terms review is required before independent display, translation, caching, offline storage or reuse of Apple editorial text. Prefer storing catalog references rather than permanent editorial bodies until permission is established.

## Product acceptance examples
- Saving an album while reading an English US note does not create a second Library entry when viewing its Chinese or UK version.
- English is above United States in the version selector; identical editorial is not repeated merely because storefront differs.
- The original can be restored after translation, including when translation fails or is unsupported.
- Read-only Apple Music statuses update after authorization and have no navigation chevrons.
- Recognition Result -> Recognition Album Detail -> back returns to Recognition Ready, never Search.
