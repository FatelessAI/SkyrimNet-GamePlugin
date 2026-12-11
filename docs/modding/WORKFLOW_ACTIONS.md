# SkyrimNet Action Creation Workflow

> **Purpose:** This is an interactive workflow for AI assistants to help users create NPC actions that execute Papyrus functions from mods.

## What Are Actions?

Actions are YAML files under a plugin's `actions/` folder (`version: 2`; see **[ACTIONS_V2_REFERENCE.md](ACTIONS_V2_REFERENCE.md)** for every YAML field and **[MIGRATING_ACTIONS_V1_TO_V2.md](MIGRATING_ACTIONS_V1_TO_V2.md)** for upgrading older v1 actions) that:
- Appear in SkyrimNet's 10 standard categories (`combat`, `follower`, `movement`, `items`, `economy`, `magic`, `expression`, `relationships`, `intimacy`, `world`) with a short natural `label` and 1-sentence `summary`
- Call a Papyrus quest script function (`questEditorId` + `scriptName` + `executionFunctionName`) or a registered C++ handler (`nativeHandler`)
- Include `eligibilityRules` controlling which NPCs can perform the action right now
- Define typed parameter slots (`actor`, `choice`, `number`, `bool`, `text`) that SkyrimNet fills in automatically after the NPC speaks

---

## PHASE 1: Discovery - Understanding the Mod

### Step 1.1: Identify the Target Mod

**ASK THE USER:**
- "Which mod are we integrating?" 
- "What functionality do you want NPCs to be able to use?"
- "Is the mod currently installed and running in-game?"
- "Do you have the mod's source code in the workspace? (Papyrus .psc files)"

### Step 1.2: Check for Source Code in Workspace

**IMPORTANT:** Source code is invaluable for understanding mod internals.

**If source is available:**
- Read Papyrus scripts (.psc files) to understand function signatures, parameters, and logic
- Look for function comments and docstrings
- Identify which functions are meant to be called externally vs internal helpers
- Understand the flow and prerequisites for functions

**If source is NOT available:**
- Search the web for mod documentation
- Ask user to provide any available documentation
- Rely more heavily on MCP exploration

> **⚠️ CRITICAL:** Source code helps you *understand* the mod, but **MCP tools are the source of truth** for live game data. Always verify quest IDs, script names, and function signatures via MCP—the source may be outdated or different from what's loaded in-game.

### Step 1.3: Find the Mod's Plugin

**Query loaded plugins:**

```
mcp_skyrimnet-mcp_get_plugins
```

**Look for** the mod's .esp/.esm/.esl file in the list.

### Step 1.4: Find the Mod's Quests (MCP - Source of Truth)

**Query quests from the mod:**

```
mcp_skyrimnet-mcp_get_quests:
  plugin: "ModName.esp"
```

Or search by name:
```
mcp_skyrimnet-mcp_get_quests:
  name_contains: "PartialQuestName"
```

**PRESENT to user:** List of quests found, ask which one handles the functionality they want.

---

## PHASE 2: Script Exploration - Finding Callable Functions

> **Note:** If you have source code, read it first to understand what functions do. Then use MCP to verify the exact signatures and that they're accessible at runtime.

### Step 2.1: Get Scripts on the Quest (MCP)

**Query scripts attached to the quest:**

```
mcp_skyrimnet-mcp_get_quest_scripts:
  quest_editor_id: "QuestEditorID"
```

**Returns:** Script names and types bound to the quest.

### Step 2.2: Get Available Functions via MCP (CRITICAL - Source of Truth)

**Query callable functions from the script:**

```
mcp_skyrimnet-mcp_get_quest_script_functions:
  quest_editor_id: "QuestEditorID"
  script_name: "ScriptName"
```

**Returns:**
- Function names
- Return types
- Parameters with exact types (Actor, Int, Float, Bool, String, Form)
- Docstrings (if available)

