# Prompts in Skyrimnet

In SkyrimNet, all prompts are defined in their respective prompt files in the content library (shipped defaults under `library/skyrimnet.base/prompts`, your edits under `overlay/prompts`). This does not only apply to the prompt for getting the npc to speak, but also things like Generating Memories, Prompts for choosing the appropriate action to call as well as prompts added through mods.

To add something to what characters say and think, you rarely need to change a shipped prompt: put a file of your own in one of the folders under `prompts/submodules/`. The most useful are `character_bio/`, for facts about an actor, and `user_final_instructions/`, for what your mod makes happen right now.

## Where your file goes

The prompts in which a character speaks or thinks are put together from folders under `prompts/submodules/`. **A folder is
one position in the prompt.** Every file in it prints there, in the order of the number its name starts with, so choosing a
folder is choosing where your text appears.

| # | Position | What belongs there |
|---|---|---|
| 1 | `system_head/` | The world, and who the character is: nothing that changes while you play a scene. |
| 2 | `guidelines/` | How to play the character and how to answer: roleplay rules, the reply format, voice tags, actions. |
| 3 | *event history* | Not a folder. What was said and done, oldest first. |
| 4 | `scene/` | The present: the character's state right now, who they talk to, the place, who is near. |
| 5 | `user_final_instructions/` | What is going on, and how to handle it: your mod's current situation. |
| 6 | `task/` | The last message: what to write now. |

