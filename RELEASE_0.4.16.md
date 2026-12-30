# Deedforged v0.4.16 — Character goals and four-source traits
**Kurt Palmer • December 29, 2026 • Foundry VTT 14 playtest**

## For players
In the existing creation wizard, after Background, open Goals & Traits. Choose one enduring campaign goal or custom goal with the GM. Select four distinct traits from any mix of Ancestry, Background, Personal Goal and Universal. The personal goal makes its two listed traits available; it does not grant either for free. There are no per-category quotas. Continue through the original five-skill, three-power and equipment-shop steps. A blank trait requirement is Universal; a listed one must match a selected trait. Prerequisites and normal advances remain.

Sixteen goals include accumulating wealth, protecting others, seeking knowledge, exploring, mastering a craft, justice, redemption, building legacy, freedom, understanding the unseen, healing, excellence, belonging, survival, discovery, and balance. The default 32 goal-linked traits and 12 Universal traits are native reference Items. Every one has a stock unlock. There are 62 trait-required stock powers or specialties; blank requirement on other options remains universal.

Use the **Personal story goal** scroll icon beside the shared point bars to log progress. Keep the goal through multiple adventures; choose a campaign milestone or an adventure-specific milestone. GM awards the existing +1 shared player-pool point only once per hero per adventure. Notes do not award points. Agree on major changes to a character's goal and identity with the GM.

## Programmer handoff
Based on Main after PR #3, merge commit 018df82285617b66640881bfbb721796faf7bf7f. Existing nine steps, creation/power/shop transaction code and visual layout preserved; only the origin step, shared identity validation, item eligibility, and small identity/item sheet fields extended. Actor data adds originTrait3/4, originSource3/4, personalGoal. Origin Trait Items add category and goalIds. Original UUID links and actor-owned entries remain. Native pack Item IDs stay stable. Existing actors retain learned items and Marks, with no forced rebuild. The character-sheet rewrite may consume existing actor system fields and identity helpers; no separate advancement subsystem.
- Read scripts/character-goals.mjs, scripts/identity.mjs, scripts/starter-plan.mjs and scripts/point-pools.mjs first.
- Normal melee/ranged mastery remains character-owned; matching trait is checked before gated specialization/mastery benefits are used.
- 150 automated tests passed. A live Foundry v14.371 smoke test, including player/GM permission and sheet layout, is still required. Back up worlds before updating, since new native pack contents and new fields are introduced.

## Books
Current five-page reference: Deedforged_Character_Goals_and_Traits_v0.4.16.pdf. Rulebook and adventure corrections distinguish enduring personal goals from adventure milestones. Older running headers reflect original playtest pages; the new appendix supersedes prior origin-trait rules.
