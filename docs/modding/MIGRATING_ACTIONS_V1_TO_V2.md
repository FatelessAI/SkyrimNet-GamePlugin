# Migrating Actions from v1 to v2

For mod authors updating existing SkyrimNet `actions/*.yaml` files to Actions v2.0.

> **Looking up a specific YAML field?** See **[ACTIONS_V2_REFERENCE.md](ACTIONS_V2_REFERENCE.md)** for every top-level, parameter, category, and eligibility field.

---

## TL;DR — Two Ways to Migrate

### Option A: One-Click Upgrade in the Dashboard (Fastest for Small Mods)
1. Open the SkyrimNet **Dashboard → Action Library**, find your v1 action, and click **Edit**.
2. Click **Upgrade to v2** in the top banner. SkyrimNet automatically:
   - Turns `CamelCase` / `snake_case` names into a natural lowercase `label`,
   - Pulls the first sentence of `description` into `summary`,
   - Maps old `customCategory` names onto the 10 standard categories,
   - Strips Papyrus prefixes (`akTarget` → `target`, `aiGold` → `gold`) and fills in `kind: actor | choice | number | bool | text`.
3. Double-check `risk`, `choicesFrom`, and `description`, click **Save**, and run `content-validate` on your plugin folder.

### Option B: Updating YAML Files Directly (Best for Larger Action Packs)
1. Add `"action_contract_version": 2` to your `manifest.json`.
2. Delete empty `SUB_CATEGORY` "folder" `.yaml` files and copy their `eligibilityRules` onto the real actions that were inside them.
3. Add `version: 2`, `label`, `summary`, and `category` (one of the 10 standard categories) to every action.
4. Add `slot` and `kind` (`actor`, `choice`, `number`, `bool`, or `text`) to every `type: dynamic` parameter.
5. Run `content-validate <your-plugin-folder>` until there are 0 errors.

---

## Do Unported v1 Actions Still Work?

**Yes.** You do not have to migrate overnight — existing `version: 1` actions keep loading and running automatically. Behind the scenes, SkyrimNet generates a temporary menu label for them and still protects them with the new post-reply check.

The same goes for actions that a script registers with `RegisterAction` or a DLL with `PublicRegisterCPPAction`. Three things to check in any v1 action:

**1. Which parameters are required.** If the reply gives no value for a required parameter, the action does not run, and the NPC gets a private note about what was missing. Any other parameter may stay empty. How you declared the parameter decides:

| Declared in | Required when |
|---|---|
| A schema with a text per parameter: `{"target": "actor"}` | Never: this form cannot mark a parameter as required. |
| A schema with an object per parameter: `{"target": {"type": "actor"}}` | The object has `"required": true` or `"optional": false`. |
| A JSON Schema: `{"type": "object", "properties": {"target": {"type": "string"}}, "required": ["target"]}` | Its `required` list names the parameter. |
| `parameterMapping` in a YAML file | The entry has neither `optional: true` nor a `default`. |

The wording of a text or description is not read for this, so writing "optional:" in one changes nothing.

For an actor or a list of values, an answer like "none" or "nobody" counts as empty. Any other answer that is not in the list and not someone nearby stops the action, even for an optional parameter, and the NPC gets the note.

**2. What a registered script or DLL receives.** An empty parameter's key is **missing** from the JSON. Read every parameter with a default, for example `SkyrimNetApi.GetJsonActor(paramsJson, "target", None)`.

A yes/no nobody mentioned can be missing too if the action also has a text or number parameter, or if no decision model is available. Otherwise it arrives as `false`, even if you marked it as required.

The first word of the declared type decides what a value arrives as. It must be the whole word: `"int: how many"` is a number, but `"intended target"` is text.

| Declared type | What arrives |
|---|---|
| `actor` | The actor's UUID, a number. Read it with `GetJsonActor`, or in a DLL with `PublicUUIDToFormID`. `GetJsonString` returns its default. |
| `bool`, `boolean` | `true` or `false`. |
| `int`, `integer` | A whole number. A fraction is rounded. |
| `float`, `number` | The number with its fraction. A whole one arrives as `5`, not `5.0`. Read it with `GetJsonFloat`: `GetJsonInt` returns its default for `2.5`. |
| Anything else | Text, even when it is a number (`"5"`). So is the value chosen from a list such as `"wave\|bow\|salute"`, also with a number type (`"int: 1\|2\|3"`). |

