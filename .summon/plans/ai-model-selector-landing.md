---
status: pending
title: AI Model Selector Landing Page
---

## Overview
Build a dark-themed landing page that showcases an AI model selector UI. It features a chat-like interface with a dropdown model picker, model tier badges, and a bottom toolbar.

---

## Steps

### 1. Set up global styles
- File: `/app/src/styles/global.css`
- Ensure the file starts with `@import "tailwindcss";`
- Define any custom CSS variables needed for the dark charcoal background (`#1c1c1e` / `#2a2a2d` range), orange accent (`#e07535`), purple accent for Advanced badges, and teal for Fastest badge.

### 2. Create shared TypeScript types
- File: `/app/src/types/models.ts`
- Define a `ModelTier` type: `"Advanced" | "Balanced" | "Fastest"`
- Define a `Model` interface with fields: `id`, `name`, `provider`, `tier`

### 3. Create a `TierBadge` component
- File: `/app/src/components/TierBadge.tsx`
- Accepts a `tier: ModelTier` prop
- Renders a pill-shaped badge with:
  - **Advanced**: dark purple/indigo background, white star icon (`★`) + "Advanced" text
  - **Balanced**: white/light background with teal-ish scale icon (`⚖`) + "Balanced" text in teal/green
  - **Fastest**: dark teal background, lightning bolt icon (`⚡`) + "Fastest" text in cyan

### 4. Create a `ModelRow` component
- File: `/app/src/components/ModelRow.tsx`
- Accepts props: `model: Model`, `isSelected: boolean`, `onSelect: () => void`
- When `isSelected` is true:
  - Full row gets a solid orange background (`#e07535`)
  - Shows a white checkmark (`✓`) on the left
  - Model name and provider text are white
- When not selected:
  - Transparent background, hover darkens slightly
  - No checkmark icon (space reserved for alignment)
  - Model name is white/light, provider name is gray
- Renders the `TierBadge` on the right

### 5. Create a `ModelDropdown` component
- File: `/app/src/components/ModelDropdown.tsx`
- Accepts props: `models: Model[]`, `selectedId: string`, `onSelect: (id: string) => void`
- Renders a dark rounded panel (background ~`#2c2c2e`) with a subtle border
- Lists all `ModelRow` items vertically with light horizontal dividers between rows
- Has a slight drop shadow and rounded corners

### 6. Create a `BottomToolbar` component
- File: `/app/src/components/BottomToolbar.tsx`
- Accepts props: `selectedModel: Model`
- Renders a dark bar at the bottom of the chat area containing:
  - Left side: model name in white, provider in gray, then the `TierBadge` for the current model, then a small chevron-down (`›`) dropdown indicator
  - Right side: three icon buttons — an image/photo icon, a database/cylinder icon, and an orange circular upload/arrow-up button
- All icons use simple SVG or Unicode symbols styled appropriately

### 7. Create a `TextBubble` component
- File: `/app/src/components/TextBubble.tsx`
- Renders a dark rounded card containing the paragraph of descriptive text visible at the top of the screenshot:
  > "If you need assistance at any stage, you can summon a real developer directly from the Builder. Developers can help with requirements clarification, technical guidance, troubleshooting, implementation challenges, and project-specific questions."
- Background slightly lighter than the page background, rounded corners, padding

### 8. Create the main `HomePage` page
- File: `/app/src/pages/HomePage.tsx`
- Manages state: `selectedModelId` (default `"claude-sonnet-4-6"`) and `isDropdownOpen` (default `true` so dropdown is visible on load)
- Defines the static list of 5 models matching the screenshot:
  1. GPT 5.5 Pro — OpenAI — Advanced
  2. Opus 4.6 — Anthropic — Advanced
  3. Opus 4.7 — Anthropic — Advanced
  4. Claude Sonnet 4.6 — Anthropic — Balanced (default selected)
  5. Gemini 3 Flash — Google Gemini — Fastest
- Layout: dark full-screen page, centered column (~640px wide max)
- Stacks: `TextBubble` at top, then `ModelDropdown` overlapping below it (mimics the floating dropdown appearance), then `BottomToolbar` pinned at the bottom of the chat area
- Clicking the `BottomToolbar` model area toggles `isDropdownOpen`
- Selecting a model in the dropdown updates `selectedModelId` and closes the dropdown

### 9. Wire up routing in `App.tsx`
- File: `/app/src/App.tsx`
- Import and render `HomePage` directly (no router needed for a single-page landing)

### 10. Verify `main.tsx` imports global styles
- File: `/app/src/main.tsx`
- Confirm `import "@/styles/global.css"` is present
- Confirm `ReactDOM.createRoot` renders `<App />`
