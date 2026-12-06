# MVP Scope and Release Gates

## Current repository status (reviewed 6 Dec 2026)
The codebase is currently a **Phase 0 catalog probe**, not the complete app. It contains a Swift 6 package, EditorialCatalog, a command-line probe, a minimal SwiftUI iPhone diagnostic app, and offline fixture tests. The repository README reports that the CLI was built locally and six fixture tests passed; the iPhone target still needs signing, a physical-device build and device verification. No complete Now, Feed, Search, Library, Reader or Share Extension implementation was present in the inspected tree.

## P0 core
- Four-tab app shell: Now, Feed, Library, Search.
- Now Playing, One-Tap Start Listening and actual playback-state display.
- Official editorial source/version selection.
- Translation to Translation Language with Show Original.
- Original Music Titles preference, where authoritative metadata exists.
- Search and Album/Playlist Detail.
- Canonical item-level Library saves.
- Immersive Editorial Feed and explicit playback interaction.
- Share Extension preview, Read Now, Save Editorial, no-editorial and error states.
- Settings: App Language, Translation Language, Original Music Titles and Apple Music authorization/status.

## P1 after core validation
- Music Recognition / ShazamKit.
- Search Browse / Genre Detail enhancement (as described in PRD).
- Any further editorial update/detection or ranking improvements after evidence.

## P2
- Widgets and future enhancements approved separately.

## Release gates
1. Physical iPhone MusicKit authorization/current-track test.
2. Real album/storefront matching and note coverage across several cases.
3. Playback eligibility and actual SystemMusicPlayer behavior.
4. Translation language availability and model downloads/cancellation.
5. Share Extension receipt and handoff while main app is closed.
6. Apple Music terms and content rights review for editorial display, excerpting, translation, caching, offline use, artwork and previews.
7. English/Simplified Chinese, Light/Dark, VoiceOver, Dynamic Type, Reduce Motion and error-state testing.

Do not promise universal editorial availability or full offline reading. Do not automatically play audio while browsing.
