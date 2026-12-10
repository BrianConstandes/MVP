# MVP Draft Assistant Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A local web app that, after league setup, grades hockey players for that league, gives live draft pointers through an LLM advisor, and analyzes trades.

**Architecture:** Pipeline of small pure modules: data loader -> signals -> value score -> draft state -> advisor / trade analyzer. Python computes every number; the LLM only narrates the supplied numbers. A stdlib web server is the UI.

**Tech Stack:** Python 3 standard library only (`unittest`, `http.server`, `urllib`, `json`). Claude API over HTTPS with the user's key in env var `ANTHROPIC_API_KEY`.

**Spec:** `docs/superpowers/specs/2026-12-09-fantasy-draft-assistant-design.md`

## Global Constraints

- Standard library only; no package installs. Tests run with `python3 -m unittest discover -s tests`.
- The assistant never auto-picks; advice is pointers, the user decides.
- Advice may cite only numbers/signals supplied in its context (no invented stats).
- The app cannot be entered until league settings are set (manual or Yahoo/ESPN preset, editable).
- Presets are best-knowledge defaults and must show an "unverified, check against your league" notice.
- Sport-specific logic lives in `sports/hockey.py`; core modules take positions/stat names from settings, not constants.
- Value formula: recency-weighted multi-season average of fantasy points (default weights 0.5/0.3/0.2, tunable), minus position replacement level.
- v1 excludes live lineup/injury scraping and news ingestion.

## Review Focus

- Rookie/one-season player: no variance or trend; show "limited history", never crash or divide by zero.
- Missing power-play data: role is "unknown", not "none".
- Goalies vs skaters: scored with different stat keys; a goalie must not be graded with skater stats.
- Player traded mid-season (several team rows in one season): counts as one season, `team_changed` true.
- LLM failure (no key, timeout, bad response): UI still shows values and needs, with a clear advisor-unavailable message.
- Draft over-run: picks beyond roster size, a duplicate pick, or an unknown player id raise a clear error and leave state unchanged.

---

## File Structure

```
src/mvp/models.py        SeasonLine, Player dataclasses
src/mvp/settings.py      LeagueSettings, validate, PRESETS, save/load
src/mvp/data.py          load_players(json), fetch_nhl(...)
src/mvp/valuation.py     points, projection, replacement level, value
src/mvp/signals.py       Signals dataclass + compute_signals
src/mvp/draft.py         DraftState
src/mvp/advisor.py       context builder, LLM client, advise
src/mvp/trade.py         analyze_trade
src/mvp/mockdraft.py     computer opponents for practice drafts
src/mvp/web.py           HTTP server + pages
data/sample_players.json small fixture used by tests and demo
tests/test_*.py          one test file per module
```

### Task 1: Models and league settings

**Files:**
- Create: `src/mvp/__init__.py`, `src/mvp/models.py`, `src/mvp/settings.py`, `tests/test_settings.py`

**Interfaces:**
- Produces: `SeasonLine(season:int, team:str, gp:int, stats:dict[str,float], pp_toi_share:float|None)`; `Player(id:int, name:str, position:str, birth_year:int, seasons:list[SeasonLine])`; `LeagueSettings(teams:int, draft_type:str, scoring:dict[str,float], roster:dict[str,int], bench:int, my_slot:int, verified:bool)`; `validate(s:LeagueSettings)->list[str]` (empty = valid); `PRESETS:dict[str,LeagueSettings]` with keys `"yahoo"`, `"espn"`; `save_settings(s, path)`, `load_settings(path)->LeagueSettings`.

- [ ] **Step 1: Write failing tests** in `tests/test_settings.py`: `test_validate_rejects_zero_teams`, `test_validate_rejects_empty_roster`, `test_presets_exist_and_are_unverified` (both presets valid, `verified is False`), `test_save_load_roundtrip`.
- [ ] **Step 2: Run** `python3 -m unittest tests.test_settings` — Expected: FAIL (import error).
- [ ] **Step 3: Implement** the dataclasses and functions above. Roster keys are positions (`C`,`LW`,`RW`,`D`,`G`); scoring keys are stat names (skaters: `goals`,`assists`,`ppp`,`shots`,`hits`,`blocks`,`plus_minus`; goalies: `wins`,`saves`,`goals_against`,`shutouts`). Preset numbers are placeholders from best knowledge, flagged `verified=False`.
- [ ] **Step 4: Run** the tests — Expected: PASS.
- [ ] **Step 5: Commit** `feat: models and league settings with presets`.

