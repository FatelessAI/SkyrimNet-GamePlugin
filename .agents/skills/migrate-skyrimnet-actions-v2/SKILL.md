---
name: migrate-skyrimnet-actions-v2
description: >-
  Migrate SkyrimNet version 1 custom action YAML files (and plugin manifests) to Actions v2.0,
  or author new version 2 SkyrimNet actions and category files. Activate whenever the user asks
  to upgrade, port, convert, or create SkyrimNet actions/*.yaml files, flatten SUB_CATEGORY
  folders, wire choicesFrom decorators, bind Public API v22 nativeHandler actions, or validate
  a SkyrimNet action plugin.
---

# Migrate & Author SkyrimNet Actions v2.0

Use this runbook whenever porting a SkyrimNet plugin's `actions/*.yaml` files from `version: 1` to `version: 2`, or creating new `version: 2` actions.

---

## Phase 1: Inspect the Target Mod Before Editing

1. **Locate the plugin root:** Find `manifest.json` and all `actions/*.yaml` files (typically under `plugins/<author>/<slug>/`, `SKSE/Plugins/SkyrimNet/external/<author>.<slug>/`, or the mod's source folder).
2. **Inventory existing v1 files:**
   - Separate **empty `SUB_CATEGORY` folder files** (`customCategory` set, `executionFunctionName` and `nativeHandler` both empty) from **executable leaf actions**.
   - Map every parent `customCategory` (and nested `customParentCategory` chain) to its `eligibilityRules` so no parent eligibility check is lost when folder files are removed.
3. **Verify target signatures & mod decorators:**
   - If Papyrus `.psc` source files (or live `skyrimnet-mcp` tools like `get_quest_script_functions` / `get_decorators`) are available, inspect the exact parameter order and Papyrus types (`Actor`, `Form`, `ObjectReference`, `Spell`, `Int`, `Float`, `Bool`, `String`, or typed arrays including `Actor[]`, `Form[]`, `String[]`, and derived form arrays like `Armor[]`, `Weapon[]`, `Spell[]`, `Keyword[]`, `Faction[]`) and any custom C++/Papyrus decorators the mod registers for `choicesFrom` or `eligibilityRules`.
   - Note whether any Papyrus wrapper can be upgraded from fragile name-string lookup (`String asItemName`) to direct typed parameters (`Form akItem`, `Armor[] akOutfit`, `Actor akTarget`), or whether an SKSE C++ mod wants to replace a Papyrus quest trampoline with a `nativeHandler` registered via `PublicRegisterNativeActionHandler` (Public API v22) — **only** if the user wants `.psc`/`.pex` or C++ changes too; otherwise keep the existing Papyrus signature and parameter order intact.

---

## Phase 2: Update `manifest.json`

Add `"action_contract_version": 2` to `manifest.json` once all `actions/*.yaml` files in the bundle are migrated:

```json
{
  "action_contract_version": 2
}
```

*(If migrating only a subset of files in a large pack first, keep `manifest.json` unchanged and set `version: 2` per migrated `.yaml` file until the whole pack is converted.)*

---

## Phase 3: Transform Every Action YAML (`version: 2`)

### 1. Flatten `SUB_CATEGORY` Containers & Assign `category`
- Copy all `eligibilityRules` from parent `SUB_CATEGORY` container YAML files onto each child leaf action (prepending parent rules before leaf rules so `Rule1 AND Rule2` semantics stay identical).
- Delete the empty `SUB_CATEGORY` container `.yaml` files and remove `customCategory` / `customParentCategory` from leaf actions.
- Set `category:` on every leaf action to one of the **10 standard category IDs**:
  - `combat` (attack, ceasefire, yield, arrest, intimidate, spare)
  - `follower` (follow along, join as companion, wait here, stop following, dismiss)
  - `movement` (walk to, sit, lie down, stand up, carriage travel)
  - `items` (give, take, let inspect pack, equip, unequip, consume)
  - `economy` (open trade, buy, sell, give gold, repay debt, rent room, train)
  - `magic` (heal, buff, ward, summon, cast spell)
  - `expression` (sing a song, compose a song, stop singing, dance, gesture)
  - `relationships` (propose dating/marriage, accept/refuse, breakup, divorce, affair milestones)
  - `intimacy` (start, guide, change pace/position, or end affectionate/intimate scenes)
  - `world` (doors, locks, campfires, quest/world interactions)
- Only create a custom `kind: category` file (`version: 2`, `kind: category`, `name`, `categoryId`, `displayName`, `summary`) if none of the 10 standard categories fit.

### 2. Author `label`, `summary`, and `description`
- **`name`:** Keep matching the `.yaml` filename stem case-insensitively (`actions/givegold.yaml` ↔ `name: GiveGold`). Preserve existing `name` when possible so user cooldown/enable overrides keep working.
- **`label` (required):** 2–4 lowercase natural words (`follow along`, `give gold`, `rent a room`, `change scene pace`). Strip mod prefixes (`TTM_`, `TTON_`, `Sever_`, `SA_`) and underscores. Multiple variant actions may share a `label` when their `description`s clearly distinguish them.
- **`summary` (required):** Single sentence (`<= 160` chars; Inja `{{ ... }}` allowed) stating what happens right now (used for semantic indexing and resolver disambiguation). If the action has major side effects, surface them dynamically (e.g. `"Accept marriage—will end your romance with {{ otherPartner }}."`).
- **`description` (required in practice):** Multi-sentence rubric read post-reply to verify immediate present-turn commitment and bind slots:
  - State what committing **right now** in this beat looks like.
  - Explicitly exclude common false-fire traps: threats/ultimatums (*"leave or I gut you"*), unmet prerequisites (*"pay me 20 gold first, then I'll do it"*), hypotheticals, quotes, or future plans (*"we can leave at dawn"*).
  - Do not waste words repeating `eligibilityRules` checks that already gated the action.

### 3. Execution Target (Mutually Exclusive)
Set **one** target — never both:
- **Papyrus Quest Script:** `questEditorId`, `scriptName`, `executionFunctionName`
- **C++ Native Handler:** `nativeHandler` (no whitespace, e.g. `BardSinging.PlayKnownSong` or an SKSE plugin ID registered via `PublicRegisterNativeActionHandler` in Public API v22; omit `questEditorId`, `scriptName`, and `executionFunctionName`).
  - **`nativeHandler` parameter conventions:** The C++ callback receives `(uint64_t entityUuid, const char* paramsJson)` directly, so omit `- type: speaker` from `parameterMapping` unless your JSON parser specifically expects a `"speaker"` hex-string field. Always include `name:` on `- type: static` entries so they serialize into `paramsJson`. Dynamic `kind: actor` slots bind a 64-bit integer `EntityUUID` (`uint64_t`, validated live before queueing and convertible on the game thread via `PublicUUIDToFormID`).

### 4. Convert `parameterMapping` (Preserve Exact Positional Order for Papyrus!)
For Papyrus actions, keep `- type: speaker` and `- type: static` (`value: ...`) at their exact indices. Upgrade every `- type: dynamic` (and `dynamic_uuid`) entry with `slot` (unique single-word or `snake_case` identifier, e.g. `recipient`, `gold_amount`, `song_title`) and `kind`:

| v1 Parameter Pattern | v2 `kind` & Modifiers |
|---|---|
| Target `Actor` (`useNearbyActors: true`) | `kind: actor`, `choicesFrom: get_nearby_actor_choices(npc.UUID)` (optional default; remove `useNearbyActors`). Add `many: true` for `Actor[]`. |
| Pipe enum in description (`"a\|b\|c"`) | `kind: choice` with `choices:` (`[a, b, c]`, `{a: "criterion", ...}`, or `[{key, display, criterion, minConfidence}]`). |
| Carried item / worn gear / spell / furniture / world ref | `kind: choice` with `choicesFrom:` (`get_actor_inventory_choices(npc.UUID)`, `get_worn_equipment_choices(npc.UUID)`, `get_actor_spell_choices(npc.UUID)`, `get_nearby_furniture_choices(npc.UUID)`, `get_nearby_object_choices(npc.UUID)`, `get_bard_known_song_choices(npc.UUID)`, or a mod decorator returning `[{value, label, display}]`). Add `open: true` if spoken custom text outside the list is valid; add `many: true` for array params (`Form[]`, `Armor[]`, `Weapon[]`, `Spell[]`, `String[]`, etc.). |
| Gold, quantity, duration (`Int` / `Float`) | `kind: number` with `min:` / `max:`. Add `buckets: [{key, min, max, representative, criterion}]` if dialogue often uses approximate phrases (*"a few coins"*). |
| Boolean toggle (`Bool`) | `kind: bool` (alias `flag` also accepted; optional `optional: true`, `default: false`). |
| Free-form prose (`String` message, topic, reason) | `kind: text` (optional `optional: true`, `default: ""`). On mixed `version: 2` actions, Jev still binds all sibling closed slots and runs the 4-way commitment gate first, calling `ActionExtractor` only for the `text`/`open` slot if Jev commits—still prefer `kind: choice` (`+ open: true`) when enumerable to avoid the extra chat call. |

**Key slot modifiers:**
- **`infer: false` (default) vs `infer: true`:** Keep `infer: false` when the target/item must be stated or clearly implied in dialogue. Set `infer: true` when unspoken scene context should pick the best fit (nearest furniture, scene pace/position, initiator, relationship tone).
- **`dependsOn: <other param name or slot>`:** Use when a slot's `choicesFrom` depends on an earlier slot's bound value (available as `{{ bound_slots.<paramName> }}` and `{{ <slot> }}` when `<slot>` is a valid identifier without spaces). Must be acyclic.
- **`optional` & `default`:** Set `optional: true` + `default: <val>` only when the action should still execute if the slot was omitted.

### 5. Set `risk`, `minConfidence`, `group` & `eventString`
- **`risk`:** Valid values are **`normal`** (default `0.50` gate), **`medium`** (`0.60`), or **`high`** (`0.70`, for attacking, handing over gold/items, permanent companion recruitment/dismissal, marriage/divorce/breakup). Every risk level is checked; `minConfidence: 0` removes the check for one action unless a picked choice option sets its own `minConfidence`.
- **`minConfidence`:** Optional `[0.0, 1.0]` override (e.g. `0.75`–`0.85` on irreversible relationship or crime actions).
- **`group` + `exclusive: true`:** Add on mutually exclusive sibling actions (e.g. `group: follower_state` across `follow along`, `wait here`, `stop following`). **Follower hand-over contract:** placing a pack's follow/wait/stop actions in `category: follower` with `group: follower_state` is the authoritative v2 signal that tells core's `AccompanyTarget` (`follow along`) and overlapping vanilla/DLC follower dialogue beats to step aside whenever those actions are eligible (unrelated `category: follower` actions that omit `group: follower_state` will not suppress core).
- **`eventString` & `confirmationText`:** Reference `{{ actor.name }}`, `{{ player.name }}`, and `{{ <slot> }}` or `{{ <paramName> }}` (both automatically render human-readable display labels instead of raw UUIDs or hex FormIDs).

---

## Hard Rules & Pitfalls to Avoid

1. **Never write `papyrusType:` in YAML:** SkyrimNet reflects Papyrus parameter types automatically from the compiled `.pex` script (or `NativeActionRegistry`).
2. **Never put spaces inside `{{ <slot> }}` Inja expressions:** Prefer single-word or `snake_case` `slot` names (`gold_amount`, `song_title`, `recipient`). If a `slot` name contains spaces, reference `{{ <paramName> }}` (or `bound_slots.<paramName>`) in `eventString`, `confirmationText`, and `choicesFrom`—writing `{{ gold amount }}` fails Inja parsing (`ACTION_V2_TEMPLATE`).
3. **Never write `risk: low`:** Only `normal`, `medium`, and `high` are valid (`ACTION_V2_RISK`).
4. **Never leave `comparisonOperator` blank** in `eligibilityRules` (`==`, `!=`, `>`, `<`, `>=`, `<=`, `contains`, `not_contains`, `is_null`, `is_not_null`, `is_empty`, `is_not_empty`).
5. **Use `currentActor` and `player` in `eligibilityRules` `arguments`:** Never write `npc.UUID` or `actor.UUID` inside `eligibilityRules` `arguments` (`npc.UUID` is for Inja expressions like `choicesFrom: get_nearby_actor_choices(npc.UUID)`).
6. **Prefer `is_effectively_following` over `is_follower`** when gating temporary `follow along` vs `wait here` actions so waiting followers can be asked to follow again.
7. **Never change `parameterMapping` order on Papyrus actions** unless the underlying `.psc` + compiled `.pex` function signature was intentionally changed to match.
8. **Check the plugin's `prompts/` folder too:** `ACTION:` and `PARAMS` text, `TriggerDialogueLine`, and lists that print `action.description` or `action.parameterSchema` belong to v1. Replace them as "Text about actions" in `docs/modding/prompts-and-decorators.md` describes, and never read `action_menu` or `eligible_actions` in a file under `prompts/submodules/guidelines/` or `system_head/`.

---

## Phase 4: Validate Every Migrated Plugin

Run `content-validate` (or `mcp_skyrimnet-mcp_validate_custom_action` per file when connected to a running game):

```powershell
# From the SkyrimNet build output (or wherever content-validate.exe is installed):
content-validate.exe "C:\path\to\plugin-folder"
```

Fix every `ACTION_*` or `YAML_*` error before finishing:
- Zero `ACTION_V2_*`, `ACTION_TARGET*`, `ACTION_ELIGIBILITY`, `NAME_STEM_MISMATCH`, or `ACTION_V2_TEMPLATE` errors may remain.
