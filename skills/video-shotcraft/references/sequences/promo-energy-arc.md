---
name: promo-energy-arc
one-line: The film's energy skeleton — low-open brand → single-hero profile → feature climb with breathing title cards → launch-event peak close
applies-to: the default full-film structure for 30–60s multi-feature web product promos (fill the skeleton first in the storyboard stage, then pick cards)
segments: 4 segments + 2–4 breathing title cards
---

## Intent

Synthesize the rhythm rules scattered across R1–R3/Q5/Q8/P4 into one fill-in-the-blanks
full-film curve. The template film's final cut (1085f) and two independent reproductions (900f each)
converged on the same skeleton across three tabulations — it is a default, not a mandate: projects may
deliberately deviate, and deviations go into the project spec.

## Segment table

| Segment | Duration share | Energy | Role | Candidate recipe cards |
|---------|----------------|--------|------|------------------------|
| ① Brand opening | 8–12% (30s film); opening + profile can total 20% (template film) | Low | Wordmark stamp + hold ≥1s (R1), hand off to the product page | brand-ink-open |
| ② Single-hero profile | 12–15% | Medium (highest texture, slowest pace) | One hero, one complete action arc ≥3s (Q5/R3), establishing the product's atomic unit | spotlight-hero-card (+aesthetic-rules.md Q2 high-res rasterize technique) |
| ③ Feature climb | 55–65% | Mid-high⇄low alternating | Each shot tied to one distinct feature; one technique is the lead only once (P4); insert breathing title cards between shots as needed | deck-deal-flyin / type-and-filter / list-stack-press / row-embed / document-typewriter-reveal |
| ④ Launch-event close | 13–16% | Peak (the film's highest) | Each shown feature contributes a representative element for a group photo around the wordmark (Q8); sign-off hold ≥1s (R1) | outro-group-photo-launch |

Breathing title card (paper-title-card) rule: insert one after every 1–2 feature shots; each
lasts 50–55f (≈1.8s), 2–4 per film; before an important feature, use one as a lead-in title card (C2).
In the template film, title cards take 4 of 10 shots; the two reproductions take 2 each — set density by feature-shot count.

## Fill-in procedure (replaces ad-hoc derivation)

1. List the product features (P4) and count the feature shots, N.
2. Allocate total frames per the segment table: first deduct the budgets for ①②④ and the title cards, then split the rest evenly across ③.
   Within each shot's budget, **carve out the hold/rest frames first** (R1 landing ≥30f, batch ending 15f, R3)
   before laying out motion — not the other way round.
3. Alternate energy in ③: place high-energy shots (dealing/stacking) and steady-rhythm shots (interaction/reading fields)
   in alternation, and put the densest shots (document/report type) before the peak close —
   the template film and both reproductions all place document/report shots 2nd–3rd from the end.
4. Scan shots/ frontmatter slot by slot to pick cards; read the selected card in full.
5. Once the shots are set, choose a transition style per seam (pick from the three styles in the shot-transitions technique card),
   and write it into the storyboard's "key motion" column — transition frames come out of the adjacent shots' budgets.

## Known pitfalls

- Treating the skeleton as a global style mandate: the segment shares are evidence from a single template film (annotated: single case),
  so 15s shorts or single-feature products should boldly merge segments — but ①'s hold and ④'s peak are the two ends you can't cut.
- Stacking only high-energy shots in ③: consecutive high energy reads as noise; alternation and title cards are the rhythm itself.
- Writing the breathing title card as a second pass at the tagline: if the card repeats the outro copy, delete it (P4 case:
  outro tagline de-duplication).

## Reference implementation

template/src/aifl/Main.tsx AIFL_SHOTS segment table (sum=1085f).
