# The Hochseeflotte: Haukland's Grand Armada

## Scope and integration

Domestic capital construction is an additional v0.3.3 development milestone beside the existing Grand Heist. The launcher version is unchanged until release validation. The original Weltenfresser focus, its prerequisites, technology grants, variant and OOB are unchanged. Both political trees share the new branch. Beyond the Weltenfresser is a direct child of A Grand Flagship, six columns to its left. Guarding Our Carriers retains its existing exclusion with the heist. The new domestic program introduces no exclusion. A Legacy of Piracy still uses The Grand Heist as its capital branch prerequisite.

## Focus progression

| Focus ID (HAU_EXP_ prefix) | Days | Rewards |
|---|---:|---|
| beyond_the_weltenfresser | 35 | 50 naval XP, two dockyards in state 659, development program and capital contracts. |
| oceans_predators | 42 | Seeadler design, cruiser range and cost improvements, procurement. |
| schlachtkreuzer_program | 56 | Donnersturm design, raider speed, heavy attack and fuel improvements, 25 XP. |
| high_seas_raiders | 56 | Deploy both raiders, 50 XP, +5 raiding probability, convoy efficiency, range and Donnersturm procurement. |
| floating_fortresses | 42 | 25 XP, battleship armor and organization, imported plates. |
| haukstahl_initiative | 56 | Two dockyards, armor improvements and one 100% naval_armor research bonus. Class-specific repair component pending. |
| successors_of_the_weltenfresser | 70 | Weltenfresser II design and deployment, battleship heavy attack, 50 XP and procurement. |
| hochseeflotte | 70 | Both raider and battleship capstones required. Consolidate bonuses, 75 XP, 5% war support, +5 raiding probability and modernization. |
| leviathan_project | 70 | Also requires Corsair Surface Fleet, 15 dockyards and the home port. Two dockyards and one naval breakthrough point assist the existing project. |
| sovereign_of_the_seas | 70 | Gate on the super-heavy equipment path and port. Leviathan design, 100 XP, 10% war support, five construction contracts. |

The two arms can be completed in either order. The first focus grants the program spirit. Class-specific improvements use focus-granted technologies without research-tree positions. The final focus for the fleet removes intermediate technologies and replaces the program spirit. Naval organization uses fixed additions of 4 or 5 against EaW base values of 40 or 50. Final heavy-cruiser cost is −10%; heavy and carrier hulls receive −15%. Final class armor and range are 15% and fuel consumption −10%. The fleet-wide repair modifier is 15%. The original heist spirit can coexist; its applicable country/equipment modifiers will stack with this program. Combined production discounts and late-game naval range need balance testing.

## Designs, deployment and DLC

| Design | Man the Guns | Legacy |
|---|---|---|
| Seeadler | ship_hull_cruiser_1, medium battery, cruiser engine and cruiser armor | heavy_cruiser_1 |
| Donnersturm | ship_hull_heavy_1, heavy battery and battlecruiser armor | battle_cruiser_1 |
| Weltenfresser II | modern_ship_hull_heavy unlocks ship_hull_heavy_6. Heavy battery III, battleship armor III, improved fire control, AA III and an additional heavy battery | advanced_battleship and modern_battleship required. The latter references undefined battleship_6 in the installed EaW. The approved interim design upgrades battleship_4 with gun, armor and engine improvements. |
| Leviathan | sp_naval_super_heavy_battleship enables ship_hull_super_heavy_1 and ship_armor_shbb. Super-heavy batteries, fire control, AA and heavy propulsion required. | The same project opens heavy_battleship2, enabling SH_battleship_2. Both completion and research are required. |

Unique design flags prevent duplicate focus-created variants. Each ship has a separate OOB per DLC mode. Every OOB references its matching variant by version_name, owner HAU, and destination 7463. Every deployment uses a scripted effect that rechecks the port and design. Focus deliveries require port control throughout. Procurement cancellation refunds the contract. No change to HAU_battleship_spawn. The decision sequence is unique; unlocking a producible design also permits normal construction through the game's production interface.

## Contracts

The existing HAU_naval_raiding category handles all contracts. Required loot is checked and debited on activation. AI keeps eight loot in reserve. The port trigger checks state 659, control of province 7463 and an existing naval base in that province. Procurement and Leviathan stages share one exclusive slip and a 30% national dockyard-output penalty. This is a scripted industrial commitment. In comparison, the existing destroyer and cruiser contracts cost 4/6 loot for 70/100 days.

