---
name: storyline-review
description: Read-only review of whether a paper draft or slide deck carries its storyline - topic-sentence chain against the author's N-sentence storyline, claim/figure cross-reference, a clear answer under every pending result branch, and side branches that dilute the line. Use before delivering a manuscript or deck, when the user asks "is the storyline coherent", or as a review dimension in a paper-review brief.
---

# Storyline review

Checks whether a manuscript or deck tells the story its author meant to
tell.  Sentence-level style (signposts, buzzwords, dashes) and code or
statistics review are other checks; this one is only about the line of
argument.

**Read-only.**  Never edit the manuscript or deck.  The output is a
break list with repair suggestions.

Why it exists: a draft can state a claim in its outline and never say it
in the argument, so two sound results read as a contradiction when the
bridge between them is missing.

## Inputs

1. **The material**: `.tex` / `.md` sections in reading order, a
   `.pptx`, or rendered text from a PDF, HTML or DOCX text layer.  For
   LaTeX, follow `\input{}` from the main file so the order is the
   compiled order.
2. **The storyline**: N sentences (usually 3-5) written by the author,
   e.g. an outline's "main line" section.  The caller may pass one it
   inferred from the material (one sentence per claim the abstract makes,
   or per claim the draft's opening makes when it has no abstract; 3-5
   sentences): accept it and report that it was inferred.  Do not ask
   the author through the caller's flow.  If no storyline exists and none
   can be drafted, that is the first finding.
   If two storyline texts exist, use the one the user named and report
   where the other diverges.
3. If several versions coexist (outline vs assembled draft, old vs new
   format, several deck copies), review the one the user named; if none
   was named, the newest, and report the gap to the others.

**Decks.**  The "topic sentence" of a slide is its title (the title
placeholder, or the largest bold text near the top; ignore the small
section eyebrow).  Review main slides only: the title slide, the summary
and backup slides (B1, B2 ...) are not in the chain, and material already
in backups counts as routed out (check 4).  A claim that appears only in
the speaker notes, not on the slide, is a buried claim.  Locations are
"slide n".

## The four checks

### 1. Topic-sentence chain

The caller may name the sections that carry the argument (the contract
may call them by their own names). When none are named, use the paragraphs
in the body in reading order and say so in the header. Extract the first
sentence of every such paragraph (for a deck, every main slide's title)
in order. A paragraph is what the reader sees
rendered (in LaTeX, text between blank lines), not a source line.  First pass: read only that list, as a
skimming reader would, and map each one to the storyline sentence it
serves.  Second pass: open the paragraph (or slide body and notes) only
where the mapping fails, to locate the hidden claim or confirm the gap.

- A storyline sentence that no topic sentence carries is a **break**.
  This is the most important finding type.  Name what the missing
  paragraph must say.
- A topic sentence that serves no storyline sentence goes to check 4.
- A topic sentence that states a method or a number instead of a claim
  is a **buried claim**.  Quote the claim hidden later in the paragraph.
- Adjacent claims that look contradictory without a bridge (strong effect,
  then a null test) are a break even when each paragraph is correct.
  Test: would a reader who only saw the two titles ask "then how can
  both be true?"  If the answer sits only in Methods, notes or another
  section, the bridge is missing.

### 2. Claims and figures, both directions

Every claim points to the evidence that carries it: a figure panel, a table,
a citation, or an in-text derivation, proof or argument. Panels are examples
of evidence, not a requirement. A claim whose evidence is not shown is a
break; name the item that would carry it. Where the venue uses no figures,
skip only the panel table and say so in one line; still check every claim
against its evidence.
- For a figure that has panels, every figure panel is cited in the text at
  least once. An uncited panel is either a missing sentence or a side branch.
- A placeholder for a result value outside the caller's named places and undrawn panels are delivery blockers; they go in the same table, last.
- For LaTeX, build a per-panel table: one row per panel letter found in
  the real caption text (wherever the captions live; ignore placeholder
  floats), with the number of body citations.  Count all citation forms:
  `Figure 2C`, `Figures 2B and 2C`, `Figure 2B-2D` / `2B–D` ranges,
  `\ref{}`.  A panel with zero citations is a finding.  For decks, check the claim
  side only: every claim on a slide has its evidence on that slide or a
  cited neighbor.

### 3. A clear answer under every pending branch

For every result not yet known (a pending measurement, a pending
experiment, a pending decision by an external party).  Skip this check, and say so in one line,
when nothing is pending (e.g. a talk on a published paper):

- Apply this rule only to the places the caller names: for example the
  abstract or Summary, the title and a concluding sentence, each only when
  that place is present. Use the caller's contract for a required fixed
  title or an omitted abstract, and for the concluding place when the
  contract names none. Each named place needs one version per outcome
  (for example positive and null; use the outcome list of the
  preregistration or plan when it has more than two). A placeholder for a
  result value belongs here when it stands in a named place, matched by
  the printed form the caller passes when it passes one; elsewhere it is
  a delivery blocker. A placeholder such as `[AUTHOR: title]` counts as
  no version.
- The body carries the outcome branch the caller names. Every other
  branch's title, abstract and concluding sentences go in one declared
  branch sidecar named by the caller; read the body for its branch and the
  sidecar for the rest.
- Each version must give a clear answer. A null branch states what the
  null shows in the paper's own terms, not a hedge that reads acceptably
  under both outcomes.
- A sentence that reads acceptably under both branches is usually
  answering neither.  Flag it.

### 4. Side branches

A paragraph, figure or section that serves no storyline sentence.  Setup
that a later storyline sentence depends on (e.g. baseline conditions
that a later comparison freezes) serves that sentence and is not a side
branch:

- Suggest moving it to Supplementary or Methods, or name the storyline
  sentence it could serve after one linking sentence.
- Also flag a model or extension section whose only link is "the same
  equation, rewritten".  It needs one sentence saying what it adds that
  the main result cannot (e.g. a prediction a further measurement could test).
- Method detail inside result paragraphs (parameter counts, settings)
  that hides the claim also goes here, with the method section as the
  destination.

## Output

Return everything in the final message; a narration of what you are
about to do is not a result.

1. A short header: the material and storyline used, whether the
   storyline was inferred, version gaps, which conclusion places the caller
   named, checks skipped and why.
2. One table, ordered by impact on the storyline (breaks first, then
   pending-branch answers, buried claims, side branches, delivery
   blockers):

   | # | Check | Location (`file:line` or slide n) | Problem | Repair |

3. A short closing: whether the storyline holds, and the one
   repair to do first.  Write in the user's working language.  Quote the
manuscript exactly.  A repair names what the missing sentence must
answer and its shape (e.g. "null branch: state what the null result
supports in the paper's own terms"), but never invents
results, numbers or figure content; mark those `[AUTHOR: ...]`.

## Using it as a review dimension

In a paper-review brief, name this skill as one dimension next to the
language and statistics reviews.  The reviewer returns the table only.
Fixing the breaks is the authors' writing task; this skill does not
write the paragraphs.
