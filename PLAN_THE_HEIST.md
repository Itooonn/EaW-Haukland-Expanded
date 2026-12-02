# Haukland Expanded --- PLAN.md

## v0.3.3 --- The Grand Heist: Stealing a Battleship

**Status:** Proposed, awaiting implementation and validation. **Scope:** v0.3.3 only.

> Why build a battleship when someone else has already built one for us?

Transform Haukland into a capital-ship power through piracy rather than conventional construction. Make the greatest act of piracy in Haukland's history a playable national focus, decision and event campaign with dynamic targets, preparation, risk, diplomatic consequences, captured technology and a legendary late-game heist. Retain the Hochseeflotte domestic construction proposal as a separate future option, not part of this implementation.

## 1. Focus tree and progression

Preserve the original A Grand Flagship (`HAU_a_grand_flagship`), its Weltenfresser design and deployment. Attach nine new core shared focuses as follows. Both preparation branches are required; they are not mutually exclusive.

``` text
A Grand Flagship (existing)
  |
Why Build What We Can Steal?
  |
The Admiralty's Most Wanted
  |-------------------------------|
Eyes Across the Oceans      The Black Flag Squadron
  |                               |
Friends in Foreign Ports    The Finest of Our Pirates
  |-------------------------------|
                 The Grand Heist
                       |
             Rechristen the Prize
                       |
           An Armada of Stolen Steel
                       |
           Steal the Unstealable (late-game operation)
```

After successful acquisition, also unlock the optional reverse-engineering focus chain described below. Use the `HAU_EXP_` prefix for new IDs. Durations assume seven days per focus cost unit. Core total: 434 focus-days; optional technology chain: 154 days; 12 new focuses in total, excluding the late-game decision operation.

  -----------------------------------------------------------------------------------------------------------------------------------
  Focus ID (prefix HAU_EXP\_)   Name                           Days / cost       Prerequisite
  ----------------------------- ------------------------------ ----------------- ----------------------------------------------------
  why_build_what_we_can_steal   Why Build What We Can Steal?   35 / 5            HAU_a_grand_flagship

  admiralties_most_wanted       The Admiralty's Most Wanted    35 / 5            why_build_what_we_can_steal

  eyes_across_the_oceans        Eyes Across the Oceans         42 / 6            admiralties_most_wanted

  black_flag_squadron           The Black Flag Squadron        42 / 6            admiralties_most_wanted

  friends_in_foreign_ports      Friends in Foreign Ports       42 / 6            eyes_across_the_oceans

  finest_of_our_pirates         The Finest of Our Pirates      56 / 8            black_flag_squadron

  grand_heist                   The Grand Heist                56 / 8            friends_in_foreign_ports AND finest_of_our_pirates

  rechristen_the_prize          Rechristen the Prize           56 / 8            grand_heist + successful acquisition

  armada_of_stolen_steel        An Armada of Stolen Steel      70 / 10           rechristen_the_prize
  -----------------------------------------------------------------------------------------------------------------------------------

### Focus rewards and narrative

**Why Build What We Can Steal?** Other nations spend years constructing their battleships, exhausting their treasuries and occupying their shipyards. We need only wait until they have finished. - 25 naval XP; 5 loot; unlock Grand Heist decision category and foreign capital ship reconnaissance.

**The Admiralty's Most Wanted.** Somewhere across the oceans lies a battleship worthy of flying Haukland's flag. Our task is to determine which one. - Unlock foreign battleship target selection interface; identify eligible maritime powers; increase `HAU_naval_raiding_probability_var` by 5.

**Eyes Across the Oceans.** Establish a worldwide intelligence network dedicated to identifying valuable foreign warships. - 20 preparation; additional intelligence decisions; reduced reconnaissance costs.

**The Black Flag Squadron.** Assemble an elite squadron dedicated to Haukland's most ambitious acts of piracy. - 25 naval XP; 15 preparation; temporary naval speed and range bonuses during operation; specialized operation decisions.

**Friends in Foreign Ports.** Haukland's international connections shall provide the resources necessary to undertake its most ambitious acquisition. - 15 preparation; reduced operation costs and diplomatic exposure risk.