**3. How strict the check is.** v1 actions are checked at `risk: medium` (`0.60`). A YAML action can set its own `risk` or `minConfidence`, even while it is still `version: 1`. `RegisterAction` and `PublicRegisterCPPAction` cannot: if such an action needs a looser check, or none, ship it as an [action file](ACTIONS_V2_REFERENCE.md#b-what-runs-in-the-game-choose-one-target) and remove the registration, which would replace the file's action of the same name. Read [what each field does](ACTIONS_V2_REFERENCE.md#c-safety-confidence--multi-action-fields) before you turn the check off.

**Why upgrade to v2 anyway?**
- **No more broken item/spell lookups:** Instead of hoping the AI types an exact item name or hex ID, `choicesFrom: get_actor_inventory_choices(npc.UUID)` shows real carried items and hands the exact `Form` directly to Papyrus.
- **Much cleaner dialogue prompts:** Your actions fit neatly into the 10 standard categories as compact flat labels, leaving more room and attention for roleplay.
- **Fewer false triggers:** Every v2 action gets the post-reply commitment check, with a bar set by `risk` (or `minConfidence`). A clear `description` helps it keep NPCs from firing actions when joking, threatening (*"Touch that again and I'll gut you!"*), or setting a price first (*"Twenty septims first, then I'll unlock it"*).

---

## Does Your Plugin Also Ship Prompt Files?

Look through its `prompts/` folder for `embed_actions_in_dialogue`, `eligible_actions`, `parameterSchema`, `TriggerDialogueLine` and `ACTION:`. Text written for the old format contradicts the new one, and a list that prints an action's `description` or `parameterSchema` has nothing left to print. [Text about actions](prompts-and-decorators.md#text-about-actions) says what each of these holds now, what to check instead, and where text about your actions goes.

---

## Step-by-Step Migration Guide

### Step 1: Opt Your Plugin In (`manifest.json`)

Add `"action_contract_version": 2` to your plugin's `manifest.json`:

```json
{
  "id": "author.my-mod",
  "type": "bundle",
  "title": "My Mod Actions",
  "author": "author",
  "version": "2.0.0",
  "min_skyrimnet_version": "0.30.0",
  "action_contract_version": 2
}
```

*(Tip: If you want to migrate a huge pack a few files at a time before flipping `manifest.json`, leave `manifest.json` alone for now and put `version: 2` at the top of each migrated `.yaml` file as you go.)*

---

### Step 2: Flatten Old `SUB_CATEGORY` Folder Files

In Actions v1, packs often shipped "folder" `.yaml` files that had `customCategory: COMBAT_MOVES`, **no** `executionFunctionName`, and shared `eligibilityRules` for every action inside that folder.

In Actions v2, there are no nested sub-menus — all actions live directly inside the **10 standard categories**:
`combat`, `follower`, `movement`, `items`, `economy`, `magic`, `expression`, `relationships`, `intimacy`, `world`.

**What to do:**
1. Find any `.yaml` file in `actions/` that has `customCategory` and an empty `executionFunctionName`.
2. Copy its `eligibilityRules` onto each real action file that used `customCategory: <THAT_FOLDER>`.
3. Delete the empty folder `.yaml` file, and remove `customCategory` / `customParentCategory` from the real action files.
4. Set `category:` on each real action to the matching standard category (for example, `combat`).

---

### Step 3: Add `label` and `summary`, and Sharpen `description`

In v1, `name` and `description` tried to do everything at once. In v2, each field has one clear job:

- **`label`:** **2–4 everyday lowercase words** describing the action (`give gold`, `rent a room`, `follow along`, `start intimate scene`). The NPC writes `<game_action>give gold</game_action>` at the end of its line. Avoid mod prefixes (`TTM_`, `SA_`) or underscores.
- **`summary`:** **One short sentence (`<= 160` chars)** used to match what the NPC said to the right action (it is not shown in the menu, which lists labels only):
  ```yaml
  summary: "Hand coins directly to someone nearby right now."
  ```
- **`description`:** Read *after* the NPC speaks to confirm the NPC actually did it **right now** and to pick parameters. Always include:
  1. What committing **right now** looks like, and
  2. Common traps that must **not** trigger the action (refusals, threats, future plans, or asking the player to do something first).

**Before (v1):**
```yaml
name: Sever_GiveGold
customCategory: ECONOMY
description: "Give gold to an actor. Only use when giving money. Pass recipient name and amount."
```

**After (v2):**
```yaml
version: 2
name: Sever_GiveGold
label: give gold
summary: "Hand coins from your purse to someone nearby right now."
description: >
  Hand septims directly to the recipient right now in this turn.
  Do NOT use when merely discussing prices, promising payment later, demanding payment FROM
  someone else, or setting a condition first ("do the job first, then I'll pay you").
category: economy
risk: high
```

---

### Step 4: Upgrade Every `type: dynamic` Parameter

Keep your `parameterMapping` entries in the **exact same order** as your Papyrus function parameters (`- type: speaker` and `- type: static` stay unchanged!). For each `- type: dynamic` entry, add `slot` and `kind`:

#### Pattern A: Target Person (`Actor`)
**Before (v1):**
```yaml
  - type: dynamic
    name: akTarget
    useNearbyActors: true
    description: "Name of the nearby actor to heal"
```
**After (v2):**
```yaml
  - type: dynamic
    name: akTarget
    slot: patient
    kind: actor
    choicesFrom: get_nearby_actor_choices(npc.UUID)
    description: "Who you are healing right now."
```

#### Pattern B: Fixed Text Options (`"a|b|c"` in v1 descriptions)
**Before (v1):**
```yaml
  - type: dynamic
    name: asStyle
    description: "Combat style to use: aggressive|defensive|ranged"
```
**After (v2):**
```yaml
  - type: dynamic
    name: asStyle
    slot: combat_style
    kind: choice
    choices:
      aggressive: Rush into melee and press the attack.
      defensive: Hold ground, block, and protect allies.
      ranged: Keep distance and use bows or magic.
    description: "Which combat approach you are switching to right now."
```

#### Pattern C: Inventory Item, Spell, or World Furniture (`Form` / `Spell` / `ObjectReference`)
**Before (v1):**
```yaml
  - type: dynamic
    name: asItemName
    description: "Exact name of the item in your inventory to give"
```
**After (v2):** *(If your Papyrus function takes `Form` — recommended — SkyrimNet passes the exact `Form` directly; if your older Papyrus function still takes `String`, SkyrimNet passes the chosen value string cleanly too.)*
```yaml
  - type: dynamic
    name: akItem
    slot: item
    kind: choice
    choicesFrom: get_actor_inventory_choices(npc.UUID)
    description: "Which item from your pack you are handing over right now."
```

#### Pattern D: Numbers & Gold Amounts (`Int` / `Float`)
**Before (v1):**
```yaml
  - type: dynamic
    name: aiAmount
    description: "Amount of gold (integer between 1 and 500)"
```
**After (v2):**
```yaml
  - type: dynamic
    name: aiAmount
    slot: gold_amount
    kind: number
    min: 1
    max: 500
    description: "How many septims you are handing over right now."
```
*(Tip: If NPCs often say things like "take a few coins" without a number, add `buckets` — see [ACTIONS_V2_REFERENCE.md §3](ACTIONS_V2_REFERENCE.md#how-to-write-buckets-kind-number).)*

#### Pattern E: Yes / No Flags (`Bool`)
**Before (v1):**
```yaml
  - type: dynamic
    name: abRun
    description: "true to run, false to walk"
```
**After (v2):**
```yaml
  - type: dynamic
    name: abRun
    slot: run
    kind: bool
    optional: true
    default: false
    description: "True if hurrying or running; false if walking normally."
```
*(Word the flag so that `false` is the normal case: a yes/no nobody mentioned can arrive as `false` even with `default: true`.)*

#### Pattern F: Open Free-Form Text (`String` — letters, custom topics, reasons)
**Before (v1):**
```yaml
  - type: dynamic
    name: asReason
    description: "Short explanation of why you made this decision"
```
**After (v2):**
```yaml
  - type: dynamic
    name: asReason
    slot: reason
    kind: text
    optional: true
    default: ""
    description: "One-sentence summary of your stated reason."
```

---

### Step 5: Pick `risk`, `infer`, and Conflict `group`s

1. **Set `risk`:**
   - `risk: normal` *(default)* for harmless or easily undone actions (`follow along`, `wait here`, `sit`, `sing a song`). Checked at a `0.50` bar; set `minConfidence: 0` if one action should skip the check (a choice option with its own `minConfidence` still brings it back).
   - `risk: medium` for noticeable state changes (`rent room`, `equip gear`, `change patrol`).
   - `risk: high` for fights, handing over gold/items, permanent companion recruitment/dismissal, or relationship commitments (`attack`, `give gold`, `propose marriage`, `divorce`).
2. **Decide whether silent context should fill in unspoken slots (`infer`):**
   - Leave `infer: false` (default) when the NPC **must** specify who/what in dialogue (for example, *which* item is being given or *who* is being attacked). If unspoken, SkyrimNet safely holds off and leaves a private note for the NPC.
   - Set `infer: true` when the NPC normally wouldn't say the parameter out loud (for example, picking the nearest chair to sit in, or judging whether an accepted proposal was warm or reluctant).
3. **Prevent conflicting actions in the same reply (`group` + `exclusive`):**
   - Put mutually exclusive actions into the same `group` with `exclusive: true` (for example, `group: follower_state` on `follow along`, `wait here`, and `stop following`).

---

### Step 6: Validate Your Plugin

Run `content-validate` against your plugin folder before testing in-game or publishing:

```powershell
content-validate.exe "path\to\your-mod-plugin"
```

Common validation messages and quick fixes:
- **`ACTION_V2_LABEL` / `ACTION_V2_SUMMARY` / `ACTION_V2_CATEGORY`:** Add the missing `label`, `summary`, or `category` field (or set `kind: category` if the file is a category definition).
- **`ACTION_V2_RISK`:** Valid values are `normal`, `medium`, or `high` (there is no `low`).
- **`ACTION_V2_PARAM_KIND`:** Every `type: dynamic` parameter needs `kind: actor | choice | number | bool | text`.
- **`ACTION_V2_CHOICES`:** Every `kind: choice` parameter needs either `choices:` or `choicesFrom:`.
- **`ACTION_TARGET` / `ACTION_TARGET_CONFLICT`:** Provide *either* `questEditorId` + `scriptName` + `executionFunctionName` *or* `nativeHandler` (never both).
- **`ACTION_ELIGIBILITY`:** A condition in `eligibilityRules` has a blank `comparisonOperator` — set `"=="`, `"!="`, etc.

---

## Proven Patterns from Complex Action Packs

### 1. Follower & Gameplay Packs
- **Automatic hand-over from core's `follow along` (`group: follower_state`):** Put your pack's follow/wait/stop actions in `category: follower` with `group: follower_state` (and `exclusive: true`). Whenever an eligible v2 action in `category: follower` declares `group: follower_state` — or whenever the speaker is already another follower framework's teammate without a SkyrimNet `FollowPlayer` package — core's built-in `AccompanyTarget` (`follow along`) and overlapping vanilla/DLC follower dialogue beats automatically step aside so your pack owns follower state without duplicates. Unrelated `category: follower` actions that omit `group: follower_state` do **not** suppress core's `follow along`.
- **Separate temporary travel from permanent recruitment:** Keep casual `follow along` / `stop following` (`risk: normal`) distinct from permanent follower-framework `join as companion` / `dismiss companion` (`risk: high`).
- **Use `is_effectively_following` instead of `is_follower`:** Gate `follow along` on `is_effectively_following == false` and `wait here` on `is_effectively_following == true` so waiting followers can be asked to follow again, and clarify in `wait here`'s `description` that *"walk ahead and meet me at the inn"* is **not** waiting on this spot.
- **Two-step shopping (`dependsOn`):** When buying from a nearby merchant, bind `vendor` (`kind: actor`) first, then set `dependsOn: vendor` on the `item` parameter (`choicesFrom: "get_merchant_choices(bound_slots.akVendor)"`).
- **Full outfits (`many: true`):** On `EquipArmor`, set `many: true` on a `Form[]` (or derived `Armor[]`, `Weapon[]`, `Spell[]`) parameter so an NPC can put on helmet, cuirass, and boots in one turn.
- **SKSE C++ plugins (`nativeHandler`, Public API v22):** C++ mods can skip Papyrus quest wrappers by calling `PublicRegisterNativeActionHandler` and setting `nativeHandler: MyMod.DoAction` in YAML (omit `- type: speaker`, include `name:` on any `- type: static` entry, and convert `kind: actor` `uint64_t` `EntityUUID` values via `PublicUUIDToFormID`).

### 2. Relationship & Consequence Packs
- **Document real consequences in `summary` and `description`:** Use clear 1-sentence `summary` strings (for semantic indexing and resolver disambiguation) and `{{ ... }}` placeholders in `description` so the resolver sees side effects (e.g. `"Accept marriage—will end your current romance with {{ otherPartner }}."`).
- **Separate "asking" from "answering":** Give the initiator and responder distinct labels (`propose marriage` vs `answer marriage proposal`) and distinct `eligibilityRules` (e.g. whether a proposal is currently pending).
- **Scale `minConfidence` with permanence:** Use `0.60` for casual dating, and `0.75`–`0.85` (`risk: high`) for marriage, breakup, divorce, or exposing secrets.

### 3. Scene & Intimacy Packs
- **Swap start vs. active-scene controls automatically:** Put both scene-starting actions and mid-scene controls in `category: intimacy`. Gate start actions on `is_in_scene == false` and mid-scene controls (`change activity`, `adjust pace`, `end scene`) on `is_in_scene == true` so the menu switches cleanly without subcategories.
- **Use `infer: true` for stage directions:** People rarely name furniture IDs or pacing labels out loud in intimate dialogue. Marking `furniture`, `pace`, and `activity` as `infer: true` lets SkyrimNet pick the natural match from the scene context.