### Task 2: Data loading and sample dataset

**Files:**
- Create: `src/mvp/data.py`, `data/sample_players.json`, `tests/test_data.py`

**Interfaces:**
- Consumes: `Player`, `SeasonLine`.
- Produces: `load_players(path:str)->list[Player]`; `fetch_nhl(seasons:list[int], out_path:str)->None` (writes the same JSON format).

- [ ] **Step 1: Write failing tests**: `test_load_sample_players` (about 20 players covering C/LW/RW/D/G, includes a one-season rookie, a mid-season trade with two team rows, and a player with `pp_toi_share` null); `test_load_rejects_missing_fields` (clear `ValueError` naming the field).
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** `load_players` (JSON -> dataclasses; merges multiple rows of one season into one `SeasonLine` with summed stats and the last team, remembering that a trade occurred via a `teams_in_season` count field on `SeasonLine`). Write the sample JSON by hand with invented players, labeled as sample data. Implement `fetch_nhl` with `urllib` against the NHL public stats API; its network path is not unit tested (sandbox may not reach it) — verify the endpoint shape against the live API when running locally.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** `feat: player data loading and sample dataset`.

### Task 3: Value formula

**Files:**
- Create: `src/mvp/valuation.py`, `tests/test_valuation.py`

**Interfaces:**
- Consumes: `Player`, `LeagueSettings`.
- Produces: `season_points(line:SeasonLine, position:str, scoring:dict[str,float])->float`; `projected_points(player:Player, settings:LeagueSettings, current_season:int, weights:tuple[float,...]=(0.5,0.3,0.2))->float`; `value_all(players:list[Player], settings:LeagueSettings, current_season:int, weights=(0.5,0.3,0.2))->dict[int,float]` (player id -> value over replacement).

- [ ] **Step 1: Write failing tests**: `test_season_points_applies_scoring_weights`; `test_goalie_ignores_skater_stats` (goalie with goals stat key scores only on goalie keys); `test_projection_weights_recent_more`; `test_one_season_player_uses_that_season_only` (weights renormalize); `test_replacement_level_is_last_starter` (replacement for a position = projected points of the player ranked `teams * roster[pos]` + 1 in that position); `test_value_changes_with_settings` (same player, hits weighted 0 vs 1 gives different values).
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** the three functions. Missing seasons drop their weight and remaining weights renormalize; seasons are normalized per game then scaled to an 82-game pace only when `gp` is below 82 and the player has at least 20 GP that season.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** `feat: league-aware player value formula`.

### Task 4: Signals

**Files:**
- Create: `src/mvp/signals.py`, `tests/test_signals.py`

**Interfaces:**
- Consumes: `Player`.
- Produces: `Signals(seasons_played:int, consistency_cv:float|None, pp_role:str, age:int, team_changed:bool, trend:float|None, games_rate:float, limited_history:bool)`; `compute_signals(player:Player, current_season:int, season_points_by_year:dict[int,float])->Signals`. `pp_role` is one of `"PP1"` (share >= 0.55), `"PP2"` (0.25 to < 0.55), `"none"`, `"unknown"` (data missing).

- [ ] **Step 1: Write failing tests**: `test_consistency_low_for_steady_scorer`; `test_rookie_has_no_variance_and_limited_history`; `test_pp_role_unknown_when_missing`; `test_pp1_threshold`; `test_team_changed_includes_mid_season_trade`; `test_trend_positive_when_improving`; `test_games_rate_flags_injury_prone`.
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** `compute_signals`: `consistency_cv` = population std dev / mean of per-season points, `None` under 2 seasons or mean 0; `trend` = latest minus mean of earlier seasons; `games_rate` = mean GP / 82.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** `feat: player signals`.

