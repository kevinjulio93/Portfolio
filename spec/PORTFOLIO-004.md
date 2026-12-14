# SPEC-PORTFOLIO-004: Winter Frost Minimal — Navidad 2026 Edition

**Status:** APPROVED (GATE 0 PASS)  
**Version:** 1.0  
**Target Branch:** `navidad-2026` (branched cleanly from `main` with Senior AI Engineer updates)  
**Design Direction:** Winter Frost Minimal (Editorial, Subtle Depth-of-Field Snow, Glacial Spotlight Accent, Navbar Badge)

---

## 1. Visual Scope
- **Animated Snowfall with Depth:** 3-layer CSS snowfall (far, mid, near with subtle depth-of-field blur) confined to `#hero`, non-interactive (`pointer-events: none`), respecting `prefers-reduced-motion: reduce`.
- **Glacial Spotlight Accent:** Subtle cool ice-blue/silver ring (`.wf-frost-ring`) inside `#hero-portrait-stage` tracking cursor movement, paired with a whisper-soft winter radial atmosphere on `#hero` in both Dark and Light modes.
- **Navbar Seasonal Pill:** Compact pill next to the availability indicator (`❄️ Navidad 2026` on desktop, `❄️ Navidad` on mobile) with matching frost accent dot.
- **CI/CD:** `.github/workflows/firebase-hosting-navidad.yml` deploying `navidad-2026` to Firebase Hosting live channel.