**The Finest of Our Pirates.** Only the most experienced sailors of Haukland shall participate in an undertaking of this magnitude. - 25 preparation; 50 naval XP; improved success chance and reduced damaged-prize chance.

**The Grand Heist.** Let the admiralties of the world remember this day. Haukland is about to commit an act of piracy that will echo throughout maritime history. - Launch operation; interactive event chain; resolve using accumulated preparation; potential foreign battleship acquisition. If no eligible target exists, defer launch safely. Unlock repeat attempts after cooldown without repeating focus rewards.

**Rechristen the Prize.** Its former flag has been lowered, its name erased and its allegiance rewritten. This vessel belongs to Haukland now. - Require successful acquisition; refit captured battleship; unlock captured foreign design; rename vessel; 50 naval XP; 5% war support. Handle damaged prizes and restoration without duplicating the ship.

**An Armada of Stolen Steel.** Our first stolen battleship was not an isolated triumph. It was the beginning of an entirely new method of building a navy. - Permanent capital ship piracy; unlock heavy cruiser, battlecruiser and additional battleship acquisition operations; grant final national spirit.

## 2. Dynamic target selection

Select eligible foreign maritime powers dynamically according to current naval strength, technology and actual capital ship ownership. Potential targets include Equestria, Griffonian Empire, Wingbardy, Hippogriffia and other eligible countries; these are examples, not guaranteed eligible targets. Never award a stolen battleship from a country known not to possess one.

  Target tier                    Potential prize            Difficulty penalty
  ------------------------------ ------------------------ --------------------
  Minor maritime nation          Early battleship                            0
  Regional naval power           Improved battleship                        10
  Major naval power              Modern battleship                          20
  Advanced maritime empire       Advanced battleship                        30
  Super-heavy battleship owner   Super-heavy battleship                     45

Validate target at selection and resolution; handle annexation, changed ownership, loss of eligible ships, war and invalid scopes. Use supported country reference storage, not a guessed numeric country variable. Ordinary heists must not bypass the legendary super-heavy operation gate.

## 3. Decision system and preparation

Reuse existing `loot` currency and piracy mechanics. Add a distinct Grand Heist decision category without duplicating existing naval raiding decisions.

-   `HAU_EXP_heist_preparation`: readiness, clamped 0--100.
-   `HAU_EXP_heist_exposure`: international exposure, clamped 0--100.
-   `HAU_EXP_heist_target`: conceptual identifier for selected country reference; use a verified event target or equivalent.
-   `loot`: existing currency.
-   Track active operation, outcome, acquisition count, restoration, cooldown, target and one-time rewards with supported flags/scopes.

  Preparation decision              Cost       Days Reward
  --------------------------------- -------- ------ -----------------
  Investigate Foreign Fleets        25 PP        30 +10 preparation
  Expand Maritime Intelligence      3 loot       30 +15 preparation
  Finance the Black Flag Squadron   5 loot       45 +20 preparation
  Acquire Foreign Naval Documents   3 loot       30 +10 preparation
  Reduce International Suspicion    2 loot       30 −15 exposure
  Prepare the Prize Crew            50 PP        45 +15 preparation

Use focus gates, cooldowns, appropriate repeat limits, upfront resource checks and deductions, no negative balances, and clear tooltips. Specify exposure accumulation, cost discounts, readiness bonuses, cancellation/refund rules and reset behavior before implementation; exact values beyond those listed are not yet approved. Do not allow repeated preparation to create unbounded benefits. Provide AI decision weights and budget limits.

## 4. Success system

Illustrative formula from the proposal:

``` text
success = clamp(round(35 + preparation * 0.65 - exposure * 0.35 - difficulty), 5, 95)
clean = round(success * 0.65)
damaged = success - clean
failure = 100 - success
```

Example: preparation 75, exposure 20, major target (20) yields 57% acquisition, 37% clean, 20% damaged, 43% failure. At super-heavy difficulty (45), the same inputs yield 32% acquisition, 21% clean, 11% damaged, 68% failure (illustrative only; legendary operation requires at least 90 preparation). Implement with verified HOI4 random weighting and arithmetic or an approved equivalent. Show actual odds in tooltips if feasible. Preparation focuses' extra success and damage benefits must be defined explicitly and not double-counted. Abandonment is a separate player choice or invalidation path, not an additional probability silently added to the three rolled outcomes.

