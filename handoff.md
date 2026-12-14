# Handoff — akshaya-portfolio

_Last updated: 2026-12-15 (Session 5)_

---

## Goal we're working toward

Ship Akshaya Nakhate's personal portfolio as a **static export deployed to GitHub Pages** (`akshayanakhate123/my-portfolio`). The site is live and largely complete. Recent sessions have focused on **performance, stability, and fixing runtime errors** rather than new features.

---

## Current state of the code

### Stack
- Next.js 15.5 (App Router), React 19, Tailwind v4, Framer Motion
- Spline (`@splinetool/react-spline` + `@splinetool/runtime`) — hero 3D robot
- Lottie — preloader animation
- Dev server: `npm run dev` on port **3050**
- Static export: `next.config.ts` → `output: "export"`, `images.unoptimized: true`, `transpilePackages: ["@splinetool/react-spline"]`
- CI: `.github/workflows/deploy.yml` → builds on push to `main`, deploys via `actions/deploy-pages@v4`
- Repo: `akshayanakhate123/my-portfolio`

### `bp` pattern (critical)
All image paths in `resume.ts` use:
```ts
const bp = process.env.NODE_ENV === "production"
  ? (process.env.NEXT_PUBLIC_BASE_PATH ?? "")
  : "";
```
This gates the `/my-portfolio` prefix to production only — dev serves files at root. Every `image:` field in projects and achievements uses `` `${bp}/...` ``.

---

## Section-by-section state

| Section | File | State |
|---------|------|-------|
| Hero | `HeroSection.tsx` | Name, tagline, description, two CTA buttons. 3D Spline robot (desktop only, hidden below `md`). `passive:true` on mousemove. `ErrorBoundary` around robot → "AI" ring fallback. Resume downloads `AkshayaNakhate_Resume.pdf`. |
| Education | `EducationSection.tsx` | Timeline (01–04), icon boxes, meta row. `py-16`, `text-4xl md:text-5xl`. |
| Work Experience | `JourneySection.tsx` | Single `useInView` per entry (not per-bullet) to reduce IntersectionObservers. `py-10`, `text-4xl md:text-5xl` heading. |
| Internships | `JourneySection.tsx` | Same component as Work Experience. |
| Builds (Projects) | `ProjectSection.tsx` | Flip-card horizontal carousel. Cards: `w-[85vw] sm:w-[54vw] lg:w-[36vw] xl:w-[28vw]`, `h-[460px] sm:h-[520px]`. Front: badge + `object-contain` image + title. Back: scrollable description + stack tags + links. Click to flip. ← / → arrow buttons with 420ms cubic ease-in-out tween. Time-based auto-scroll (`PX_PER_MS = 50/1000`, delta capped at 50ms). RAF paused when section off-screen via IntersectionObserver. |
| Awards & Achievements | `AchievementSection.tsx` | Infinite RTL marquee. Tiles duplicated for seamless loop. `animation: marquee-rtl 40s linear infinite`. Hover pauses. |
| Let's Connect | `ConnectSection.tsx` | `py-24`, `text-4xl md:text-5xl`, both heading words white. InteractiveDots canvas: RAF paused via IntersectionObserver when section is off-screen. |
| Chatbot | `ChatBotLoader.tsx` → `ChatBot.tsx` | Loaded via `next/dynamic` with `ssr: false` inside a `"use client"` wrapper (`ChatBotLoader`) to avoid SSR errors in the Server Component `layout.tsx`. Heavy FAQ bundle is not parsed during initial hydration. |
| Footer | `Footer.tsx` | Unchanged. |

---

## Typography scale

| Level | Classes | Used for |
|-------|---------|----------|
| Section label | `text-xs font-mono tracking-[0.4em] uppercase` | "01 / CAREER", "BACKGROUND" |
| **Section H2** | **`text-4xl md:text-5xl font-display font-black uppercase tracking-tighter`** | Education, Journey, Builds, Achievements, Connect — all identical |
| Item/role H3 | `text-lg md:text-xl font-display font-black uppercase tracking-tight` | Job role titles |
| Body | `text-sm leading-relaxed` | All descriptions |
| Meta | `text-xs font-mono` | Dates, CGPA, duration, location |
| Micro | `text-[9px]–text-[11px] font-mono uppercase` | Tags, badges, tile events |

