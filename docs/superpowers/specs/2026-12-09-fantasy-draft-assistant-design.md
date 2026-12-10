# Fantasy Draft Assistant (Hockey first) - Design

## Intent and why
A live assistant for fantasy drafts. It does NOT auto-pick for the user. It gives
pointers like a knowledgeable friend: "consistent 4 years running, on PP1",
"likely breakout after his trade", "a reach here, but your roster needs a D".
The user makes every decision. A trade analyzer reuses the same machinery.

## Goals
- Player value formula: one generalized, tunable score per player from past seasons.
- Live draft board: enter picks as they happen; see available players and roster needs by position.
- Advisor: LLM turns computed signals into short plain-language pointers, including
  when a reach or risk is justified.
- Mock draft mode: practice drafts against computer-controlled opponents (value-based
  picks with randomness, filling roster needs) so the user can rehearse and test the advice.
  Real drafts never auto-pick.
- Trade analyzer: compare two sides, show value and positional impact on the user's roster.
- Sport-agnostic core; hockey is the first sport plugin.

- League setup gate: the app cannot be entered until league settings are set, either
  manually (scoring weights, roster slots, team count, draft type) or by choosing a
  Yahoo or ESPN default preset (editable afterwards). All player values are recomputed
  from these settings, so the same player grades differently per league.

## Non-goals (v1)
- Auto-drafting or telling the user a single "correct" pick.
- Live lineup/injury scraping (v2; sandbox can't reliably test scrapers).
- Multi-user accounts, hosting, mobile app.
- Other sports (architecture allows them later).

## Anti-goals
- Advice that cites stats the data doesn't contain (hallucinated numbers).
- A black-box score the user can't see or tune.

## Constraints
- Python. Standard library plus what is preinstalled; no package installs in the build sandbox.
- Data: NHL public stats API for past seasons (live fetch may not be testable here; ship a
  small sample dataset for tests and let the user run the real fetch locally).
- LLM: Claude API, user supplies their own key.
- League format is chosen by the user at startup (manual entry or Yahoo/ESPN preset).
  Preset values are my best knowledge of those platforms' defaults and must be
  verified/edited by the user, since platforms change them.

## Approaches considered
1. Numbers first, LLM explains (CHOSEN): Python computes value, consistency, role and
   change signals; the LLM only narrates and weighs risk using those signals.
2. LLM does everything from raw stats: faster, but inconsistent and prone to invented numbers.
3. Formulas only, no LLM: reliable but can't explain or judge reach/risk.

## Design
Pipeline: data loader -> signals -> value score -> draft state -> advisor / trade analyzer.

- Value formula (user-tunable weights): projected fantasy points from a weighted multi-season
  average (recent seasons weigh more), then adjusted by position scarcity (replacement level).
- Signals per player: consistency (variance across seasons), power-play role (PP TOI share),
  age curve, team change (new team/line), production trend, games-played/injury risk.
- Draft state: picks taken, own roster, slots filled vs. needed.
- Advisor input: top-N available players with their values and signals plus roster needs;
  output: short pointers, with an explicit "reach/risk" note when value-over-ADP-style gap
  justifies it. The prompt requires citing only supplied signals.
- Trade analyzer: value delta for both sides plus the user's positional needs after the trade.
- Interface: small local web page (Python stdlib server) used during the draft.

## Left to the builder
Exact weights and age curve shape, data schema, sample dataset, UI layout, prompt wording,
and tests (value formula and draft state must be unit tested without network).

## Open questions for the user
- None blocking. Presets are Yahoo and ESPN defaults, editable.
- Whether v1 should pull trade/news context (needs web access at runtime) or derive
  "team change" only from season data. Current call: season data only.
