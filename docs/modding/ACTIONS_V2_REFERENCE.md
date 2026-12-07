# Actions v2.0 Authoring & Migration Guide

Actions v2.0 separates **dialogue generation** from **parameter binding**:

1. **Compact 10-Category Menu (`components/action_menu.prompt`):** Eligible actions are grouped into 10 standard categories at the end of `dialogue_response.prompt`. Unfocused categories render as compact `label1, label2` lists; focused categories and actions expand 1-line Inja `summary` descriptions within a deterministic `1,500`-token budget.
2. **Natural `<game_action>` Intent Tag:** The dialogue LLM speaks naturally in character and ends every reply with `<game_action>label</game_action>`, `<game_action>label | brief specifics</game_action>`, or `<game_action>none</game_action>` — never raw JSON, UUIDs, or hex FormIDs.
3. **Typed Post-Reply Binding (`ActionV2Pipeline`):** After speech commits, SkyrimNet resolves shared/category labels (`ActionResolver`), binds typed slots and verifies immediate present-turn commitment (`ActionSlotBinder` on the `decisions` model, or `ActionExtractor` `json_schema` on `action_evaluation` when no decision provider is configured), and dispatches pre-bound UUIDs, FormIDs, scalars, and typed Papyrus arrays directly to Papyrus/C++.

---

## 1. Bundle Opt-In (`manifest.json`)

Add `"action_contract_version": 2` to your plugin's `manifest.json` so `content-validate` enforces `version: 2` rules across every file under `actions/`:

```json
{
  "id": "author.my-action-pack",
  "type": "bundle",
  "title": "My Action Pack",
  "author": "author",
  "version": "2.0.0",
  "min_skyrimnet_version": "0.30.0",
  "action_contract_version": 2
}
```

> Unported `version: 1` actions continue to load at runtime through `ActionV1Adapter`, which inherits parent `SUB_CATEGORY` `eligibilityRules`, maps legacy category aliases onto the 10 standard categories, derives natural labels/summaries, and routes closed `Actor`/`Bool`/`a|b|c` slots to the decision model and free-form parameters to `ActionExtractor`.

---

## 2. Standard Categories (`kind: category`)

Every `version: 2` action sets `category:` to one of the 10 standard category IDs shipped in `skyrimnet.base/actions/cat_*.yaml`:

| `category` ID | Display Name | Typical Actions & Default `focusWhen` |
|---|---|---|
| `combat` | Combat & Standoff | Attack, ceasefire, yield, arrest, intimidate, spare (`is_in_combat` / drawn weapons / guard dialogue) |
| `follower` | Follower & Companion | Follow along, join as companion, wait here, stop following, dismiss (`is_effectively_following` / follower) |
| `movement` | Movement & Posture | Walk to, sit, lie down, stand up, carriage travel (`JobCarriageFaction`) |
| `items` | Items & Gear | Give, take, inspect pack, equip, unequip, consume |
| `economy` | Trade & Coin | Barter, buy, sell, give gold, repay debt, rent room, train (`JobMerchantFaction` / innkeepers / trainers) |
| `magic` | Magic & Spells | Heal, buff, ward, summon, cast spell |
| `expression` | Expression & Music | Sing known song, compose song, stop singing, dance, gesture (`JobBardFaction`) |
| `relationships` | Relationships & Commitments | Propose dating/marriage, breakup, divorce, affair milestones (`PlayerMarriedFaction` / Lover rank) |
| `intimacy` | Intimacy & Affection | Start, guide, adjust pace/position, or end affectionate/intimate scenes |
| `world` | World & Quests | Projected quest dialogue beats, doors, locks, campfires, world objects |

Category descriptor files (`actions/cat_<id>.yaml`) carry `kind: category`, `version: 2`, `name`, `categoryId`, `displayName`, `summary`, and optional `focusWhen` (boolean, Inja expression, or `eligibilityRules` array). Categories automatically stay focused for 2 turns after an action in that category executes.

---

## 3. Action Schema (`version: 2`)

