# Figma Design Reference

## Links
- **Figma source design:** https://www.figma.com/design/HSuLU7wJkQs9ehJbeuj88Z/Music-Editorial-App-%E2%80%94-UI-UX-v1.0
- **Interactive Prototype copy (current):** https://www.figma.com/proto/u88LxWq3XoMzfPB03ypr05/Music-Editorial-App-%E2%80%94-UI-UX-v1.0--Copy-?node-id=149-9923&p=f&viewport=-23%2C-11523%2C0.3&t=8LJDZHDjqVwgEz80-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=149%3A9923&page-id=0%3A1&show-proto-sidebar=1
- **Notion PRD:** https://app.notion.com/p/Editorial-Explorer-Product-Requirements-Document-42ca1cfb821c8035ac0ef2efbc5aecf8

The interactive prototype is in the Copy file, not necessarily the original design file. Use the Prototype Copy link for flow review and click-through QA.

## High Fidelity groups
- HF.01 — Now
- HF.02 — Feed
- HF.03 — Editorial Reader
- HF.04 — Library
- HF.05 — Search
- HF.06 — Music Detail
- HF.07 — Settings
- HF.08 — Share Extension
- HF.09 — Music Recognition (P1)

The Recognition flow includes a separate HF.09.5 Album Detail destination for Light and Dark. Do not reuse the Search-origin HF.06.1 destination: the recognition-origin detail has no active bottom tab and its back control returns to HF.09.1 Ready.

## Engineering guidance
Use the Figma prototype for navigation behavior and the design file for pixel-level appearance. Build shared SwiftUI components rather than one-off views for every frame. Preserve Light/Dark, typography, spacing, control states and accessibility. The prototype is an interaction reference, not evidence that MusicKit, translation, Share Extension or recognition APIs are implemented.
