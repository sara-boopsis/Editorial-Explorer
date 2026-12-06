# Editorial Explorer — Current Product Spec

**Current PRD:** [Product Requirements v1.15](PRODUCT_REQUIREMENTS.md)  
**Source Notion PRD:** https://app.notion.com/p/Editorial-Explorer-Product-Requirements-Document-42ca1cfb821c8035ac0ef2efbc5aecf8  
**Figma source design:** https://www.figma.com/design/HSuLU7wJkQs9ehJbeuj88Z/Music-Editorial-App-%E2%80%94-UI-UX-v1.0  
**Interactive Figma Prototype copy:** https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1

## Product at a glance
A native iOS Apple Music companion for discovering and reading official album and playlist editorial, selecting verified official versions and requesting clearly labelled translations.

## Approved experience rules
- Four bottom tabs: Now, Feed, Library, Search. Settings opens from the upper-right profile/person control.
- App Language defaults to supported iOS system language, with a persistent Settings override. Official Editorial source language and Translation Language are separate from App Language.
- China Mainland defaults to Simplified Chinese official Editorial when available and Simplified Chinese as the translation target. Switching to Japanese or another official source does not auto-translate; the user must tap Translate. Translation target can be changed in Settings.
- Translation routing: Seed for China Mainland, Gemini or OpenAI GPT for international markets, behind a provider abstraction and subject to rights/privacy review. Original Music Titles is a separate preference.
- No Preferred Reading Language and no global Default Editorial Region setting.
- Editorial selector is language-first, region/storefront second.
- Saving an album or playlist saves the item as a whole, not one language/storefront version.
- Share Extension preview has a separate Translate action; Save Editorial saves the full item.
- Apple Music Connection Status and Playback Eligibility are read-only status rows; Authorize Apple Music is the action. No dedicated access detail page.
- Search-origin Album Detail keeps Search selected and returns to Search.
- Recognition-origin Album Detail is a separate route with all bottom tabs inactive; Back returns to HF.09.1 Ready.

See [User Flows](USER_FLOWS.md), [Data Model](DATA_MODEL.md), [MVP Scope](MVP_SCOPE.md), and [Development Handoff](DEVELOPMENT_HANDOFF.md).
