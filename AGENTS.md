# Agent Guide

## Project
Astro website for DEORI BOUTIQUE, a quiet-luxury Assam textile boutique. The first screen should feel like a tea-estate editorial storefront, not a generic ecommerce catalog.

## Commands
- `npm run dev` starts the local Astro server.
- `npm run build` verifies the production build.
- `npm run check` runs Astro type/content checks.

## Design Context
Use the design direction in `.impeccable.md`: Assam heritage, tea-estate luxury, soft ivory, warm stone, charcoal ink, taupe hairlines, and tiny coral/indigo/gold textile accents.
Keep visible copy English-only for now. Keep the circular floral buti pattern subtle but continuous across the page.

## Editing Notes
- Central boutique content, lookbooks, and motif notes live in `src/data/boutique.ts`.
- Global visual tokens and responsive behavior live in `src/styles/global.css`.
- Keep the layout image-led and chapter-based. Product/story cards are fine; avoid wrapping full page sections in decorative cards.
- Prefer precise boutique copy over explanatory website text.
- When adding buttons with icons, use `lucide-astro` components.
