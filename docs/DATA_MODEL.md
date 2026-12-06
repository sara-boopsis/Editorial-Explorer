# Proposed Data Model and Identity Rules

This is a product-facing proposal, not a claim that these models already exist in Swift.

## Entities
- **MusicItem:** canonical app identity; resource kind (album or playlist), title, artist/curator, artwork reference, optional release date/genre and catalog links.
- **CatalogEdition:** storefront, Apple catalog ID, source item reference, optional UPC or other equivalence evidence, requested API localization and availability.
- **EditorialVersion:** associated catalog edition, source language (verified or unknown), notes coverage (standard, short-only, absent), content source and fetch metadata. Store body only where rights permit.
- **TranslationView:** derived text tied to one exact EditorialVersion and target language; label as translation, not Apple official copy. Invalidate when source version changes.
- **SavedItem:** one local unique record per canonical album/playlist, save timestamp and optional last-read reference. This is the Library identity; it is not one record per regional version.
- **UserPreferences:** app interface language mode (system default or explicit override), optional app-language override, translation target language, Original Music Titles preference and accessibility/display preferences approved for v1.
- **MarketProfile:** internal market-default/routing context (e.g. China Mainland vs international), derived from an explicitly approved product signal. This is not a user-facing Default Editorial Region preference.

## Language and provider preferences
- App interface language defaults to the supported iOS system language on first launch. A user-selected Settings override persists until reset to System Default.
- Official Editorial source language, App Language and Translation Language are three separate values.
- China Mainland market default: prefer Simplified Chinese official Editorial when available; default Translation Language to Simplified Chinese (zh-Hans).
- Switching the official source version (e.g. to Japanese) does not start translation or change Translation Language. Translation requires an explicit Translate action.
- Translation target can be changed in Settings; changing it does not mutate the original source version.
- Provider routing is market-based and hidden behind TranslationService/TranslationProvider: Seed for China Mainland; Gemini or OpenAI GPT for international deployment. Exact model IDs and fallback rules are configurable engineering decisions.

## Identity rules
1. Album IDs may differ by storefront. Resolve equivalence conservatively; title alone is insufficient for ambiguous deluxe, clean, remastered or reissued editions.
2. Keep storefront/region separate from language. Record requested API locale separately from verified prose language.
3. Deduplicate identical editorial text across regions where reliable comparison is available; retain genuinely distinct regional editorial as distinct official sources.
4. Saving an album/playlist creates one SavedItem. Do not create a new saved row when the user changes language or region.
5. Store stable catalog references by default. Do not persist full Apple editorial bodies, artwork copies or translations without a documented permitted basis.

## Service boundaries
- MusicKitService: authorization, subscription, catalog and playback eligibility.
- EditorialService: regional edition discovery, equivalence and official note fetch.
- TranslationService / TranslationProvider: explicit user-triggered translation, supported language pairs, request/cancel, source/target tracking, market-based provider routing (Seed domestically; Gemini or GPT internationally), privacy and rights checks.
- LibraryService: canonical save/remove and retrieval.
- ShareImportService: validated Apple Music URL parsing and App Group handoff.
- RecognitionService (P1): ShazamKit recognition and result mapping.

## Phase 0 mapping
The current AlbumReference (storefront + album ID + localization) is useful for regional lookup/reopen experiments. It is not the production Library bookmark identity.