`character_bio/` is not a position. It holds the parts of one actor's profile, and prints wherever a prompt asks for a
profile (see [Character Bio](#character-bio)).

Where each kind of text goes:

| Your text | Folder |
|---|---|
| World and lore that never changes | `system_head/`, numbered below `0100` |
| Something about one actor | `character_bio/` |
| Rules of play that always hold | `guidelines/` |
| The present: the place, who is near, what the character can see | `scene/` |
| What is going on, and how to handle it: a curse, an event under way, a role the character plays in your quest | `user_final_instructions/` |
| What to write now | `task/`. Keep it short: it competes with the question the model has to answer. |

`user_final_instructions/` is not the end of the prompt, however high your file is numbered: the whole `task/` message
follows it. A file that must be the last thing the model reads goes in `task/`, numbered above the shipped files (`0800` to
`9899`). A file that must come just before the shipped task text goes in `task/` too, numbered below `0500` (`0450`, for
example). Both need a check of `ask`, described below.

One shipped file still follows yours in a reply: `task/9900_action_tag` closes the prompt with the instruction to end the
reply with its action tag. Leave it last: when the closing text speaks only of dialogue, models leave the action out.

Give your file a number no shipped file uses. A file with the same path as a shipped one replaces it, with two exceptions.
For now SkyrimNet keeps its own version of `guidelines/0750_embedded_actions` and `character_bio/0410_equipment`: a copy in
a published plugin is not used. The player's own edit is used, and so is a local plugin, so a copy can work while you test
it and stop working once you publish it. The first of the two is empty: it held the list of actions before Actions v2, and
an old copy would ask for a reply format that is no longer used.

### Two rules for `system_head/`

- **Print the same text for every `render_mode`.** A character's replies, spoken lines and thoughts all begin with this
  folder, and a provider with prompt caching reuses that beginning from one to the next. A file that prints only in replies
  ends the sharing.
- **Number world text below `0100`.** The character's profile starts at `0100`. Text after it reads as part of that profile.

Two prompts do not follow the pattern. A diary entry prints `system_head/` but not `guidelines/`, so lore kept in
`guidelines/` does not reach a diary. And the Universal Translator, which rewrites a finished line, renders two files of
`system_head/` by name, `0010_setting` and `0100_who_you_are`. No other file in the folder reaches rewritten lines, so text
that must stay out of them, such as notes on a language, belongs in a file of its own and not in a copy of `0010_setting`.

### Keep changing text out of the first two folders

A provider with prompt caching reuses the text of the last call up to the first character that differs. `system_head/` and
`guidelines/` come before the event history, so one changing value there (the time, a distance, a health percentage) makes
the provider read the whole history again on every call. It costs players money and time. Text that changes from turn to
turn goes in `scene/`, `user_final_instructions/` or `task/`.

### Which prompt is being built

Three variables tell a file where it is being printed.

**`render_mode`** says what kind of text is being written:

| `render_mode` | The prompt |
|---|---|
| `full` | An NPC's reply. Also `system_head/` and `scene/` in a diary entry. |
| `transform` | A line the player's character says aloud. |
| `thoughts` | A silent thought, of the player's character or an NPC. |

A thought about a book the player has just read is `thoughts` like any other; the mode `book` is no longer used. To tell it
apart, check `triggeringEvent and triggeringEvent.type == "book_read"`. Files in `character_bio/` get other modes, described
under [Character Bio](#character-bio).

**`ask`** is set for the files in `task/` and names the prompt exactly: `reply`, `player_line`, `player_thought` or
`npc_thought`. A file in `task/` states which of them it prints for:

```
{% if default(ask, "") == "reply" %}
## Mudcrab
Answer as someone who has just been turned into a mudcrab.
{% endif %}
```

For more than one: `{% if default(ask, "") in ["reply", "player_line"] %}`.

**`detail`** is `full` or `lean`. It is `full` today; `lean` is for a shorter form of a long text. Read it as
`default(detail, "full")`. You can ignore it.

### Text about actions

While Actions are on, every reply ends with a `<game_action>` tag that names what the character does, or `none` (see
[ACTIONS_V2_REFERENCE.md](ACTIONS_V2_REFERENCE.md)). Three shipped files say so:

| File | What it prints |
|---|---|
| `guidelines/0700_action_format` | The rules of the tag. The same text on every turn. |
| `task/0700_actions_now` | The menu: the labels of what the character can do right now. |
| `task/9900_action_tag` | The last line of the prompt: end the reply with the tag. |

Most text about an action belongs in the action's own file, not in a prompt:

| Your text | Where |
|---|---|
| What the action is called | `label` in `actions/<name>.yaml`. The menu shows the character this and nothing else. |
| What the action does, when it is meant and when it is not | `summary` and `description` in the same file. SkyrimNet reads them after the reply, to find the action the character meant. |
| Something the character has to know before it speaks, on every turn | A file of your own in `guidelines/`, such as `0760_mymod_actions`. |
| The same, but only on some turns, such as while your action is in the menu | A file of your own in `task/`, numbered `0800` to `9899`. |

Keep prompt text of this kind short, and write it only when the label is not enough. Text that points at one action makes
characters use it when they should not.

These variables tell a file about actions:

| Variable | What it holds |
|---|---|
| `actions_v2_enabled` | `true` in the reply of a character who can act. `false` in the player's own lines and while the player has Actions switched off. |
| `action_menu` | The menu of this turn: `has_actions`, and `categories`, each with `display_name`, `labels`, `count` and `collapsed`. A collapsed category is shown as a count, without its labels. |
| `eligible_actions` | The actions in the menu, each with `name`, `label` and `category`. It exists only while `actions_v2_enabled` is `true`, and it can be empty. |
| `embed_actions_in_dialogue` | The same value as `actions_v2_enabled`. It is kept for older files. |

**In `guidelines/`, read none of these but `actions_v2_enabled`.** `action_menu` and `eligible_actions` change from turn to
turn, and that folder is ahead of the event history (see
[Keep changing text out of the first two folders](#keep-changing-text-out-of-the-first-two-folders)). Read them in `task/` or
`user_final_instructions/`.

A rule that holds on every turn:

```
{% if default(actions_v2_enabled, false) and render_mode != "thoughts" %}
## Brewing tea
A pot takes a while. {{ decnpc(npc.UUID).name }} brews one only for someone who means to stay and drink it.
{% endif %}
```

A line for the turns on which your action, here `MyMod_BrewTea`, is in the menu:

```
{% if default(ask, "") == "reply" and default(actions_v2_enabled, false) %}
{% for action in eligible_actions %}{% if action.name == "MyMod_BrewTea" %}
## Tea
There are leaves left for one more pot.
{% endif %}{% endfor %}
{% endif %}
```

**If your file was written before Actions v2:**

- Replace `embed_actions_in_dialogue and eligible_actions and length(eligible_actions) > 0` with
  `default(actions_v2_enabled, false)`. In `task/`, add `and action_menu.has_actions` for text that needs at least one action
  in the menu.
- Remove any list of actions you print. `description` and `parameterSchema` are gone from `eligible_actions`, and the menu
  prints the labels.
- Remove any text about an `ACTION:` line or `PARAMS`. It contradicts the rules of the tag, and the line does nothing.
- `TriggerDialogueLine` is never in `eligible_actions`. A line of the game's own dialogue that the character can bring about is
  in the menu as an action with a label of its own, such as `rent a room`.

### Which prompt prints which folder

Not every prompt prints every folder:

| Prompt | `system_head` | `guidelines` | `scene` | `user_final_instructions` | `task` |
|---|---|---|---|---|---|
| `dialogue_response`, `player_dialogue`, `player_thoughts`, `npc_thoughts` | yes | yes | yes | yes | yes |
| `diary_entry` | yes | no | yes | no | no |
| `transformers/universal_translator` | `0010_setting` and `0100_who_you_are` only | no | no | no | no |

### Headers

The shipped files print a top-level header (`#`) where a part of the prompt begins: each actor's profile, `# Roleplay`,
`# Response Format`, `# The Scene`, `# What Is Happening Now`, and `# Your Reply`, `# Your Line` or `# Your Thought`.
**In your files, use `##` or lower.** Your text then reads as a section of the part it stands in; a `#` would end that part,
and everything after your file would seem to belong to you.

The first part, `# Setting`, prints only once there is text under it. The shipped `system_head/0010_setting` holds the
header and nothing else, so a new install does not show it. It appears when the player writes a setting in that file, or
when a file of yours numbered between `0010` and `0100` adds a section.

Start your file with a header. Text without one reads as the end of the section above it.

A header with nothing under it is removed, so you can leave a header outside the condition that prints its text.

### Files at an earlier path

Some shipped files have moved. **A file your plugin ships at the old path still works:** it is used at the new one, with
the same priority and the same on/off switch, and a template rendered by its old name is found. Move it when you next
update the plugin. If a plugin ships both, the file at the new path is used.

| Old path in `prompts/submodules/` | New path |
|---|---|
| `system_head/0010_instructions` | `task/0500_task` |
| `system_head/0100_actor_bios` | `scene/0100_actor_bios` |
| `system_head/0200_scene_context` | `scene/0200_scene_context` |
| `system_head/0250_omnisight` | `scene/0250_omnisight` |
| `user_final_instructions/0200_combat_status` | `task/0200_combat_status` |
| `user_final_instructions/0650_audio_tags` | `guidelines/0650_audio_tags` |
| `user_final_instructions/0760_spoken_language` | `guidelines/0660_spoken_language` |
| `user_final_instructions/0800_direct_narration` | `task/0400_direct_narration` |
| `user_final_instructions/0805_merged_events` | `task/0405_merged_events` |
| `user_final_instructions/0810_continue_narration` | `task/0410_continue_narration` |

Four files were split, and each part has its own path. **A copy of one of these is not used**, because it would say again
what the new files already say. The Content Library marks it. Make your change in the file that holds that part now:

| Old file | Its parts now |
|---|---|
| `user_final_instructions/0500_response_format` | `guidelines/0600_response_format` (the shape of a reply), `0610_narration`, `0620_private_thought`, `0630_two_minds`; single lines in `0500_roleplay_guidelines` and `0550_thought_rules` |
| `user_final_instructions/0750_embedded_actions` | `guidelines/0700_action_format` (how to end a reply with its action), `task/0700_actions_now` (the actions on offer), `task/9900_action_tag` (the last line). `guidelines/0750_embedded_actions` is kept empty. Put guidance about your own actions in a file of its own: see [Text about actions](#text-about-actions). |
| `system_head/0020_format_rules` | `task/0300_length`, `guidelines/0550_thought_rules` |
| `system_head/0400_speech_style_bio` | `system_head/0100_who_you_are`, `scene/0400_speaking_through` |

A file of your own, at a path SkyrimNet never shipped, stays where it is.

The variables `speech_cached`, `task_at_end` and `combat_at_end` are gone. Nothing sets them, so a check for one of them can
be removed. `stable_split` has one job left: it marks the second half of a profile.

- **Keep the check** in a `character_bio/` file that must print in only one of the two halves. Without it, the text prints
  twice. See [Character Bio](#character-bio).
- **Remove the check** from any other file. Shipped files in `system_head/` and `user_final_instructions/` used to be
  rendered twice, and `{% if not default(stable_split, false) %}` kept them from printing the second time. Every file in the
  five folders is now rendered once. In a file you move to `scene/` the check does harm: `stable_split` is always set there,
  so the file would never print.

### If your plugin ships a whole prompt

This is about a plugin that ships its own copy of `dialogue_response`, `player_dialogue`, `player_thoughts`,
`npc_thoughts`, `diary_entry` or `warmup`.

These prompts now do little more than name the folders in order; the text they used to contain is in `task/`. A copy made
before that change would print some parts twice and leave others out, so **a copy without this first line is not used**, and
the Content Library says so:

```
{# layout: 2 #}
```

1. Look for the text you changed in `task/` or `guidelines/`. If your change fits in one file, ship that file and drop
   your copy of the prompt. You then keep getting fixes to the rest.
2. If you do need the whole prompt, start again from the shipped one, keep its first line as it is, and make your change
   there. Do not add the line to an old copy.
3. Keep rendering `user_final_instructions` in a reply and in both thought prompts. Other plugins rely on it.

### If your plugin ships `character_bio/0010_header`

The path has not changed, so your copy is still used, but the shipped file does more than it did. It now prints the line
"You are Lydia, a Female Nord in Skyrim.", which the prompts used to print themselves. With an older copy, no prompt says it.
The header above it is also a top-level one now. Start again from the shipped file, or give your copy this for the `stable`
half:

```
{% if render_mode == "stable" %}
# {{ decnpc(actorUUID).name }}'s Character Profile (THIS IS WHO YOU ARE ROLEPLAYING AS)
You are {{ decnpc(actorUUID).name }}, a {{ decnpc(actorUUID).gender }} {{ decnpc(actorUUID).race }} in Skyrim.
{% endif %}
```

Use `#` as well for the header of the second half (`full` with `stable_split`) and of the person spoken to
(`dialogue_target`). The other modes keep `##`.

### If your plugin has a prompt of its own

A prompt that rendered `system_head` used to get everything from it: the setting, the rules, the whole profile, the other
person and the place. The folder now holds the setting and the half of the speaker's profile that does not change. For the
rest, render these folders, in this order:

```
[ system ]
{{ render_subcomponent("system_head", "full") }}
{{ render_subcomponent("guidelines", "full") }}
{{ render_subcomponent("scene", "full", {"stable_split": true}) }}
[ end system ]

[ user ]
Greet {{ player.name }} in one short sentence.
[ end user ]
```

- Pass `stable_split` to `scene`. Without it, the profile prints a second time.
- `guidelines` now also holds the format of a spoken reply: voice tags, private thoughts, the action tag. If your prompt asks
  for anything else, such as a letter or JSON, leave it out and write your own rules, as the diary prompt does.
- The length and the task are in `task/`, which only answers the four values of `ask`. Write your own.

## Character Bio

All prompt files in the `character_bio` folder get combined into each characters bio. 

They are combined in the order they appear in the folder, so having your prompt start appropriate number, you can choose at which point in the bio you would like your custom entry to be rendered (eg. `0001_myMod.prompt` would render before anything else)

Since you character bios are always evaluated for a specific npc, you have the npc for which it is evaluate available in the `npc` variable

```
{% if render_mode == "full" %}
## Mudcrab
{{ decnpc(npc.UUID).name }} has been magically turned into a mudcrab
{% endif %}
```

**Always check `render_mode` here.** The profile of the one who speaks or thinks prints in two halves: what does not change
goes before the event history, and what does goes after it. Every file in the folder is rendered for both, and for the
person spoken to, so a file without a check prints several times.

| Your text | Check | Where it prints |
|---|---|---|
| Changes during play: a condition, a mood, a curse | `render_mode == "full"` | Second half |
| Does not change: background, a lasting trait | `render_mode == "stable" or (render_mode == "full" and not default(stable_split, false))` | First half, and once in a prompt that prints the profile in one piece |
| What others can see of the actor | `render_mode == "dialogue_target"` | The profile of the person spoken to |

## Decorators

Decorators are functions callable from within your prompt, that return some value.

There are several native decorators supplied, an overview of which can be found in the SkyrimNet dashboard.

## Creating Custom Decorators

You can register your own custom decorators using papyrus, to get your mods data into the prompts.

In your papyrus code, register a decorator with SkyrimNet
```
Function Init()
    SkyrimNetApi.RegisterDecorator(\
            "get_npc_mudcrab_status",\  ; Decorator name
            "MudcrabMod_Decorators",\ ; Script name that contains the function
            "GetMudcrabStatus") ; function name
EndFunction
```

Then implement the registered function to return all the data you need as json
```
String Function GetMudcrabStatus(Actor akActor)
    return "{\"isMudcrab\": \"true\", \"mudcrabName\": \"Crabby Mc'" + akActor.GetDisplayName() + "\"}"
EndFunction
```

In any prompt, you can then call the decorator
```
{{ get_npc_mudcrab_status(npc.UUID).mudcrabName }}
```


> [!CAUTION]
> Trying to evaluate a mod-added decorator on an npc, that is neither speaker nor target will result in a 'decorator function not found' error. 
> This can, for example, happen as a result of looping over nearby npcs and calling your custom decorator on them 
> 
> This will not work:
> ```
> {% for npc in get_nearby_npc_list(player.UUID) %}
>     {{ get_npc_mudcrab_status(npc.UUID) }}  
> {% endfor %}
> ```

