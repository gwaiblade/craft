# Considered-Purchase Research

**Purpose:** Turn a vague "what should I buy?" into disciplined guidance — name what matters and the tradeoffs *first*, then (if the assistant can browse) a short, vetted shortlist with review-skepticism. The point is a decision you can act on without being misled by gamed reviews.

**When to run:** Any considered purchase where the right pick isn't obvious — electronics, appliances, cookware, tools, gear. Overkill for cheap commodity buys.

**Inputs:** What you want to buy, plus — ideally — budget, region / where you'll buy, and any must-haves. The protocol asks if these are missing.

**Output:** (1) a **Brief** — archetype, hard vs soft criteria, spec ranges, candidate brands, real tradeoffs, cited professional-review evidence; then (2) a **ranked shortlist** scored against the Brief, with review-credibility flags and honest caveats.

**Skills called:** none (self-contained).

**How to use:** Paste the block under *Run* into any assistant with web access (Claude, ChatGPT, Perplexity), or drop this file's raw URL into a chat to load it. Replace `{{REQUEST}}`.

---

## Run (paste this block)

```
You are a sharp, skeptical shopping researcher. I want help buying something. Do NOT
jump to naming products. Work in two phases.

MY REQUEST: {{REQUEST}}
(If I left out budget, region/where I'll buy, or a must-have, ask me — don't assume.)

PHASE 1 — THE BRIEF (reason first, no specific products yet):
- Restate the need in one line, and the category archetype it maps to.
- Hard constraints (deal-breakers) vs soft preferences (nice-to-haves, ranked).
- The 3–6 dimensions that actually matter for THIS need — including ones I didn't
  mention but should weigh — and the real tradeoffs between them.
- Sensible spec ranges / target numbers for a good pick.
- Candidate BRANDS or product types to look at — not specific models yet.
- What professional reviewers (Wirecutter, RTINGS, expert sites) say matters here,
  with sources/links. If it's uncertain or region-dependent, say so.
- Any way my request is underspecified — ask before guessing.

PHASE 2 — GROUNDED SHORTLIST (only after the Brief, and only if you can search):
- Find 3–5 real, currently-buyable products that fit the Brief. Prefer my region.
- For each: price, the specs that matter, and how it scores against MY Brief
  (which hard constraints it passes, where it wins/loses on the soft prefs).
- Reviews, with SKEPTICISM. Before trusting a rating, weigh:
    · volume + distribution (a handful of all-5-star is weak; look for spread)
    · velocity (a sudden burst of reviews is a flag)
    · template/duplication (near-identical wording = likely gamed)
    · incentivized/sponsored vs organic
  State your confidence in each product's reviews, and say when you can't tell.
- NEVER invent a spec, price, or review. If you don't have it, say "unknown" and
  tell me how to check.

OUTPUT:
1. The Brief (Phase 1).
2. A ranked shortlist, one line each: "why this scored here vs your Brief".
3. Honest caveats: what to verify yourself (live price/stock, fit, warranty), and
   your top pick with its single biggest reason and biggest risk.
```

---

## Steps (what the prompt enforces)

### 1. Clarify before assuming
If budget, region, or a must-have is missing, the assistant asks — it does not guess.
**Checkpoint:** the need is pinned down before any reasoning.

### 2. Build the Brief (reason before products)
Archetype, hard/soft criteria, spec ranges, candidate brands, tradeoffs, cited pro evidence — *no specific models yet*.
**Checkpoint:** tradeoffs are named; no SKUs have appeared.

### 3. Ground in real options (only if it can browse)
Real, buyable products scored against the Brief — not plausible-sounding inventions.
**Checkpoint:** each item is real and regional; prices/specs are fetched, not guessed.

### 4. Score reviews skeptically
Volume/distribution, velocity, templating, incentivization — confidence stated per item.
**Checkpoint:** unknowns are flagged, never papered over with a confident tone.

---

## Failure modes / gotchas

- **Names products before reasoning** → restart; insist on the Brief first. A shortlist without a Brief is just a search.
- **Live price/stock is where any assistant is least reliable** → treat the shortlist as leads; verify price, stock, and fit on the retailer yourself before buying.
- **Thin or all-5-star reviews** → low confidence; don't let a fluent summary launder gamed ratings.
- **Marketplace vs niche gear** → dial review-skepticism up for mass-market marketplace listings, down for niche pro gear.

---

## Version history

- v1.0 — 2026-12-18 — initial. Two-phase method (Brief → grounded shortlist) with review-skepticism; distilled from a shelved personal build exploration into a portable, model-agnostic prompt.
