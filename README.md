# artcraft — The Chronicles of Aetheria

Story canon and visual prompts for the AI anime series **The Chronicles of Aetheria** (80 episodes × 1 min, vertical 9:16).

This repo is the **source of truth** for the story and the look. The other production repos (voicestudio, opentune, sfx-kit, openverse-api, opencut) follow it. See [`PRODUCTION_CONVENTIONS.md`](PRODUCTION_CONVENTIONS.md) for the pipeline, IDs and specs.

## Contents

| Path | What |
|---|---|
| [`canon/00_series_bible_v1.0.md`](canon/00_series_bible_v1.0.md) | Official series bible |
| [`canon/01_bible_addendum.md`](canon/01_bible_addendum.md) | Lore fixes, locked character sheets, production standards |
| [`prompts/style.md`](prompts/style.md) | Global style block, negative prompt, magic color code |
| [`prompts/characters.md`](prompts/characters.md) | Copy-paste character prompts + reference sheet prompts |
| [`prompts/locations.md`](prompts/locations.md) | Establishing-shot prompts for kingdoms and legendary places |
| [`episodes/TEMPLATE.md`](episodes/TEMPLATE.md) | Template for one episode: script, shot list, prompts |
| [`episodes/S01E01.md`](episodes/S01E01.md) | Episode 1 — The Awakening Ceremony |

## How to build a prompt

```
[character LOCK]  +  [action / camera for this shot]  +  [location]  +  [style block]
```

1. Copy the character's **LOCK** from `prompts/characters.md` word for word.
2. Write **one** action and one camera move.
3. Add the location line from `prompts/locations.md`.
4. End with the style block from `prompts/style.md`.
5. Use the character reference sheet as an image reference whenever the tool allows it.

## Canon rule

If anything elsewhere contradicts `canon/`, `canon/` wins. Change the canon only on purpose, with a new version number.