---

## Spacing

- `page.tsx`: `space-y-0 mb-16` (was `space-y-40` — was adding ~160px dead black zones between sections)
- Education: `py-16` | Journey: `py-10` | Projects: `py-20` | Achievements: `py-16` | Connect: `py-24`

---

## Key files and what changed

| File | What changed |
|------|--------------|
| `src/components/ui/splite.tsx` | Full rewrite — see Spline section below |
| `src/components/ui/ErrorBoundary.tsx` | Standard class ErrorBoundary; wraps SplineScene in HeroSection; shows "AI" ring fallback |
| `src/components/projects/ProjectSection.tsx` | Time-based auto-scroll, IntersectionObserver RAF pause, arrow tween |
| `src/components/journey/JourneySection.tsx` | Single `useInView` per entry, `py-10` |
| `src/components/hero/HeroSection.tsx` | `passive:true` mousemove, `ErrorBoundary` around robot |
| `src/components/connect/ConnectSection.tsx` | InteractiveDots IntersectionObserver RAF pause |
| `src/components/chatbot/ChatBotLoader.tsx` | `"use client"` wrapper for `next/dynamic ssr:false` |
| `src/app/layout.tsx` | Uses `ChatBotLoader` (not direct `ChatBot`), `suppressHydrationWarning` on `<body>` |
| `src/app/globals.css` | Removed `feTurbulence` SVG noise filter (was repainting full viewport on every scroll); removed duplicate Google Fonts `@import` |
| `src/data/resume.ts` | All 6 project descriptions + stacks. GitHub URL `akshayanakhate123`. |
| `public/AkshayaNakhate_Resume.pdf` | Actual resume file |
| `next.config.ts` | Added `transpilePackages: ["@splinetool/react-spline"]` |

---

## Spline robot — full fix history

The 3D robot (`src/components/ui/splite.tsx`) has been the most heavily debugged part of the codebase. Here is the complete fix history in order:

### 1. ResizeObserver crash in Chrome (commit `29c515b`)
- **Problem:** Spline's internal `ResizeObserver` fired before the canvas was mounted, crashing the page.
- **Fix:** Deferred mount with a `useEffect` guard (`mounted` state).

### 2. Spline crash in Next.js App Router (commit `b4cc2e1`)
- **Problem:** `@splinetool/react-spline` uses browser-only APIs that break during SSR.
- **Fix:** Added `transpilePackages: ["@splinetool/react-spline"]` to `next.config.ts`. The `mounted` guard prevents SSR execution.

### 3. WebGL crash bubbling to page (commit `166e86c`)
- **Problem:** When WebGL context creation failed, the error propagated up and crashed the whole page.
- **Fix:** Wrapped `SplineScene` in `ErrorBoundary` in `HeroSection.tsx` with the "AI" ring as fallback.

### 4. WebGL context leak on unmount (commit `ab558aa`)
- **Problem:** `SplineScene` never called `app.dispose()` on unmount. Each remount (hot-reload, ErrorBoundary catch-remount) leaked a WebGL context slot. Chrome has a global limit of ~8–16 contexts across all tabs; hitting it caused new context creation to fail.
- **Fix:** Added `SplineWithDispose` inner component: captures the Spline `Application` via `onLoad` callback, calls `app.dispose()` in `useEffect` cleanup.

### 5. WebGL context collision from Spline's internal reload (commit `77a385e`) ← LATEST
- **Problem:** Spline's runtime detects when the hosted scene has a newer version and calls `load()` again internally. This creates a **second** `THREE.WebGLRenderer` while the first is still alive. Chrome marks the page as having caused a context loss and blocks all further WebGL creation on the page. Browser console shows `THREE.WebGLRenderer: A WebGL context could not be created. Reason: Web page caused context loss and was blocked` repeating 5+ times before a final `Error: Error creating WebGL context.`
- **Fix 1 — `React.memo`:** Wraps `SplineWithDispose` in `memo()`. Since `scene` and `className` are constant strings, the component never re-renders after mount. This prevents React re-renders from overlapping with Spline's internal reload timing.
- **Fix 2 — `webglcontextlost` listener:** In `onLoad`, attaches a `webglcontextlost` event listener to the canvas. On context loss, immediately calls `app.dispose()` and clears the ref, cutting off Spline's retry loop before Chrome blocks further contexts. The ErrorBoundary then shows the "AI" ring fallback cleanly.