```yaml
version: 2
name: GiveItem                      # Must match filename stem (`giveitem.yaml`, case-insensitive)
label: give item                    # 2-4 lowercase natural words written inside <game_action>...</game_action>
summary: "Hand an item from your pack to someone nearby right now."
description: >                      # Multi-line rubric read by the post-reply resolver & commitment gate
  Physically hand a carried item to the recipient right now in this exchange.
  Do NOT use when merely discussing items, promising something later, or setting a price first.
category: items
risk: normal                        # low | normal | high (high defaults to 0.70 4-way commitment gate + omits <internal_thought>)
minConfidence: 0.60                 # Optional explicit commitment threshold override (0.0 - 1.0)
focusWhen: false                    # Optional bool, Inja expression, or eligibilityRules array
group: item_transfer                # Optional mutual-exclusion group within a single reply
exclusive: true                     # At most one action per `group` fires per turn

questEditorId: MyMod_Controller
scriptName: MyMod_Actions
executionFunctionName: GiveItem_Execute
defaultPriority: 5
enabled: true

parameterMapping:
  - type: speaker
  - type: dynamic
    name: akRecipient
    papyrusType: Actor
    slot: recipient
    kind: actor
    choicesFrom: get_nearby_actor_choices(npc.UUID)
    description: "Who receives the item right now."
  - type: dynamic
    name: akItem
    papyrusType: Form
    slot: item
    kind: choice
    choicesFrom: get_actor_inventory_choices(npc.UUID)
    description: "Which item from {{ decnpc(npc.UUID).name }}'s inventory is handed over."
  - type: dynamic
    name: aiCount
    papyrusType: Int
    slot: quantity
    kind: number
    min: 1
    max: 100
    default: 1
    description: "How many copies to hand over (defaults to 1 when unspecified)."

eventString: "{{ actor.name }} handed {{ quantity }}x {{ item }} to {{ recipient }}."
isShortLived: false
```

### Key Action Fields
- **`label` (required):** Short lowercase verb phrase (`follow along`, `give gold`, `propose marriage`). Multiple actions may intentionally share a `label` when they represent variants of one conversational beat — `ActionResolver` picks the exact action post-reply using each action's `description`.
- **`summary` (required):** Single-line (`<= 160` chars, Inja-enabled) menu hint shown when the category or action is focused.
- **`description` (required):** Detailed semantic rubric evaluated after speech by `ActionResolver` and `ActionSlotBinder`. State positive commitment criteria and common false-positive traps (threats, unmet preconditions, future plans).
- **`risk` & `minConfidence`:**
  - `low`: `0.0` gate floor unless `minConfidence` is set (e.g., harmless posture/gesture).
  - `normal` (default): `0.60` gate floor when parameterized or `minConfidence` set.
  - `high`: `0.70` 4-way commitment gate floor (`committed_now` vs `conditional_prerequisite` / `threat_hypothetical_or_future` / `not_committed`), omits `<internal_thought>` so private irritation cannot suppress/trigger irreversible actions, and extracts spoken number words strictly from the speaker's line.
- **`eventString` Display Overlay:** Both `{{ akItem }}` (`name`) and `{{ item }}` (`slot`) resolve to the human-readable **display label** (`"Fine Iron Sword"`, `"Lydia"`) rather than raw hex FormIDs or UUIDs.

---

## 4. Parameter Slot Kinds (`parameterMapping`)

Every `- type: dynamic` entry declares `slot` (human-readable slot label) and `kind`:

| `kind` | Supported Modifiers | Binding Behavior |
|---|---|---|
| `actor` | `choicesFrom` (defaults to `get_nearby_actor_choices(npc.UUID)`), `infer`, `optional`, `many`, `dependsOn` | Binds directly to `EntityUUID` (`Actor` / `Actor[]`) with zero name-substring matching; respects stealth hidden-player masking. |
| `choice` | `choices` (`[{key, display, criterion}]`), `choicesFrom`, `infer`, `open`, `many`, `optional`, `default`, `dependsOn` | Sharded (`80`/shard) closed choice; `open: true` adds `"other (spoken in dialogue)"` and extracts custom text on demand; `many: true` binds `<= 24` items via packed `noul`s (`> 24` items run a `<= 16`-shard shortlist pass first). |
| `number` | `min`, `max`, `default`, `buckets` (`[{key, min, max, representative, criterion}]`), `optional`, `dependsOn` | Extracts digits and English cardinal words from the exchange + named `buckets` ranges, clamps to `[min, max]`, and falls back once to `ActionExtractor` for arithmetic expressions (*"half of the hundred"*). |
| `bool` | `default`, `optional`, `dependsOn` | Packed as a binary `noul` question in the same `DecisionRequest` wave. |
| `text` | `optional`, `default`, `dependsOn` | Delegated in one batched `json_schema` call to `ActionExtractor` once the commitment gate passes. |

- **`infer: false` (default) vs `infer: true`:** By default, slots require the target/choice to be stated or clearly implied in dialogue (`"not stated"` refuses cleanly and records a private speaker-only `action_refusal` note so the NPC knows why it did not fire). Set `infer: true` when situational context should pick the best fit even if unspoken (e.g., nearest bed/chair, OStim scene role, relationship resolution tier).
- **`dependsOn: <upstream param or slot>`:** Runs in a subsequent topological wave with `{{ bound_slots.<name> }}` and `{{ <slot> }}` populated in `ContextEngine` so downstream `choicesFrom` decorators can inspect the upstream pick (e.g., `vendor` → `get_merchant_inventory(vendor)`).

---

## 5. Core Choice & State Decorators

