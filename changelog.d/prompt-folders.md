---
title: The prompt folders are sorted by where they print
area: For Mod Authors
kind: breaking
---
Each folder under `prompts/submodules/` is now one position in the prompt, with two new ones, `scene/` and `task/`.

- A plugin's file at an old path still works where the shipped file only moved.
- A plugin's own copy of the reply, player line, thought or diary prompt is no longer used until it is made again from the new one.
- A plugin's copy of `0500_response_format`, `0750_embedded_actions`, `0020_format_rules` or `0400_speech_style_bio` is no longer used; those files were split.
- The modding guide (`docs/modding/prompts-and-decorators.md`) lists the folders and every moved file.