## 5. Operation outcomes

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Outcome                             Effects
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------
  The Perfect Crime                   Acquire intact battleship; +10% war support; +75 naval XP; moderate diplomatic consequences.

  A Prize Worth Repairing             Acquire damaged ship or deferred reward; mandatory 90-day restoration; additional loot cost (TBD); increased diplomatic consequences.

  An International Incident           No ship; −5% stability; invested loot lost; victim receives retaliation options.

  The Heist That Never Was            Abandon operation; no ship; partial resource recovery; reduced diplomatic consequences; retry available.
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Failure must never permanently lock the tree. Allow retries after a balanced cooldown; no repeat focus XP or loot. Define restoration costs and refund fractions before coding. Do not grant both a deferred ship and an immediate ship. Handle loss of port during restoration.

## 6. Event chain and presentation

Create country events and international newspaper events with unique namespaced IDs, complete localisation, valid event pictures and AI choices. Use fictional narrative framing.

**International News --- A Battleship Vanishes!**

Naval authorities have confirmed the disappearance of one of their nation's prized battleships. Initial reports remain contradictory, with officials refusing to disclose the circumstances surrounding the incident.

Meanwhile, celebrations have erupted across Haukland following the arrival of a mysterious capital ship flying the nation's colors.

International observers suspect that the notorious pirate state may have committed the most audacious act of maritime theft in modern history.

Option: "Surely, this cannot be a coincidence."

Additional events: - A Most Valuable Prize --- successful acquisition. - The Admiralty Demands Answers --- diplomatic protest. - Return Our Battleship! --- victim ultimatum. - Finders Keepers --- refusal to surrender vessel. - A New Flag, A New Name --- rechristening ceremony. - The World's Most Wanted Pirates --- international reaction. - The Greatest Pirate Who Ever Lived --- Meyer-specific event; provide appropriate republican alternative or omit this leader-specific event on that route. - The Heist of the Century --- legendary super-heavy acquisition.

Use dynamic target and ship names when supported. News must reflect actual outcome; do not announce a successful theft on failure.

## 7. Diplomatic consequences

  Victim response          Consequence
  ------------------------ --------------------------------------------
  Diplomatic protest       Relations deteriorate
  Demand return            Haukland receives ultimatum
  Economic sanctions       Temporary economic penalties
  Financial compensation   Haukland can spend loot to resolve dispute
  Military retaliation     Potential war goal against Haukland
  Accept loss              No further escalation

AI response should consider strength, ideology, relations, current wars and ability to reach Haukland using verified proxies. Define costs, durations, opinion modifiers, escalation and return mechanics before implementation. Do not force a war automatically. If returning the exact vessel is unsupported, document the limitation and seek approval for an equivalent resolution. Avoid repeat compensation or duplicate retaliation.

## 8. Rechristening the captured prize

Preferred flagship name: **Gestohlene Krone (The Stolen Crown)**. Alternative names: The Black Sovereign; Schwarzkrone (Black Crown); Seeteufel (Sea Devil); König der Piraten (King of the Pirates); Meeresräuber (Sea Raider); Unrechtmäßiger Erbe (Illegitimate Heir); Weltenräuber (World Raider). Use unique names for subsequent prizes. Preserve captured hull and design characteristics where possible. Black hull, gold trim and pirate heraldry are optional visual inspiration, not mandatory new assets.

## 9. Optional captured-technology branch

Attach after successful acquisition (recommended anchor: Rechristen the Prize). Sequential prerequisites; do not require this optional chain for ordinary repeat heists.

  ---------------------------------------------------------------------------------------------------------------------------------------------
  ID suffix                         Focus                             Days / cost       Reward
  --------------------------------- --------------------------------- ----------------- -------------------------------------------------------
  reverse_engineer_the_prize        Reverse Engineer the Prize        42 / 6            Research assistance based on captured hull technology

  secrets_of_foreign_shipbuilding   Secrets of Foreign Shipbuilding   56 / 8            Naval engineering and module research assistance

  improve_upon_their_creation       Improve Upon Their Creation       56 / 8            Unique Haukland-derived battleship design
  ---------------------------------------------------------------------------------------------------------------------------------------------

