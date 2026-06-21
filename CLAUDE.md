# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A single React component implementing **Deal Stream**, a mobile-first real estate
"60-second deal analyzer" built around the "Mr. Jackson framework" for wholesaling
and creative financing. The entire app lives in one file:

- `Calculator` — note: **no file extension**, but it is JSX/React. Treat it as
  `.jsx`/`.tsx` source when editing. The default export is `DealAnalyzer`.

There is no `package.json`, build config, lint config, test suite, README, or
tooling of any kind in this repo. The file is a drop-in component meant to be
pasted into a host React project that already provides its dependencies. Do not
fabricate build/test/lint commands — none exist here. If asked to "run" it, the
component must be mounted in an external React + Tailwind project (see
Dependencies below).

## Dependencies (provided by the host project, not declared here)

- **React** with hooks (`useState`, `useMemo`).
- **lucide-react** for icons.
- **Tailwind CSS** — all styling is Tailwind utility classes; there is no CSS
  file. The design relies on a dark `slate` palette with per-tab accent colors.

## Architecture

`DealAnalyzer` is a tab container holding four independent, self-contained tab
components. Each tab owns its own local `useState`; there is no shared/global
state, no props passed between tabs, and no persistence (all input is lost on
tab switch or reload). The tab switcher at the bottom of the file maps tab id →
component and accent color.

The four tabs, each a distinct stage of evaluating a deal:

1. **`CompsTab`** (`comps`, cyan) — Comparable-sales research helper. Computes a
   ±20% square-footage range from the subject sqft and generates external lookup
   links (Zillow, Redfin via Google, county records, Street View) from a typed
   address. Pure reference/UI; no offer math.
2. **`WholesaleTab`** (`wholesale`, "Cash" tab, emerald) — Assignment max offer.
   `Max Offer = As-Is Comp − Target Profit`. Optional seller mortgage balance
   triggers a warning when the offer falls below the payoff. Deliberately ignores
   ARV/repairs — see the in-app "Why no ARV?" note.
3. **`InvestorTab`** (`investor`, violet) — MAO (Maximum Allowable Offer) for cash
   buyers / fix-and-flip. Formula:
   `MAO = (ARV − ARV×market% ) × margin − repairs − closing − assignment`,
   floored at 0. `market%` (10/12/15) and `margin` (0.60/0.65/0.70) are selected
   via pill buttons.
4. **`CreativeTab`** (`creative`, amber) — Seller-finance / sub-to amortization.
   Standard monthly P&I formula (with a zero-interest branch), optional balloon
   balance at year N, and a memoized year-by-year amortization schedule.

### Shared primitives (defined at top of the file)

- `fmt(n)` — currency formatter; returns `'$0'` for non-finite/NaN.
- `fmtNum(n)` — plain number formatter; returns `'0'` for non-finite/NaN.
- `Card`, `Label`, `Hint` — layout/typography wrappers.
- `NumberInput` — `type="number"` input with optional `prefix`/`suffix`.
- `PillGroup` — segmented selector with `violet`/`amber`/`emerald` accent variants.

## Conventions to follow when editing

- **Inputs are strings.** All numeric state is stored as the raw input string and
  converted at use with `parseFloat(x) || 0`. Preserve this pattern; do not store
  numbers in state.
- **Guard every calculation.** All results clamp with `Math.max(0, …)` and rely on
  `fmt`/`fmtNum` to absorb `NaN`/`Infinity`. New math must stay safe for empty
  inputs.
- **Styling is Tailwind-only and accent-coded per tab** (cyan / emerald / violet /
  amber). Match the existing accent when adding UI to a tab. Reuse the gradient
  "result card" pattern (`bg-gradient-to-br … blur-3xl` glow) for headline outputs.
- **Each tab is independent.** Keep new state local to its tab unless there is a
  clear reason to lift it; there is currently no cross-tab data flow.
- The app embeds domain commentary (e.g. the wholesale "you're not fixing the
  house" philosophy). Keep copy consistent with the wholesaling framework when
  touching user-facing text.
