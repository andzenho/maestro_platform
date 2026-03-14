# CLAUDE.md — Project Instructions

## UI / Web Design Workflow

When asked to build **any webpage, UI component, landing page, or visual interface**, follow this process:

### Step 1 — Define Design Direction (always ask first)
Before writing any code, ask the user which aesthetic direction fits the project:

| Direction | Character |
|---|---|
| **Brutalist** | Raw, stark, intentional ugliness, bold type, harsh contrast |
| **Maximalist** | Dense, layered, rich, pattern-heavy, sensory overload |
| **Retro-futuristic** | Sci-fi nostalgia, CRT effects, terminal aesthetics, neon on dark |
| **Luxury** | Restraint, whitespace, serif type, gold/cream/matte, editorial |
| **Editorial** | Magazine-inspired, strong grid, mixed type scales, photo-driven |
| **Playful** | Organic shapes, bright palettes, quirky motion, humanist type |

Also clarify:
- **Purpose** — what is this page/component for?
- **Audience** — who will use/see it?
- **Tone** — serious, ironic, warm, authoritative, etc.

### Step 2 — Architecture (for full-stack features)
For features beyond pure UI (data, APIs, state, routing), define:
- Component/module structure
- Data flow and state management approach
- API contracts if applicable
- File/folder layout before writing code

### Anti-patterns — Never do these
- No system fonts (`system-ui`, `Arial`, `sans-serif` as defaults) — always pick a specific, intentional typeface
- No purple gradients (the default "AI aesthetic")
- No cookie-cutter component libraries used as-is (shadcn, MUI, etc.) without significant customization
- No generic hero sections with centered h1 + subtitle + CTA button layout unless it genuinely fits
- No generic card grids unless the content calls for it
- No blue primary buttons by default

### Code Standards for UI
- CSS: use custom properties (variables) for all design tokens (colors, spacing, type scale)
- Prefer CSS Grid and Flexbox; avoid frameworks unless requested
- Animations: purposeful only — no entrance animations for their own sake
- Responsive: mobile-first, but consider the primary use context first
- Accessibility: semantic HTML, proper contrast ratios, focus states always

### Workflow Summary
```
User asks for UI/component
       ↓
Ask: aesthetic direction + purpose + audience + tone
       ↓
Define design tokens and layout approach
       ↓
Build with intentional, specific choices
       ↓
Explain the "why" behind key design decisions
```
