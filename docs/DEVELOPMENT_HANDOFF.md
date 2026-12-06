# Development Handoff — Editorial Explorer

**Prepared:** 6 December 2026  
**Audience:** iOS engineer, product owner and coding agents  
**Status:** Engineering handoff draft; verify platform behavior and rights before production.

## Source of truth
- **Current English PRD:** docs/PRODUCT_REQUIREMENTS.md (v1.14 sync)
- **Notion PRD source:** https://app.notion.com/p/Editorial-Explorer-Product-Requirements-Document-42ca1cfb821c8035ac0ef2efbc5aecf8
- **Figma design source:** https://www.figma.com/design/HSuLU7wJkQs9ehJbeuj88Z/Music-Editorial-App-%E2%80%94-UI-UX-v1.0
- **Interactive Prototype copy:** https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1
- **Current code and Phase 0 findings:** repository README, agent.md, Sources/EditorialCatalog/, DeviceProbe/ and Tests/.

Use the interactive Prototype Copy link for click-through review. It is separate from the original Figma source file.

## Critical reconciliation with older specs
Older repository documents describe per-regional-version bookmarks, Preferred Reading Language, Preferred Editorial Storefront and more extensive in-app playback controls. These are not the approved current UX decisions. Follow v1.15:
- Save one canonical album or playlist, not one save per language/storefront edition.
- Version selector hierarchy is language first, region second.
- App Language defaults to supported system language, with a persistent Settings override; Translation Language and Original Music Titles are independent settings. No Preferred Reading Language or user-facing Default Editorial Region.
- China Mainland defaults to Simplified Chinese official Editorial when available and Simplified Chinese translation target. Selecting Japanese official text does not auto-translate; Translate must be tapped. Translation target is independently configurable in Settings.
- Translation provider routing: Seed for China Mainland; Gemini or OpenAI GPT internationally. Keep this behind a provider abstraction and validate rights/privacy before sending editorial text to third parties.
- Playback UI is Play/Pause and actual state only; advanced player controls remain in Apple Music/iOS.
- Recognition-origin Album Detail has its own navigation context and returns to Recognition Ready.

Do not silently rewrite old technical investigation notes; reconcile them in a reviewed PR.

## Recommended first actions
1. Run swift build --product editorial-probe and swift test with a compatible Swift 6 toolchain; record actual results in the PR.
2. Build/sign the EditorialProbe iPhone target using the proper MusicKit entitlement and a physical iPhone.
3. Verify currently playing song access, song-to-album resolution, storefront equivalents, ambiguity, missing/short/full Editorial Notes and actual note language.
4. Verify subscriber/non-subscriber authorization and playback eligibility; test SystemMusicPlayer without disrupting existing audio.
5. Test Translation framework language pairs and model downloads/cancellation.
6. Test Share Extension URL receipt, App Group handoff, idempotence and main-app-closed behavior.
7. Complete rights/terms review before enabling independent editorial display, excerpting, translation, caching, offline storage or preview use.
8. Align agent.md with the new product rules after review; avoid overwriting Phase 0 evidence.

## First vertical slice definition of done
Given a supported current Apple Music track:
- resolve and display item metadata;
- fetch permitted official editorial when available;
- show a verified official version selector with language above region;
- request translation and restore Show Original;
- save the album once and reopen it from Library;
- preserve navigation context and playback state;
- cover no-editorial, unsupported version, authorization denied, network error and retry states;
- test English/Simplified Chinese and Light/Dark.

## Engineering practices
- Use SwiftUI with testable service boundaries and fixture-backed view models.
- Keep developer tokens, signing keys and secrets out of source control.
- Use feature branches and PRs; do not push experiments directly to main.
- Include acceptance criteria and test evidence with code changes.
- Treat Figma transitions as UX references, not proof of native capabilities.


## Screen-by-screen implementation specifications
- [HF.01 — Now](screen-specs/HF-01-NOW.md)
- [HF.02 — Feed](screen-specs/HF-02-FEED.md)

Additional HF screen specifications will be added here as each group is reviewed.
