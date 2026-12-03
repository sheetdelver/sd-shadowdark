# Shadowdark module architecture

## Optional item naming and sharing

[ADR-0010](adr/0010-item-naming-and-chat-sharing.md) adds `treasure/name` and
`actors/[id]/items/chat` through the public module routes. Naming draws the three
exact native name tables with the existing caller-bound resolver and SDK rolls;
the UI applies the suggestion only on explicit Apply name. Catalog availability,
source revalidation and existing tool lifecycle govern the control.

Owned-item sharing reuses caller lookups, prepared card models and sanitized
informational descriptions. It posts a public SDK chat card with character
speaker attribution, excluding actions, diagnostics and alternate identities.
Unidentified items omit mechanics/effect summaries. Owner/source/context checks
precede posting; a durable request receipt prevents duplicate retry dispatch.
The shared card footer handles feedback and retires stale callbacks. No inventory
writes, independent chat UI, Core change or compatibility bump is involved.

## Character Creator

The current rules-guided flow enforces source-defined level award entitlements,
language pools and ordinary spell counts in the UI and server. Grant spells are
filtered with existing eligibility helpers and share exact-identity duplicate
checks with fixed/ordinary spells. `creator-spell-progression.ts` assigns ordinary
selections to each tier's earliest native level allowances using the existing
advancement delta helper. The UI exposes all levels and tiers in one progression table, gates subsequent choices, and keeps selected spells visible. The server validates
intermediate progression and acquisition-level grant eligibility as well as final
totals. Known picker rows are disabled, and invalidated selections remain removable.
`creatorAwardAllocation` matches awards to
Class/Patron entitlements; missing rows never mean unlimited choices. Valuables
are bounded draft data converted to native Basic/Gem Items, and rich-text notes
use public SDK sanitization. The review stays procedural with final values. Planner issues carry field/choice
targets for local validation; bounded numeric editing prevents invalid drafts.
Verification failures expose the exact owner-readable marked Actor and bounded
differing field paths without relaxing completion or allowing replay.
Forward navigation reuses current planner errors; stage tabs cannot bypass required
entries, and Back remains available. Background/alignment are required at every
level; Level 0 is excluded from adventuring Class choices by exact identity.
No general base/total selector or no-op review banner remains. Constant additive
numeric reconciliation stays internal. HP dice use the existing advantage helper,
per-level Class dice and first-level CON; constant bonuses prepare once. The HP
UI keeps one input/roller block per level and calculates the full starting total
automatically. Relevant rule-input changes invalidate the old total; increasing
level keeps earlier rolls and adds required entries. Per-level Max uses the native
hit die and the same HP calculator. Starting gold reuses `GoldRollSection` and
`advancement.STARTING_GOLD` with staged Add/Cancel behavior. Table dropdowns map
rolled totals to result ranges while preserving the original total. Generator
uses the Creator’s continuous paper surface around its existing controls.


[ADR-0005](adr/0005-character-creator.md) implements a separate player tool for
transcribing paper characters at levels 0–10, with optional rolls and a final
prepared review. Its
[workflow audit](audits/2026-10-23-character-creator-workflow.md) maps reuse of
existing creation/advancement, grant, language, inventory and preparation helpers.
The creator keeps source values distinct from paper totals, does not extrapolate
native spell progression beyond available rows, and creates the completed Actor
through one reviewed dispatch with outcome recovery. Existing creation routes
remain limited to levels0/1 for Generator compatibility. The original creator implementation had no SDK/floor/version change; the
subsequent shared-header adoption below raises the UI requirement.

Shared header/UI correction was accepted. The October 25 rules-guided Creator
refinement in ADR-0005 supersedes permissive transcription allowances. `ui/components/ModulePageHeader.tsx`
supplies content and theme tokens to Core SDK3.8/UI3.6 `PageHeader`. All four
dashboard tools and ActorPage use it; sheets omit the tool heading. ActorPage
owns the sole navigation bar outside the centered sheet. ShadowdarkSheet and
ShadowdarkPaperSheet render character content only. The page uses a 1280px
maximum container, with no additional width cap inside the tabbed content.
The sheet meets navigation with no top gap and sizes only to its content.
Only the transparent page canvas has a viewport minimum; sheet panels do not
grow to fill unused space. Dock clearance remains outside the sheet background. The paper view has no outer black
frame or inset canvas; content padding and individual field borders remain.
Core owns both rows and responsive layout. Creator discard and Importer Back callbacks
and Generator actions retain their existing handlers. No per-page navigation
markup or mutable header registry is needed. The UI floor rises3.3→3.6; Core
application floor and CI/release now align on Core0.22.3 (October31). API floors remain module-api1.7.0/UI3.6.0.

`logic/character-creation.ts` owns bounded draft/wire contracts and numeric
reconciliation; `logic/creator-awards.ts` supplies shared source requirements and
exact table groups. The request-local server planner resolves readable sources,
validates independent choices, prepares final numbers and fingerprints the entire
intent/source/context. The wizard reuses collection lifecycle, selectors, stat
allocation and SDK confirmation. Its compendium selector opts into ModuleDialog.

Public routes are `characters/creator/prepare`, `roll`, `hp`, `create` and `status`.
Prepare/HP never write documents; optional dice use the request roll runtime.
`creation-operation.ts` persists caller/world-bound bookkeeping before one Actor
create with all Items. Exact positive primary-source marker evidence can settle
uncertain receipts without writes; absent/ambiguous/changed evidence cannot.
Confirmed create/explicit recovery responses navigate directly to the Actor sheet;
uncertain responses retain recovery without redirecting.
Generated document IDs, native defaults and canonical legacy/modern effect
migration are the permitted source-comparison normalizations, including the
verified v14 permanent-duration replacement for explicitly all-null legacy
duration fields. Timed/unknown duration data remains significant. Fresh Creator
visits omit complete historical receipts, while pending receipts retain recovery; nested native
references and array order remain significant. Queues serialize one process;
no distributed CAS or public SDK idempotency guarantee is claimed.

See [creator rules and limitations](rules/character-creator.md). User acceptance
and the withdrawn extra shell-discard gate are recorded in ADR-0005. Persistent
editable drafts and arbitrary effects remain excluded. The October 27 corrective
spell table and casting-source diagnostics have isolated and user acceptance
evidence. Core 0.22.2 resolves the reported stale Knight casting grant; no native
source repair or module casting exception is required.

## Optional HUD sheet settings

`module/ui.tsx.settingsTabs` optionally exposes the existing Single page/Tabbed
preference through Core SDK3.7/UI3.5. The module owns semantic `SheetSettings`
content and behavior; Core owns presentation, controls, modal/tab navigation,
lifecycle and error handling. The tab is labeled Shadowdark.
`ui/settings/sheet-view-preference.ts` retains `shadowdark_view_mode`, shared
across worlds/accounts in this browser/site, and makes the actual sheet and panel
reactive consumers of the same persisted value. Reset removes only that key;
failures keep the old mode and present errors. The panel checks its abort signal.
The original sheet button remains on older Core, so no floor/version/workflow
change is needed. See [ADR0004](adr/0004-optional-hud-sheet-settings.md) for archive
verification and completed operator acceptance. Existing native world settings stay
read-only under their current contracts.

## Existing presentation and rules

`module/ui.tsx` declares `assets/presentation.css` through the public stylesheet
contract. Scoped management-dialog rules restore the established paper/serif/
border treatment around `ModuleDialog`; compact cards retain their proportions.
Picker width and tablet header sizing are presentation-only.
See [ADR-0003](adr/0003-preserve-module-presentation.md) and the
[whole-UI review](audits/2026-10-20-presentation-regressions.md). Shared focus,
overlay suspension, current preparation and persistence remain authoritative.

