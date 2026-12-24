# Bond Portal — AI Dungeon Script

Summon characters from **821 characters across 12 pools** into any AI Dungeon adventure — and have them actually remember how they feel about you and each other.

Bond Portal is a complete scripting system for AI Dungeon: a character summoning portal, a dynamic relationship engine, a story clock with event memory, and character wants/moods, all tuned to work even on small-context (4k) models.

## Features

- **821 characters, 12 pools** — Nintendo, Square Enix, Koei-Tecmo, Sega & Atlus, Konami, Nexon / Blue Archive, Bandai Namco, Japanese Studios, Gacha & Mobile, Capcom, Western & Indie Games, Anime/Books/Film. Full list in `Roster.txt`.
- **613 canonical relationships** — summon Cloud and Tifa and their childhood-friend bond is already there; summon Sephiroth and the hostility is too. Everyone else forms bonds organically.
- **Dynamic bonds, −100 to 250** — scored from the story itself: rescues, affection, fighting together, thoughtful gifts, gratitude, warmth raise bonds; deception, conflict, violence, and betrayal lower them. Gains diminish near the cap; falls from high trust hit harder. Milestones at 25/70/120/170/220, with mandatory portrayal rules so low-bond characters actually act distant or hostile instead of defaulting to friendly.
- **Jealousy & neglect** — affection scenes in front of a rival sting; characters left unseen for 15+ turns slowly cool toward you.
- **Character wants & moods** — each summoned character pursues a personality-derived goal; injuries, exhaustion, grief, and elation are tracked and portrayed.
- **Party summoning** — `!portal party` pulls a canonically connected group; `!portal reunion` pulls someone tied to your current cast; `!portal rival` pulls their enemy; `!portal duo` pulls a connected pair.
- **Story clock & memory** — calendar date + time, 2 minutes/turn baseline, prose timeskips raise a `Confirm timeskip = nightfall? y/n` prompt instead of silently jumping, seasons and holidays color scenes, `!remember` logs events the AI keeps in mind.
- **Key moments** — big bond shifts (±20, or ±20 within 5 turns), milestone crossings, and manual entries lock into character cards and a dedicated Key Moments card. Soulbound characters earn epithets.
- **Adapt-to-world mode** — summoned characters rewritten to belong in your setting (a legendary general in a school story becomes a respected senior) while keeping identity and voice.
- **Small-context friendly** — bond rules are compact, prioritized, and placed last in context; tested at ~600 tokens with 10 summoned characters.

## Install

1. Download the latest release zip.
2. In your AI Dungeon scenario's scripting tabs, paste:
   - `Library.txt` → Library
   - `Input.txt` → Input
   - `Context.txt` → Context
   - `Output.txt` → Output
3. Keep `modifier(text);` as the last line of Input/Context/Output.
4. Paste all four files from the **same version** — mixing versions causes crashes.
5. Start the adventure and type `!portal` (or `!portal party`).

On first use a **System: Portal Settings** story card is created. Set `PLAYER_NAME` there before summoning anyone.

## Commands

| Command | What it does |
|---|---|
| `!portal` / `!portal 3` | Random summon(s) |
| `!portal <name>` / `!portal <name>, <name>` | Summon by name |
| `!portal [count] [pool] [female\|male]` | Filtered random summon, e.g. `!portal 2 square enix female` |
| `!portal party` / `duo` | Connected group / pair |
| `!portal reunion` / `rival` | Someone tied to / hostile to your current cast |
| `!pool` / `!who` | Pool counts / who is summoned |
| `!recall <name\|all>` | Send character(s) back |
| `!bonds` / `!relationships <name>` | Bond scores / one character's web |
| `!bond A + B \| score \| label` | Manual bond override |
| `!undo` | Revert last turn's bond changes |
| `!time` / `!time 3h "the party arrives"` | Show clock / jump time with a scene prompt |
| `!timeskip 1 week` | Big jump with time-apart bond drift |
| `!remember <event>` / `!events` | Event memory |
| `!moment Name: text` | Lock a key moment into a character's card |
| `what time is it` | Ask the clock naturally |

## Settings (System: Portal Settings card)

- `PLAYER_NAME` — your character's name in bonds (set before summoning)
- `MAX_MULTI_PULL` — max characters per random pull (default 3)
- `ADAPT_TO_WORLD` / `WORLD_SETTING` — rewrite summons to fit the setting; blank setting = inferred
- `TIME_PACE` — slow = 2 min/turn (default), normal = 5, fast = 15, off = 0
- `CONFIRM_TIMESKIP` — prose timeskips prompt y/n (default true)
- `PORTAL_INSTABILITY` — rare uninvited arrivals / rift events (default false)
- `AGE_DISCLAIMER`, `RESET_POOL` — disclaimer toggle / bond reset

## Notes

- All summoned characters are portrayed as adults (18+).
- Character data focuses on appearance, personality, and voice; clothing/armor is folded into appearance.
- Duplicate names are disambiguated (e.g. Margaret (Persona) vs Margaret (Rune Factory); Lyn vs Lyn SS).
- Works alongside the Entity Cards script (system cards file as "SysConfig" when present).

## Version

v68 — 821 characters, 613 relationships. Every release zip includes Library, Context, Output, Input, Roster, and README.