### Current `splite.tsx` structure
```
SplineScene (exported)
  └─ mounted guard (useState/useEffect — prevents SSR)
     └─ Suspense fallback={null}
        └─ SplineWithDispose (React.memo — prevents re-renders)
              onLoad → appRef.current = app
                     → canvas.addEventListener('webglcontextlost', dispose + { once: true })
              useEffect cleanup → app.dispose()
```

---

## Performance fixes (commit `d7ee834`)

1. **SVG `feTurbulence` noise filter removed** from `globals.css` `body::before` — this was the biggest win. The filter forced a full-viewport GPU repaint on every scroll frame, causing the scroll lag / blank page on initial load.
2. **Duplicate Google Fonts `@import` removed** from `globals.css` — `next/font` already handles Inter and Syne; the duplicate wasted a network round-trip.
3. **InteractiveDots RAF paused** when ConnectSection is off-screen (IntersectionObserver). Was running 3,600 distance calculations per frame the entire time the user scrolled through Journey section.
4. **ProjectSection auto-scroll RAF paused** when section is off-screen (IntersectionObserver). Was competing with Spline WebGL for GPU time constantly.
5. **JourneySection IntersectionObserver count** reduced from ~30+ (per-bullet `whileInView`) to 1 per journey entry (`useInView` on the `<ul>`).
6. **`passive: true`** added to HeroSection's `mousemove` listener — unblocks the browser's scroll thread.
7. **ChatBot lazy-loaded** via `next/dynamic ssr:false` — heavy FAQ bundle excluded from initial hydration parse.

---

## What's been tried that failed / needed rework

### Project card image display
- `object-cover` → crops image. Rejected.
- `object-contain` with `fill` + natural height → variable card heights, uneven row. Rejected.
- **Final:** `fill` + `object-contain` + `p-2` inside `flex-1`, fixed card height `h-[460px] sm:h-[520px]`. Background `#18181b` fills letterbox gaps cleanly.

### Spacing / dead zones
- `space-y-40` on `page.tsx` was adding 160px between every section ON TOP of each section's own `py-*` — giving ~300–400px dead black zones. Removed → `space-y-0`.

### Hydration mismatch
- **Cause:** Grammarly browser extension injecting attributes onto `<body>` after SSR.
- **Fix:** `suppressHydrationWarning` on `<body>` in `layout.tsx`.

### Resume download 404
- `.env.local` set `NEXT_PUBLIC_BASE_PATH=/my-portfolio` even in dev, so the path resolved to `/my-portfolio/ResumeDraft.pdf` in dev — 404.
- **Fix:** `bp` pattern gates the prefix to `NODE_ENV === "production"` only.

### ChatBot SSR error
- `next/dynamic` with `ssr: false` cannot be called from a Server Component (`layout.tsx`).
- **Fix:** `ChatBotLoader.tsx` marked `"use client"` acts as the bridge.

---

## Next steps / known gaps

1. **Mobile flip cards** — tap-to-flip should work but verify the scrollable back description actually scrolls on touch (may need `overscroll-behavior: contain`).
2. **Mobile marquee** — `w-[260px]` tiles at `40s` speed should be fine; check on narrow viewports.
3. **WebGL fallback UX** — when the AI ring fallback shows, there's no indication to the user that the 3D robot failed. Could add a subtle "3D unavailable" label or a retry button.
4. **Unused files** — `src/components/role/RoleSection.tsx` and `src/components/demo/SplineSceneBasic.tsx` appear unused. Confirm and delete to reduce bundle.
5. **Production build check** — run `npm run build` and verify no TypeScript errors; last known clean build was at commit `886c90e`.
