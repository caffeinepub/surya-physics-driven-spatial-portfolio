# Specification

## Summary
**Goal:** Rebuild `frontend/public/index.html` as a fully production-ready, single self-contained file for Surya Ravichandran's 7-chapter spatial portfolio, eliminating all JavaScript errors and ensuring all interactive systems work correctly.

**Planned changes:**
- Rebuild the entire `frontend/public/index.html` from scratch with all CSS and JS embedded inline, zero external dependencies, and no console errors
- Add SEO meta tags (title, description, og:title, og:description, og:image), canonical URL, and Schema.org Person JSON-LD block
- Fix the custom inertial smooth scroll system (SmoothScroll class with lerp per layer, spring overshoot on fast scroll, native scroll disabled)
- Fix the Chapter 3 horizontal-scroll project rail (400vh sticky section, infinite loop reset, card morph-expand overlay animating from getBoundingClientRect to full viewport and back, touch swipe momentum)
- Fix the Chapter 4 AI Systems floating capsule physics (sin/cos rAF loop, static on mobile < 768px, SVG proximity connection lines)
- Fix the multi-plane parallax depth system (layers at 0.3x, 0.5x, 1x, 1.15x inside a single top-level rAF loop)
- Fix all IntersectionObserver-based scroll-reveal animations across all 7 chapters (fade-up, blur-reveal, staggered entrances, page load entrance sequence)

**User-visible outcome:** The portfolio loads and runs without any JavaScript errors; all 7 chapters are fully visible and functional with smooth scrolling, parallax depth, animated project cards, floating AI capsules, and scroll-reveal animations all working correctly.
