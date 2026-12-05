# Editorial Explorer

A native iOS Apple Music editorial companion app.

## Current product and design references
- **Current English PRD:** [docs/PRODUCT_REQUIREMENTS.md](docs/PRODUCT_REQUIREMENTS.md) — v1.14 engineering sync
- **Developer handoff:** [docs/DEVELOPMENT_HANDOFF.md](docs/DEVELOPMENT_HANDOFF.md)
- **Current product spec index:** [docs/PRODUCT_SPEC.md](docs/PRODUCT_SPEC.md)
- **Figma source design:** https://www.figma.com/design/HSuLU7wJkQs9ehJbeuj88Z/Music-Editorial-App-%E2%80%94-UI-UX-v1.0
- **Interactive Prototype copy:** https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1
- **Notion PRD source:** https://app.notion.com/p/Editorial-Explorer-Product-Requirements-Document-42ca1cfb821c8035ac0ef2efbc5aecf8

## Current implementation status
The repository is currently a **Phase 0 technical validation project**, not a complete production app.

The inspected codebase contains:
- A Swift 6 package and EditorialCatalog.
- Song ID to album ID resolution.
- Regional album equivalence lookup for US and mainland China test cases.
- Requested storefront localization selection and editorial field coverage reporting.
- A command-line probe and a minimal SwiftUI iPhone diagnostic target.
- Offline fixture tests for catalog matching, invalid input, missing data and reopening a saved regional reference.

Still pending or not verified:
- Signed physical-iPhone build and MusicKit authorization/device verification.
- Broad real-catalog coverage and actual source-language validation.
- Complete Now, Feed, Search, Library, Reader and Settings UI.
- Production Translation, Share Extension, P1 Music Recognition and full app navigation.
- Rights/terms review for editorial display, translation, excerpting, caching/offline storage, artwork and previews.

The current PRD and handoff docs supersede conflicting older product requirements. The original v1.6 PRD has been preserved at docs/LEGACY_PRD_v1.6.md for historical reference. Preserve Phase 0 technical findings; reconcile old technical notes through review rather than deleting evidence.

## Run the catalog probe
Requires a compatible Swift 6 toolchain.

    swift build --product editorial-probe
    .build/debug/editorial-probe --help
    swift test

For live Apple Music API requests, set APPLE_MUSIC_DEVELOPER_TOKEN in the shell as described in Apple's developer token documentation. Never commit developer tokens, signing keys or other secrets.

## Release scope
P0 covers the core editorial reading and discovery experience. Music Recognition / ShazamKit is P1. Continuous Listening and automatic playback while browsing are out of scope. See MVP_SCOPE.md.
