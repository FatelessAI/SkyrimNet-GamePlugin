# Prompts in Skyrimnet

In SkyrimNet, all prompts are defined in their respective prompt files in the content library (shipped defaults under `library/skyrimnet.base/prompts`, your edits under `overlay/prompts`). This does not only apply to the prompt for getting the npc to speak, but also things like Generating Memories, Prompts for choosing the appropriate action to call as well as prompts added through mods.

To add something to what characters say and think, you rarely need to change a shipped prompt: put a file of your own in one of the folders under `prompts/submodules/`. The most useful are `character_bio/`, for facts about an actor, and `user_final_instructions/`, for what your mod makes happen right now.

## Where your file goes

The prompts in which a character speaks or thinks are put together from folders under `prompts/submodules/`. **A folder is
one position in the prompt.** Every file in it prints there, in the order of the number its name starts with, so choosing a
folder is choosing where your text appears.

| # | Position | What belongs there |
|---|---|---|
| 1 | `system_head/` | Who the character is and the world they live in: nothing that changes while you play a scene. |
| 2 | `guidelines/` | How to play the character and how to answer: roleplay rules, the reply format, voice tags, actions. |
| 3 | *event history* | Not a folder. What was said and done, oldest first. |
| 4 | `scene/` | The present: the character's state right now, who they talk to, the place, who is near. |
| 5 | `user_final_instructions/` | What is going on, and how to handle it: your mod's current situation. |
| 6 | `task/` | The last message: what to write now. |

`character_bio/` is not a position. It holds the parts of one actor's profile, and prints wherever a prompt asks for a
profile (see [Character Bio](#character-bio)).

To choose a folder:

- **It is about one actor:** `character_bio/`.
- **It is a rule that always holds:** `guidelines/`.
- **It is true at this moment** (a curse, an event under way, a role the character plays in your quest): `user_final_instructions/`.
- **It must be the last thing the model reads:** `task/`. Keep it short. Everything here competes with the question the
  model has to answer.

Give your file a number no shipped file uses. A file with the same name as a shipped one replaces it.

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
| `full` | An NPC's reply. Also `system_head/` and `scene/` in a diary entry, and `system_head/` in the Universal Translator. |
| `transform` | A line the player's character says aloud. |
| `thoughts` | A silent thought, of the player's character or an NPC. |
| `book` | `task/` only: the player's thought about a book they have just read. |

**`ask`** is set for the files in `task/` and names the prompt exactly: `reply`, `player_line`, `player_thought` or
`npc_thought`. A file in `task/` states which of them it prints for:

```
{% if default(ask, "") == "reply" %}
Answer as someone who has just been turned into a mudcrab.
{% endif %}
```

For more than one: `{% if default(ask, "") in ["reply", "player_line"] %}`.

**`detail`** is `full` or `lean`. It is `full` today; `lean` is for a shorter form of a long text. Read it as
`default(detail, "full")`. You can ignore it.

Not every prompt prints every folder:

| Prompt | `system_head` | `guidelines` | `scene` | `user_final_instructions` | `task` |
|---|---|---|---|---|---|
| `dialogue_response`, `player_dialogue`, `player_thoughts`, `npc_thoughts` | yes | yes | yes | yes | yes |
| `diary_entry` | yes | no | yes | no | no |
| `transformers/universal_translator` | yes | no | no | no | no |

### Headers

The shipped files print a top-level header (`#`) where a part of the prompt begins: `# Setting`, each actor's profile,
`# Roleplay`, `# Response Format`, `# The Scene`, `# What Is Happening Now`, and `# Your Reply`, `# Your Line` or
`# Your Thought`. **In your files, use `##` or lower.** Your text then reads as a section of the part it stands in; a `#`
would end that part, and everything after your file would seem to belong to you.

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
| `user_final_instructions/0750_embedded_actions` | `guidelines/0700_action_format`, `0750_embedded_actions` (the list of actions) |
| `system_head/0020_format_rules` | `task/0300_length`, `guidelines/0550_thought_rules` |
| `system_head/0400_speech_style_bio` | `system_head/0100_who_you_are`, `scene/0400_speaking_through` |

A file of your own, at a path SkyrimNet never shipped, stays where it is.

The variables `speech_cached`, `task_at_end` and `combat_at_end` are gone. `stable_split` is still set where `scene/` is
rendered, for the profile, and nowhere else. A check such as `{% if not default(stable_split, false) %}` in a file outside
`scene/` can be removed.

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

## Character Bio

All prompt files in the `character_bio` folder get combined into each characters bio. 

They are combined in the order they appear in the folder, so having your prompt start appropriate number, you can choose at which point in the bio you would like your custom entry to be rendered (eg. `0001_myMod.prompt` would render before anything else)

Since you character bios are always evaluated for a specific npc, you have the npc for which it is evaluate available in the `npc` variable

```
{{ decnpc(npc.UUID).name }} has been magically turned into a mudcrab
```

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

