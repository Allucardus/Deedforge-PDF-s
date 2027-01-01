# Deedforged changelog

**Kurt Palmer · Through 0.5.0 · December 31, 2026**

This history covers the tabletop rules, Foundry VTT system, books and adventures. Private builds and draft decisions are labeled where documented. Later entries supersede earlier rules. The latest Foundry compatibility target is **14.371**.

[0.5 series](#05-series) · [0.4 series](#04-series) · [0.3 series](#03-series) · [Early development](#early-development) · [Verification](#verification)

## 0.5 series

### Unreleased — Medium and Heavy Armor Revision

*December 31, 2026 · Foundry VTT v14*

- Medium and heavy armor no longer remove dice from Agility checks. One effective Agility Attribute die steps down (the smaller if two, exactly one if tied): d10 → d8 → d6 → d4 → RP (d4−1). Already-RP Agility rolls d4−2.
- Applies automatically to checks, attacks, defenses, initiative and encounter simulations. Skill/equipment dice, earned ranks, Marks, and injury/condition removals are unchanged.
- Medium armor retains Armor 2 and heavy armor Armor 3; heavy armor also retains −5 ft Stride (minimum 5 ft).
- Armor explanations, the Starter Rules and Universal Core playtest PDFs have been revised. This source revision is not a new packaged Foundry release.

### 0.5.0 — Unified Skill Dice and Customizable Themes

*December 31, 2026 · Foundry VTT v14*

**New Features**

- Added a modular character sheet with customizable campaign themes.
- Added genre-specific banners and color palettes.
- Added support for third-party modules to register additional themes.
- Added an integrated dice tray above the chat input, with detachable and redockable controls.
- Added Attribute Specializations and Masteries.
- Added Active and Legacy Trait management.
- Added reusable Ability Points and Weapon Points.
- Added starting equipment allocation using Starting Equipment Points (SEP).

**Rules Changes**

- Unified checks around Attributes and governing Skills.
- Skill advancement now allows players to increase die size or die quantity.
- Powers use governing Skills for checks and advancement.
- Weapon Specializations provide reusable Weapon Points for attack effects.
- Martial techniques share an effect budget based on the higher applicable rank.
- Updated Critical Boost mechanics for matching dice.
- Expanded support for charged abilities, concentration and flexible areas of effect.
- Legacy Traits retain their history while restricting advancement and acquisition.

**Improvements**

- Redesigned the character sheet header, resource trackers and navigation.
- Reorganized the Play tab and added character-wide search.
- Updated the Growth tab to support Skill dice pools and Attribute talents.
- Updated the Character Creation Wizard to support selectable starting dice pools, governing Skills and equipment allocations.
- Added party-based starting equipment budgets and configurable SEP-to-coin conversion.
- Updated the Compendium Browser to display governing Skills, Weapon Points, prerequisites and Trait eligibility.
- Added genre-based equipment filtering.
- Applied campaign themes to the Character Creation Wizard, Compendium Browser and dice tray.

**Data Updates**

- Added Attribute Specialization and Mastery definitions.
- Expanded equipment catalogs and organized equipment by genre.
- Updated governing Skill assignments for existing abilities.
- Updated compendium rules and reference material.

**Bug Fixes**

- Corrected Skill advancement when editing Marks through the Item sheet.
- Corrected inconsistencies between embedded and detached dice tray behavior.
- Improved handling of suspended equipment purchases.
- Updated automated tests for modular character sheets and Foundry v14 compatibility.

**Migration Notes**

- Back up existing worlds before upgrading.
- Cancel incomplete charged abilities before migrating existing characters.
- Use the GM migration preview to review existing characters.
- Custom powers may require manual governing Skill assignments.
- Review existing Traits, weapon specializations and ability effects after migration.

## 0.4 series


### 0.4.17 — Character sheet and GM tools

*December 29, 2026 · Foundry only*

**Improvements**

- Color-coded physical armor reduction red and mental armor reduction teal. Simplified action, reaction and healing counters while keeping manual corrections and accessible counts.
- The point picker shows costs and affordability, then asks only for details the selected effect needs.
- The boss creator fills in tier and mechanic presets. The encounter builder starts with the current party and defaults to 500 simulation trials.
- GMs can resize map counters and choose who sees each one. Players can scale their own view independently.

**Data Updates**

- Added 12 optional boss powers and eight GM-run mechanics with warnings, costs and counterplay.

**Changes**

- New counters start at about one grid square. Opening the GM manager updates older counters while preserving their centers, values and audiences. Visibility settings do not protect confidential data.

### 0.4.16 — Personal goals and traits

*December 29, 2026*

**Changes**

- New heroes choose one personal goal and four distinct traits from ancestry, background, personal goal or Universal options. There are no quotas by source.
- A goal makes two traits available to choose. Players still select five skills and three powers and use the equipment shop integrated before this update.
- Existing heroes can fill new slots voluntarily. Losing a prerequisite preserves earned Marks.

**Improvements**

- Players can record milestones before an adventure starts. The GM still approves the shared point award once per hero per adventure.

**Data Updates**

- Added 16 goals, 32 goal-linked traits and 12 Universal traits, bringing the trait pack to 55. Added trait requirements to 62 powers and specialties.

**Bug Fixes**

- Corrected obsolete two-trait instructions and adventure reward wording in 34 PDFs.

### 0.4.15 — Calendar themes

**Improvements**

- Added a dedicated calendar toolbar button, six presets, automatic genre matching and a GM appearance editor with live preview.
- Added seasonal and monthly artwork, optional lunar phases and event categories.
- GMs can share calendar structure and appearance separately without copying dates or events.

### 0.4.14 — Character creation and campaign calendar

**Improvements**

- Integrated gryvon’s nine-step character creation wizard. Existing heroes retain their items and Marks.
- Added a shared calendar with custom months, weekdays, eras and leap years. Everyone can browse. Only GMs can change dates and public events.
- The wizard recognizes eligible world items and custom compendium origins, including same-name copies linked by UUID.

**Data Updates**

- Added native packs for 17 ancestries, 16 backgrounds and 11 origin traits.

### 0.4.13 — Conditions and renamed content

*December 29, 2026 · Published across all three repositories*

**Improvements**

- Added system conditions to the token HUD and a panel showing definitions and remaining turns. Visual effects are optional.

**Data Updates**

- Added an alphabetical condition and trait reference. Revised book, setting, power and creature names, replaced selected portraits and updated ORC notices.
- Published 13 system-neutral adventures separately.

**Changes**

- Stock renames preserve identifiers and advancement. Back up existing worlds and review the GM migration preview before confirming. Imported scenes and journals stay unchanged.

### 0.4.12 — Defense, movement and recovery

*December 29, 2026 · Private playtest candidate*

**Changes**

- Measure movement cumulatively, including diagonals, then round to the nearest 5 feet. Round ties up.
- Shield Block adds a base Melee Combat die. Perfect Defense can negate one hit’s Harm per round while leaving other effects intact.
- Area attacks use one roll against each target’s defenses. Each area upgrade adds 5 feet of radius.
- Capped Recovery at 2 for base training, 3 for a relevant specialization and 4 for mastery. Removed the separate Stabilize action.
- Adopted Fortune and Threat as the generic player and GM pool names. Genre-specific labels remain available.

**Improvements**

- Encounter estimates now account for clustered targets and shared area attack rolls.

### 0.4.11 — Criticals, armor and healing

*Private rules review*

**Changes**

- Each extra matching trained die grants one bonus success, even below the challenge rating. Raw Potential and equipment dice do not qualify.
- Initiative defaults to Awareness + Perception. GMs can approve a relevant opening check instead.
- Damaging hits deal at least 1 Harm. Armor ratings range from 0 to 3. Mental armor uses the highest applicable rating.
- Failed healing checks can be retried. Each target can receive one successful physical heal and one successful mental heal per encounter. Potions restore 1 plus successes, capped by dose.
- Added language training at 10 Marks and clarified companion commands and vehicle checks.

**Data Updates**

- Updated stock descriptions, rule journals and reference tables while retaining compendium IDs.

### 0.4.10 — Rulebook consolidation

**Data Updates**

- Merged defeat and recovery into the core and themed rulebooks. Removed duplicate PDF editions and updated starter journals and GM Desk links.

**Improvements**

- Added a GM tool to refresh old PDF links.

### 0.4.9 — Boss creator and defeat

**Improvements**

- Added editable Solo boss presets and guidance for warning players and countering boss abilities.

**Changes**

- Zero physical health causes Downed. Zero mental health causes Overwhelmed. Heroes need both tracks above zero to act again. Permanent character death requires GM and player agreement.

**Data Updates**

- Expanded the reference books, settings and travel material.

### 0.4.8 — Encounter builder

*Private playtest*

**Improvements**

- GMs can simulate encounters, compare difficulty and defeat risk, adjust the party and export estimates.

**Bug Fixes**

- Corrected the defense disadvantage display from +2 to +1. Rolls already used +1.

### 0.4.7 — Starting characters and balance

*Private balance playtest*

**Changes**

- Raw Potential became d4−1 on all rolls, including initiative and defense.
- Novices start with 7 physical and mental health, one trained attribute, five trained skills and three trained powers. Higher starting tiers receive 8, 9 or 10 health on each track.
- Companions start with 7 health per track, two trained skills and one trained power. Mobs have no reaction.

**Data Updates**

- Reviewed 139 stock profiles and revised maximum health on 128.

### 0.4.6 — Combat feedback

*Private playtest*

**Improvements**

- Added critical feedback to ordinary skill checks and color-coded actions, reactions, movement and healing.
- Owners and GMs can correct action and reaction counters. Healing displays show attempts and remaining eligibility separately.
- Added a reproducible combat simulator for balance testing.

### 0.4.5 — Chat portraits and messaging

*Test build*

**Improvements**

- Added a GM-only recipient shortcut and configurable chat portraits. Plain chat uses the controlled, owned token while preserving explicit chat commands.

### 0.4.4 — Sidebar diagnostics

*Diagnostic build*

**Changes**

- Moved the free dice tray into a separate window to isolate the sidebar issue. A fresh test world worked, but the original world remained affected.

### 0.4.3 — Foundry 14 chat

**Bug Fixes**

- Fixed dice tray detection for Foundry 14’s rich-text chat editor, including popouts and editors that load late.

### 0.4.2 — Free dice controls

**Improvements**

- Added a compact dice tray with editable formulas, a calculator, modifiers and Foundry roll visibility controls.

### 0.4.1 — Shared points and approvals

**Changes**

- Both pools start at one point per player and cap at twice the party size. Points carry across sessions and reset at adventure boundaries or distinct downtime. Removed Helping Hand and clarified spending and reward limits.

**Improvements**

- Added GM approval requests, spending history and safeguards against overlapping acquisitions for the same actor.

**Data Updates**

- Added steampunk and cyberpunk point labels.

### 0.4.0 — Criticals, shared points and enemy roles

**Changes**

- Matching trained dice initially boosted rolls. Version 0.4.11 later replaced the boost with bonus successes.
- Introduced shared player and GM point pools, Mob, Encounter and Solo enemy roles, and advance warnings for boss effects.
- This build required Sequencer and JB2A for visual effects.

**Data Updates**

- Expanded boss and campaign material across genres.

## 0.3 series

### 0.3.9 — Crafting and combat effects

*Private playtest*

**Changes**

- Defense advantage applies −1 to the attacker and disadvantage applies +1. Stored defense stays unchanged.
- Advanced projects require appropriate Crafting, specialization and knowledge ranks.

**Improvements**

- Added optional attack effects, a campaign memory preview and GM access to defense and healing status.

### 0.3.8 — Compendium browser and scaling adventures

**Improvements**

- Integrated gryvon’s searchable native compendium browser. Added draggable map counters and fallback mouse-wheel zoom for players.

**Data Updates**

- Added 100 tokens for a total of 160, plus five scaling adventures with 55 actors, 20 scenes and 10 journals.

### 0.3.7 — Character identity and map tools

**Improvements**

- Added ancestry, background, two origin traits and starting languages to character creation. Added token-based chat portraits and labeled map countdowns.

**Changes**

- Set the defense die minimum to d4 for this build. Version 0.4.7 later revised Raw Potential.
- Moved standalone books to the separate PDF library.

**Data Updates**

- Expanded the transparent token library to 60.

### 0.3.6 — Adventure storytelling

**Data Updates**

- Expanded both new starter adventures with GM backstories, secrets, clues, read-aloud scenes and keyed rooms. Updated Foundry journals while preserving existing IDs.

### 0.3.5 — Starter adventures

**Data Updates**

- Expanded *The Silent Signal* and *The Museum After Midnight* with tactical maps, pregenerated heroes, creatures and separate GM and player journals.

### 0.3.4 — Native item catalog

*Private playtest*

**Changes**

- Removed the runtime `catalog.json` fallback. Character creation, learning, crafting and stock imports now read the native item compendiums.

### 0.3.3 — Compendiums and communication

*Private playtest*

**Data Updates**

- Added 577 stock entries across three item packs and 24 transparent tokens.

**Improvements**

- Added a GM migration preview, image sharing, private messaging, language support and a dice tray.

**Changes**

- Tracked physical and mental healing separately with a two-attempt limit per track. Version 0.4.11 removed the failed-attempt limit.

### 0.3.2 — Resumable character creation

**Improvements**

- Starter builds save skills and completed powers separately so players can resume an interrupted build.
- The power builder shows a live summary and missing fields. Sheets remember the active tab, expanded entries and scroll position.

**Bug Fixes**

- Resuming a starter build no longer grants the optional one-shot Marks twice.

### 0.3.1 — Character sheet and one-shot play

**Improvements**

- Integrated gryvon’s compact, expandable skill and power rows, alphabetical lists and visible edit and delete controls for owners.

**Changes**

- GMs could grant Novice heroes up to 40 bonus Marks for one-shot games.
- A trained die rolling its natural maximum and passing the check could trigger a critical. Version 0.4.0 later introduced matching dice.

### 0.3.0 — Playtest baseline

**Data Updates**

- Documented starting tiers, five base skills, three powers and the rules for initiative and round defense.

## Early development

- Established classless advancement through use, three actions per turn, separate physical and mental health, and independent power progression.
- Introduced opposed checks, round defense, reactions, armor, movement progression, specializations, mastery, crafting and companions.
- Revised starting training and optional one-shot Marks after early playtests. Added Foundry sheets, automated combat, maps and compendiums.
- Adopted the ORC notice for open rules and reserved the Deedforged name, artwork and original stories.

## Verification

These figures come from the original build reports. Automated checks do not establish live multiplayer compatibility.

| Version | Reported automated tests passed | Additional checks |
| --- | ---: | --- |
| 0.4.17 | 154 | Sheet and builder templates compiled |
| 0.4.16 | 150 | Edited PDF pages inspected |
| 0.4.15 | 147 | Six calendar views rendered |
| 0.4.14 | 143 | Combined wizard and calendar build |
| 0.4.13 | 136 | 49 PDFs opened |
| 0.4.12 | 132 | Document and native pack fixtures |

## Maintaining this changelog

- Add the newest version first. Include the date when known, affected content, migration steps and verification status. Label drafts and private tests.
- Use **Bug Fixes**, **Improvements**, **Data Updates** and **Changes** only where relevant. Preserve earlier decisions when later rules replace them.
- Record corrections here and keep matching copies in the Foundry system, PDF library and system-agnostic adventure repositories.


<details>
<summary>Archived 0.4.18 draft notes from December 30, 2026</summary>

These notes describe individual development builds. Later entries supersede earlier decisions.

## 0.4.18-local.5 — weapon specialization points (2026-12-30; draft review candidate)
- Weapon attacks roll the relevant Attribute plus broad Melee Combat or Ranged Combat. A learned matching weapon specialization awards one reusable Weapon Point per rank (10/30/60/100 Marks); equipment never gains Marks. Reallocate before each attack. Nonweapon and defense specialties retain their dice pools.
- Legal weapon effects: H +1 available Harm, maximum 4; R +5 ft for ranged/thrown (max 4) or explicitly reach-tagged melee (max 1); A one chosen legal square per point for sweep/scatter weapons (max 4); D only on explicitly duration-enabled grapples/restraints (max 4). No weapon cone/burst templates. Effort respects the same effect caps. Damage type remains weapon-defined.
- Martial techniques using weapon mastery share a single rank budget, max(ability rank, specialty rank), never two full budgets. Specialty points buy H, ability points buy its other eligible effects. Matching learned weapon specialty and broad combat Skill each earn Marks per paid action, once per attack.
- Migration preserves old specialty Marks and saved dice as legacy data, credits an existing corresponding broad Skill up to the highest old specialty Marks (not their sum), flags missing parent Skills, and retires automatic sword rank perks in favor of reusable allocations; separately learned techniques remain. Active/Legacy Trait restrictions remain.
- Updated relevant native compendium entries, roll/advancement adapters, rules cards, sheet labels, core manuscript/rules reference and all 37 books plus reference supplement (eight-page superseding appendix). 203 automated tests passed; no live Foundry session. Main and Jack’s branch remain untouched; this is for draft PR #6 only.

## 0.4.18-local.4 — reusable effects, concentration and flexible area (2026-12-30; draft review candidate)
- Ability ranks earn reusable Ability Points (1–4 at 10/30/60/100 Marks); allocate supported effects at each activation. Existing R/A/D/H/V choices become presets, not irreversible purchases. Attribute + governing Skill; no independent ability dice or P/Q spend. Standard base range 5 ft, unless inherent or a fixed creature profile.
- Each Area Point selects one distinct 5-ft square within legal range, including separated squares. 15-ft cone and 20-ft-diameter burst cost 4 points. Shared roll, individual defenses and one Harm packet per target; GM confirms shape/footprint.
- Duration can be bought only with rank points and first-turn Effort. Later Effort applies on the release round only; sustained effects use the first-round property allocation and eligible targets. Existing three-round charge and critical rules kept.
- Actual PH/MH Harm prompts the charging owner for a free concentration check; only a full Success maintains; failure loses charge and spent actions with no additional ill effect. Pending checks block release/strengthening. Primary GM validates native roll and checks ownership, handles offline actors; no extra actions or Marks.
- 10 concentration powers (six interventions/pressure, four passive wards), four reusable power families (Fire/Frost/Force Magic, Energy Projection), governing Skills, prerequisite Traits and native compendium records. Pressure max +2, wards −1 min CR 2, no stacking; no direct Harm on disruption. Existing learned powers retained.
- Consolidates the earlier local.1–.3 backend/content: unified Skill pools, fixed eight-rank Attributes and 90 talents, active/legacy Trait validation, hybrid SEP, curated themed equipment, corrected crits and charge lifecycle. See handoff and QA summary for integration gates. 198 automated checks, including native response mock, flexible allocation/shape/cap checks, owner prompts, and all v14 registration/content fixtures. No live Foundry server used.
- All 37 rules/adventure books plus equipment/talent supplement get seven-page superseding current rules reference; historical illustrated pages remain intact. No weapon point system added pending design approval. No merge to main or Jack's branches.

## 0.4.18-local.3 — criticals and charged ability playtest (2026-12-30; not pushed)
- Natural trained groups of n adjust every matching face by n−1; qualifying groups produce n−1 extra Critical Boosts after CR comparison. RP/Equipment d4 excluded; no cascading; initiative and Perfect Defense unchanged. Exact large-pool hit odds now use the matching threshold.
- Eligible non-reaction combat abilities can be charged for up to three turns; first turn normal paid action/Effort, next turns 2 then 3 actions per extra Effort. One deferred native roll and paid receipt, target/range revalidation, normal die/property caps; no multiple Marks. Actual PH/MH loss checks free CR 3 Endurance + Stamina / Presence + Resolve. Failed concentration, incapacity, invalid usage or expiration loses payment.
- Added pure lifecycle rules and simulated document/actor exchange tests for three-round release, successful/failed concentration and payment verification. Updated native book excerpts, local book appendices and rules reference.
- Local-only candidate; live Foundry (particularly synthetic actors, UI, GM/client synchronization and handoff to Jack) must be tested before merge.

## 0.4.18-local.2 — local quality-assurance candidate (2026-12-30; not pushed)
- Implemented derived Advancement/Growth queue and existing GM acquisition approval for eligible Attribute talents; validates Trait, slot, rank at confirmation, auto clears completed options.
- Corrected Attribute Marks field max to 900, locked dependent Legacy Trait growth, required complete origins before saving starter identity. Kept presentation adapter minimal for Jack.
- Fixed native Museum source/pack governing Skill discrepancies and boss Dread command name collision.
- Updated regression fixtures for the approved unified dice/rules/SEP; added focused growth and critical cases. 190/190 tests passed, none skipped, no live Foundry verification.
- Ran exact Skill/Effort/defense, injury, harm and alternative critical calculations and 5,400 seeded simulated boss fights. Quantity critical dominance flagged; no balance rule was altered. Raw data and summary in qa-results.
- Created four separate native editable review Docs in the user's DeedForged folder; all local/current rules and catalog review. No changes to GitHub main, Jack's branch, or PR.
- Install only in a copied world; the prior local.1 package and books are retained. Local.2 is not a public release.

## Unreleased draft — December 30, 2026: unified Skill dice and ability effects
- Approved design: all ordinary checks, weapons and abilities roll Attribute + relevant Skill; abilities no longer contribute separate Power or Quantity dice. Their independent ranks buy legal effect upgrades only (Range, Area, Duration, Harm, Recovery).
- Skill and specialization Rank 1 remains one trained d4. At Ranks 2–4, each rank buys one choice: increase every Skill die's size or add one die of the same size. Marks thresholds and the four-rank Skill/ability cap remain unchanged. Attribute Rank 8 progression remains a separate fixed track.
- The editable core manuscript now documents the design, Skill pools, Effort and independent Marks awards. Older release PDFs are not yet synchronized.
- Draft branch adds `scripts/unified-skill-rules.mjs`, 12 passing isolated Node tests in `tests/unified-skill-rules.test.mjs`, and `UNIFIED_SKILL_DICE_DRAFT.md` with migration stages and integration/merge gates. Legacy Skill dice are preserved; retired Power/Quantity allocations are refundable as pending ability effect points, with ambiguous builds flagged for review.
- **Not a released or integrated Foundry feature:** the existing runtime, saved characters, compendiums and system version remain unchanged. Wire and test the engine/UI/companion/content paths with the programmer before merging; synchronize the other repository changelogs with the coordinated release.

## Unreleased draft — December 30, 2026: cross-book/system consistency review
- Compared the current editable core manuscript against the v0.4.18 consolidated book collection and Foundry v0.4.17 main/draft.
- Added `scripts/unified-consistency.mjs`, the read-only `tools/review-unified-actors.mjs` preview, and 12 additional regression tests. Explicit roll Skill assignment, fixed Attribute progression, specialization selection, effect refunds, outcome wording, Attribute talent context, Active/Legacy access, and goal milestone reward checks are represented in isolated helpers.
- Stock JSON preview: 74 actors, 192 Skill/specialization entries, 96 non-Bond ability entries requiring explicit roll Skill assignment, and 130 retired P/Q points pending review. No saved content changed. All 24 focused tests pass; full package tests need the missing classic-level development dependency (127 tests pass, 14 test files blocked on import).
- The revised tabletop books use unified Skill dice and effect-only abilities; historical profiles requiring designer/GM conversion remain explicitly flagged. This is a tabletop rules-review edition, not a Foundry release.
- No main, runtime engine, schemas, sheets, packs, equipment or programmer branches modified. Continue review and coordinate live wiring before changing the release version or synchronizing published repositories.

## 0.4.18-local.1 — local test candidate (2026-12-30; not pushed)
- Unified Attribute + governing Skill checks, Skill size/quantity allocation, direct final pool choice, Attribute Rank 8 and separate PH/MH advancement preserved.
- Retired ability P/Q from new effect allocation, retained legacy snapshots and fixed NPC governing Skill presets. Added explicit governing Skills, stock and pregen/adventure migrations, and GM preview/assignment.
- Added 60 Attribute Specializations, 30 Attribute Masteries, Active/Legacy Trait backend and GM test controls.
- Hybrid party SEP resources: 4/6/8/10/14/18/24 per hero by GM resource tier, half protected; group divides remainder. Default 5 coins per unused allocated SEP, configurable 4. Native curated genre equipment packs; basic kit abstraction and meaningful tracked items.
- Added six boss power options, modeled unified checks in encounter helper, and adapted companion pools and growth.
- Local-only interim wizard adapter and sheet display changes; Jack's branch and main are untouched. See LOCAL_PLAYTEST_HANDOFF.md for testing and review gates.

</details>