> **⚠️ ALWAYS use MCP results**, even if you have source code. The MCP returns what's actually loaded in-game, which may differ from source files.

### Step 2.3: Analyze Functions for Action Potential

**GOOD candidates for actions:**
- ✅ Clear action-oriented names (StartFollow, GiveItem, CastSpell)
- ✅ Accept Actor parameters
- ✅ Perform visible game actions
- ✅ Simple parameter lists

**AVOID:**
- ❌ Internal state functions (SetState, UpdateProgress, _Internal*)
- ❌ Quest stage modifications (SetStage, CompleteObjective)
- ❌ Complex object parameters you can't construct
- ❌ Functions with no gameplay effect

### Step 2.4: Check Script Properties (Optional)

**Get current state/properties:**

```
mcp_skyrimnet-mcp_get_quest_script_properties:
  quest_editor_id: "QuestEditorID"
  script_name: "ScriptName"
```

**Useful for:** Understanding what game state the mod tracks, informing eligibility conditions.

### Step 2.5: Present Findings to User

**SHOW:**
- Available functions with their signatures
- Which functions look suitable for NPC actions
- Any relevant properties/state

**ASK:** "Which of these functions would you like to create actions for?"

---

## PHASE 3: Eligibility Design

### Step 3.1: Understand Eligibility Requirements

**ASK THE USER:**
- "Who should be able to perform this action?" (merchants, followers, faction members?)
- "What conditions must be met?" (not in combat, specific faction, etc.)

### Step 3.2: Find Available Decorators

**Query decorator functions for eligibility:**

```
mcp_skyrimnet-mcp_get_decorators:
  category: "Actor"
```

Or search by name:
```
mcp_skyrimnet-mcp_get_decorators:
  name_contains: "faction"
```

**Common decorators for eligibility:**

| Decorator | Arguments | Returns | Use For |
|-----------|-----------|---------|---------|
| `is_in_faction` | `actor`, `factionEditorID` | boolean | Faction membership |
| `get_faction_rank` | `actor`, `factionEditorID` | integer | Faction rank |
| `get_actor_value` | `actor`, `avName` | number | Skills, stats |
| `is_follower` | `actor` | boolean | Vanilla/framework follower check |
| `is_effectively_following` | `actor` | boolean | Active non-waiting `FollowPlayer` / `kFollow` package check (unclobbered) |
| `is_in_combat` | `actor` | boolean | Combat state |
| `is_hostile_to_actor` | `actor`, `otherActor` | boolean | Hostility |
| `distance_between` | `actor`, `otherActor` | number | Proximity (game units) |
| `actor_has_keyword` | `actor`, `keywordEditorID` | boolean | Keyword check |
| `is_unconscious` / `is_knocked_down` | `actor` | boolean | Incapacitated |
| `has_magic_effect` | `actor`, `effectEditorID` | boolean | Active effect |
| `get_relationship_rank` | `actor1`, `actor2` | number | Relationship |
| `get_global_value` | `globalEditorID` | number | Global variable |

Names are exact; `decoratorName` is looked up in the same decorator registry prompts use, so confirm each one with `get_decorators` (there is no `is_following_player`, `has_keyword`, `is_dead` or `is_essential`).

### Step 3.3: Find Faction/Global IDs (if needed)

**For faction checks:**
```
mcp_skyrimnet-mcp_get_factions:
  name_contains: "Merchant"
```

**For global variables:**
```
mcp_skyrimnet-mcp_get_globals:
  plugin: "ModName.esp"
```

---

## PHASE 4: Build the Action

### Step 4.1: Map Function Parameters

**For each parameter in the Papyrus function, determine the mapping:**

| Papyrus Type | Mapping Type | When to Use |
|--------------|--------------|-------------|
| `Actor` (self/speaker) | `speaker` | The NPC performing the action |
| `Actor` (target) | `dynamic` | LLM chooses target |
| `Int` / `Float` (fixed) | `static` | Known value |
| `Int` / `Float` (variable) | `dynamic` | LLM chooses value |
| `Bool` | `static` or `dynamic` | Depends on context |
| `String` | `static` or `dynamic` | Depends on context |
| `Form` | `static` | Form ID hex string |