### Task 5: Draft state and roster needs

**Files:**
- Create: `src/mvp/draft.py`, `tests/test_draft.py`

**Interfaces:**
- Consumes: `Player`, `LeagueSettings`.
- Produces: `DraftState(settings:LeagueSettings, players:list[Player])` with `record_pick(team_slot:int, player_id:int)->None` (raises `ValueError` on duplicate, unknown id, bad slot, or full draft; state unchanged on error); `available()->list[Player]`; `roster(team_slot:int)->list[Player]`; `needs(team_slot:int)->dict[str,int]` (open starter slots per position); `pick_number()->int`; `on_the_clock()->int` (snake order).

- [ ] **Step 1: Write failing tests**: `test_snake_order_reverses_each_round`; `test_duplicate_pick_rejected_state_unchanged`; `test_unknown_player_rejected`; `test_needs_decrease_as_positions_fill`; `test_draft_complete_rejects_more_picks`; `test_available_excludes_picked`.
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** `DraftState`. Total picks = `teams * (sum(roster.values()) + bench)`. Extra players at a position beyond starter slots fill bench.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** `feat: draft state with roster needs`.

### Task 6: Advisor

**Files:**
- Create: `src/mvp/advisor.py`, `tests/test_advisor.py`

**Interfaces:**
- Consumes: `DraftState`, `Signals`, value dict from Task 3.
- Produces: `build_context(state:DraftState, values:dict[int,float], signals:dict[int,Signals], team_slot:int, top_n:int=10)->dict` (top available by value, each with value, signals, positional need; plus own roster and `reach_gap` = value minus the median value of picks 5 slots later); `LLMClient` protocol with `complete(system:str, user:str)->str`; `ClaudeClient(api_key:str, model:str)` implementing it via `urllib` to the Anthropic Messages API; `advise(context:dict, client:LLMClient)->str`; `AdvisorError(Exception)`.

- [ ] **Step 1: Write failing tests** using a fake `LLMClient`: `test_context_lists_top_n_by_value`; `test_context_includes_positional_need`; `test_prompt_forbids_unsupplied_numbers` (system prompt text contains the rule and the user prompt contains only context values); `test_advise_returns_text`; `test_advise_wraps_client_failure_in_advisor_error`; `test_missing_api_key_raises_advisor_error`.
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** the above. The system prompt instructs: give 3 to 5 short pointers, never pick for the user, cite only supplied numbers, and say explicitly when a reach or risk is or is not justified. Model name comes from env var `MVP_MODEL` with a documented default; verify the current model id when running.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** `feat: LLM advisor`.

### Task 7: Trade analyzer

**Files:**
- Create: `src/mvp/trade.py`, `tests/test_trade.py`

**Interfaces:**
- Consumes: `DraftState`-style roster (`list[Player]`), values dict, `LeagueSettings`.
- Produces: `TradeResult(value_delta:float, needs_before:dict[str,int], needs_after:dict[str,int], verdict:str)`; `analyze_trade(my_roster:list[Player], give:list[int], get:list[int], values:dict[int,float], settings:LeagueSettings)->TradeResult`. `verdict` is `"favors you"`, `"even"` (within 5% of the larger side), or `"favors them"`. Raises `ValueError` if `give` ids are not on `my_roster`.

- [ ] **Step 1: Write failing tests**: `test_even_trade_is_even`; `test_two_for_one_value_sums`; `test_trade_opens_positional_need`; `test_give_player_not_on_roster_rejected`.
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** `analyze_trade`.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** `feat: trade analyzer`.

### Task 8: Mock draft engine

**Files:**
- Create: `src/mvp/mockdraft.py`, `tests/test_mockdraft.py`