Progression: steal foreign battleship → study captured technology → reverse engineer design → develop domestic improvements → produce superior Haukland warships. Tie rewards to actual captured technology where supported. Avoid generic redundant research bonuses, unsupported tech grants and downgrading existing technology. Verify design modules and hull availability for both DLC configurations.

## 10. Final national spirit --- Armada of Stolen Steel

  Target effect                                    Value
  ---------------------------------------------- -------
  Captured warship acquisition cost                 −20%
  Capital ship production cost                      −10%
  Capital ship repair speed                         +20%
  Convoy raiding efficiency                         +15%
  Naval maximum range                               +10%
  Naval experience gain                             +15%
  Future piracy operation starting preparation       +15

Description: Every great maritime empire believes its navy to be untouchable. Every great maritime empire is mistaken. Our fleet is built from their arrogance, their wealth and their stolen steel.

Acquisition cost and starting preparation are custom scripted mechanics, not assumed native modifiers. Define integer cost rounding and minimum cost. Apply starting preparation once per operation, not every day. Verify equipment-specific modifiers and avoid silently broadening them to all ships. Remove temporary operation bonuses at resolution; avoid unintended stacking with earlier milestones.

## 11. Legendary late-game operation --- Steal the Unstealable

Unlock after Armada of Stolen Steel. This is the alternative to building the Leviathan in the reserved Hochseeflotte proposal. A separate, one-time legendary success operation, with retry rules for failures.

Requirements: - At least one previous successful battleship theft. - 30 loot and 150 political power. - At least 15 dockyards. - At least 90 preparation. - Completed The Corsair Surface Fleet (`HAU_EXP_corsair_surface_fleet`, verify current ID). - Eligible foreign super-heavy battleship owner with actual eligible vessel.

Rewards: acquire super-heavy battleship; prestigious national spirit (name and exact modifiers TBD); unique achievement-style event The Heist of the Century. This is an in-mod event, not a promise of a Steam achievement. Apply diplomatic consequences, validate destination port, prevent duplicate legendary rewards. Verify special project, equipment and DLC requirements before enabling this operation.

## 12. Technical feasibility and implementation gate

Investigate these approaches in order:

1.  Actual transfer: target loses the exact vessel, Haukland receives it with its design and identity.
2.  Equivalent acquisition: target loses an eligible vessel and Haukland receives an equivalent ship.
3.  Simulated theft: Haukland receives a scripted ship and narrative/diplomatic consequences, without actual target ship removal.

Prefer actual transfer. Inspect naval transfer effects, ship capture mechanics, peace conference scripts, vanilla and EaW naval events, OOBs, scopes and effect documentation. Do not assume individual ship selection, damage, renaming, removal or tracking is scriptable. Never silently duplicate a victim's ship. If only simulated theft is possible, document precisely what is simulated and obtain approval before implementing that fallback. Do not transfer an entire navy to simulate one ship. If exact eligibility cannot be checked, disclose that limitation and seek approval for a proxy or curated targets. Apply the same checks to later cruiser, battlecruiser and battleship operations.

Support Man the Guns and non-Man the Guns; verify all other DLC gates. Validate state 659 and actual port province (previous implementation used 7463); require controlled valid port or defer delivery safely. Verify hulls, modules, technologies, variants, ship deployment and effects against installed files. No guessed scripting identifiers.

## 13. Integration and layout

-   v0.3.1: specialized cheap/conventional submarines; preserve mutual exclusivity and rewards.
-   v0.3.2: Corsair Surface Fleet, affordable escorts and loot-funded shipbuilding; preserve existing decisions and national spirits.
-   v0.3.3: capital ship piracy and captured technology.
-   v0.3.4: future carrier warfare; do not implement now.
-   Late game: self-sufficient maritime superpower through stolen technology and industrial development.

