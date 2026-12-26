# Actions v2.0 Complete YAML Reference

This guide covers every field you can write in a SkyrimNet `version: 2` action file (`actions/*.yaml`), category file, and plugin `manifest.json`.

> **Migrating older v1 actions?** See **[MIGRATING_ACTIONS_V1_TO_V2.md](MIGRATING_ACTIONS_V1_TO_V2.md)** for a step-by-step upgrade guide with Before/After examples.

---

## How Actions v2.0 Works (Plain Overview)

In Actions v1, the dialogue AI had to read giant JSON parameter instructions and write exact computer code like `ACTION: GiveItem PARAMS: {"akItem": "0x00012EB7"}` at the same time it was trying to roleplay. Small typos broke actions, and NPCs often triggered actions when merely talking or threatening.

Actions v2.0 splits that job into three simple steps:

1. **A Short Menu of Everyday Phrases:** At the bottom of the NPC's prompt, SkyrimNet lists only the actions the NPC is currently allowed to do, grouped into 10 everyday categories (like *Combat & Standoff* or *Trade & Coin*). Each category lists its actions as short 2–4 word labels (`follow along, wait here`). If the menu outgrows its size limit, the largest categories shrink to a one-line count.
2. **A Simple `<game_action>` Tag:** The NPC speaks naturally in character and ends its line with `<game_action>give item</game_action>`, `<game_action>give gold | 50 septims</game_action>`, or `<game_action>none</game_action>`. The dialogue AI never writes JSON, script names, or item IDs.
3. **Automatic Follow-Up Check & Detail Picker:** After the NPC finishes speaking, SkyrimNet checks whether the NPC *actually agreed to act right now* (rather than joking, refusing, or saying *"pay me first"*), picks the exact nearby person, inventory item, or number from the conversation, and runs your game function. How sure it must be depends on the action's `risk` (see [Section 2C](#c-safety-confidence--multi-action-fields)).

The text of the menu and of the tag's rules comes from prompt files. If a label is not enough for the character to use your action well, see [Text about actions](prompts-and-decorators.md#text-about-actions) for where to add a line of your own.

---

## 1. Plugin `manifest.json` Setting

Add `"action_contract_version": 2` to your plugin's `manifest.json`:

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

- When `"action_contract_version": 2` is set in `manifest.json`, every file inside your `actions/` folder defaults to `version: 2`, and `content-validate` checks all of them against v2 rules.
- Older `version: 1` actions from other mods still load and work automatically alongside v2 packs.

---

## 2. Action File (`actions/<name>.yaml`) — All Top-Level Fields