**Automatic completion correction (October 19):** SD02-N14-01/02 pass offline
and targeted native v14 checks. The existing caller Actor projection now joins
the shared Actor queue and refreshes only that caller's owned advancement
receipt. A fully dispatched operation with exact final primary source and all
confirmed grant IDs settles automatically; zero-write attempts retire using the
existing policy. This is local bookkeeping, with no Foundry writes or new
world cache. Uncertain/partial/mismatching source remains blocked. A boolean
`advancementPending` exposes review on either sheet independently of XP without
leaking another caller's receipts. Review loads its original request directly,
not a new level's Class/Patron prerequisites. Invalid selection shapes/references
return typed validation errors. See the [native evidence](audits/2026-10-19-adr-0002-native-acceptance.md#automatic-completion-correction-and-native-recheck).
The selected native13.351/14.367 acceptance is complete; Core/SDK are unchanged.
Recovery controls now have explicit field/button/focus/disabled styling, spaced
review actions and long-text wrapping. See the [final closeout](audits/2026-10-19-adr-0002-native-acceptance.md#v13-completion-and-final-closeout--october-19-2026)
for the UI-only delta and native evidence qualification.

**Corrective implementation (October 19):** R1b's acknowledgement and receipt
separation and R2/R3 remain covered. SD02-R1a-R1 removes old-source equality from
proven zero-write retirement, preserving independent Actor edits and requiring
fresh preparation. CI now invokes all 17 maintained source suites with the pinned
native reference. The original review and corrective evidence are recorded in
[SD02-R1a-R1](audits/2026-10-18-spellcasting-and-native-parity.md#sd02-r1a-r1--zero-write-actor-edits-still-block-restart-p1).
Native D6/final D7 and the selected A02 matrix are complete; see the final ledger above.

**Completed follow-up (October 19):** the post-release 0.9.5
[native parity audit](audits/2026-10-18-spellcasting-and-native-parity.md) and
[ADR-0002](adr/0002-native-data-and-behavior-parity.md) cover newly observed
actor-data omissions, alternate spell lists, owned-spell accounting and selection
safety, plus action phases, Potion identification, NPC focus/outcomes and language
fields (SD02-01–13). The audit includes bounded matching native-method controls,
a model coverage matrix and separately scoped F01–F06 feature proposals.
ADR-0002 is completed within its selected scope; F01–F06 remain deferred. The released0.9.5 gap descriptions below
are historical baseline; current corrections are recorded here and in its checkpoint record.
Independent review of `dbbe93f2` identified SD02-R1–R3. Corrective checkpoints now
verify durable advancement completion/recovery, final creation spell validation
and current facts in mounted spell management through offline regressions.
See the [review findings and corrective checkpoints](audits/2026-10-18-spellcasting-and-native-parity.md#independent-implementation-review--october-18-2026).
The older acceptance below remains scoped evidence, not a claim that every
historical actor or spell-management workflow has been validated.

**Current status (October18, completed):** ADR-0001's selected native alignment,
resource cards and G8 adoption are accepted on actual Foundry13.351/14.367 with
native Shadowdark4.0.6 and Core0.19.2. The [final ADR closeout](adr/0001-native-alignment-and-resource-cards.md#final-native-v14-acceptance-and-closeout--october-18-2026)
records evidence and retained qualifications. Explicit feature deferrals and
CG-4/6/8 remain separately qualified; historical pending text is not a new queue.

The [adoption evidence](audits/2026-10-15-native-alignment.md#core-0192-adoption-implementation--october-18-2026)
separates controlled results from the completed native acceptance. Resource dialogs
clear floating tools at active layer160 and lower to90 while suspended beneath
the shared SDK roller/confirmation. Phone footer actions remain reachable while
the host retains its shared dialog focus/lifecycle.

`info.json` is the compatibility authority. Its Core floor is **>=0.24.0**;
the CI checkout, reusable release workflow and `core_ref` select **v0.24.0**.
Required contracts are module API `>=1.8.0 <2.0.0`, UI API
`>=3.6.0 <4.0.0` and roll-engine API `>=1.0.0 <2.0.0`.
The host's aggregate SDK version is informational and has no manifest field.
`info.json` owns the module release version; SDK/API versions do not change
with a module point release.

Initialization warms the runtime-backed registry. The adapter then prepares
Actors deterministically for sheets, cards and rolls without writing derived
values back to Foundry. Preserve explicit NPC AC rather than deriving it from
Player equipment rules. Combat stat suggestions are defaults; saved GM choices
take precedence.

Core owns authorization, world/session lifecycle and shared chat/media/dice
presentation. Generator/importer pages own only their resource loading and
Actor-specific operations. Spell-description references are not starting
inventory; do not convert linked templates into owned items implicitly.

## Caller spell preparation

`logic/spell-model.ts` supplies owned Item-ID rows, exact identity/list/grant
inputs and explicit known/unavailable progression limits. `callerLookups` reads
only the selected Actor's bounded dependencies through public caller capabilities;
these never enter the registry. The sheet's caller-view route uses the same
preparer as actions, compares source reviews around awaited reads, and rejects
stale results. ActorPage retires responses by Actor, caller, role, world and
connection; public Item/context events refresh dependency results.

Advancement uses the exact alternate list, the Actor Class's own table and native
planned/active grants. Mandatory tier choices are validated before all writes;
missing catalogs and invalid progression do not waive choices. HP/XP computation
is unchanged. Generic Core preparation remains synchronous and user-invariant.

The spell picker consumes `derived.spellModel` owned rows and the shared caller
spell catalog. Management sends exact additions and owned Item-ID removals to
`actors/:id/spells/manage`; it never subtracts the catalog from inventory. The
server validates the reviewed source, list, tier, progression limit and native
source filters before writes. Adds run first and stop removal on failure or
uncertainty. Durable module operation receipts preserve confirmed identities;
unknown creates require explicit inventory review. The process queue is not a
distributed transaction. Partial receipts from another process require fresh
review; completed receipts never repeat their writes.

`fetch-pack/spells` and `spells/list` use one catalog over readable declared packs
and caller-visible world Items. The collection store retains rows plus explicit
partial-source warnings/retry, under its existing world/caller/context lifecycle.
Native `sourceFilters` is a world Array (default[] proven4.0.0–4.0.6) read from
Core context, filtering choices by native source title without changing owned
items. Known exact undeclared-pack reads and catalog discovery are separate.
The picker uses ModuleDialog, shared range/duration facts and separate owned
removal/addition controls. Search survives refresh; authority changes retire intent.

## Known spell workflow gaps in 0.9.5

Casting actions are shared, but spell management is not yet a unified model.
`SpellsTab` derives class sources/counts/limits; `SpellSelectionModal` represents
selection by catalog UUID; adapter/server level-up uses another class/list path.
The current picker omits source-less owned spells, collapses duplicate origins
and can derive removals from missing catalog rows. Add failures do not stop its
subsequent removals. These are SD02-03–07 correction targets, not supported
inventory semantics. Paper/tabs/cards must retain owned Item identity and the
same source-based availability reasons in the proposed replacement.

Native casting eligibility comes from active grants. A class's casting ability,
its alternate spell list and its progression table serve different purposes.
Knight of St. Ydris uses the Witch list with Knight's own spells-known table;
current advancement ignores that list override. Missing Class references on a
Spell and missing casting grants on an Actor need separate diagnostics and a
proven repair disposition, not class-name or spell-name inference.

Current synchronous lookups use declared pack data. Public Core 0.19.3 supports
caller world/embedded reads and exact known, present compendium UUID reads;
connecting these bounded dependencies to preparation is module work to prove.
Arbitrary pack catalog discovery is a distinct capability question. Native
`sourceFilters` is not yet declared/consumed by the module. The existing world
Array-setting contract can support it without inventing a settings transport.

These statements describe observed current gaps. Proposed remedies, acceptance
and historical-data qualifications are owned by ADR-0002 and its active audit.

## Native language inventory and creation choices

`logic/languages.ts` projects stored rarity and validates exact fixed grants plus
separate ancestry/class/common/rare pools. Unknown rarity is explicit. Counts
come from native Class/Ancestry fields; there is no inferred Common/INT allowance
or Background pool. A nonempty selectOptions array with select0 grants nothing.
Native Number/Array initial values are0/[]; invalid/required unavailable inputs
block creation instead of providing a guessed rule. Fixed/restricted refs resolve
exactly through the caller, separate from browsing/discovery.

The caller language-plan route supplies one bounded form plan and current readable
rows. Generator and advancement use it with the shared generation lifecycle and
accessible choice controls. The module creation route validates assignments before
public SDK Actor creation; advancement validates before HP/XP/items and checks its
Actor source/context again. Existing languages survive advancement.
The guided Details picker uses these allowances under the user-selected
[ADR-0003 policy](adr/0003-preserve-module-presentation.md), superseding its
previous unrestricted editing. Common/Rare headers include fixed and homogeneous
restricted grants; mixed pools retain independent counts. `allocateLanguageInventory`
matches each UUID to one slot. Inventory mode always browses the full authorized
catalog, even for fixed-only characters. `languageEditingPlan` permits replacement
of fixed defaults and homogeneous pools within their native Common/Rare totals.
Mixed/unknown-rarity grants retain explicit allocation rather than guessed quotas.
Custom, unreadable and excess existing languages survive unless explicitly removed.
Effects are displayed separately. This differs from native's unrestricted ordinary
editor; it does not claim native inventory quotas.

`languages/plan` with `mode: inventory` returns the owner-authorized Actor's current
inventory and a stable review of its exact source/allowances. `languages/manage`
rechecks owner, context and review under the Actor queue, then validates and sends
one primary Actor patch. The UI submits exact UUIDs; IDs are not routine labels.
Unchanged saves are no-ops. Changed context/source retires draft intent; an
unconfirmed write requires refresh, never automatic replay. External native edits
are not made atomic with the final patch. Actor identity exposes current
caller-readable language rarity/labels.

## Released0.9.5 action and language baseline before ADR-0002

The released baseline executor spent limited uses after the result, despite native
spend-before-roll/chat ordering. Potion use posts before identifying and updates
only the identified flag; native also swaps name/description and enables effects.
Incomplete consumption therefore leaves inconsistent source. NPC spell failure
inherited the Player focus exemption. Shared outcome evaluation treats
a zero critical-success threshold as always successful, while native disables it.
SD02-09/10/11/13 define corrections and ordered-state/failure evidence.

Registry and language UI infer rarity from names, ignoring `system.rarity`.
The general language-limit helper also infers allowances from nonempty pools and
combines restricted choices. Native fields already provide explicit counts and
separate class/ancestry pools; ordinary language editing has a distinct contract.
SD02-12 plans one field-based projection and validation path across consumers.

New controlled comparisons match native defaults for 31 weapons, 69 physical
item slot records, nine no-effect armor configurations, four mixed inventory/coin
configurations and nine ordinary roll outcomes. These are bounded source/method
comparisons; they neither establish whole-system parity nor replace A02 native
acceptance. The twelve existing offline suites pass despite the new defects.

## Initiative

Preparation exposes `derived.initiative.value` and `derived.initiative.advantage`
from Player DEX or an explicit NPC modifier, initiative bonus and supported
numeric effects. Native 4.0.6 source fields include
`system.roll.initiative.bonus` and `system.roll.initiative.advantage`.
A modern zero advantage overrides legacy advantage arrays. Keep signed zero
explicit in the formula, such as `1d20+0`.

Core resolves a saved GM override first, then the module formula, then its
generic fallback. A GM reference must exist on the current prepared Actor;
`@derived.initiative.value` is the prepared modifier path.
The SDK roller frame displays the resolved formula/audience read-only and
returns a roll choice or final manual total. It does not execute native
Foundry browser hooks or import the sheet's bonus/audience controls into the HUD.

## Source, prepared view and identity

Native authority is released Shadowdark 4.0.6 (`release-4.0.6`). The adapter
prepares one module view from serialized source and publishes it as `derived`
(`computed` is an alias of the same object). It is SheetDelver's preparation of
native rules, not native browser-prepared data. Preparation never mutates source:
raw items, effects and reference fields stay as Foundry stored them.

- `logic/effects.ts` reads ActiveEffects in both shapes: Foundry 14
  `system.changes` (string `type`, `phase`, `priority`) and legacy top-level
  `changes` (numeric `mode`). When both are present, `system.changes` wins, as in
  Foundry 14 `migrateData`. Owner-qualified refs (`ActiveEffect.<id>`,
  `Item.<itemId>.ActiveEffect.<id>`) address writes; the serializer writes the
  effect's own shape and keeps unknown change fields. Suppression (stashed,
  unequipped Weapon/Armor, unidentified), transfer and situational state follow
  native `ActiveEffectSD`.
- `logic/actor-preparation.ts` follows `PlayerSD`/`NpcSD`: `base` → `value`
  migration, `initial` then `final` effect phases ordered by priority, bounded
  Player modifiers (−4..+4), explicit NPC modifiers and AC, native best/bonus
  armor AC, slots `10 + effects + max(0, STR − 10)`, spellcasting classes and
  initiative. Effects on `system.bonuses*` and `system.attributes.ac` are
  rejected as in native `applyRules`.
- `logic/formula.ts` resolves numbers, `@path` references, arithmetic, rounding
  functions and dice terms without `eval`. A missing reference is a failure with
  a diagnostic, never zero.
- `logic/roll-keys.ts` ports `_getActiveEffectKeys` for `system.roll.*` selectors
  (ADD, then MULTIPLY, then OVERRIDE). Situational effects are listed as options;
  the roll UI does not select them yet.
  Reference diagnostics for these selectors use completed Actor roll data, just
  as action preparation does. A later effect may supply the referenced value
  (for example, Destined Die). Initial/final application order is unchanged;
  genuinely missing references still appear on their Effects rows.
- `logic/identity.ts` parses exact UUIDs. Views carry structured references
  (`{ kind, pack, documentType, id }`) with prepared labels. Core 0.19 keeps
  canonical source strings in Actor responses and adds a separate,
  caller-filtered `referenceLabels` map (Core 0.18 rewrote `Compendium.` strings
  into names); the sheets and cards present the prepared labels, so neither
  response shape shows a raw UUID or loses a label. Editors send diff patches and
  never echo reference fields. A terminal ID or name is never treated as an
  identity. Prepared labels come from user-invariant preparation, so a label for
  a reference held by a visible Actor is part of that Actor's projection.

The registry indexes declared packs only (including the `shadowdark.monsters`
Actor pack). It is a system-level warmed projection used for user-invariant
preparation lookups. `attach` (a new runtime) and `refresh` (a world-context
change) start a new generation: a load from an older generation cannot publish,
and the previous projection keeps answering synchronous lookups until the new one
replaces it whole. World and embedded documents are always read through
`req.runtime`, so Core's caller projection applies; the shared resolver serves
declared compendium UUIDs only.

Compendium content reaches callers under one policy, `server/access.ts`: Core's
effective native pack capability for the calling user,
`req.runtime.access.canReadPack(pack)` (module-api 1.5). It applies to every
pack, as the world's compendium ownership configuration sets it, and to every
serving path: `document/[uuid]` and every other caller-bound resolution
(`resolveDocumentFor`, `resolveReadable`), `fetch-pack/*` collections, the
`index` route and Core's `/api/system/data`, bestiary list and cards, class spell
lists, level-up sources and table draws, effect choice options, the generator and
the importer. Rows are filtered after the awaited cache read and single documents
are checked before and again after it, so a revocation applies to warm caches at
once and a GM's earlier read is never served to a player. There is no system-level
serving path and no fallback: a runtime without `access` reads no pack content.
A collection whose rows are all unreadable is refused (403). Core 0.19.2 applies
native role ownership on both Foundry 13 and 14 (a Player reads packs that grant
`PLAYER: OBSERVER`); the module adds nothing to Core's answer.

`getSystemDataForUser` (the host hook behind `/api/system/data`, also served by
the module `index` route) builds the caller's name index and class titles from
the caller's own `compendium.findAll` reads, rechecks each row against `access`,
and adds the native rule tables. It never returns the warmed projection. The
legacy `getSystemData` remains for Core's full-GM path.

Effect keys follow native 4.0.6. `logic/effect-key-coverage.ts` maps every key
in the pinned native packs to its consumer (actor data, roll-key selector, choice
template, native no-op, or out of scope such as scene light). Pre-4.0 keys
(`system.bonuses.*`, `system.abilities.<stat>.bonus|base`, and others in native
`Update_251001_1`) are not applied, matching native. Each is reported on its
effect with the native 4.0 replacement (`logic/legacy-effect-keys.ts`). Effect
definitions come only from compendium documents and the generated
`data/native-predefined-effects.ts`. Languages added by effects appear as
granted, not as editable languages. Level-up HP rolls apply
`system.roll.hp.advantage`.

## Actions and consequences

`logic/actions.ts` is the single action preparer for checks, weapon and NPC
attacks, owned/scroll/wand/NPC spells, Class Abilities and potions. Sheets,
cards, dialog defaults and the server use it. An unsupported situation is
`available: false` with a reason; there is no generic d20 fallback.

Each Weapon attack mode is a separate action with its own label: the weapon's
type (Melee or Ranged), an added Thrown attack for Thrown melee weapons, and for
Versatile weapons both grips (one-handed and two-handed damage), stored grip first.
Native rolls one stored grip and toggles it on the sheet; SheetDelver offers both
as actions without writing the grip. A two-handed grip is unavailable while a
shield is equipped. Sheet attack lists and inventory details omit unavailable
modes; the item card shows them disabled with the reason. The server only rolls
modes the weapon has.

Attacks roll through the existing item-roll hook. Spells, Class Abilities and
Potions use the owner-bound module action route and one common preparer.
`planPrerequisites` runs before the result: a limited ability spends first; an
unidentified Potion swaps active/alternate fields and activates every owned
effect by exact parent/ID. The effect group follows native Promise.all semantics.
Only successful prerequisites permit roll/no-check chat. Potion use then deletes
the whole owned Item, independent of quantity. Partial source remains explicit.

An Actor operation queue serializes module action/management requests in this
process. It is not a distributed CAS/transaction. Write-ahead operation receipts
through SDK DataStore bind world, caller, Actor, request and body; they contain
operation outcomes, not a second world store. Unknown spend/result calls stop;
the same request never rolls/posts/spends again after an uncertain result. A
known result can retry outstanding consequences after fresh source/ownership/
dependency checks. Completed durable receipts replay without writes. Partial
receipts without their process continuation need fresh review after restart or
lease expiry. No automatic claim resolves a lost upstream acknowledgement.

The Actor provider retains the exact request for explicit recovery. Its dialog
suspends the resource card and distinguishes pending prerequisites, uncertain
results and outstanding consequences. Actor/unmount changes retire UI results.
Player owned-spell actions with `system.duration.type === "focus"` alone allow
focus to exempt loss; NPC cards hide it
and the server applies NPC loss even to a crafted focus request. Scroll/Wand
rules remain distinct. Zero disables critical thresholds, missing thresholds
retain native defaults, and manual totals establish no natural critical.

World settings: `info.json.worldSettings` declares the two native settings the
rules use, `shadowdark.usePulpMode` (default false) and
`shadowdark.autoConsumeAmmunition` (default true): world-scoped Booleans,
identical in native releases 4.0.0–4.0.6, so declared for exactly that range,
`affectsPreparation: true`, `exposure: authenticated`. Core resolves each to the
stored world value, the declared registered default when no world row exists, or
unavailable (not ready, unsupported native version, invalid value).
`logic/world-settings.ts` turns a Core snapshot into rule inputs and never
substitutes a default for an unavailable value. Preparation reads
`context.world` and records the inputs and their context revision in
`derived.ruleInputs`; request routes read `req.runtime.world`; the browser reads
the prepared Actor. Re-preparation for an option-dependent roll uses the Actor's
own recorded inputs. No route reads Setting documents, localStorage or Actor data
for these values.

Luck: `derived.luck.mode` is `pulp`, `standard` or null (unavailable), with
native `hasLuckToken`. Presentation (user decision, October 16): no visible label
in either mode. Standard shows only the centred tick box (`luck.available`);
Pulp shows only a number input (`luck.remaining`), with −/+ spinner buttons where
there is space; the paper sheet's compact box shows the input alone. The "Luck"
box headings stay. Unavailable shows an inert placeholder whose accessible name
and tooltip give the reason; no mode is guessed. Writes go through
`POST actors/[id]/luck` with the mode the sheet showed and the Actor's prepared
context revision; the route re-reads the mode from the request's world context
and refuses a stale or unknown mode (409) before writing the caller's own patch.

Ammunition: with `autoConsumeAmmunition` on, a Player weapon with an
`ammoClass` states native's behavior (one ammunition per attack, refused without
any) and that SheetDelver does not consume it; off, nothing is stated; unknown,
a diagnostic says so. Consumption itself is not implemented.

World context changes: Core calls `onWorldContextChanged` before it rebuilds
prepared Actors. A setting-only change needs nothing from the adapter (values
reach preparation through `context.world`); a declared pack change or same-world
recovery rebuilds the registry before the hook returns, and a failure rejects so
Core keeps the world unavailable. The rebuild reads Core's compendium cache:
content Core itself did not re-read (for example a pack edited in Foundry while
SheetDelver was disconnected) is not seen until Core does (audit CG-4). Setting-dependent requests (actions, rolls,
luck) send `X-SheetDelver-Context-Revision`; Core refuses a stale one (409) and
the page reloads the re-prepared Actor. When the context changes while a request
is already running, Core fails the request runtime's reads with a plain `Error`;
the index, collection, luck and action routes check `world.assertRevision`
against the revision captured at the start (`server/access.ts`
`contextConflict`) and answer 409 instead of an internal 500.

The browser's caller-scoped caches (`ui/context/system-index-store.ts`, used by
`ShadowdarkUIProvider`) belong to one world, user, role and connection. A change
of any of these, Core's `world:contextChanged` event or a manual retry starts a
new generation: in-flight requests are aborted, the retry timer cleared, late
responses discarded, the index and collection shards dropped, and a replacement
index request starts at once, even while the first request is still pending.
The index request ends in current data or an explicit, retryable failure (the
sheet shows an alert with Retry). Each collection independently records loading,
ready or failed, including a denied/unavailable/read-error reason. An HTTP 200
array, including `[]`, is ready; an invalid response, denied read or failed read
never populates a successful empty cache. Collection retry retries failed shards
and preserves successful shards. There is no automatic collection failure loop.

`system-index-session.ts` retains this same store for the lifetime of the SDK
browser event bus, across provider and tool unmounts. It is memory-only and scoped
to the current world/user/role/connection; no second Foundry cache or polling was
added. Event subscriptions remain active while tools are closed, so context,
package, permission and reconnect changes retire cached data before reuse. Module
disposal releases subscriptions and pending work. Item/RollTable/User signals
invalidate the index and collections; Actor signals invalidate tool projections
that include world NPCs or recipient names/access. Routine Setting events do not
invalidate catalogs; relevant setting changes arrive through world context.

Monster Stats and Treasure consume `useToolCatalog` using the same store's demand,
request deduplication and error handling. Successful catalogs survive tab changes
and navigation; explicit Refresh sources invalidates the requested projection.
Monster detail cards still load on selection, and Treasure status/prepare/deliver
remain fresh server calls. A completed matching receipt settles assignment even
when its Actor event retires the catalog during the write.

`useShadowdarkCollections` registers active demand in that same store. Mounts
before index readiness wait for the current index; a context/caller/role/world/
connection change reloads each demanded shard after its replacement index is
ready. Requests are deduplicated across consumers. The last consumer leaving
aborts unused pending reads and settles their promises; retirement discards late
results even when transport ignores abort. Provider renders also mask data from
a different scope before its layout effect applies that scope. Gear retains
search and expanded categories, Spells and the spell/language/mastery/details
pickers show collection-specific failures and Retry, and dependent selections
are gated until current data is ready. Generator requires ancestries, classes,
backgrounds, deities and languages for both modes, and patrons for level 1.
It derives identity documents from current full collection rows; document reads
and derived async results are retired on generation changes/unmount. Manual form
values survive refresh; missing selected identities must be selected again.

For the index, 5xx, 429 and 409 responses are retried with backoff;
other client errors fail at once. The action replay key
does not include the context revision and recovery does not change the adapter
generation, so a replay after a context change returns the recorded result and
never rolls again.

Rest recovery is implemented through the [shared rest utility](#shared-rest-completion).
Luck tokens have explicit sheet controls; roll actions do not spend them automatically.
Ammunition consumption, damage auto-roll and duration expiry remain manual or
Foundry-managed. Supported permanent modifiers and Boon effects use validated
native effect fields; arbitrary custom change types are not executed.

## Weapon and mastery preparation

Weapons use native 1h/2h damage and properties resolved by exact declared-pack
UUID; blank handedness follows the native rule. STR is never added to damage
implicitly. Missing damage stays **Damage unavailable** with the source field.
Thrown modes are separate attack rows. `NPC Attack` uses its own damage, ranges
and item bonuses. Inventory shows **Base damage** separately from **Actor
damage**. A Foundry 14 Weapon Mastery effect (`type: "add"`, value
`1+floor(@level.value/2)`, `phase: "initial"`) gives a level-1 STR 9 Longsword
`+0 d8+1` on every surface.

Mastery and other choices come from declared base weapons/armor/spells and the
39 native predefined effects. `REPLACEME` is resolved in both shapes; unresolved
required choices block creation before any write. Fixed/rolled grants keep exact
counts. Learning a spell validates a Spell source on the class list and copies
the full document with `_stats.compendiumSource`. Level-up resolves grants on
the server and ignores client-supplied class objects. Finalization follows native
4.0.6 `LevelUpSD._finalizeLevelUp`: advancement from level zero sets XP to zero;
otherwise it subtracts the Actor's current level × 10 and preserves the remainder
(level 1 with 25 XP becomes level 2 with 15 XP). This is the server's single XP
write path for advancement; it does not repair previously discarded XP.
`logic/advancement.ts` shares HP calculation between Generator and server:
prepare the assembled grants first; level1 replaces HP with `max(hit die +
prepared CON modifier, 1)`, while later levels add the die to prepared current
and maximum HP, retaining wounds. Existing Actor HP is not retrospectively
repaired. The level-up UI reads bare documents from the module's caller-safe
`document/:uuid` route; missing required references block completion.
The importer resolves
references first and asks for confirmation before creating unresolved or custom
items. Existing Actors are not repaired.

## Sheets, cards and bestiary

ADR-0003's illustrated resource cards use the same `CardBody` for owned resources,
previews and bestiary entries: absolute full-width artwork behind an inset black
centered title and property/description content, with top/bottom fades. The modal
bar contains Close; the accessible dialog name remains available without a duplicate
visible title or subtype. Type is a property. Missing artwork collapses its space.
`CardNotes` belongs in the divided footer before controls/actions, also on read-only
cards. The existing responsive shell, scrolling and host-overlay lifecycle remain.


Both layouts read the prepared view. Edits are Actor-scoped drafts with
debounced writes cancelled on Actor change, sequenced responses, optimistic
rollback with an error, and shared confirmation dialogs. The paper sheet lists
every attack. Selecting a spell, item or feature opens one module dialog
(`ResourceDetailModal`) built from `logic/resource-cards.ts`. On tablet and
desktop the card is 24rem × 24rem and grows to 34rem wide and 88dvh tall for
longer content; phones use the full width. Cast and Use
delegate to the shared action and open the SDK RollDialog above it, and Drink
asks for confirmation. An owned spell card's Class comes from the prepared view's `spellClasses`
labels (robust to both Core 0.18's name rewrite and Core 0.19's preserved UUIDs). Owned physical items also show inventory controls on
their card (Equip/Unequip for Weapon and Armor, Stash/Retrieve, Light/Put out
for native light sources, quantity). `logic/inventory-controls.ts` follows the
native sheet handlers: equipping clears stashed and stashing clears equipped;
equipping a shield switches equipped two-handed Versatile weapons to one hand
and unequips other two-handed weapons; lighting a source puts out any other lit
source. Light sources come from `system.light.isSource`, not item names. The
inventory row uses the same helper. Both sheet inventories display active
`system.light.remainingSecs` through `LightRemaining`, refreshed from Item updates.
Missing time is unavailable, not a fabricated full duration. Scene light, light
chat cards and the light tracker are not run; no independent browser clock is added. Cards show
the current identified presentation only, never the alternate identification
fields. Descriptions go through `logic/description.ts` and the SDK sanitizer.

The **Monster Stats** dashboard action (stable tool ID/route `bestiary`) declares
GM Tools placement (Core UI3.4.0+). Older supported hosts retain Tools placement.
The read-only catalog groups NPC Actors by exact pack reference or world source,
never by name or inferred creature type. It includes declared `shadowdark.monsters`
and optional `shadowdark-community-content.monsters`; Core skips an absent pack.
Public caller pack metadata supplies labels (identical labels include the pack ID).
Each row shows native level/alignment/move, with move notes and source context;
missing fields stay unavailable rather than becoming level0 or Near. Name, inclusive
level range, alignment, movement and source filters combine and reset together.
Rows activate the shared informational NPC card by mouse or keyboard. The shared
NPC card no longer manufactures a type from level. Visible card artwork has an
additional3.5em copy offset into the fade; cards without working art stay compact.
NPC facts pair Level/Alignment and AC/HP, with other values spanning the row.
Shared fact labels use weight800 and values600.
No spawn, encounter, sharing or source-edit action is introduced. Per-pack capability
checks run after asynchronous work; context changes retire pending lists/cards.

## Known alignment limits

[Shadowdark ADR-0001](adr/0001-native-alignment-and-resource-cards.md) and the
[native-alignment audit](audits/2026-10-15-native-alignment.md) record findings,
dispositions and external dependencies. Offline tests and fixtures are not
native/operator acceptance, now completed for the selected scope above. Development-only 4.1 behavior
is outside the supported baseline.

## Distribution and verification

`info.json` declares the module version, API compatibility and world settings.
CI checkout, the reusable release workflow and its `core_ref` all use the
Core `v0.24.0` toolchain. CI also runs on `migration.json` and
`migrations/**` changes. Release assets include the package archive, checksum,
catalog manifest and release history. A module release tag identifies the
matching manifest version. With the root `migration.json`, packaging compiles
each hook to confined `.cjs`, rewrites the packaged definition and writes a
`sheet-delver-release.v2` manifest whose catalog digest and step count Core
derives from the packaged catalog.

Repository workflow and verification commands live in [AGENTS.md](../AGENTS.md).
The shared contracts are described in Core's
[module authoring guide](https://github.com/sheetdelver/sheetdelver/blob/main/docs/MODULE_AUTHORING.md),
[world context and migrations](https://github.com/sheetdelver/sheetdelver/blob/main/docs/MODULE_MIGRATIONS.md)
and [release process](https://github.com/sheetdelver/sheetdelver/blob/main/docs/RELEASING.md).

## Effect-key migration

Stored pre-4.0 effect keys are repaired only by Core's admin-approved maintenance
job, never by a module route, initialization, preparation or rendering. The root
`migration.json` names the native milestone `4.0.6`; `migrations/4.0.6/` holds
`definition.json` (`dataReadVersion` `>=4.0.0 <=4.0.6`) and synchronous pure
`check`/`plan`/`verify` hooks over `effect-keys.ts`, which uses
`logic/effect-key-migration.ts`. Both steps share those hooks and the parameter
`nativeSpellSlugs`, generated from the native spells pack.

| Step | Required | Targets | Reads |
| --- | --- | --- | --- |
| `shadowdark-effect-keys-4.0` | yes | `ActiveEffect`, `ActorDelta` | relations: `parent` and `baseActor`, field `type` only |
| `shadowdark-effect-keys-4.0-world-packs` | yes | `WorldPack` | relation: `parent`, field `type` only |

Paths are `changes` and `system.changes`. Neither step declares whole-kind
`reads.targets` or `reads.packs`, so each hook receives only its target and the
projected `type` of the related documents, and Core can refresh just the
affected roots during execution. `ActorDelta` is a target kind (the hooks report
non-effects as current) because Core enumerates unlinked token deltas only when
that kind is selected; their Items and effects then arrive as `Item` and
`ActiveEffect` targets with `baseActorUuid`.

Scope and results follow native `Update_251001_1`: Player Actor-level effects and
every Item effect, `.this` keys for Weapon parents, each effect's stored shape,
order, unknown fields and priorities kept, Weapon Mastery's extra change appended,
and keys native cannot migrate left alone. Parent types come from Foundry's own
merge rules, never a guess:

- A token delta's `type` is optional; `ActorDelta.applyDelta` drops a null or
  absent value, so the base Actor's type applies, and a stored delta type wins.
- A token delta Item is a complete Item that replaces the base Actor's Item of
  the same id; Foundry never merges the two (`#mergeEmbeddedCollection`) and
  validates it against the full Item schema. Its type is its own stored `type`.
  A delta Item without one is invalid in Foundry and has no inherited type, so
  its effects block with that identity. There is no base-Item lookup.
- A missing parent relation, an Actor or Item without a stored type, or a
  spell-advantage value that is not a native spell (by slug or SheetDelver 0.9.4's
  stored name) is unresolved with an actionable reason. In the required step
  this blocks the world until it is repaired in Foundry; Core shows the reason
  to administrators.

World-owned Actor/Item packs are covered by a required step: every eligible
effect must verify before readiness. Pack-only legacy data requires maintenance;
an unresolved effect blocks with its identity and repair reason. System and
package packs, tombstones and lazily null deltas are not targets.

**Strict lock policy (RV-09):** Core 0.19.2 refuses enumeration when any world
Actor/Item pack is locked or unreadable, even if its effects might be current.
The module leaves its lock, permissions and contents untouched. The catalog
description explains that administrators must inspect those pack locks and
service-account access in Foundry, then retry/check/review; retry is not write
approval. Intentionally locked packs cannot currently be excluded while requiring
every eligible unlocked effect. That policy would need a Core provision for
scoped enumeration and visible exclusions. `required: false` does not express it.
Core 0.19.2 corrects CG-7: an absent or null lock override defaults to unlocked
for proven world packs; metadata is not an override. Unavailable/malformed
configuration and unresolved provenance still block. The strict module policy
does not acquire an intentional-lock exclusion merely from this correction.

Core 0.19.2 plans the complete inventory in its own workers with no global
deadline (each hook keeps Core's one-second bound). Because `dataReadVersion` is
`>=4.0.0 <=4.0.6`, Core refuses to serve a world whose native system version is
outside that range while this catalog is installed.

## Independent review resolution

The [October 16 independent review](audits/2026-10-15-native-alignment.md#independent-review-addendum--october-16-2026)
records the historical gaps and corrective evidence. RV-05/RV-08 settings and
migration corrections, RV-06 recovery, and the selected native acceptance are
closed under [ADR-0001](adr/0001-native-alignment-and-resource-cards.md).
The active migration catalog and current world-context behavior are documented
above and below; the original proposal is not a pending Core implementation gate.

Maintenance uses Core's admin-owned job and packaged pure module hooks. No
caller, renderer or initialization path may start repairs, and ordinary bootstrap
may only resume an already approved job. Existing content ambiguities still need
explicit source review; migration completion does not prove all character content
is correct. Retain the separately qualified and deferred items in the audit.

Core's full-Gamemaster **service account** gate shipped in 0.19.0. It does not
change ordinary Assistant/player permissions or authorize module-side promotion.

## Pack-permission signal boundary (CG-9)

Core 0.19.2 advances the world-context revision on effective ownership changes,
restoration and override removal. The normal `world:contextChanged` publication
may have empty `keys`; the module invalidates on the event itself, not on a
specific setting name. Core keeps raw ownership data private. New generations
retire index and collection requests, clear cached data, and refetch mounted
consumer demand. Fresh failures show explicit reasons and retry. The module
must verify these paths through the installed host as well as the controlled
consumer suite; it must not add privileged Setting reads or polling. This fixes
the ownership-only signal gap reported on 0.19.1, not the separately recorded
CG-4 content-freshness concern across an offline interval.

Required creation/advancement fixed references fail before writes if unavailable.
Native talents and separate talentChoices are not interchangeable. Exact caller
Class dependencies are authoritative; copied origins cannot fill a missing read.
Secondary grants retain owned inventory with unknown progression. Historical
missing grants/refs require the reviewed exact-source remediation guide; published
migration history is unchanged.

The module Actor view is a bounded caller SDK read, dependency resolution and
independent source re-read, normalized once with a compact review token. Context
changes retire visibility/interactions while mounted UI state awaits current
authority. Fetch callback identity is not a world scope. Class collection browsing
is not a prerequisite for an already resolved world Class. Catalog world pages
follow the SDK's zero-based contract.

Identity labels follow the exact reference. An owned copy is a label source only
when the reference itself addresses that Actor+embedded Item. Caller identity
lookups remain bounded and permission-checked. Hidden/absent action Actors return
404; explicit owner denials retain403, including durable receipt replays. Explicit
native session kicks and ordinary transport loss have separate recovery evidence.

Owner-bound workflows share an SDK guard that distinguishes a visible non-owner
(403) from hidden/absent source (404) using observer visibility only after an
unsuccessful strict owner read. No denied operation writes. Pending action UI
callbacks retire with context/scope; late results require source review and cannot
authorize replay under a new context. Generator SDK creation avoids the generic
Core Actor writer's demonstrated string-array cleaning.

World Item detail/directory hints coalesce into the same collection generation
invalidation as context changes; pending catalog responses retire and open pickers
retain search. HP rolls read the exact referenced Class die, never an unrelated
owned copy or an unavailable-source fallback.

Final controlled evidence and package identity are recorded in the
[ADR-0002 validation record](audits/2026-10-18-adr-0002-validation.md).
Actual native A02-01–15 acceptance remains open on both generations.

### Advancement operation completion

`server/advancement-operation.ts` persists a bounded advancement plan/receipt,
not world data. Grants run before the frozen Actor patch. Exact confirmed IDs
survive retries. A proven zero-write refusal/stale attempt retires durably and
requires fresh preparation; partial refusals can resume, while uncertain outcomes
stop for explicit exact-source review. Pending partial advancement blocks replacement requests.
Restart continuation requires review; unavailable/changed rules and unrelated
Actor edits require remediation rather than guessing. The mounted workflow uses
a completed operation response, never a level-change event, as its success signal.

### Final Generator write validation

Level-one `characters/create` repeats the authoritative new-character advancement
preparation, checking exact identities, current revision and canonical grant
review against both the earlier prepared plan and the final submitted Items.
Counts/lists/tiers and complete native source fields must agree; a client plan
hash alone is never trusted. Generator copies prepared grants intact and forwards
the choices/review. Gear keeps its separate creation flow. Level-zero creation,
ordinary inventory edits and authorized GM imports retain their own contracts.

### Open spell-management facts

SpellsTab stores Class UUID/tier identity, deriving current source/list/limits
from the latest prepared view. The modal stays mounted across alternate-list
changes; search/details survive while intent is masked against new authority
facts. Stored operation requests/receipts remain bound to their original list
and IDs and are never rebound as new intent. Retry errors preserve known receipts.

Corrective archive verification runs compiled public apiRoutes against the public
SDK test runtime, independently of source-route tests. Advancement responses
expose operation receipts rather than saved grant payloads. This offline contract
evidence does not satisfy deployment's full-GM guard or native acceptance.

Proven zero-write attempts retire automatically after current owner/caller and
context verification. Durable no-write receipts permit retirement even when an
independent Actor edit invalidates the old source snapshot. Preserve current
Actor data and require a new current plan. The pre-write source guard returns
the retired result immediately when it discovers such an obsolete attempt.
Partial writes retain the source-restoration check.
Only a durable terminal disposition releases the
active block; retained journals can never replay after retirement. Operation
reviews share the Actor queue with writes, so review cannot retire in-flight work.
Partial operations retain explicit reconciliation and independently verified
restoration controls, without module rollback or stale-rule replay.

Native SDK acknowledgements, primary-source verification and journal persistence
are separate outcomes. Returned Item IDs remain authoritative after a receipt
save fails. Acknowledged grants reconcile their own exact IDs, full planned
source and Actor parent; other grant/operation IDs are excluded. Receipt or
verification failure stops later writes and cannot downgrade an acknowledged
creation to an uncertain outcome or authorize another creation. Reconciliation
must persist first. Lost acknowledgements/failed reads never establish zero writes.
A total journal outage leaves the durable started fence; an exact response ID
must be retained for later review. No distributed transaction/CAS is implied.
The mounted workflow retires old review reads across write attempts, preserves
known receipts on errors, uses the current review revision and reports completion
only from the confirmed full-operation response. See [recovery](advancement-recovery.md).

### Optional native monster artwork

`logic/community-artwork.ts` recognizes exact native NPC placeholder paths and
canonical Actor origins, including the community-content default image only for
`shadowdark-community-content.monsters`. Custom portraits are preserved.
`server/community-artwork.ts` calls optional public
`runtime.artwork.resolve`; it never fetches native manifests or maintains an art
cache. The bestiary reads through the caller runtime and rechecks scope/access
around optional resolution. Source/prepared Actor values are unchanged. Responses
carry original fallback and optional credit, rendered through `ArtworkImage` and
card notes. Original/custom artwork remains usable on older hosts or failure.
Mounted consumers retire stale cards on package/context changes and keep manual
search/filter state. See ADR-0003 SD-UI12 and Core ADR-0067; other module catalog
expansion remains separate.

### Optional Core combat artwork policy

`ShadowdarkAdapter.resolveDisplayArtwork` opts in to Core ADR-0067's generic
read-only display hook. It shares `monsterPortraitRef` with bestiary artwork: only
NPCs with exact canonical Actor origins and either verified cowled placeholder
qualify. The currently displayed image is checked, preserving custom Combatant
and Token images even when the Actor portrait is a default. Combat manager
portraits use portrait art; HUD images sourced from a Token/Combatant request token
art. Actor fallback requests portrait art. Missing capability/provider/origin or
an aborted request returns null, retaining the original. No source is mutated.

The supplied caller runtime is used; the initialization runtime is not used for
artwork authority. Older supported hosts simply omit invocation of the optional
hook. Module version and compatibility declarations remain unchanged. Core owns
caller authorization, image precedence, deadlines and stale-result retirement.
Dashboard cards are not automatically covered by this hook. No Shadowdark package
IDs, default-image paths or rules are added to Core.

The display-artwork policy also consumes optional host-verified
`context.compendiumSourceUuid`. Core encounter copies intentionally lack native
origin stamps; the SDK field supplies their exact recorded source after Core
checks encounter registration and folder agreement. The module does not inspect
Core-private flags or match monster names. Existing copies require no repair or
recreation; custom current images still decline replacement.

### Optional compendium reference viewer

Core ADR-0068 owns the optional shared contract. `ShadowdarkAdapter.prepareReferenceView`
delegates to `server/reference-view.ts`, preparing exact original NPC Actor or Item
sources with the same `buildNpcCard`/`buildDocumentCard` models as existing cards.
Player Actors and unsupported origins decline. Core owns source reads, pack type,
caller access, lifecycle and deadline checks. The module never inspects encounter
flags, substitutes a current Actor or matches names. Optional artwork uses the
existing caller-bound artwork reader.

`module/ui.tsx::referenceViews` registers Actor and Item content. The Core combat
manager consumes Actor views; Item-consuming Core links remain deferred. The
structural declaration preserves the existing older-host floor. No module version,
compatibility or workflow Core pin changes are needed for optional adoption.

`ResourceCardBody.tsx` is the shared card body extracted from ResourceDetailModal;
existing interactive cards retain their default behavior. The reference component
uses `informational` mode, and `presentReferenceDescription` sanitizes and renders
inline links/roll controls as text. Card actions are empty; the component mounts
no Actor/action context. Core provides the sole frame, close button and keyboard
behavior. Artwork fades, inset black title, paper typography and notes remain.
The reference is informational original content, not live HP or an encounter sheet.

Maintained `reference-view.test.ts` verifies exact NPC/Item sources, frozen-source
preservation, actions omitted, aborted work and inert rich text. The installed
`--artwork-only --reference-views` suite checks real Core public copy creation,
modified copy HP vs original facts, both typed routes, desktop/mobile rendering,
focus return, native ownership-setting revoke/restore and existing-copy restart.
These are isolated production/development tests with controlled upstream data,
not a new live Foundry acceptance claim.


## Selected release compatibility — 2026-10-22

The user requested alignment with the completed Core SDK work. The next module
release requires Core>=0.20.0, module-api>=1.7.0<2.0.0 and
ui-extension-api>=3.3.0<4.0.0; roll-engine-api remains>=1.0.0<2.0.0. CI checkout,
CI_CORE_REF and release validation fingerprint all target v0.20.0. Core must be
published first. The current Core source checkout's0.19.8 metadata intentionally
fails the new floor; no bypass or runtime metadata change is introduced here.
Historical older-host acceptance remains valid only for its tested manifests.
Native-art installation and per-source reference availability remain optional;
no artwork replacement occurs when a provider is absent/disabled/unavailable.


### Shared page canvas

Generator, importer and bestiary keep transparent outer canvases and opaque paper
content panels. Core owns world artwork and theme fallback (Core ADR0070); no
module status fetch or private background hook is used. Shadowdark leaves
`--sd-module-page-background` unset to follow Core's current player theme when
world artwork is unavailable. See module ADR0003 / SD-UI13 for rollout and checks.

Core's final ADR0070 design applies the same canvas through SDK SurfaceHost to
module actor pages and tools. The player layout also hosts dashboard, combat and
future routes with one image loader and shared viewport-fixed CSS. Modules may
configure the documented fallback color; no module background hook is needed.


### October22 review corrections (ADR0003)

`knownSpellSources` compares canonical owned origins independently of casting
lists and grant types. Management and advancement validate against it before
writes; catalog UI disables the matching source without hiding it or deleting
existing copies. `grantedSpellSources` additionally accepts exact planned talent
references for first-level preparation. It does not infer grants from class names.

`languageInventorySections` uses `allocateLanguageInventory` to reserve selected
languages in other categories before reporting each category's capacity. Mixed
class/ancestry pools are shared, not two independent quotas.

Descriptions use `presentDescription(raw, baseUrl?, rollData?)` everywhere they
are presented, with `presentReferenceDescription` removing controls from reference
views. Optional inline labels are display text, never executable markup.
`derived.rollData` comes from the same effective Actor model used by actions;
owned cards, inventory, talents and the spell picker pass it explicitly. Catalogs
have no implicit Actor. Deterministic parenthetical dice counts are bounded to
0–1000 and use the existing arithmetic parser. Missing references never become
zero. Rendering never rolls dice or changes source descriptions. Core's SDK
sanitizer remains the final HTML boundary; source editors retain original markup.
See ADR0003 for the limits and potential future generic SDK extraction.

Advancement preflight errors may return `advancementWrites: "none"` in their JSON
body. This module-local field is emitted only while no original operation exists
and before invoking write orchestration. The mounted form may discard that rejected
submission and let the player correct choices. It never infers this state from
an error status or absent response; potentially persisted operations keep recovery.


SD-UI16c supersedes SD-UI16b's manual missing-grant addition. `knownSpellSources`
means actual owned Spell Items; `grantedSpellSources` means exact fixed native
entitlement. `server/spell-grants.ts` resolves missing fixed Spells as caller-readable
source copies. `assembleFinalItems` includes them in creation/advancement plans,
so the original writer/receipts own those writes. Choice-based talent/boon spells
still use the selected native choice; no choice is invented.

For existing characters, read-only `actors/:id/view` exposes `spellGrants` with
`missing` and owner-only `canApply`. ActorPage's `useAutomaticSpellGrants` issues
`POST actors/:id/spells/grants` when needed, and refreshes the actual source. This
uses no polling and does nothing for complete inventories or observer sheets.
The route computes grants server-side, serializes with Actor operations, refuses
unfinished advancement from any caller, rechecks source/context/ownership and
persists per-Actor/source write-ahead receipts across callers and reloads. Unknown
create outcomes never authorize a replacement; a visible failure offers retry,
which reuses that durable fence. The queue is process-local, not distributed CAS.
No background bootstrap or migration writes are added. Source filters and ordinary
quotas do not suppress a fixed entitlement; compendium read access still applies.

The picker disables fixed grants even before automatic completion, showing
“Granted automatically”. Actual saved Items appear in Known spells with casting
actions; fixed grants do not consume ordinary slots. Ordinary management refuses
manual fixed-grant additions and duplicate owned origins across every class list.


### Talent and boon spell choices (SD-UI16d)

The shared `logic/spell-grants.ts` registry identifies native fixed and choice
grants by exact source identity. The picker and final writer use the same list,
tier and independent-choice matcher. Saved bonus Spells carry
`flags.shadowdark.spellGrant` (grant source, casting Class, acquisition level),
which the common prepared model uses for quota exemption and casting ability.
Caller lookups resolve grant Classes through the same readable-document boundary.
Additional casting permission never borrows another Class's progression table.
Native source effects remain unchanged. See [SheetDelver spell-grant handling](rules/spell-grants.md)
for the published-rule boundary, approved Shune rounding and historical limits.

### Effect targets and stat distributions (SD-UI18)

`logic/talent-choices.ts` identifies weapon, armor and pending spell effect
targets. The creation/advancement UI collects each selection, and the shared
final assembler validates it against caller-readable catalogs or owned/planned
Spells before resolving native effects. Fixed spell targets require no picker.
`logic/stat-choices.ts` supplies distribution limits to UI and server; ordered
`statChoices` retain independent allocations. Repeated rolled native source
templates remain independent grants. Final creation and existing-Actor paths
share validation; receipt/replay handling is unchanged. See
[talent choice handling](rules/talent-choices.md) for supported rules and limits.

### Legacy scroll sources and spent state (SD-UI20)

`logic/scrolls.ts` is the shared capability/identity policy for modern Scrolls and
the two exact-origin native Basic scrolls. Caller lookups resolve their explicit
spell references; preparation publishes linked actions and `ItemView.scroll.spent`.
The Spells tab consumes prepared item actions instead of filtering only by stored
Scroll/Wand type. Inventory/cards/list share the spent state.

Historical Gear Add copies lost origins. A bounded compatibility check recognizes
only complete native name/artwork/description signatures for those two source-less
Basic magic Items, without manufacturing source metadata. Conflicting origins
and partial matches are excluded. Gear Add now uses `ownedCopy` to preserve full
Item data and exact provenance on future additions.

Scroll casting persists a module-owned spent flag through the existing action
prerequisite/receipt path before attempting the result. It retains the Item and
server validation blocks new casts. This user-selected departure from native
deletion is documented in [scroll handling](rules/scrolls.md). Native UI, Potion
and Wand behavior are unchanged; no Core contract or migration is introduced.

### Spellcasting mishaps (SD-UI21)

`logic/spell-mishaps.ts` maps exact supported casting Class/Talent identities to
the appropriate native tier table. Prepared actions carry a structured table
reference, shared by ordinary spell and item casting. `server/spell-mishaps.ts`
uses caller-readable table data and Core dice/chat after casting consequences.
The action receipt records dispatch before rolling and retains the result;
replays never repeat uncertain/complete mishaps. Missing Diabolical tables are
explicit manual-resolution warnings, never a Wizard substitution. Penance and
custom traditions are not inferred from names. Table result instructions and
effects remain manual; see [scroll and wand handling](rules/scrolls.md).

### Legacy wand capability (SD-UI22)

`logic/wands.ts` centralizes wand recognition, linked spell rows, breakage and
failure/rest patches. `data/legacy-wands.ts` records the three exact native4.0.6
legacy templates (Blind/Deafen, Unlife, Warding). Caller lookups, preparation,
actions, cards and item controls consume the shared capability instead of
assuming stored type `Wand`. Conflicting origins fail recognition; originless
historical copies need the complete native signature. No source types are changed.
Legacy schema-safe state lives in `flags.shadowdark.sheetDelver.wand`; modern
Wands retain native fields. Existing authorized item controls provide explicit
Restore after rest, clearing loss only for unbroken wands. See the
[scroll/wand policy](rules/scrolls.md) for casting and native-UI boundaries.

The settings pilot now uses the tab label **Shadowdark** and semantic controls
without module panel CSS. Core supplies settings typography/colors/widgets and
retains SDK identity without the module stylesheet scope (Core ADR0072 R72-02).
The sheet itself keeps its paper styling. This supersedes the initial pilot's
paper-panel presentation, not its preference storage behavior.

## Gear selection and bundles

`logic/gear-additions.ts` expands the exact native Crawling Kit using its own
linked source list and component quantities. The shared Gear Selection picker
preflights all components and passes each `ownedCopy` to existing sheet writes
or Creator draft additions. It stops on failure/context retirement and reports
partial additions; the public Item writer is not an atomic batch. No name-only
recognition, existing-kit migration, currency deduction or implicit stack merge.

## Shared rest completion

Both sheet layouts invoke `openRest` in `ShadowdarkActorProvider`; `RestModal`
reuses `ModuleDialog` and current module controls. Rest is a successful-rest
utility, not an interruption simulator. Consume ration? defaults checked; when
unchecked, no personal food is required or written. Preview has separate recovery
and exclusion lists. Completion refreshes the Actor and closes the modal.

`logic/rest.ts` builds exact source patches from shared HP preparation/reconciliation,
owned counters and existing wand helpers. Recovery classifications use native
source identities. Unsupported daily prose/effects, permanent loss, penance and
broken/spent items remain visible exclusions. Unknown spell losses and completed
penance have explicit eligibility controls. `server/spell-loss.ts` validates loss
metadata against a confirmed native modification stamp; native changes or missing
evidence require manual eligibility instead of automatic recovery.

The caller-bound `actors/[id]/rest/plan`, `/complete` and `/status` routes share
the Actor lock and durable SDK data store. Source/choice/context-bound previews
are revalidated before dispatch. Optional ration spending happens first, retaining
empty Items. Each absolute write is journaled and read back; unknown writes never
replay, active operations prevent replacement spending, and exact final values
can settle independently completed resets. This is not an atomic SDK transaction.
See [ADR-0006](adr/0006-shared-character-rest.md) and the
[rest audit](audits/2026-10-26-resting-workflow.md) for coverage and acceptance.

Owned spell cards and the Spells tab share `SpellLossControl`, using
`manualSpellLoss` through the existing Actor update path. Manual changes clear
casting-loss provenance; native Shadowdark4.0.6 stores only the lost boolean,
so rest eligibility for native/manual losses remains explicitly confirmed.

Inventory light controls post feedback only after all item patches succeed.
`server/api/light-chat.ts` validates caller ownership and current light state,
reads `shadowdark.playerShowLightRemaining` from SDK world context, and posts a
public SDK ChatCard with Actor speaker. Durable notification receipts prevent
reposting after uncertain acknowledgements. No scene-light or timer automation
is invoked. The shared Pulp LuckControl uses a numeric-text input and −/+ buttons
in both layouts; it retains the existing world-aware luck write route.


### October 26 Creator scope and operator closeout

Creator supports levels 0–10 using one shared maximum for the selector and draft
validation, following the user-verified core rulebook p. 39 cap. Native Class
spells-known tables supply levels 1–10 and tiers 1–5. The earlier 0–20 request is
superseded; higher-level progression is not a missing standard feature.
The existing leave-warning behavior is accepted; additional Core draft protection
and editable-draft restoration are not required. Creation operation receipts
still prevent duplicate writes after uncertain responses; they are not drafts.
User acceptance closes the implemented presentation/settings/Creator/rest scope,
with wand-rest operator verification subsequently accepted on October 27. See the owning
ADRs for evidence and remaining explicit limitations.

`logic/advancement.ts` owns `MAX_CHARACTER_LEVEL = 10`, shared with Creator.
Prepared sheet eligibility and the shared level-up hook suppress new advancement
at the cap. Server data/HP/finalize routes reject above-cap new operations; saved
operation reconciliation/replay remains accessible. Existing above-cap Actors are
not clamped. This enforces the rulebook despite native 4.0.6's uncapped XP button.


## Manual Renown and ability state

[ADR-0007](adr/0007-renown-and-ability-card-controls.md) adds shared RenownControl
on the tabbed Abilities and paper views, writing native `system.renown` through
the existing actor draft/update path. The selected control floor is −4; there is
no gameplay maximum or automatic recalculation. AbilityStateControls reuses the
native prepared `uses`/`lost` state on ability rows and owned resource cards;
writes go through the existing exact-owned-item update path. Catalog cards do
not mount these controls. Normal ability actions and rest recovery are unchanged.


## Character base editing

`EditCharacterModal` is mounted once in `ShadowdarkActorProvider` and opened
from either sheet header. `logic/character-edit.ts` reads preserved source fields
and produces a sparse name/score/max-HP patch. ActorPage sends that patch through
the existing public actor-update endpoint in one request; current HP and effect
documents are excluded. The caller view's `canEdit` is an owner-qualified read,
with server write authorization still authoritative. See ADR-0008 for validation,
stale-editor behavior and acceptance.


## GM treasure authoring

`tools/Treasure` implements ADR-0009's first single-item slice. The caller-bound
`treasure/catalog`, `draw`, `prepare`, `deliver` and `status` routes require GM
access. Current declared source tables are rolled through the SDK and Registry;
missing table outcomes are entered manually. `logic/treasure.ts` shares draft
validation and native item shapes, preserving template effects with `ownedCopy`.
Scroll/Wand drafts link exact available Spell UUIDs, without class restrictions.
No missing official table rows or probability rules are shipped.

Complete drafts and the server-reviewed payload render with the existing
`CardBody`/`buildDocumentCard` read-only preview. The draft uses the same
`treasurePayload` builder as preparation; it performs no preview fetch or write.
The caller-filtered spell catalog includes type and image for this purpose.
Native template and chosen spell images are preserved. New Basic/Gem/Scroll/Wand/Boon
payloads explicitly include the native 4.0.6 default image when no source artwork
supplies one, so the card previews the actual saved image. SDK image resolution
and existing reference-description processing remain the presentation boundary.

Prepare binds review to sources, fields, recipient and world context; delivery
revalidates them before one SDK embedded Item create. Durable module receipts
record dispatch before writing and reconcile uncertain outcomes by an exact Item
marker, never by name. Source notes and draw provenance remain in module storage;
only the operation marker is added to Item flags. The first slice supports fully
disclosed items and does not implement secret projection or coin/bundle grants.


### Category tabs and world-item library

Treasure tabs preserve independent page-memory drafts. Weapons exposes a native
base, separately entered features/qualities/personality, and an additive bonus
built from native predefined weapon attack/damage effects via `createEffect`.
Other prose remains descriptive. Mundane Items now has the original-content
recipe described below; the remaining category recipes are not yet complete.

Library-mode completion uses `server/treasure-library.ts`: caller-bound Folder
and Item operations create/reuse SheetDelver/type Item folders, save a GM-visible
world Item and optionally copy it to the selected Actor. Persistent operation
states separate pending, saving, saved, assigning and complete. Unknown writes
require exact-marker readback; only a step not yet dispatched can resume. Folder
creation is serialized per world in this process and separately fenced; this is
not a distributed transaction or uniqueness guarantee. Existing legacy direct
actor-delivery receipts still reconcile through their original path.

Only successful completion resets the owning tab. Reloaded unfinished operations
return to that category; other tabs retain drafts during ordinary tab changes.
Native source tables shown in this slice are restricted to the verified Treasure
0–3 table. No OSR data, automatic book-table probability rules, secret-item
projection or general world-item manager is introduced. Native Boon delivery is
described in the category section below.


Unchanged native templates use assignment-only completion. `treasureUnchanged`
compares editable values and effective recipe additions against the source defaults;
category, private notes, draw references and copy-time defaults are not edits.
The server recomputes this before dispatch and requires a recipient. These operations
skip Folder and world Item creation, while retaining the same assignment fence and
exact-marker recovery. Modified/new items retain the library save path. Reverting
edits restores assignment-only behavior. Native `system.cost` GP/SP/CP populate the
form and source value is shown beside the editable amounts. No rulebook price is
inferred for an unpriced source.

The retired Magic category excludes recognized scrolls/wands, including legacy Basic/Weapon
representations, using the existing shared capability helpers. Their own tab
supports native templates as well as spell-derived creation, and recognized legacy
items save under Scrolls/Wands without changing their native document types.


### Mundane Items and original tables

`data/mundane-tables.ts` contains SheetDelver Originals revision1: eleven small
uniform tables, 90 authored rows across forms, workmanship, gems/cuts, jewelry,
parent-specific details, unique features and suggested per-item values. No book
or external dataset was imported. `logic/mundane.ts` provides the shared recipe,
source/result metadata, dependent-detail validation, description assembly and
integer quantity totals. Value suggestions are editable module content, not native
price rules. Native templates still supply their own prices, art and effects.

Treasure & Items admits native Gamemaster and Assistant roles from the verified
request access context. The strict SDK `isGM` flag remains full-GM-only; the tool
does not change that contract or Core’s service-account requirement. Source pack
visibility, recipient ownership and caller-bound native writes remain enforced.

`treasure/original-draw` accepts those same roles and a known table/version. It uses the
public SDK roll service with chat disabled, checks the current context after the
await, and resolves the module-owned row. It does not use Registry or pretend to
be a compendium. Original metadata records selection/roll origin and edited text;
it is descriptive provenance, not an authorization or tamper-proof dice receipt.
Library operation storage retains that provenance privately; generated descriptions
are escaped and then go through the existing HTML processing path.

The Mundane Items UI reuses Creator input/dice rows in the connected paper layout.
Luxury, gemstone and jewelry each have form and material/cut fields, an optional
unique feature and applicable nested detail. Per-part rerolls retain independent
parts and custom names. Roll object replaces form/material/detail and suggested
value together only after all draws succeed; it preserves notes and unique features.
Changing a parent form retains but invalidates an old dependent detail until the
GM edits, reselects or clears it. Path changes start a new base while preserving
notes, quantity/space and the optional feature. Tab changes preserve the draft.

Generated gemstones create native Gem items; jewelry/luxury use Basic items.
Gemstones and jewelry save under Gems & Jewelry; luxury objects under Mundane
Items. Existing native templates preserve their type and unchanged-source
assignment behavior. The existing save/assign receipt and completion reset are
reused. No Actor coin/XP update, Core change, cache or PDF importer is introduced.

### Boons

The Boons tab uses `logic/boons.ts` for its oath, secret and blessing recipes.
Four original prompt tables share the existing SDK draw route through the small
`data/original-tables.ts` registry; generic result identity/validation lives in
`logic/original-tables.ts`. Existing Mundane IDs and version1 remain unchanged.
The category keeps separate editable parts, generated/custom name handling and
atomic multi-part rolls. Textareas reuse the established input/dice row.

`treasurePayload` emits native Boon fields (`description`, `boonType`, `level`)
with its native icon and no physical-item fields. Library
destination is Boons. Shared save/assign receipts and private source provenance
are reused; no new transport or lifecycle is introduced. Blessing use limits and
duration remain descriptive, because native BoonSD has no counters or expiration
schema. The preview shows subtype and acquisition level using `buildDocumentCard`.
Boons do not offer item Attributes or Personality. Validation rejects enabled
item extras on Boon drafts, and their payload never appends that material;
disabled legacy extra fields cannot affect the preview or saved description.

[ADR-0011](adr/0011-boon-effect-authoring.md) adds explicit optional effects to
the Boon recipe. `BoonEffectFields` and `logic/boon-effects.ts` are shared with
the existing custom-boon form: native presets without unresolved choices or
item restrictions, and explicit custom changes. Name, key, operation, value and
enabled state remain editable. Shared validation runs in draft review and payload
creation; `createEffect` produces transferring native effects. Preview, world
save and assignment use the same payload. Effects contribute to review hashes
and receipts; edits require a fresh review. Descriptive duration/uses do not
create timers, daily resources or rest resets. Existing-boon editing still
preserves its effects and uses the Effects tab for individual effect updates.

### Shared attributes and personality

`logic/magic-attributes.ts` owns the two independently enabled sections;
`ui/tools/MagicAttributes.tsx` is reused inside item builders, excluding Boons. Each
benefit/curse/virtue/flaw is an `OriginalPart` with editable text and optional
source provenance. Add/remove controls specify the number of results. Disabled
sections retain their draft data but contribute neither validation nor payload
text. Empty enabled Attributes do not change native-source equality. An enabled
Personality requires a trait and GM-chosen alignment.

Armor, Potion, Utility, Weapon, Wand and Scroll bases select their corresponding
benefit/curse family, including recognized legacy scroll/wand native shapes.
Otherwise untyped drafts expose a family choice. Virtues/flaws share the Item
Personality family. Existing results survive a family change and retain their
source table labels; the new family controls subsequent selections/rerolls.
Ten original alternative tables contain six equally likely rows each, resolved
through the existing authenticated GM SDK roll route. Text entry is always
available. These are original suggestions, not official table distributions.

There is no standalone Magic Items or Personalities tab, random item-type roller
or three-part naming aid. Retired category IDs remain recognized solely for
recovering existing saved operations; their exact payloads are not rebuilt.
Existing weapon recipe fields remain readable for older operations; new UI uses
the shared sections without duplicate property controls.

Property text is escaped and appended through `treasurePayload`. Physical items
with additions get native `magicItem`; effects, base mechanics, costs and artwork
remain intact. Boons only receive descriptive additions. No effect inference or
automatic resource tracking is added. Source provenance stays in private receipts.

### Armor treasure procedure

`logic/armor-treasure.ts` owns base eligibility, recipe validation, generated
names and native payload changes. `ui/tools/ArmorParts.tsx` supplies type/bonus/
feature controls inside Treasure's established workflow. The existing-item path
bypasses the recipe and preserves exact source data; shared reset/clear actions
retire the current review and rebuild or clear the selected source draft.

The GM original-draw route also accepts `armor-type`, selecting equally among
current caller-readable ordinary native gear Armor documents. It returns an exact
UUID; the UI resolves it in the current catalog and requests refresh if absent.
This dynamic pool is not a fabricated compendium or a bundled official table.
Bonus/feature draws use versioned original data. Preparation resolves the exact
source again and the existing review/receipt boundary protects saving/assignment.

New armor copies the base AC, properties, slots, cost and artwork. Its bonus adds
to ac.modifier without a duplicate effect. Its baseArmor uses the original value
or the shared Foundry slug of the original base name, preserving mastery selectors.
Feature text is escaped and descriptive. Unchanged existing sources still assign
without creating a library duplicate; generated armor follows the normal Armor
folder save/assign operation. Document preview cards now include the same AC
formatting already used by owned armor cards.

### Potion treasure procedure

`logic/potion-treasure.ts` owns build/existing mode and three validated OriginalPart
features. `ui/tools/PotionParts.tsx` uses the common input/dice rows, individual
choices and atomic roll-all requests through the existing original-draw route.
The original table registry includes three feature tables; no new transport,
cache or native compendium is introduced. Source provenance stays in the existing
private library receipt.

TreasureDraft adds kind Potion only for a validated Potions build recipe. Its
payload has native type Potion, native default artwork, magicItem=true, physical
fields and escaped feature/additive descriptions. It does not infer formulas,
spell links or effects. Existing templates use the unchanged native copy path.
The existing potion action recognizes the new native type; feature generation
adds no consumption/resource behavior. Shared source reset/clear and whole-form
Clear also apply to Potions, including review invalidation and recipient reset.


### Remaining treasure procedures and permanent modifiers

`logic/treasure-procedures.ts` shares validation and exact-source eligibility for
Utility, Scroll/Wand and weapon recipes. Their distinct UI sequences reuse
`TreasureProcedureParts`, the original-draw route and the common delivery path.
New original table IDs extend version1 without changing existing rows. Dynamic
weapon/spell draws use caller-readable native pools; spell tier is rechecked
against the exact Spell at preparation. Tier changes retire spell choice/review.
Weapon/ammunition bases retain native fields; generated names preserve mastery
baseWeapon identity. Basic ammunition's bonus is descriptive/manual, while a
Weapon receives the native weapon-specific attack/damage effects.

`logic/treasure-modifiers.ts` allowlists generated native predefined definitions
for non-expiring equipment AC, ability, slots and initiative grants. UI sends
IDs/amounts only; payload generation constructs native effects through createEffect.
Validation runs before review and again against the resolved item type. Modifiers
participate in source equality and exact review hashing; private receipts retain
the recipe alongside the frozen payload. No source document or Actor is edited.
Native equipped/stashed/identification suppression is handled by the existing
preparation/action path. Armor ac.modifier remains separate from any explicitly
additional effect. Consumables and Boons cannot receive newly authored permanent
equipment grants; copied native effects remain intact. Prose is not executed.


### Item card effects and embedded editing — October 31

Shared item cards include an Effects section in both sheet views and catalog/
treasure previews. Owned cards select only canonical prepared effects belonging
to that exact Item; their status formatter is shared with the Effects tab.
Document previews use the existing lossless effect reader (v14 changes take
precedence over legacy changes) and display enabled/disabled state without
claiming activation on an Actor. Native predefined labels describe known keys;
unknown keys retain their actual name and operation. Values/formulas are shown
as text, never evaluated by the card. No effect mechanics or permissions change.

The module rich-text theme supplies a paper border for embedded editors, including
the Treasure and Creator overrides. Core's editor remains unchanged. Treasure
review no longer requires a redundant recipient-disclosure checkbox; GM access,
source visibility, current-review validation, identification restrictions and exact
save/recovery remain enforced. The review note explains manual written qualities.

## Observed creation corrections (ADR-0012)

Prepared Players initialize the optional Backstab bonus accumulator before effects;
unknown formula paths remain errors. Preparation exposes stored HP separately
from effect-adjusted HP. Later advancement adds the gain to stored values, so
permanent max-HP bonuses apply once. Generator ancestry choices travel as exact
`ancestryTalentChoices` references through preparation and the final review; the
server enforces the native pool/count and retains owned choices on advancement.
The complete native class/ancestry creation matrix is `creator-matrix.test.ts`;
`progression-matrix.test.ts` advances the same Actors from 0 through 10, including
receipt replay, spell quotas and retained source state. See
[ADR-0012](adr/0012-observed-creation-and-card-corrections.md) for scope and limits.

Treasure review validation focuses and scrolls to the first invalid control or
inline error after its busy fieldset unlocks. Required TreasurePart fields show
an asterisk and link their inline error through aria-describedby (ADR-0013).

## Native version admission

Current native minimum: **4.0.0**, with no upper admission bound. See
[ADR-0014](adr/0014-native-version-compatibility.md). Shadowdark retains the published 4.0.6 definitions unchanged. A 4.1.2 milestone admits >=4.0.0 and adds required forward checks for >4.0.6 with new step IDs. Both effect-key checks and pack checks remain mandatory. The light-display setting retains its 4.0.6 minimum.
Dated native verification does not claim parity with every future release.

## Current system contract adoption

[ADR-0016](adr/0016-system-contract-adoption.md) supersedes older compatibility/identity guidance:
Core >=0.24.0, module API >=1.8.0, UI API >=3.6.0, roll API >=1.0.0.
Core 0.24.0 is published; the module adoption remains unreleased and its version is unchanged.
Native matching comes from info.json foundry.systems, not a directory or alias guess.
Core owns provider availability, optional selections, exclusions and refresh.
Existing caller reads and context invalidation consume that scope; no new cache,
transport, settings owner or browser runtime is introduced.
