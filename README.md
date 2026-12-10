# MVP

A fantasy sports draft assistant, hockey first. It ranks players using your league's settings, gives live pointers during the draft through an AI advisor, and explains why. It never picks for you; every pick stays yours.

**Status:** in development. The value formulas are still being worked out (see "Player value model").

## Core concepts

- Ranks players dynamically as the draft goes on
- Suggests options at each pick
- Adapts to your league settings
- Explains the reasoning for each suggestion

## How the project is meant to work

### Inputs

- League settings: scoring (goals, assists, hits, blocks, and so on), roster slots, number of teams, draft type
- Your draft position
- Historical stats (past 1-3 seasons, NHL public stats API)
- Average draft position (ESPN and Yahoo), planned

### Outputs

- Best options right now, with ranked alternatives
- A plain-language explanation for each, written by the AI advisor

## The four systems

### 1. Player value model (core engine)

The "brain" of the app. It turns a player's recent history into one projected fantasy value for your league.

- Inputs: last 1-3 seasons of stats (the number of seasons may change), position, team role (power-play unit, ice time), injury history (optional, later)
- Output: a projected fantasy value score
- Formula: **in progress (n/a for now)**

### 2. Average draft position and draft value layer

Compares a player's value to where the market drafts him, using ESPN and Yahoo ADP.

- A player ranked high by value but with a late ADP is a steal
- A player with an early ADP but only a middling value is one to avoid
- Formula: **in progress (n/a for now)**
- Data: ADP is likely to start as an imported file, since the live sites are hard to read automatically

### 3. Team optimization logic

Keeps track of your roster as it fills.

- Positions filled and positions still open
- Category strengths and weaknesses (category leagues, later)
- Adjusts a player's ranking up when he fills a real need
- Formula: **in progress (n/a for now)**

### 4. AI explanation layer

Takes the top options and your team's state and explains them in plain language, for example: "Consider X because you need RW depth and physical stats. He offers more shots and hits than the remaining players."

- The numbers come from code. The AI only explains them and is told to cite only the numbers it is given
- It also says when a reach or a risk is, or is not, justified

## Draft loop

At each pick:

1. Remove drafted players
2. Recalculate the best available players and your team's needs
3. Rank the players
4. Return the top 5 options with an explanation

## Other features

- **League setup first:** the app can't be used until a league is configured. Enter your settings by hand, or start from a Yahoo or ESPN preset and edit it. The presets are best-guess defaults and must be checked against your real league.
- **Trade analyzer:** compares two sides of a trade using the same values and shows how it changes your roster needs.
- **Mock draft mode:** practice against computer-controlled teams to rehearse and test the advice. Real drafts never auto-pick.
- **Player signals:** consistency over several years, power-play role, age, team change, trend and games-played risk, computed in code and fed to the advisor.

## Tech

- Python, standard library only
- Local web page used during the draft
- Claude API for the advisor (needs your own `ANTHROPIC_API_KEY`)
- Sport-specific logic is kept separate so other sports can be added later

## Roadmap

- v1: league setup, value model, draft board with needs, advisor, trade analyzer, mock draft
- v2: ADP import and the draft value layer, live lineup and injury tracking, news context (trades and role changes)
- Later: keeper and dynasty leagues, category leagues, other sports

## Docs

- Design: `docs/superpowers/specs/2026-12-09-fantasy-draft-assistant-design.md`
- Build plan: `docs/superpowers/plans/2026-12-10-mvp-draft-assistant.md`

## Running it

Not available yet. Setup and usage instructions will go here once the first version is built.
