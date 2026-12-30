# Frontend Anti-Patterns

Patterns specific to frontend frameworks, CSS, performance, HTML semantics, and UX that AI generates incorrectly. The accessibility entries rest on WCAG itself, not on a failure rate. For missing cleanup there is a count: a 2026 scan of 500 public frontend repositories, whoever wrote them, found at least one case in 86% ([StackInsight](https://stackinsight.dev/blog/memory-leak-empirical-study/)).

How to apply this file: these are defects rather than tells, so one instance counts, and the bug-class entries (a leak, a class that never reaches the stylesheet, a hydration mismatch) come before anything cosmetic. Check which framework and browser versions the project actually runs before flagging a modern-CSS or React idiom as missing; a project on an older browser floor is not wrong for staying off `@container`.

## React Anti-Patterns

### useEffect Addiction

The single most common AI-React mistake. AI reaches for useEffect to sync derived state, transform data, or respond to prop changes.

```jsx
// BAD (useEffect for derived state)
const [fullName, setFullName] = useState('')
useEffect(() => {
  setFullName(`${firstName} ${lastName}`)
}, [firstName, lastName])

// GOOD (compute during render)
const fullName = `${firstName} ${lastName}`
```

```jsx
// BAD (useEffect for data filtering)
const [filtered, setFiltered] = useState([])
useEffect(() => {
  setFiltered(items.filter(i => i.active))
}, [items])

// GOOD (useMemo or inline)
const filtered = useMemo(() => items.filter(i => i.active), [items])
```

Also: fetch-in-useEffect without AbortController cleanup, missing error/loading states, and race conditions when dependencies change rapidly. Use React Query/TanStack Query or SWR for data fetching.

### Wrong Dependency Arrays

AI gets dependency arrays wrong frequently. Missing deps cause stale closures; over-specified deps (objects/arrays recreated each render) cause infinite loops. Empty arrays used when the effect depends on changing values.

```jsx
// BAD (stale closure)
const handleClick = () => {
  setTimeout(() => setCount(count + 1), 1000) // captures stale count
}

// GOOD (functional updater)
const handleClick = () => {
  setTimeout(() => setCount(prev => prev + 1), 1000)
}
```

### Missing useEffect Cleanup

Of the missing cleanups in the 500-repository scan above, 44% were timers, 19% event listeners and 14% subscriptions.

```jsx
// BAD (memory leak)
useEffect(() => {
  window.addEventListener('resize', handleResize)
}, [])

// GOOD
useEffect(() => {
  window.addEventListener('resize', handleResize)
  return () => window.removeEventListener('resize', handleResize)
}, [])
```

### Monolithic Components

AI generates 300-500 line components that handle fetching, state, business logic, and rendering in one function. Split by concern: data-fetching hooks, presentational components, container components.

### Next.js "use client" Overuse

AI adds "use client" to components that do not need it, which defeats React Server Components. Server components can fetch data directly, stream HTML, and reduce client bundle size. Only add "use client" when the component uses useState, useEffect, event handlers, or browser APIs.

AI also mixes Pages Router patterns (getServerSideProps, useRouter from next/router) with App Router patterns (app/ directory, useRouter from next/navigation). Pick one and stay consistent.

### State Management Confusion

Each kind of state has a home, and the tell is mixing them: server data cached in `useState` and refetched by hand in `useEffect`, a UI toggle routed through the global store, form state scattered across a dozen `useState` calls. Server data belongs in a cache with invalidation (React Query or SWR are the usual choices), a toggle belongs in the component that owns it, and a form belongs in one form-state object (a form library or server actions). The specific libraries are examples: the project's existing choice wins over any of them, and the finding is a new kind of state wired a third way in a codebase that already has two.

### Hydration Mismatches

AI generates code that renders differently on server vs client: Date/time formatting, Math.random(), typeof window checks, browser-specific APIs. The "fix" of `suppressHydrationWarning` silences the warning without fixing the bug. It is correct on a single value that is meant to differ between server and client (a rendered "last updated" timestamp) and wrong as a blanket over a component whose markup differs.

## CSS Anti-Patterns

For magic numbers, !important, excessive nesting, duplicate styles, and over-engineered layouts, see `design-patterns.md`.

### Z-Index Stacking Context Blindness

AI treats z-index as "higher number = on top" and escalates to z-index: 9999. It ignores that `transform`, `opacity < 1`, `filter`, `will-change`, and `isolation: isolate` create new stacking contexts. A child's z-index cannot escape its parent's stacking context regardless of value.

Use a z-index scale with CSS custom properties: `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.

`z-index-escalation` matches the escalated value in CSS (`z-index: 9999`), in a Tailwind class (`z-[9999]`), and in a JS or JSX style object (`zIndex: 9999`), since the same defect arrives through all three. **Remediation is the scale above, not a smaller magic number.** Where the element genuinely will not stack, the cause is usually an ancestor's stacking context rather than the value, and raising the number cannot fix that; move the element in the tree, or remove the `transform` / `filter` / `opacity` on the ancestor that created the context.

### Sticky/Fixed Positioning Bugs

- `position: sticky` without at least one inset property (`top`, `bottom`, `left`, `right`) does nothing
- `position: sticky` fails silently inside any ancestor with `overflow: hidden`, `scroll`, or `auto`
- `position: fixed` breaks when an ancestor has `transform` (creates a new containing block)

### Tailwind Dynamic Class Construction

```jsx
// BROKEN (Tailwind can't detect at build time)
<div className={`bg-${color}-500`}>

// GOOD (use complete class strings)
const colorClasses = { red: 'bg-red-500', blue: 'bg-blue-500' }
<div className={colorClasses[color]}>
```

`tailwind-dynamic-class` matches the interpolated form, **Hard defect**, medium severity: Tailwind scans source text for complete class names at build time, so `bg-${color}-500` produces a class that never enters the stylesheet and an element that silently renders unstyled. It is a defect rather than a smell because the failure is total and invisible in review. **Remediation:** map to complete class strings, as above. `` className={`${base} rounded`} `` interpolates a variable that already holds complete classes and does not match.

Also: @apply abuse (increases bundle, loses co-location; removed entirely in Tailwind v4), arbitrary values `[347px]` bypassing the design system, conflicting classes without tailwind-merge.

### Missing Modern CSS

AI defaults to older approaches when modern CSS handles the job natively:

- **Container queries**: AI uses viewport media queries for component-level responsive behavior. Use `@container` when layout depends on the container's size, not the viewport.
- **`:has()` selector**: AI reaches for JavaScript to style parents based on children. `:has()` handles this in CSS (e.g., `form:has(:invalid) { border-color: red }`).
- **`@layer`**: AI fights specificity with `!important` or deeply nested selectors. Cascade layers (`@layer base, components, utilities`) give explicit control over ordering.
- **Subgrid**: AI duplicates track definitions in nested grids. `grid-template-columns: subgrid` inherits the parent's tracks.

When not to: each of these has a browser floor, and a project whose stated floor predates the feature is not wrong for staying on the older approach; check `browserslist` or the support policy before writing the finding. Container queries earn their place where a component is placed at more than one width; a component that lives in one place responds to the viewport as well as it ever did.

### Animation Performance

Prefer animating `transform` and `opacity` (GPU-composited, cheapest). Properties like `filter` and `clip-path` are also compositor-friendly in modern browsers. Avoid animating layout-triggering properties (`width`, `height`, `top`, `left`, `margin`, `padding`) on every frame. For simple state changes, `background-color` and `color` (paint-only, no layout) are acceptable.

```css
/* BAD (triggers layout every frame) */
@keyframes slideIn { from { left: -100%; } to { left: 0; } }

/* GOOD (compositor only) */
@keyframes slideIn { from { transform: translateX(-100%); } to { transform: translateX(0); } }
```

Micro-interactions (hover, focus, toggle): under 200ms. Medium transitions (panels, dropdowns): 200-300ms. Full-screen transitions: up to 400ms. Over 500ms feels sluggish. Wrap all animations in `@media (prefers-reduced-motion: reduce)`.

### Font Loading

- No `font-display: swap`: the text stays invisible for up to 3 seconds while the font downloads
- Loading unused font weights (all 100-900 when only 400/700 are used): every extra weight is a file the reader waits for and never sees
- No `<link rel="preload" as="font" crossorigin>` for critical fonts: the font is discovered late, after the stylesheet, so the swap happens in front of the reader
- Missing fallback font metric matching (`size-adjust`, `ascent-override`): the layout shifts when the web font replaces the fallback

### Dark Mode Failures

- Hardcoded hex colors instead of CSS variables (components become invisible when theme changes)
- Pure black (#000000) backgrounds cause halation on OLED (use #0f172a to #1e293b)
- No `prefers-color-scheme` detection; toggle-only implementation
- Flash of wrong theme on page load (theme read from localStorage too late)

### Fluid Typography

```css
/* BAD (jumps between sizes) */
h1 { font-size: 24px; }
@media (min-width: 768px) { h1 { font-size: 48px; } }

/* GOOD (smooth scaling) */
h1 { font-size: clamp(1.5rem, 1rem + 2vw, 3rem); }
```

Also: no `max-width: 65ch` for readable line length, no vertical rhythm, text sizes in px instead of rem (ignores the user's browser font-size preference, an accessibility issue; borders, hairlines, and icon boxes in px are fine).

**The fix is a fluid ramp, never a fixed size.** A stepped scale is a finding about *how*
the scale is expressed; being responsive is not the defect. Replacing
`h1 { font-size: 24px }` + a breakpoint override with a single `font-size: 48px` clears the
match and leaves the page worse than it started, failing WCAG 1.4.4 Resize Text. The same
holds for the verbatim Tailwind hero run in `design-patterns.md` entry 9. This is the
general rule in `confidence-and-evidence.md`: a remediation may never reduce
responsiveness, keyboard reachability, screen-reader output, contrast, hit-target size, or
motion-preference handling.

### Physical Properties Where Logical Ones Belong

```css
/* BAD -- reads correctly only left-to-right */
.sidebar { margin-left: 1rem; padding-right: 2rem; text-align: left; }
.badge { position: absolute; left: 0; }

/* GOOD -- follows the writing direction */
.sidebar { margin-inline-start: 1rem; padding-inline-end: 2rem; text-align: start; }
.badge { position: absolute; inset-inline-start: 0; }
```

In a product that ships in Arabic, Hebrew, or Persian, or that has an i18n layer at all, every `left` and `right` is a layout that mirrors wrong under `dir="rtl"`: the sidebar sits on the wrong side, the badge overlaps the text, the alignment fights the reading direction. The logical properties cost nothing in a left-to-right product and are right in both. A project that is English-only and says so is exempt; the finding is the physical property in a codebase that already carries translations.

## Performance Anti-Patterns

### Full Library Imports

```javascript
// BAD (70-80KB)
import _ from 'lodash'

// GOOD (~2KB)
import debounce from 'lodash/debounce'
```

Also: barrel file re-exports often prevent tree shaking, especially without `sideEffects: false` in package.json (one project: 1.5MB to 200KB after removal). moment.js (~72KB minified, up to 350KB with all locales, not tree-shakeable) instead of dayjs (~2KB) or date-fns (tree-shakeable). Importing entire icon libraries.

### Missing Image Optimization

- No `width`/`height` attributes (causes CLS)
- No `loading="lazy"` for below-fold images
- Never `loading="lazy"` on above-the-fold images, especially the LCP element (delays LCP by deferring the fetch)
- No `srcset`/`sizes` for responsive images; no `<picture>` for art-directed crops at different breakpoints
- No WebP/AVIF modern formats
- No `fetchpriority="high"` on LCP image
- In Next.js: raw `<img>` instead of `<Image>` component

### No Code Splitting

AI ships everything in one bundle. Use `React.lazy()` + `Suspense` for routes, dynamic `import()` for heavy components (charts, editors, maps), and Next.js `dynamic()` with `{ ssr: false }` for client-only libraries.

### Render-Blocking Resources

- Synchronous Google Fonts in `<head>` (use `font-display: swap` + preload)
- Third-party scripts without `async`/`defer` (analytics can add 500-1500ms)
- Missing resource hints: `<link rel="preconnect">` saves 100-500ms per origin

### Inline Object/Function Creation in JSX

```jsx
// BAD (new references every render, defeats React.memo)
<Child style={{ color: 'red' }} onClick={() => handleClick(id)} />

// GOOD (hoist constants outside the component)
const style = { color: 'red' }  // defined once, outside component
function Parent({ id, onClick }) {
  const handleClick = useCallback(() => onClick(id), [id, onClick])
  return <Child style={style} onClick={handleClick} />
}
```

Use `useMemo` only for values that depend on props or state. For constant objects, hoist them outside the component body.

Only memoize when the child uses React.memo or when the computation is expensive. Don't memoize string literals or primitive props.

### Styled Components Inside Render

Defining styled-components or emotion `styled()` calls inside a React component body creates a new component type on every render. React unmounts and remounts the subtree, destroying state and DOM.

```jsx
// BAD (new component type every render)
function Card() {
  const Title = styled.h2`color: red;`
  return <Title>Hello</Title>
}

// GOOD (defined outside component)
const Title = styled.h2`color: red;`
function Card() {
  return <Title>Hello</Title>
}
```

## HTML Semantic Anti-Patterns

### Div Soup

AI generates `<div>` for everything. Use semantic elements:

| Instead of | Use |
|-----------|-----|
| `<div class="nav">` | `<nav>` |
| `<div class="header">` | `<header>` |
| `<div class="main">` | `<main>` |
| `<div class="footer">` | `<footer>` |
| `<div class="sidebar">` | `<aside>` |
| `<div class="article">` | `<article>` |
| `<div onclick>` | `<button>` |
| `<div class="modal">` | `<dialog>` |
| div-based accordion | `<details>` / `<summary>` |

Landmarks are how a screen-reader user moves around a page: `<nav>`, `<main>`, and `<aside>` show up in the rotor, and a `div` with a class name does not. A `<div onclick>` is worse than unlabelled, because it cannot be reached from the keyboard at all.

### Link vs Button

`<a>` navigates to a URL. `<button>` performs an action. AI reverses these constantly. `<a href="#" onclick="doThing()">` is wrong; use `<button type="button" onclick="doThing()">`.

### Heading Hierarchy

AI skips levels (h1 to h3), uses multiple h1s, or picks heading level by font size rather than document structure. Each page needs one h1. Headings must not skip levels. Use CSS for sizing; headings are for structure. Headings are the other navigation map: screen readers list them, so a skipped level reads as a missing section and a heading chosen for its size lands the reader in the wrong place.

### Tables

Tabular data needs `<table>`, not CSS Grid divs. Include `<th scope="col">` for column headers, `<th scope="row">` for row headers, and `<caption>` for context. For responsive tables, do not convert to `display: block` on mobile (destroys semantics); use horizontal scroll with visible affordance or card-based layout with aria-labels.

### Native Elements AI Ignores

`<time datetime>` for dates, `<dialog>` for modals (modal mode makes background inert, ESC to close, `::backdrop`; still requires returning focus to trigger on close), `<details>/<summary>` for accordions (no JS needed), `<progress>` for progress bars, `<meter>` for gauges, `<output>` for calculation results, `<abbr title>` for abbreviations, `<dl>/<dt>/<dd>` for definition lists.

## UX Anti-Patterns

### Happy Path Only

AI generates the populated, successful view. Production needs:

- **Empty states**: what shows with zero data (guide the user to their first action)
- **Error states**: what shows when the API fails (with recovery actions)
- **Loading states**: skeleton screens matching the actual layout (not just a centered spinner)
- **Edge cases**: very long strings, empty strings, extreme values, missing optional data
- **Onboarding**: first-use experience with contextual guidance

Design empty and error states first. For the full missing states checklist including responsive intermediates, see `design-patterns.md`.

### Demo-ware

AI produces interfaces that look complete but collapse under use. Buttons with empty onClick handlers. Forms that display "Success!" without sending data. Toggles that animate but don't persist state. Search bars without search logic. Pagination without page switching.

Test every interactive element for actual functionality, not just visual presence.

The empty-handler leg has a rule: `dead-control` matches `onclick=""`, `onClick={() => {}}`, and `onClick={() => null}`, plus handlers whose only body is a comment. **Hard defect**, medium severity, presence-flagged, because a visible affordance that does not act is wrong on any reading. **Remediation:** wire the handler, or remove the control until it works. A handler with a real body and a comment explaining a deliberate no-op does not match. The other legs of demo-ware (a form that posts nowhere, a toggle that does not persist) need the network or the store and stay agent territory, per the coverage matrix in `empirical-rankings.md`.

### Modal Overuse

Modals interrupt the user's context. Use them only when the user must complete a task before continuing. For content viewing, navigation, or multi-step workflows, use a page or slide-over instead. When using modals:

- Move focus into the modal on open
- Trap focus inside (Tab cycles within modal)
- Close on Escape
- Return focus to the trigger element on close
- Use `<dialog>` element (handles focus/ESC/backdrop natively)
- Prevent background scroll without CLS from scrollbar disappearance (`scrollbar-gutter: stable`)

### Search Without Debounce

AI fires API calls on every keystroke. Add 300ms debounce, AbortController for race conditions, and handle empty results with suggestions rather than a blank page.

### Forms That Lose State

AI forms lose data on browser back/forward, page refresh, and login redirects. Persist form state to sessionStorage for multi-step flows. Preserve user input on validation failure.

### Infinite Scroll Without an Exit

A list that loads more on every scroll has no end, so the footer, the pagination the search engine indexes, and the position the user was at before a refresh are all unreachable. Generated lists reach for it because it removes a control from the design. Use it only for feeds where the order is recency and nobody needs to get back to item 400; give it a "load more" control after a few pages, keep the footer reachable, and preserve the scroll position and the loaded range in the URL or history state so back and refresh land where the user was. A table or a search result set gets pagination.

### Toast/Notification Failures

A toast on every action is the other failure: a confirmation for a saved preference, a "Copied!" for a copy, a "Deleted" for a delete, until the corner of the screen is a ticker nobody reads. A toast is for a result the interface does not otherwise show (a background job finished, a save that happened off-screen); an action whose result is visible where the user is looking needs none, and a destructive action needs an undo, not a notice. aria-live containers must exist in the DOM at page render (not created dynamically). Use `aria-live="polite"` for routine updates, `"assertive"` for urgent alerts. Don't auto-dismiss toasts that contain interactive elements (users can't reach them in time). Position toasts to avoid covering content or overlapping with mobile keyboards.

### Hardcoded User-Visible Strings

```jsx
// BAD -- in a project with an i18n layer
<p>{count} items in your cart</p>
<p>{"Welcome, " + user.name + "!"}</p>

// GOOD
<p>{t("cart.count", { count })}</p>
<p>{t("greeting", { name: user.name })}</p>
```

A string inline in a component is a string the translation layer never sees, and a sentence built by concatenation, or with the number outside the string, cannot be pluralised or reordered in a language that puts the noun first. The exemption is a project with no i18n layer, where this is a note rather than a defect; the finding is the inline string in a codebase that already has `t()` and a message catalogue.

### Inputs Without a Matching Type

An email field with `type="text"`, a phone field with no `type="tel"`, a quantity with no `inputmode="numeric"`: the mobile keyboard is the wrong one, autofill has nothing to match, and the browser's own validation never runs. Add the `type` that matches the data, `inputmode` where the type has to stay text but the keyboard should not, and `autocomplete` on personal-data fields (`design-patterns.md` § Forms Without Validation States). An absence claim, so agent territory: no scanner rule.

## Design System Integration

### Hardcoded Values vs Tokens

AI writes `padding: 12px` when the system defines `--space-200: 8px` and `--space-300: 12px`. One project found 418 hardcoded values across 28 files. Use design tokens; audit with automated checks.

`token-drift-spacing` is that automated check, scoped so it can only fire where there is a scale to drift from: it stays silent unless the file itself declares at least two `--space-*` custom properties, and then it wants two or more off-scale raw pixel values before it says anything. **Remediation:** use the nearest existing token, or add a token if the value is genuinely new and name it. Never delete the spacing. A file with no spacing scale, however many raw values it carries, is a different conversation and this rule does not have it.

### Cross-Session Drift

Each AI session starts fresh. Session 1 picks #2563EB for links. Session 5 picks #3B82F6. By session 10, the prototype has five different blues. Define tokens in a single source file and reference them everywhere.

### Component Library Defaults

Unmodified shadcn/ui, Material UI, or Ant Design produces instantly recognizable interfaces. Customize border colors, radii, shadows, and transitions to match the project. See also `design-patterns.md` "Component Library Fingerprint" section.

### Deprecated API Usage

In a 2024 test on eight Python libraries, seven models chose the deprecated form of an API over its replacement in 25 to 38% of cases (arXiv 2406.09834). Examples from the frontend: MUI `components` prop (use `slots`), React class components (use function components), old Chakra `width="768px"` (use responsive array syntax). Check the library's current documentation before using unfamiliar props.

### Icon Consistency

Standardize on one icon library. AI mixes Lucide, Heroicons, FontAwesome, and Material Icons in the same project, creating mismatched stroke weights, corner radii, and visual density. Pick one set and use it throughout.