Do not require a particular submarine specialization. Preserve original A Grand Flagship, Weltenfresser and A Legacy of Piracy. Keep both Meyer and Republican trees functional. Resolve relative coordinates recursively, reserve space for future carrier/infrastructure/amphibious branches, avoid collisions, minimize crossed lines, keep preparation branches symmetrical, place optional technology chain alongside the core branch. Do not change gameplay prerequisites just to improve layout.

## 14. Alternative proposal retained

  --------------------------------------------------------------------------------------
  Feature                 Hochseeflotte (future option)   Grand Heist (primary v0.3.3)
  ----------------------- ------------------------------- ------------------------------
  Philosophy              Build fleet                     Steal fleet

  Investment              Industrial capacity             Loot and preparation

  Acquisition             Construction                    Piracy operations

  Technology              Domestic research               Captured technology

  Consequences            Limited                         Significant

  Events                  Few                             Extensive

  Ultimate flagship       Construct Leviathan             Steal super-heavy battleship

  Replayability           Moderate                        High

  Pirate identity         Moderate                        Very strong
  --------------------------------------------------------------------------------------

Do not implement the alternative in this milestone.

## 15. Execution plan for Codex

Inspect current repository, existing PLAN.md, original EaW and installed HOI4 files before editing. Reconcile any already implemented v0.3.3 content, preserve tested v0.1--v0.3.2 and never edit parent mod or base game. Suggested file areas: common/national_focus, common/decisions, common/decisions/categories, common/ideas, common/scripted_effects, common/scripted_triggers, events, history/units, localisation/english and interface only if necessary. Use actual repository conventions. Localisation UTF-8 BOM; unique keys, matching IDs, appropriate existing icons and event pictures. Record modified files and verified source paths.

Implement in stages: - \[ \] Audit engine capabilities; report transfer feasibility and unresolved design decisions before implementing materially different fallbacks. - \[ \] Implement core and optional focus layout and prerequisites. - \[ \] Implement target selection, variables, preparation decisions and operation state lifecycle. - \[ \] Implement success resolution, safe ship acquisition, restoration and retry logic. - \[ \] Implement events, diplomacy, naming and captured technology. - \[ \] Implement repeat capital ship piracy and final spirit. - \[ \] Implement legendary operation with one-time success guard. - \[ \] Complete localisation, AI, balance and static validation. - \[ \] Record manual in-game testing results and remaining blockers.

## 16. Acceptance criteria

-   [ ] Nine core and three optional focuses, correct durations and AND prerequisites; no overlaps in either tree variant.
-   [ ] Dynamic eligible targets; no theft from a country without an eligible ship; invalid target handled safely.
-   [ ] Loot and PP checks/deductions, preparation/exposure caps, cooldowns, refunds and no duplicate activations.
-   [ ] Test all three rolled outcomes plus abandonment; odds match displayed values; retry after failure; no permanent focus lock.
-   [ ] Verify actual victim loss and recipient gain where supported; no silent duplication; approved fallback if needed.
-   [ ] Damaged prize restoration, port loss, target annexation and ship loss handled without duplicate rewards.
-   [ ] All diplomatic options and AI responses work; no repeated compensation or unintended automatic war.
-   [ ] Correct captured design, naming and technology rewards; DLC compatibility verified.
-   [ ] Final spirit and custom discounts apply correctly; temporary bonuses removed; no unintended stacking.
-   [ ] Repeat heists bounded and balanced; legendary operation gated and unique.
-   [ ] Original piracy, Weltenfresser, industrial, submarine and surface fleet features unchanged.
-   [ ] Complete localisation, event text, tooltips, icons; no new script errors in error.log.
-   [ ] Static validation and manual game testing distinguished; no claim of testing without evidence.

## 17. Open decisions and development log

All reward values, probability formula and durations are proposed balance targets. Exact transfer effects, exposure increments, discounts, damage adjustments, restoration cost, retry cooldowns, refunds, sanctions, repeat heist costs and legendary prestige modifiers remain to be verified or approved. No engine implementation has been validated by this document. Codex must document verified identifiers, alternatives, test results, blockers and decisions as work progresses. Do not begin v0.3.4 until reviewed and approved. Proceed with actual implementation after feasibility checks rather than merely generating another plan.
