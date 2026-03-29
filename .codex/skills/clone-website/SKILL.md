---
name: clone-website
description: Use when the user wants to clone, reverse-engineer, faithfully recreate, or rebuild a public website or landing page in the current folder. Prefer explicit invocation for full-page cloning work. This skill can start from an existing app, a partial project, or an empty folder. It prefers browser automation when available, falls back to manual DevTools when it is not, and can split research, assets, page implementation, and verification across sub-agents when delegation is explicitly allowed.
argument-hint: "<url>"
user-invocable: true
---

# Clone Website

Use this skill when the goal is to turn a live website into a faithful build in the current folder.

Keep the workflow staged:

1. Lock the brief and shared rules.
2. Capture the real site carefully.
3. Build small, readable pieces.
4. Use sub-agents only after the shared shell is clear.
5. Compare the result against the source before you stop.

One coordinating agent should always keep ownership of the brief, shared rules, and final merge.

## Scope Defaults

The target is whatever page `$ARGUMENTS` resolves to. Clone exactly what is visible at that URL unless the user asks for more pages.

Unless the user says otherwise, assume:

- Fidelity target: visually faithful, including spacing, typography, imagery, and obvious interactions
- In scope: public content, public assets, responsive layout, and important UI behavior
- Out of scope: hidden backend behavior, authentication flows, analytics, and production integrations

If the user provides stronger requirements, follow those instead.

## Pick The Starting State

Look at the current folder before doing anything else.

### State A: existing app

If the folder already has a usable app scaffold, keep it.

### State B: partial project

If the folder has some project files but is missing clone-workflow files, add only what is missing.

### State C: empty folder

If the folder is empty or close to empty, bootstrap a fresh project first.

Use the stack already present in the repo when possible. Do not replace an existing working stack unless the user asked for that.

## Before You Start

1. Read `AGENTS.md`, `TARGET.md`, and any existing notes in `docs/research/` when they exist.
2. Confirm the target URL from `$ARGUMENTS`.
3. If the URL is missing, stop and ask for it.
4. Create these folders if they do not exist:
   - `docs/research/`
   - `docs/research/components/`
   - `docs/design-references/`
   - `public/images/`
   - `public/videos/`
   - `public/seo/`
5. Check whether the current project builds.
6. If dependencies are missing, install them before large edits when possible.
7. Decide whether delegation is explicitly allowed and useful for the site size.
8. Pick the inspection path:
   - Preferred: browser automation or browser MCP tools
   - Fallback: manual browser DevTools, screenshots, and careful note-taking

Do not block the entire task just because the preferred browser path is unavailable. Use the best path available and write cleaner notes when automation is limited.

## Staged Workflow

### 1. Set The Brief

1. Read `TARGET.md` if it exists.
2. If `$ARGUMENTS` gives the real URL and `TARGET.md` is still a placeholder, update it.
3. Keep the requested scope narrow.
4. Default to the home page if the user did not list more pages.
5. Write down the requested pages and any stated exclusions before building.

### 2. Capture The Shared Rules First

Start with a site-wide pass before you break work apart.

Create or update shared notes such as:

- `docs/research/DESIGN_TOKENS.md`
- `docs/research/COMPONENT_INVENTORY.md`
- `docs/research/LAYOUT_ARCHITECTURE.md`
- `docs/research/INTERACTION_PATTERNS.md`
- `docs/research/TECH_STACK_ANALYSIS.md`

Save screenshots in `docs/design-references/`.

At minimum, capture:

- Desktop layout
- Tablet or intermediate layout when relevant
- Mobile layout
- Header and navigation behavior
- Important hover states
- Menus, tabs, accordions, or carousels
- Scroll-based changes and obvious animation timing

Do not send page builders off to work until typography, spacing, color, shared navigation, and asset naming rules are written down.

### 3. Write Specs Before Building

Before building a section or page, write its notes in `docs/research/components/`.

Keep every spec short, specific, and easy to scan. A useful spec covers:

- What the section or page is
- Exact text content
- Exact assets
- Important spacing and sizing
- Responsive behavior
- States and interactions
- What needs special care during implementation

If a builder would still have to guess, the spec is not done.

### 4. Build The Foundation

Build from the outside in:

1. Global styles, fonts, colors, and metadata
2. Shared primitives and icons
3. Reusable section components
4. Page assembly
5. Interaction polish

Keep the code readable:

- Prefer small components
- Prefer simple data structures
- Prefer obvious names
- Avoid clever abstractions
- Leave short comments only where they reduce confusion

### 5. Parallelize Only After The Shell Is Stable

Use this only when sub-agents are explicitly allowed in the current conversation and the site is large enough to justify it.

The coordinating agent owns:

- The target URL and page scope
- `TARGET.md`
- Shared style and naming rules
- Shared layout direction
- Final integration
- Final comparison against the source

After the brief is locked, split only independent work:

- Research agent:
  - Capture site-wide tokens, breakpoints, navigation behavior, and interaction patterns
  - Write shared notes first so builders do not guess
- Asset agent:
  - Download and organize images, videos, icons, fonts, PDFs, and metadata
  - Keep naming and folder placement consistent
- Page agent:
  - Own one page or one page group
  - Write the page spec and build that page only
- Interaction agent:
  - Use only when menus, tabs, hover systems, or mobile navigation are important and shared
- Verification agent:
  - Use after the app builds
  - Compare assigned pages or breakpoints and report mismatches

Do not split work until the shared shell direction is clear.

Do not let multiple agents edit these files at the same time:

- Global styles
- Shared layout files
- Header and footer
- Shared icons and primitives
- Shared data files

Good ownership examples:

- Agent A: site-wide research notes only
- Agent B: asset download and file organization only
- Agent C: home page spec and implementation
- Agent D: secondary pages spec and implementation
- Agent E: project detail pages, split by route group if needed

Bad ownership examples:

- Two agents both editing global styles
- Two agents both renaming downloaded assets
- Page agents starting before shared typography and spacing rules are written down

### 6. Verify As You Go

Do not wait until the end to check the work.

After meaningful progress:

- Run `npm run lint`
- Run `npm run build`
- If TypeScript checks are available, run `npx tsc --noEmit`

If dependencies are not installed yet, say that clearly and verify whatever you can with file inspection and visual comparison.

### 7. Compare Against The Original

Before reporting success:

- Compare the clone against the original at desktop and mobile sizes
- Test important interactions
- Check spacing, typography, color, and image usage
- Fix obvious mismatches

Do not stop at "close enough" if the request is for a faithful clone.

## Working Rules

- Prefer real content over placeholder content.
- Prefer real assets over remade placeholders.
- Prefer exact values over guessed utility classes when the target clearly differs.
- Keep research notes readable by a human.
- Keep changes easy to review.
- When using sub-agents, give each one a narrow scope.
- When using sub-agents, keep write ownership disjoint.
- Merge shared rules before parallel page implementation, not after.
- If browser automation is unavailable, continue with manual inspection instead of blocking.

## Early Stops

Stop and ask the user only when one of these is true:

- The target URL is still unknown
- The page needs authentication the user has not provided
- The site is blocked by anti-bot measures and manual inspection cannot continue
- The requested scope changed in a way that invalidates the existing work

Everything else should be handled without pausing.
