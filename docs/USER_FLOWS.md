# User Flows and Navigation Contract

## Primary tabs
Now, Feed, Library and Search are the four bottom tabs. Settings opens from the upper-right profile/person control.

## Language defaults
- App interface language follows the supported iOS system language on first launch (English or Simplified Chinese); unsupported system languages fall back to English. A Settings override persists until reset to System Default.
- In the China Mainland market profile, the default official Editorial source is Simplified Chinese when available. If the user selects Japanese or another official source, display that source unchanged.
- The China Mainland default Translation Language is Simplified Chinese (zh-Hans). Changing the official source never triggers translation; the user must tap Translate. Translation Language is independently changeable in Settings.
- Translation providers route by market: Seed for China Mainland; Gemini or OpenAI GPT for international markets. Keep providers behind a service abstraction; validate content rights and data handling before sending editorial text to a provider.

## Now
- Cold launch with confirmed active Apple Music playback -> Now.
- No active playback, paused, unavailable playback or authorization denied -> Feed on cold launch.
- In Now's no-playback state, Start Listening requests/uses MusicKit and only moves to Active Playback after playback succeeds. In the No Editorial state, Explore Editorials routes to Feed.
- Track changes update the current item without forcing a tab change after the user navigates elsewhere.

## Search
Search home -> query/input state -> results -> song/album/playlist/artist detail. A song can route to its associated album. Search -> Album Detail is Search-context navigation: Search remains selected and Back returns to Search. Genre cards open Genre Detail; the genre back button returns to Search.

## Editorial Reader
A shared reader can be reached from Now, Feed, Library, Search/detail and Share Extension. The source-version selector chooses official content; Translate renders a translated view to the configured Translation Language; Show Original returns to the exact selected official source. Save is attached to the canonical album/playlist item, not the selected language or storefront.

## Library
Library displays one saved item per canonical album/playlist. Opening it makes all verified official versions accessible. Removing a saved item removes the item, not one regional variant.

## Settings
Settings -> App Language selection -> Back to Settings. Settings -> Translation Language selection -> Back to Settings. Do not introduce Preferred Reading Language or Default Editorial Region screens. Apple Music authorization/status is displayed in Settings; Connection Status and Playback Eligibility are read-only rows, with an Authorize Apple Music action and no misleading row chevrons.

## Share Extension
Apple Music share sheet -> Editorial Explorer preview -> choose official version (language above region) -> optionally Translate -> Read Now (open main app reader) or Save Editorial -> Saved Confirmation. Save confirms the item, not a specific regional/language edition. No Editorial and Error/Retry are separate states.

## Music Recognition (P1)
Now upper-right recognition entry -> HF.09.1 Ready -> tap to identify -> HF.09.2 Listening -> HF.09.3 Result (or HF.09.4 No Match). Result -> View Album Notes -> HF.09.5 Recognition-origin Album Detail. On HF.09.5, all four bottom tabs are inactive. Its back control returns to HF.09.1 Ready. It must not go to Search or the Search-origin HF.06.1 screen.

## Prototype vs production
Figma links demonstrate screen transitions only. Actual playback, current-track detection, recognition, authorization, subscription checks, translation, content rights and Share Extension behavior require native implementation and device tests.