| Decorator | Signature | Purpose |
|---|---|---|
| `get_nearby_actor_choices` | `(actorUUID, [radius])` | Nearby valid actors as `{value: UUID, label, display}`, honoring hidden-player stealth masking. |
| `get_actor_inventory_choices` | `(actorUUID, [filter])` | Carried items (`weapons`, `armor`, `potions`, `food`, `books`, `keys`, `misc`, or all) as `{value: hexFormID, label, display}`. |
| `get_worn_equipment_choices` | `(actorUUID)` | Currently equipped gear deduplicated by `FormID`. |
| `get_actor_spell_choices` | `(actorUUID)` | Castable spells known by the actor. |
| `get_nearby_furniture_choices` | `(actorUUID, [radius])` | Nearby world furniture references (`value` = world `ObjectReference` `FormID`). |
| `get_nearby_object_choices` | `(actorUUID, [radius], [filter])` | Nearby interactive world references (`doors`, `containers`, `activators`, etc.). |
| `get_bard_known_song_choices` | `(actorUUID)` | Playable cached/composed bard songs matching the singer. |
| `is_effectively_following` | `(actorUUID)` | `true` only when `WaitingForPlayer == 0`, packages are not held, and `FollowPlayer` / `kFollow` actually wins on the actor (avoids false positives from shadowed low-priority package overrides). |

---

## 6. Dashboard One-Click `"Upgrade to v2"` Workflow

1. Open **Dashboard → Action Library**, select a `version: 1` action, and click **Edit**.
2. Click **Upgrade to v2** in the header banner:
   - Splits `CamelCase` / `snake_case` names into a natural `label`,
   - Extracts a 1-line `summary` from the first sentence of `description`,
   - Maps legacy `customCategory` onto the 10 standard categories,
   - Strips Hungarian prefixes (`akTarget` → `target`, `aiGold` → `gold`) and pre-fills `kind: actor | choice | number | bool | text` slots.
3. Review `risk`, `choicesFrom`, `infer`, and `eventString`, click **Save**, and run `content-validate <plugin-dir>` before publishing.

---

## 7. Flagship Pack Authoring Patterns

### A. Gameplay & Follower Packs (`SeverActions` Pattern)
- **Distinct Follower Verbs (`follower`):** Keep casual accompaniment separate from permanent recruitment/dismissal:
  - `follow along` (`risk: normal`, gated on `is_effectively_following(currentActor) == false`),
  - `join as companion` (`risk: high`, permanent follower-framework recruitment),
  - `wait here` (`risk: normal`, gated on `is_effectively_following(currentActor) == true`, rubric explicitly excluding *"walk ahead and wait for me at the inn"*),
  - `stop following` (`risk: normal`), and
  - `dismiss companion` (`risk: high`, permanent dismissal).
- **Leaf Eligibility Over Container Gates:** Move every condition that used to live on a v1 `SUB_CATEGORY` container (e.g., combat standoff checks on `Surrender`, `Intimidate`, `SpareEnemy`, `Taunt`) directly onto each leaf action's `eligibilityRules`.
- **Disambiguated Economy & Multi-Wave Slots:** Split `give gold` (gift/payment) from `repay debt` (settling an active balance); wire `BuyItem`'s item slot with `dependsOn: vendor`; use `many: true` on `EquipArmor` so an NPC can don a full outfit in one turn.

### B. Relationship & Consequence Packs (`M.A.R.A.S` Pattern)
- **Dynamic Consequence Summaries:** Set `focusWhen: true` on high-salience relationship milestones and surface side-effects in `summary` via Inja (e.g., `"Accept marriage—will break existing romance with {{ loversBecomingEx }}."`).
- **Role-Distinct Labels & Graduated Confidence:** Separate initiator vs. responder labels (`propose dating` vs. `consider dating proposal`; `confess affair` vs. `expose affair` vs. `resolve affair`), include off-screen partners via mod `choicesFrom` (`{{ ttm_get_partners(npc.UUID) }}` plus `"both"`/`"all"` sentinels), mark situational slots `infer: true` (`decision`, `resolution`), keep free-form `reasoning` as `kind: text`, and graduate `minConfidence` (`0.60` dating, `0.70`–`0.85` marriage, divorce, or affair exposure).

### C. Scene & Intimacy Packs (`OStimNet` Pattern)
- **Unified `intimacy` Category with Leaf State Swap:** Place both scene-start and active-scene management actions in `category: intimacy`. Leaf `eligibilityRules` (`is_in_ostim_scene(currentActor) == false` vs. `true`) automatically swap the menu from start labels (`start intimate scene`, `start affectionate scene`) to active-scene controls (`change scene activity`, `adjust pace`, `end scene`) without nested subcategories.
- **Situational Inference:** Set `focusWhen: true` on active-scene actions with current/next phase summaries, wire `ostimnet_available_*` and `get_nearby_actors_not_in_ostim(npc.UUID)` into `choicesFrom`, and set `infer: true` on `furniture`, `intent`, `activity`, and `initiator` so natural spoken dialogue never stalls on unspoken stage directions.