**Interfaces:**
- Consumes: `DraftState`, value dict from Task 3.
- Produces: `auto_pick(state:DraftState, team_slot:int, values:dict[int,float], rng:random.Random, noise:float=0.15)->int` (returns a chosen available player id; picks by value with random noise, preferring positions that team still needs); `run_until_user(state:DraftState, user_slot:int, values:dict[int,float], rng:random.Random)->list[int]` (records computer picks until it is the user's turn or the draft ends; returns the ids picked).

- [ ] **Step 1: Write failing tests** (seeded `random.Random`): `test_auto_pick_returns_available_player`; `test_zero_noise_picks_top_value_at_a_needed_position`; `test_auto_pick_prefers_needed_position`; `test_same_seed_same_draft` (determinism); `test_run_until_user_stops_on_users_turn`; `test_run_until_user_completes_draft_after_users_last_pick`; `test_no_player_picked_twice_over_full_mock`.
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** both functions. Noise multiplies each candidate's value by `1 + rng.uniform(-noise, noise)`; candidates at positions with no open starter or bench slot are skipped unless nothing else remains.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** `feat: mock draft engine`.

### Task 9: Web app with setup gate and mock mode

**Files:**
- Create: `src/mvp/web.py`, `run.py`, `tests/test_web.py`

**Interfaces:**
- Consumes: everything above.
- Produces: `make_app(players:list[Player], current_season:int, client:LLMClient|None)->WSGI-style handler` served by `http.server` from `run.py`. Routes: `GET /` redirects to `/setup` until settings exist; `GET/POST /setup` (preset buttons Yahoo/ESPN plus manual form, unverified notice on presets); `GET /draft` (available players with values, needs, signals); `POST /draft/pick`; `POST /draft/advice` (returns advisor text, or an "advisor unavailable" message on `AdvisorError`); `GET/POST /trade`; `POST /mock/start` (user picks a draft slot, computer teams auto-draft up to the user's turn); in mock mode `POST /draft/pick` records the user's pick then calls `run_until_user`, and the page shows a "MOCK DRAFT" banner and a restart button. Real-draft mode never auto-picks.

- [ ] **Step 1: Write failing tests** with the app called directly: `test_root_redirects_to_setup_without_settings`; `test_draft_page_blocked_before_setup`; `test_choosing_preset_unlocks_draft`; `test_pick_updates_available`; `test_advice_failure_shows_message_and_page_still_works`; `test_trade_route_returns_verdict`; `test_mock_start_auto_drafts_until_users_slot`; `test_mock_pick_advances_to_next_user_turn`; `test_real_draft_never_auto_picks`.
- [ ] **Step 2: Run** — Expected: FAIL.
- [ ] **Step 3: Implement** the app with plain HTML forms (phone-friendly, single column). Persist settings to `league.json` in the working directory.
- [ ] **Step 4: Run** the full suite `python3 -m unittest discover -s tests` — Expected: all PASS. Then `python3 run.py --sample` and load `/` manually to confirm the setup screen appears.
- [ ] **Step 5: Commit** `feat: web app with league setup gate`.

### Task 10: Live data and README usage

**Files:**
- Modify: `src/mvp/data.py`, `README.md`

- [ ] **Step 1:** Run `python3 -c "from mvp.data import fetch_nhl; fetch_nhl([2023,2024,2025], 'data/players.json')"` locally (needs network). Expected: file written; `load_players` loads it without error. If the endpoint shape differs, fix `fetch_nhl` to match the live API.
- [ ] **Step 2:** Document in the README: setup, `ANTHROPIC_API_KEY`, `--sample` vs real data, how to verify presets, and the v2 list (lineup/injury tracking, news context, other sports).
- [ ] **Step 3: Commit** `docs: usage and live data`.

---

## Self-Review

- Spec coverage: setup gate (T1, T9), value formula (T3), signals (T4), draft board and needs (T5), advisor with reach/risk (T6), trade analyzer (T7), mock draft mode (T8, T9), sport-agnostic core (File Structure, constraint), data source (T2, T10). Non-goals are untouched.
- Type consistency: `Player`/`SeasonLine`/`LeagueSettings` defined in T1 and used unchanged; `value_all` returns `dict[int,float]` consumed by T6/T7; `Signals` defined in T4 consumed in T6.
- Review Focus tests are placed in T2 (trade/missing data fixtures), T3 (goalies, one season), T4 (rookie, unknown PP, mid-season trade), T5 (draft over-run), T6/T8 (LLM failure).