| Contract | Loot | Days | Minimum dockyards | Cooldown days |
|---|---:|---:|---:|---:|
| Salvage Heavy Naval Armaments | 4 | 45 | 3 | 90 |
| Import Naval Armor Plates | 5 | 60 | 5 | 120 |
| Commission a Seeadler | 10 | 180 | 8 | 180 |
| Commission a Donnersturm | 15 | 240 | 10 | 240 |
| Commission a Weltenfresser II | 20 | 365 | 15 | 365 |
| Modernize the Battle Fleet | 5 | 60 | 8 | 120 |
| Overhaul the Flagship | 5 | 60 | 10 | 90 |

Armaments grant 50 naval XP. Plates reduce heavy and carrier hull costs by 10% for 120 days. Modernization improves refit speed by 20% for 120 days. Overhaul is defined but gated while the scope of its repair bonus is awaiting approval. The installed repair_speed_factor affects the navy. There is no verified capital-only repair modifier.

The five project stages require 15 dockyards. Keel (60 days), citadel (90), batteries (90), propulsion (60), and commissioning (30) cost 5 loot each. Country flags record completed stages; timed decisions hold the active stage. Losing the port, required capacity or technology refunds the active stage, releases the slip and leaves completed stages intact. The final stage records permanent completion and deploys the ship once. A repeat contract cannot start while its timed decision is active. No stage bypasses the existing special project.

## Events and prestige

Country events hau_armada.1 through .7 announce the program, Haukstahl, Weltenfresser II, the battle fleet, the proposal, the first keel and commissioning. News event .8 announces actual commissioning. Narrative events carry no repeatable ship rewards.

The Leviathan OOB requests pride_of_the_fleet = yes. Installed vanilla on_pride_of_the_fleet_sunk receives the owning country and the attacker. It exposes no documented individual ship identity. Players can reassign pride. Using this callback or a battleship count to remove a Leviathan-specific spirit risks identifying another vessel. A custom prestige replacement and loss event are pending an agreed tracking rule. Native designation requires runtime verification, including an existing pride and the legacy DLC path.

## Source audit and files

Installed sources: C:/Games/Hearts of Iron 4/documentation/{effects,triggers,modifiers}_documentation.md, interface/eventpictures.gfx, common/on_actions/04_mtg_on_actions.txt; ../1826643372/common/{national_focus/HAU.txt,technologies/MTG_naval.txt,technologies/MTG_naval_Support.txt,technologies/naval.txt,technologies/griffon_tech.txt,technologies/zebra_tech.txt,special_projects/projects/naval_projects.txt,units/equipment/ship_hull_heavy.txt,units/equipment/ship_hull_cruiser.txt,units/equipment/modules/00_ship_modules.txt}, history/states/659-Haukland.txt and history/units/HAU_battleship_spawn.txt. Verified identifiers include add_breakthrough_progress, specialization_naval, is_special_project_completed, set_technology, repair_speed_factor, refit_speed, navy_capital_ship_attack_factor, load_oob and any_province_building_level.

New files: HAU_EXP_hochseeflotte.txt under common/national_focus, common/decisions, common/ideas, common/scripted_effects, common/scripted_triggers, common/technologies and events; localisation/english/HAU_EXP_hochseeflotte_l_english.yml; history/units/HAU_EXP_{seeadler,donnersturm,weltenfresser_ii,leviathan}_{mtg,legacy}.txt; this document. All implementation is additive. Existing Grand Heist and baseline files were not edited during this milestone.

## Validation and outstanding checks

Static coordinate resolution from each political tree's three roots found all ten focuses reachable. The new coordinates span x −47 to −45, y 6 through 12. None of the new focuses shares a cell with another reachable focus. Focus costs sum to 567 days. Checked brace nesting, module and hull identifiers, technology identifiers, eight OOB references, event pictures, event text keys and localisation BOM EF BB BF. No repository layout validator was found.

Runtime acceptance remains open. Inspect the error log on both DLC paths, check design classification and production cost in the designer, verify hidden technology removal and both completion orders, test the shared slip and capacity refunds across save/load, confirm variant identity and port arrival, and check the native pride when a prior flagship already exists. In particular, compare the MtG heavy cruiser price before and after its subunit cost modifier. Commission a second ordinary contract and confirm that the Leviathan decision never repeats. No in-game run is recorded.

Final static pass verified all four MtG designs against the module categories permitted by their installed hull slots, following parent and archetype inheritance. All eight OOB hull and variant-name pairs matched their design effects. The twelve decision blocks have English names, descriptions and reward tooltips. The five stage flags form an ordered sequence costing exactly 25 loot over 330 days. Final script nesting passed.
