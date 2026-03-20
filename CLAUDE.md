# Website Design Recreation

## How to Provide the Reference

Before starting, provide the following:

1. **Reference image** — Upload a screenshot or export of the site you want to use as a visual base.
2. **New content or data** — Any text, brand names, colors, or section changes you want applied.
3. **Scope** — Clarify if this is a single page or multi-page site, and which pages to build first.
4. **Font preferences** *(optional)* — If you have a specific font in mind, name it. Otherwise, the closest visual match to the reference will be used via Google Fonts.
5. **Mobile First** — Always design mobile first, then scale up to desktop.

---

## Workflow

1. **Analyze** the reference image. Identify:
   - Layout structure (grid, flex, full-width sections, etc.)
   - Color palette (exact or approximate hex values)
   - Typography (font sizes, weights, hierarchy)
   - Spacing and padding patterns
   - UI components (cards, navbars, CTAs, footers, etc.)

2. **Generate** `index.html` using Tailwind CSS via CDN. All styles inline — no external files unless requested. Use placeholder images from `https://placehold.co/` when source images aren't provided.

3. **Apply changes** requested by the user (new content, added sections, swapped data, etc.) while preserving the reference's layout structure, spacing ratios, and color palette.

4. **Present the result** and ask for feedback (see Feedback Loop below).

5. **Iterate** based on feedback until the user is satisfied.

---

## Feedback Loop

After each build or revision, always ask the user:

> "Here's the current version — does this match what you had in mind?  
> Specifically: Does the layout feel right? Any spacing, color, or font issues? 
> Are there sections you'd like added, removed, or changed?"

Do **not** assume the output is final after one pass. Always wait for explicit approval before considering a page done.

---

## Multi-Page Strategy

- Build and review pages **one at a time**, starting with `index.html`.
- Shared elements (navbar, footer) should be consistent across pages — copy them verbatim into each new page file.
- Name files clearly: `index.html`, `about.html`, `contact.html`, etc.
- Do not start a new page until the previous one is approved.

---

## Design Rules

- **Adapt, don't improve.** Preserve the reference's layout, spacing, and visual structure exactly. Do not redesign or "enhance" unless the user asks.
- **Changes are additive.** Only modify content, sections, or data the user explicitly requests. Everything else stays true to the reference.
- **Be precise in feedback requests.** When describing issues, be specific — e.g., *"heading is 32px but reference shows ~24px"* or *"gap between cards should be 24px, currently 16px"*.
- **Use verbatim class tokens** if the user provides CSS classes or design tokens.
- Inline Tailwind classes are fine — don't over-abstract.

---

## Technical Defaults

- **CSS framework:** Tailwind CSS via CDN
  ```html
  <script src="https://cdn.tailwindcss.com"></script>
  ```
- **Placeholder images:** `https://placehold.co/` (e.g., `https://placehold.co/600x400`)
- **Fonts:** Google Fonts — match the reference visually, or use the user's specified font
- **Responsive:** Mobile-first by default
- **Structure:** Single-file pages unless the user requests otherwise