Each `.yaml` file in `actions/` defines one action (unless `kind: category` is set; see [Section 4](#4-category-files-kind-category--all-fields)).

> **Filename rule:** The filename before `.yaml` must match `name` (case does not matter). For example, `actions/giveitem.yaml` with `name: GiveItem` is valid; `actions/hand_over.yaml` with `name: GiveItem` will be rejected. Use only letters, numbers, `_`, and `-`.

### Complete Example (Papyrus Script Action)

```yaml
version: 2
name: GiveItem
label: give item
summary: "Hand an item from your pack to someone nearby right now."
description: >
  Physically hand one of your carried items to the recipient right now in this exchange.
  Do NOT use when merely discussing items, promising something later, or asking for coin first.
category: items
risk: normal
minConfidence: 0.60
group: item_transfer
exclusive: true

questEditorId: MyMod_Controller
scriptName: MyMod_Actions
executionFunctionName: GiveItem_Execute

enabled: true
defaultPriority: 5
availableForVirtualNpc: false
useConfirmationWindow: false

parameterMapping:
  - type: speaker
  - type: dynamic
    name: akRecipient
    slot: recipient
    kind: actor
    choicesFrom: get_nearby_actor_choices(npc.UUID)
    description: "Who receives the item right now."
  - type: dynamic
    name: akItem
    slot: item
    kind: choice
    choicesFrom: get_actor_inventory_choices(npc.UUID)
    description: "Which item from {{ decnpc(npc.UUID).name }}'s inventory is handed over."
  - type: dynamic
    name: aiCount
    slot: quantity
    kind: number
    min: 1
    max: 100
    optional: true
    default: 1
    description: "How many copies to hand over (defaults to 1 if not stated)."

eligibilityRules:
  - conditions:
      - decoratorName: is_in_combat
        arguments: [currentActor]
        comparisonOperator: "=="
        expectedValue: false
    logicalOperator: AND
    required: true

eventString: "{{ actor.name }} handed {{ quantity }}x {{ item }} to {{ recipient }}."
isShortLived: false
```

### Complete Example (Built-In C++ `nativeHandler` Action)

```yaml
version: 2
name: PLAYBARDSONG
label: sing a song
summary: "Begin performing a song you already know right now."
description: >
  Start performing a song you already know right now because {{ player.name }} asked for a song
  or agreed to hear one. Do not use this to compose a brand-new song or talk about music.
category: expression
risk: normal
group: bard_song
exclusive: true
nativeHandler: BardSinging.PlayKnownSong
defaultPriority: 5
enabled: true

parameterMapping:
  - type: dynamic
    name: title
    slot: song_title
    kind: choice
    choicesFrom: get_bard_known_song_choices(npc.UUID)
    open: true
    description: "The title of the song to play, or a short description of what was requested."
```

---

### A. Identity & Menu Text Fields

> **Note on `{{ ... }}` placeholders:** Several text fields below support **Inja templates** — dynamic `{{ ... }}` placeholders that SkyrimNet fills in with live game values before showing text to the AI, such as `{{ player.name }}` (the player's name) or `{{ decnpc(npc.UUID).name }}` (the speaking NPC's name).

| Field | Required? | Default | What It Does |
|---|---|---|---|
| `version` | Required unless set in `manifest.json` | Manifest value (else `1`) | Set to `2` for Actions v2.0 (`1` keeps legacy behavior). |
| `kind` | Optional | `"action"` | Leave unset (or `"action"`) for normal actions. Set to `"category"` only when defining a category file (see [Section 4](#4-category-files-kind-category--all-fields)). |
| `name` | **Required** | — | Unique internal ID of the action (e.g. `GiveItem`). Must match the `.yaml` filename (ignoring uppercase/lowercase). |
| `label` | **Required** | — | Short **2–4 word lowercase phrase** shown in the NPC's menu and written inside `<game_action>...</game_action>` (e.g. `follow along`, `give gold`, `sing a song`). Two actions may share the same `label` if they are variations of one action — SkyrimNet uses `description` afterward to pick the exact match. |
| `summary` | **Required** | — | One short sentence (aim for `<= 160` characters; supports `{{ ... }}` placeholders) used to match what the NPC said to the right action and to choose between actions. It is not shown in the NPC's menu, which lists labels only. |
| `description` | Recommended | `""` | Detailed instructions (supports `{{ ... }}`) read *after* the NPC speaks, to choose between actions, pick parameters, and check that the NPC committed. Clearly state **when to trigger** and **common false alarms to ignore** (joking, refusing, threatening without attacking, or saying *"give me 20 gold first"*). *(With `minConfidence: 0`, a parameterless action with a unique `label` may fire without `description` being read.)* |
| `category` | **Required** | — | Which menu group this action appears under. Must be one of the 10 built-in categories (`combat`, `follower`, `movement`, `items`, `economy`, `magic`, `expression`, `relationships`, `intimacy`, `world`) or a custom `categoryId` defined by a `kind: category` file. |

### B. What Runs in the Game (Choose ONE Target)

Every v2 action must specify **either** a **Papyrus Quest Script** (3 fields) **or** a **C++ Native Handler** (`nativeHandler`). Setting both in the same file is an error.

| Field | Required? | What It Does |
|---|---|---|
| `questEditorId` | Required for Papyrus actions | The **Editor ID** of the Quest in your `.esp`/`.esl`/`.esm` mod that holds the Papyrus script (e.g. `skynet_MainController`). |
| `scriptName` | Required for Papyrus actions | The name of the Papyrus script attached to that Quest (e.g. `skynet_Library`). |
| `executionFunctionName` | Required for Papyrus actions | The name of the function inside that script to run when the action fires (e.g. `StartFollow_Execute`). SkyrimNet automatically reads the compiled `.pex` script to learn each parameter's type (`Actor`, `Form`, `Int`, `Float`, `Bool`, `String`, or typed arrays like `Form[]`, `Armor[]`, `Weapon[]`, `Spell[]`). |
| `nativeHandler` | Required for C++ native actions | Calls a C++ handler registered inside SkyrimNet or by an SKSE C++ plugin via `PublicRegisterNativeActionHandler` (Public API v22) instead of a Papyrus script — no `.esp` quest or `.pex` script needed. Contains no spaces (built-in examples: `BardSinging.PlayKnownSong`, `BardSinging.ComposeSong`, `BardSinging.StopSong`). Omit `questEditorId`, `scriptName`, and `executionFunctionName` when using `nativeHandler`. Any `eligibilityRules` and `eventString` in the YAML still work normally alongside the C++ handler. |

### C. Safety, Confidence & Multi-Action Fields

| Field | Required? | Default | What It Does |
|---|---|---|---|
| `risk` | Optional | `"normal"` | Controls how cautious SkyrimNet is before firing the action:<br>• **`normal`**: Everyday reversible actions (following, waiting, singing, opening a pack). Requires **`0.50`** (50%) confidence that the NPC acted *right now*. Set `minConfidence: 0` to remove the check for one action (a choice option with its own `minConfidence` still brings it back).<br>• **`medium`**: Moderate gameplay changes. Requires at least `0.60` (60%) confidence that the NPC acted *right now*.<br>• **`high`**: Major or hard-to-undo effects (attacking, giving away gold/items, permanent companion dismissal, marriage/divorce). Requires **`0.70` (70%)** confidence, ignores private `<internal_thought>` text so hidden irritation cannot accidentally start a fight, and only reads spoken number words from the NPC's own line.<br>Players can raise or lower every bar above `0` with the **Action Confidence Bias** setting.<br>Lowering `risk` does not help when the NPC acts without announcing it, because the bar only counts once "doing it right now" is the check's top answer; only `minConfidence: 0` does. |
| `minConfidence` | Optional | Based on `risk` | A number from `0.0` to `1.0` (for example `0.75` or `0.85`). Overrides the default confidence requirement from `risk` when you want a specific action to be stricter or looser. With `0` there is no check, so the tag alone is enough: an NPC who only *threatens* to do something but writes the tag does it. |
| `group` | Optional | `""` | Shared group name for related actions (e.g. `follower_state` on `AccompanyTarget`, `WaitHere`, and `StopAccompanying`). **Hand-over contract:** setting `group: follower_state` on a `category: follower` action also tells SkyrimNet's core `AccompanyTarget` (`follow along`) and vanilla/DLC follower dialogue beats to step aside whenever your action is eligible. |
| `exclusive` | Optional | Unset | `true` or `false`. When `exclusive: true` and `group` is set, at most **one** action from that group can fire on a single turn (preventing contradictions like following and waiting in the same breath). |
| `useConfirmationWindow` | Optional | `false` | When `true`, Skyrim shows a Yes/No popup box asking the player for permission before the action runs. Clicking *No* cancels silently. |

### D. Availability, Ordering & History Log Fields

| Field | Required? | Default | What It Does |
|---|---|---|---|
| `enabled` | Optional | `true` | Whether the action starts enabled. Players can toggle any action on or off in the Dashboard without editing your YAML file. |
| `defaultPriority` | Optional | `5` | Whole number, stored with the action. A reply currently runs at most one action, so it has no visible effect today. |
| `availableForVirtualNpc` | Optional | `false` | Keep `false` for physical in-world actions. Set `true` only if an off-screen ("virtual") narrator/speaker with no 3D body nearby should be allowed to trigger this action. |
| `tags` | Optional | `[]` | List of tag names (e.g. `[my_tag]`) checked by C++ plugins that register custom tag checks. Leave omitted or `[]` for normal Papyrus mods. |
| `eligibilityRules` | Optional | `[]` (always eligible) | Conditions checking game state (factions, combat, distance, globals) to decide whether the NPC can see and use this action right now. See [Section 5](#5-eligibility-rules-eligibilityrules--all-fields). |
| `parameterMapping` | Optional | `[]` (no parameters) | List of inputs passed to your Papyrus function or `nativeHandler`, in exact top-to-bottom parameter order. See [Section 3](#3-parameters-parametermapping--all-fields). |
| `eventString` | Optional | `""` | A sentence added to the conversation history log after the action runs (e.g. `"{{ actor.name }} gave {{ amount }} gold to {{ recipient }}."`). Both `{{ paramName }}` and `{{ slot }}` automatically resolve to readable names like `"Lydia"` or `"Iron Sword"` instead of raw IDs.<br>In `eventString` and `confirmationText` (the text of the Yes/No popup) a `bool` is a real yes/no, so `{% if abRun %}` works. When `confirmationText` uses a parameter that got no value, the popup shows the standard question instead, so give an optional one a `default`. |
| `isShortLived` | Optional | `false` | Controls how long `eventString` stays in memory:<br>• `false`: Saved as a lasting event that NPCs can remember later.<br>• `true`: A brief scene note (like changing posture or combat style) that fades after a few lines. |

> **Retired v1 fields (`customCategory`, `customParentCategory`):** Actions v1 used empty "folder" YAML files with `customCategory` / `customParentCategory` to build nested menus. Actions v2 replaces these with `category` and per-action `eligibilityRules`. Do not add them to new v2 actions.

---

## 3. Parameters (`parameterMapping`) — All Fields

`parameterMapping` is an ordered list (`- ...`). **Order matters:** item 1 goes to the 1st parameter of your Papyrus function, item 2 goes to the 2nd parameter, and so on.

### Parameter `type` Values

Every entry in `parameterMapping` starts with `type`:

| `type` | What Gets Passed to Your Function | Other Fields Used |
|---|---|---|
| `speaker` | Automatically passes the speaking NPC (`Actor`) to Papyrus. *(Unneeded on `nativeHandler` actions, whose C++ callback already receives the speaker's `uint64_t entityUuid` as its first argument; if included there, serializes `"speaker"` as a hex UUID string.)* | None — just write `- type: speaker`. |
| `static` | Always passes a fixed constant value you choose. | `value:` (number, `true`/`false`, or string, e.g. `value: 10` or `value: "Whiterun"`). *(For `nativeHandler`, always include `name:` so it appears in `paramsJson`.)* |
| `dynamic` | SkyrimNet picks the value from the conversation after the NPC speaks and converts it to your Papyrus parameter's type (`Actor`, `Form`, `Int`, `Float`, `Bool`, `String`, or typed arrays like `Form[]`, `Armor[]`, `Weapon[]`, `Spell[]`) — or serializes it into `paramsJson[name]` for `nativeHandler` (`kind: actor` binds a `uint64_t` `EntityUUID`, convertible via `PublicUUIDToFormID`). | `name`, `slot`, `kind`, `description`, plus any optional modifiers below. |
| `dynamic_uuid` | Same as `dynamic` for choosing an actor/entity, except it passes SkyrimNet's internal **UUID** (a unique numeric ID SkyrimNet assigns to every character, including virtual off-screen characters) instead of a Papyrus `Actor` object. Use only when calling a mod function built for SkyrimNet UUIDs. | Same as `dynamic` (`kind: actor`). |

---

### Dynamic Parameter `kind` Values

Every `type: dynamic` (or `dynamic_uuid`) parameter in `version: 2` **must** set `kind`:

| `kind` | Plain Meaning | Matching Papyrus Types | Required Extra Fields |
|---|---|---|---|
| `actor` | A person or creature in the scene. Automatically hides a sneaking player who hasn't been detected. | `Actor`, `Actor[]` *(or `Int`/`String` with `dynamic_uuid`)* | None (`choicesFrom` defaults to `get_nearby_actor_choices(npc.UUID)` automatically, or you can supply your own). |
| `choice` | One option (or multiple with `many: true`) picked from a list of items, spells, furniture, locations, or modes. | `Form`, `ObjectReference`, `Spell`, `String`, `Int`, or arrays (`Form[]`, `Armor[]`, `Weapon[]`, `Spell[]`, `String[]`, etc.) | Must set **either** `choices` (a fixed list in YAML) **or** `choicesFrom` (a live list from a game decorator). |
| `number` | A whole or decimal number (gold, item count, hours, distance). Understands digits (`50`), English words (`"fifty"`), and named `buckets` ranges. An `Int` is rounded; a `Float` keeps its fraction. | `Int`, `Float`, `Int[]`, `Float[]` | None (`min`, `max`, and `buckets` are optional). |
| `bool` *(or `flag`)* | A yes/no (`true` or `false`) switch. | `Bool`, `Bool[]` | None. |
| `text` | Open free-form text written from what was said (a letter's message, a song topic, a custom reason). On mixed `version: 2` actions, sibling closed slots and the 4-way commitment gate still run on the decision model first before extracting the `text` slot. | `String`, `String[]` | None. |

---

### All Dynamic Parameter Modifiers

| Field | Applies To | Default | What It Does |
|---|---|---|---|
| `name` | All `dynamic` | — | **Required.** Parameter name matching your Papyrus function or `nativeHandler` (e.g. `akRecipient`, `aiGold`, `title`). |
| `slot` | All `dynamic` | Uses `name` | Unique identifier for what is being picked (prefer single words or `snake_case`, e.g. `recipient`, `gold_amount`, `song_title`). Can be used directly in `eventString` and `choicesFrom` as `{{ recipient }}` or `{{ gold_amount }}` when it has no spaces (if a `slot` name has spaces, use `{{ <paramName> }}` or `bound_slots.<paramName>` instead, since `{{ gold amount }}` is invalid Inja syntax). |
| `description` | All `dynamic` | `""` | Plain-English explanation of what belongs in this parameter (supports `{{ ... }}` placeholders). |
| `optional` | All `dynamic` | `false` | • **`false`**: If the conversation didn't specify a value (and `infer` is `false` and there is no `default`), SkyrimNet **cancels** the action safely and records a private speaker-only note so the NPC knows why it didn't happen (for example, nobody said *how much* gold).<br>• **`true`**: The action still runs and uses `default` when unspoken (without a `default`, a Papyrus function gets `None`).<br>For an `actor`, or a `choice` without `open: true`, "none" or "nobody" counts as no value. Any other answer that is neither an option nor someone nearby cancels the action in both cases (with `many: true`, only when nothing else was picked). The decision model cannot give such an answer: it picks an option or none. |
| `default` | All `dynamic` | Unset | Fallback value used when no value was stated in dialogue (e.g. `default: 1` or `default: "polite"`). A parameter with a `default` is not required, even without `optional: true`.<br>For a `bool`, `default` and `optional` count only when the chat model fills the parameter: when no decision model is available, or when the `bool` has a `dependsOn` on a parameter the chat model fills, such as a `text` one. Otherwise a yes/no nobody mentioned is `false`.<br>The value is passed on as you write it, so write `5`, not `5.0`, for a whole number, and `true` or `false` in lowercase. |
| `infer` | `actor`, `choice` | `false` | • **`false`** *(default)*: The person or option must be mentioned or clearly implied in the dialogue; otherwise `"not stated"` wins and the action holds off.<br>• **`true`**: Pick the most natural fit from the scene even if nobody named it out loud (great for nearest chair/bed, scene pace, or relationship outcome). |
| `dependsOn` | All `dynamic` | `""` | Name or `slot` of another parameter in the same action that must be picked **first** (cannot form a loop). Once that first parameter is chosen, its bound value is available inside this parameter's `choicesFrom` and `description` as `{{ bound_slots.<paramName> }}` and `{{ <slot> }}` (for example, pick `vendor` first, then load `get_merchant_items(vendor)`). |
| `choices` | `choice` | `[]` | Fixed list of allowed options written directly in YAML. Supports 3 formats (shown below). |
| `choicesFrom` | `actor`, `choice` | `""` *(or nearby actors for `actor`)* | A decorator function call that returns live options from the game, e.g. `get_actor_inventory_choices(npc.UUID)` (you can write it with or without `{{ ... }}`). Custom mod decorators simply return an array of `{value, label, display}` objects: `value` is sent to Papyrus, `label` is shown to the AI picker, and `display` (optional) is used in `eventString`. |
| `open` | `choice` | `false` | When `true`, adds an `"other (spoken in dialogue)"` option to the list. If the player/NPC names something not in `choices` / `choicesFrom` (such as requesting a song title not in the cache), SkyrimNet extracts the spoken phrase instead of failing. |
| `many` | `actor`, `choice` | `false` | When `true`, lets SkyrimNet pick **multiple** options at once (for example, equipping a full set of armor pieces or selecting two scene partners) and passes them as a typed Papyrus array (`Actor[]`, `Form[]`, `Armor[]`, `Weapon[]`, `Spell[]`, `String[]`, etc.). |
| `min` / `max` | `number` | Unbounded | Lowest and highest allowed number (`min` must be `<= max`). Any chosen number outside this range is clamped into `[min, max]`. |
| `buckets` | `number` | `[]` | Named ranges for approximate amounts when no exact number was spoken (for example *"a small tip"* vs *"a generous reward"*). Format shown below. |
| `useNearbyActors` | Legacy v1 | `true` | Old v1 flag; not needed in v2 because `kind: actor` automatically lists nearby actors. |

---

### Three Ways to Write `choices` (`kind: choice`)

Pick whichever style fits how much explanation the AI needs:

**1. Simple list** (when the option names speak for themselves):
```yaml
choices:
  - aggressive
  - defensive
  - ranged
```

**2. Key + explanation map** (when each option needs a short rule):
```yaml
choices:
  aggressive: Rush into close combat and press the attack.
  defensive: Hold position, block, and protect nearby allies.
  ranged: Stay back and fight with bows or spells.
```

**3. Detailed list** (when you also want a cleaner `display` name for `eventString` or a custom `minConfidence` on one risky option):
```yaml
choices:
  - key: forgive_debt
    display: "forgiven debt"
    criterion: "Wipe the entire balance clean with no payment required."
    minConfidence: 0.75
  - key: extend_deadline
    display: "extended deadline"
    criterion: "Give the debtor more time to pay later."
```
*(Note: `description` is also accepted as a synonym for `criterion`.)*

---

### How to Write `buckets` (`kind: number`)

Use `buckets` when players or NPCs might say words like *"a few coins"* or *"a hefty bribe"* instead of an exact number. If an exact number *is* spoken (like *"35 gold"*), SkyrimNet uses `35`; if only a vague phrase is spoken, SkyrimNet picks the matching bucket and sends its `representative` number:

```yaml
- type: dynamic
  name: aiGold
  slot: gold_amount
  kind: number
  min: 1
  max: 1000
  buckets:
    - key: small_tip
      min: 1
      max: 15
      representative: 10
      criterion: "A couple of coins, a small tip, or spare change."
    - key: modest_sum
      min: 16
      max: 75
      representative: 40
      criterion: "A fair wage, modest payment, or decent pouch of coin."
    - key: large_sum
      min: 76
      max: 500
      representative: 150
      criterion: "A hefty bribe, generous reward, or heavy purse of gold."
```
*(Note: `value` is accepted as a synonym for `representative`, and `description` or `label` as a synonym for `criterion`.)*

---

## 4. Category Files (`kind: category`) — All Fields

SkyrimNet ships **10 standard categories** in `skyrimnet.base/actions/cat_*.yaml`. Almost every mod action should simply set `category:` to one of these 10 IDs so the NPC's prompt stays compact and organized:

| `category` ID | Menu Heading | Typical Actions |
|---|---|---|
| `combat` | Combat & Standoff | Attack, ceasefire, yield, arrest, intimidate, spare |
| `follower` | Follower & Companion | Follow along, join as companion, wait here, stop following, dismiss |
| `movement` | Movement & Posture | Walk to, sit, lie down, stand up, carriage travel |
| `items` | Items & Gear | Give item, take item, let inspect pack, equip, unequip, drink/eat |
| `economy` | Trade & Coin | Trade/barter, buy, sell, give gold, repay debt, rent room, train |
| `magic` | Magic & Spells | Heal, buff, ward, summon, cast spell |
| `expression` | Expression & Music | Sing known song, compose song, stop singing, dance, gesture |
| `relationships` | Relationships & Commitments | Propose dating/marriage, accept/refuse, breakup, divorce |
| `intimacy` | Intimacy & Affection | Start, guide, change pace/position, or end affectionate/intimate scenes |
| `world` | World & Quests | Quest dialogue beats, unlock/lock doors, campfires, world objects |

### Defining a Custom Category File (Rare / Optional)

If your mod genuinely needs a brand-new category heading, add a `actions/cat_<id>.yaml` file with `kind: category`:

```yaml
version: 2
kind: category
name: cat_alchemy
categoryId: alchemy          # Also accepts `id:` — actions reference this in `category: alchemy`
displayName: "Alchemy & Brewing"
summary: "Brew potions, distil poisons, or test ingredients at an alchemy lab."
```

| Field | Required? | What It Does |
|---|---|---|
| `version` | Optional if in `manifest.json` | Set to `2`. |
| `kind` | **Required** | Must be `"category"`. |
| `name` | **Required** | Must match the filename before `.yaml` (e.g. `cat_alchemy` in `actions/cat_alchemy.yaml`). |
| `categoryId` *(or `id`)* | **Required** | Short lowercase ID that actions put in their `category:` field. |
| `displayName` | **Required** | Heading printed in the NPC's action menu. |
| `summary` | Optional | 1-sentence description (supports `{{ ... }}`). |

---

## 5. Eligibility Rules (`eligibilityRules`) — All Fields

`eligibilityRules` check live game state **before** the prompt is built. If an action's rules fail, the action is completely hidden from the NPC on that turn.

- **Multiple rule blocks combine with `AND`:** Every rule block with `required: true` must pass.
- **Conditions inside one rule block combine with `logicalOperator`:** `"AND"` (default — every condition must pass) or `"OR"` (at least one condition in that block must pass).

```yaml
eligibilityRules:
  - logicalOperator: AND
    required: true
    conditions:
      - decoratorName: is_effectively_following
        arguments: [currentActor]
        comparisonOperator: "=="
        expectedValue: true
      - decoratorName: get_actor_info
        arguments: [currentActor]
        resultPath: "stats.health"
        comparisonOperator: ">"
        expectedValue: 25
```

| Field | Required? | What It Does |
|---|---|---|
| `logicalOperator` | Optional (`"AND"`) | `"AND"` or `"OR"` — how conditions inside this rule block combine. |
| `required` | Optional (`true`) | Keep `true` (`required: false` rules are ignored). |
| `decoratorName` | **Required** | Exact name of a SkyrimNet decorator function (use Dashboard / MCP `get_decorators` to browse all available decorators). |
| `arguments` | Optional (`[]`) | List of inputs passed to the decorator. Use the special word **`currentActor`** for the speaking NPC and **`player`** for the player character (do *not* write `npc.UUID` inside `arguments`). |
| `resultPath` | Optional (`""`) | Dot-separated path (like `"stats.level"` or `"items.0.name"`) when a decorator returns a nested object or list and you want to check one field inside it. |
| `comparisonOperator` | **Required** | How to compare the decorator's result against `expectedValue` (never leave blank!):<br>• `"=="`, `"!="` (equals / does not equal)<br>• `">"`, `"<"`, `">="`, `"<="` (number comparisons)<br>• `"contains"`, `"not_contains"` (substring in text, or item inside a list)<br>• `"is_null"`, `"is_not_null"`, `"is_empty"`, `"is_not_empty"` |
| `expectedValue` | Required *(except null/empty checks)* | Value to compare against (`true`, `false`, `50`, `"JobMerchantFaction"`, etc.). |

---

## 6. Built-In Choice & Helper Decorators

Use these ready-made decorators in `choicesFrom` and `eligibilityRules`:

| Decorator | How to Call It | What It Returns |
|---|---|---|
| `get_nearby_actor_choices` | `get_nearby_actor_choices(npc.UUID)` *(or `(npc.UUID, radius)`)* | Nearby valid characters (automatically excluding an undetected sneaking player), ready for `kind: actor`. |
| `get_actor_inventory_choices` | `get_actor_inventory_choices(npc.UUID)` *(or `(npc.UUID, "weapons")`)* | Items carried by that character. Optional filter: `"weapons"`, `"armor"`, `"potions"`, `"food"`, `"books"`, `"keys"`, `"misc"`. Passes the item's `FormID` directly to `Form` parameters. |
| `get_worn_equipment_choices` | `get_worn_equipment_choices(npc.UUID)` | Gear currently worn/equipped by that character. |
| `get_actor_spell_choices` | `get_actor_spell_choices(npc.UUID)` | Spells known and castable by that character (`Spell` parameter). |
| `get_nearby_furniture_choices` | `get_nearby_furniture_choices(npc.UUID)` *(or `(npc.UUID, radius)`)* | Nearby chairs, benches, beds, crafting stations (`ObjectReference` parameter). |
| `get_nearby_object_choices` | `get_nearby_object_choices(npc.UUID)` *(or `(npc.UUID, radius, "doors")`)* | Nearby interactive world objects (`"doors"`, `"containers"`, `"activators"`, etc.). |
| `get_bard_known_song_choices` | `get_bard_known_song_choices(npc.UUID)` | Cached or player-composed songs playable by this bard. |
| `is_effectively_following` | `[currentActor]` in `eligibilityRules`, or `is_effectively_following(npc.UUID)` in templates | `true` only when the NPC is genuinely following the player right now (not waiting in place, and not overridden by another scene/package). Much more reliable than `is_follower` for `follow along` vs `wait here` checks. |