### Step 4.2: Write the Description (IMPORTANT)

**The description tells the LLM when to use this action.**

**DO:**
- Describe what the action DOES
- Explain WHEN the LLM should choose it (from roleplay perspective)
- Use `{{ player.name }}` for player references

**DON'T:**
- Repeat eligibility conditions (they're already checked!)
- Be vague or generic

**BAD:**
```yaml
description: "Opens trade menu. Only works for merchants not in combat."
```

**GOOD:**
```yaml
description: "Use ONLY if {{ player.name }} asks to trade and you agree. Otherwise, do NOT use this action."
```

### Step 4.3: Construct `version: 2` YAML Structure

See [ACTIONS_V2_REFERENCE.md](ACTIONS_V2_REFERENCE.md) for all slot kinds (`actor`, `choice`, `number`, `bool`, `text`), `choicesFrom` decorators, `buckets`, `infer`, `open`, `many`, and `dependsOn`.

```yaml
version: 2
name: "ActionName"                  # Must match filename stem (`actionname.yaml`)
label: "natural verb phrase"        # 2-4 lowercase words written inside <game_action>label</game_action>
summary: "One short sentence shown in the menu (<= 160 chars, supports {{ ... }})."
description: "Detailed instructions explaining what the action does and when the speaker actually does it right now (vs. refusing, joking, or setting a price first)."
category: "items"                   # combat | follower | movement | items | economy | magic | expression | relationships | intimacy | world
risk: "normal"                      # normal | medium | high

# Target Option A: Papyrus quest script (OR use `nativeHandler: Handler.Id` instead of these 3 fields)
questEditorId: "QuestEditorID"
scriptName: "ScriptName"
executionFunctionName: "FunctionName"

parameterMapping:
  - type: "speaker"                 # First param: the speaking NPC
  - type: "dynamic"
    name: "akTarget"
    slot: "target"
    kind: "actor"
    choicesFrom: "get_nearby_actor_choices(npc.UUID)"
    description: "Who this action targets right now."
  - type: "static"
    value: "fixed_value"

eligibilityRules:
  - conditions:
      - decoratorName: "decorator_name"
        arguments: ["currentActor", "OtherArg"]  # Use currentActor or player
        comparisonOperator: "=="                 # ==, !=, >, <, >=, <=, contains, not_contains, is_null, is_not_null, is_empty, is_not_empty
        expectedValue: true
    logicalOperator: "AND"
    required: true

tags: []

eventString: "{{ actor.name }} performed the action on {{ target }}"
isShortLived: false

enabled: true
defaultPriority: 5
```

### Step 4.4: Eligibility Rule Logic

**CRITICAL: How rules combine:**

```
Final Eligibility = Rule1 AND Rule2 AND Rule3 ...

Each rule's result = condition1 [logicalOperator] condition2 ...
```

**To express "A AND (B OR C)":**
```yaml
eligibilityRules:
  # Rule 1: A (required)
  - conditions:
      - decoratorName: "check_A"
        arguments: ["currentActor"]
        comparisonOperator: "=="
        expectedValue: true
    logicalOperator: "AND"
    required: true
  
  # Rule 2: B OR C (required)  
  - conditions:
      - decoratorName: "check_B"
        arguments: ["currentActor"]
        comparisonOperator: "=="
        expectedValue: true
      - decoratorName: "check_C"
        arguments: ["currentActor"]
        comparisonOperator: "=="
        expectedValue: true
    logicalOperator: "OR"  # Combines B and C
    required: true
```

**⚠️ WARNING:** `required: false` rules are IGNORED entirely!

### Step 4.5: Actor Reference Values

**In eligibility conditions, use these special tokens:**

| Token | Meaning |
|-------|---------|
| `currentActor` | The NPC being evaluated |
| `player` | The player character |

**DO NOT** use `actor.UUID` or other variable formats in eligibility rules.

---

## PHASE 5: Validation (REQUIRED)

### Step 5.1: Validate with MCP

**ALWAYS validate before finalizing:**

```
mcp_skyrimnet-mcp_validate_custom_action:
  yaml_content: |
    name: "YourActionName"
    # ... full YAML content ...
```

**Check response:**
- `valid: true` + `actionName` → Proceed
- `valid: false` + `error` → Fix and re-validate

### Step 5.2: Test Function (CAUTION)

**Optionally test the function directly (modifies game state!):**

```
mcp_skyrimnet-mcp_execute_quest_function:
  quest_editor_id: "QuestEditorID"
  script_name: "ScriptName"
  function_name: "FunctionName"
  arguments: ["arg1", "arg2"]  # Must match signature exactly
```

### Step 5.3: Review with User

**PRESENT:**
- Complete YAML
- What NPCs can use it (eligibility)
- What parameters the LLM will provide
- The function being called

**ASK:** "Does this action look correct? Would you like to adjust eligibility or parameters?"

---

## Event String Templates

**Available variables for `eventString`:**

| Variable | Description |
|----------|-------------|
| `{{ actor.name }}` | NPC performing the action |
| `{{ actor.UUID }}` | NPC's UUID |
| `{{ player.name }}` | Player's name |
| `{{ player.UUID }}` | Player's UUID |
| `{{ action_name }}` | Name of the action |
| `{{ param_name }}` / `{{ slot_name }}` | Human-readable display label of any dynamic parameter/slot (never raw UUIDs or hex FormIDs) |

**For pronouns, use `decnpc()`:**
```
{{ decnpc(actor.UUID).possessivePronoun }}  → his/her/their
{{ decnpc(actor.UUID).subjectivePronoun }}  → he/she/they
{{ decnpc(actor.UUID).objectivePronoun }}   → him/her/them
```

---

## Complete Examples

### Example: Trade Action (`economy`)

```yaml
version: 2
name: "OpenTrade"
label: "open trade"
summary: "Open your shop inventory so {{ player.name }} can buy and sell goods."
description: "Open the barter menu right now because {{ player.name }} asked to trade and you agreed. Do NOT use when refusing service, closed for the night, or merely chatting about prices."
category: "economy"
risk: "normal"

# Your mod's quest and script; OpenTrade_Execute calls akActor.ShowBarterMenu()
questEditorId: "MyMod_Quest"
scriptName: "MyMod_Actions"
executionFunctionName: "OpenTrade_Execute"

parameterMapping:
  - type: "speaker"

eligibilityRules:
  - conditions:
      - decoratorName: "is_in_faction"
        arguments: ["currentActor", "JobMerchantFaction"]
        comparisonOperator: "=="
        expectedValue: true
    logicalOperator: "AND"
    required: true

enabled: true
defaultPriority: 5
```

### Example: Follow Action with Conflict Group (`follower`)

```yaml
version: 2
name: "AccompanyTarget"
label: "follow along"
summary: "Start following and travelling with {{ player.name }} right now."
description: "Start accompanying {{ player.name }} right now. Only use when {{ player.name }} asked you to come along and you agree to head out now (not when promising to travel together later)."
category: "follower"
risk: "normal"
group: "follower_state"
exclusive: true

questEditorId: "skynet_MainController"
scriptName: "skynet_Library"
executionFunctionName: "StartFollow_Execute"

parameterMapping:
  - type: "speaker"

eligibilityRules:
  - conditions:
      - decoratorName: "is_effectively_following"
        arguments: ["currentActor"]
        comparisonOperator: "=="
        expectedValue: false
    logicalOperator: "AND"
    required: true

eventString: "{{ actor.name }} began following {{ player.name }}."
isShortLived: false
enabled: true
defaultPriority: 5
```

### Example: Complex Eligibility (`AND` with `OR`)

```yaml
version: 2
name: "DF_DemandOral"
label: "demand service"
summary: "Initiate an intimate dominance scene with {{ player.name }} right now."
description: "Start the scene right now in this exchange. Do NOT use for verbal warnings, threats, or reminders."
category: "intimacy"
risk: "high"

questEditorId: "_DTools"
scriptName: "_dftools"
executionFunctionName: "SexOral"

parameterMapping:
  - type: "speaker"

eligibilityRules:
  # Rule 1: Must be the Devious Follower master
  - conditions:
      - decoratorName: "is_in_faction"
        arguments: ["currentActor", "_DMaster"]
        comparisonOperator: "=="
        expectedValue: true
    logicalOperator: "AND"
    required: true

  # Rule 2: Either has sex rule OR willpower is broken
  - conditions:
      - decoratorName: "is_in_faction"
        arguments: ["player", "_DFSexRule"]
        comparisonOperator: "=="
        expectedValue: true
      - decoratorName: "get_global_value"
        arguments: ["_DWill"]
        comparisonOperator: "<="
        expectedValue: 2
    logicalOperator: "OR"
    required: true

eventString: "{{ actor.name }} initiated a scene with {{ player.name }}."
isShortLived: false
enabled: true
defaultPriority: 5
```

### Example: Dynamic Choice Parameter (`kind: choice`)

```yaml
version: 2
name: "SetCombatStyle"
label: "change combat style"
summary: "Switch your fighting approach between aggressive, defensive, or ranged."
description: "Change how you fight right now because {{ player.name }} asked you to adjust tactics and you agreed."
category: "combat"
risk: "normal"

questEditorId: "FollowerModQuest"
scriptName: "FollowerScript"
executionFunctionName: "SetCombatStyle"

parameterMapping:
  - type: "speaker"
  - type: "dynamic"
    name: "asStyle"
    slot: "combat style"
    kind: "choice"
    choices:
      aggressive: Rush into melee and press the attack.
      defensive: Hold position, block, and protect allies.
      ranged: Keep distance and fight with bows or magic.
    description: "Which combat approach you are switching to right now."

eligibilityRules:
  - conditions:
      - decoratorName: "is_effectively_following"
        arguments: ["currentActor"]
        comparisonOperator: "=="
        expectedValue: true
    logicalOperator: "AND"
    required: true

eventString: "{{ actor.name }} switched to a {{ combat style }} combat style."
isShortLived: true
enabled: true
defaultPriority: 5
```

---

## MCP Tools Quick Reference

| Tool | Purpose |
|------|---------|
| `get_plugins` | List loaded mods |
| `get_quests` | Find quests by plugin/name |
| `get_quest_scripts` | Get scripts on a quest |
| `get_quest_script_functions` | **Get callable functions with signatures** |
| `get_quest_script_properties` | Get script state/properties |
| `get_quest_property_value` | Read specific property value |
| `execute_quest_function` | Test function (use carefully!) |
| `get_decorators` | Find eligibility check functions |
| `get_factions` | Find faction editor IDs |
| `get_globals` | Find global variable IDs |
| `get_keywords` | Find keyword editor IDs |
| `validate_custom_action` | **Validate action YAML** |

---

## Workflow Checklist

- [ ] Identified target mod and plugin
- [ ] Found relevant quest(s) with `get_quests`
- [ ] Listed scripts with `get_quest_scripts`
- [ ] **Explored functions with `get_quest_script_functions`**
- [ ] Selected suitable function(s) for actions
- [ ] Designed eligibility rules with appropriate decorators
- [ ] Mapped function parameters correctly
- [ ] Wrote clear description for LLM
- [ ] **Validated with `validate_custom_action`**
- [ ] Reviewed final YAML with user

