# Bond/Portal v71 — compact rebuild

Paste Library.txt into Library, Input.txt into Input, Context.txt into Context, Output.txt into Output. Keep `modifier(text);` as the last line of Input/Context/Output. All files must be the same version — mixing versions causes crashes.

Set `PLAYER_NAME` in the System: Portal Settings card (created on first use) to customize the player character name in bonds — set it before summoning anyone. `!bond` accepts You/Player/Me as aliases.

## What's new in v71
- Roster grows to **1038 characters** with **2179 canonical directed relationships** across 12 pools.
- Pool renames: Nexon / Blue Archive → **Blue Archive**, Japanese Studios → **Other Japanese Games**, Gacha & Mobile → **Gacha & Mobile Games**, Koei-Tecmo → **Koei Tecmo**. Old names still work as summon aliases.
- Duplicate Kassandra and Ezio entries removed. Adam Jensen moved to Western & Indie Games; Fullmetal Alchemist moved to Anime, Books & Film; Edgar (Phantom Dust) and Beatrice (Freedom Wars) moved to Other Japanese Games.
- 43 summon-key collisions fixed. Bare `ryu` is Street Fighter Ryu (`hayabusa` for Ryu Hayabusa), bare `snake` is Solid Snake, Mega Man X / Zero use qualified keys only.
- **Tied companions:** Princess Donut (Carl), Hootle (Rinwell), Grotto (Arlo Xor'Drel), Screenie (Danny Kendrick), and Croc (Discount Dan) arrive and recall only with their anchor, do not count as a summon slot or roster character, and have their own bonds. Direct `!portal donut` etc. is refused with guidance. `!companions` lists them.
- Build-time lint now asserts no duplicate names/keys, valid relationship endpoints, companion anchors, and matching counts.

## Migration from v70
- Replace all four script tabs together (Library, Input, Context, Output) with v71. Roster.txt and this README are reference files.
- Existing summoned character cards do not auto-update appearance/personality/voice. Recall and resummon a character to refresh their card.
- If Carl, Rinwell, Arlo, Danny, or Discount Dan is already summoned when v71 first runs, their tied companion auto-adds once with bonds seeded; existing bonds and key moments are preserved.
- Existing bonds, clock, events, and settings carry over.

## Settings (System: Portal Settings card)
- `PLAYER_NAME: You` — name used for player bonds; set before summoning.
- `MAX_MULTI_PULL: 3` — max characters per random pull.
- `AGE_DISCLAIMER: true` — age disclaimer toggle.
- `RESET_POOL: false` — pool reset toggle.
- `ADAPT_TO_WORLD: false` — when true, summoned characters are rewritten to belong in the adventure's setting: name, personality, voice, and recognizable look kept; clothing, gear, abilities, background, and social role translated to fit. No portal or original-world mentions.
- `WORLD_SETTING:` — leave blank to infer the setting from the adventure itself, or type one (e.g. `a modern high school`) to force it.
- `PORTAL_INSTABILITY: false` — when true, rare random portal events are woven into context.
- `TIME_PACE: slow` — clock drift per turn (slow = 2 min, normal = 5, fast = 15, off = 0).
- `CONFIRM_TIMESKIP: true` — prose time cues prompt a y/n confirm instead of moving the clock.

## Commands
- `!portal [count] [franchise] [female|male]` | `!portal <name>` | `!portal <name>, <name>` | `!pool` | `!recall <name|all>` | `!portal party` (connected group) | `!who` | `!bonds` | `!undo` | `!portal reunion` (tied to cast) | `!portal rival` | `!portal duo` | `!relationships <name>` | `!companions` | `!timeskip 1 week`
- `!bond A + B | score | label` — manual override, protected from auto-adjustment
- `!time` | `!time 3h "the party finally arrives"` / `!time 30m` / `!time 2h30m` | `!time day 3 14:00` | prose timeskips prompt a y/n confirm
- `!remember <event>` | `!events`
- `!moment Name: text` — lock a key moment into that character's card

## Bonds
- Player ↔ summoned and summoned ↔ summoned. Every summon seeds a player bond at +10 ("Newly summoned"); canonical ties seed when the second character arrives and upgrade auto/default bonds. Tied companions seed their own player and anchor bonds.
- Dynamic, event-weighted scoring, cap 250: rescue +18, affection +14, fighting together +10, thoughtful gift +12, generosity +8, gratitude +6, warmth +4, shared scene +2; deception −8, conflict −10, violence −18, betrayal −40. Events stack, gains diminish near the cap, falls from high trust hit harder. Milestones at 25/70/120/170/220.
- Relationships: 2179 canonical directed pairs — everyone else forms auto-bonds only.

## Key moments, time & memory
- Milestone crossings and manual `!moment` entries lock into the character's own Story Card (12 most recent kept per card).
- A dedicated 🔒 Key Moments card collects singular moments (single-turn bond shifts of **±20 or more**), strings of smaller shifts reaching **±20 within a rolling 5-turn window**, milestone crossings, and manual `!moment` entries. It keeps the **40 most recent** entries.
- Clock starts Year 1, May 1, Day 1, 8:00 AM. Context injects current time plus the last 8 remembered events each turn; the Time & Memory card keeps the last 60 events.
- System cards (Bonds, Key Moments, Time & Memory, Portal Settings) use type "SysConfig" when the Entity Cards script is present, "System" otherwise.

## Roster
- Nintendo: 117
- Square Enix: 110
- Koei Tecmo: 89
- Sega & Atlus: 82
- Konami: 81
- Blue Archive: 65
- Bandai Namco: 48
- Other Japanese Games: 76
- Gacha & Mobile Games: 84
- Capcom: 35
- Western & Indie Games: 128
- Anime, Books & Film: 123

- Single CHARACTERS table, 1038 rows, 12 pools (Conception II merged into Sega & Atlus; `!portal conception` / `c2` aliases still work), plus 5 tied companions listed under their anchors in Roster.txt and not counted.
- Focus is appearance + personality + voice; clothing/armor is folded into appearance.
- Duplicate names disambiguated with qualified summon keys.
- Pool availability derives from summoned Story Cards (no stale state pool); recall returns the character automatically.

## Tips for small-context models (~4k)
- **Summoning three at once can "meld" characters on small models** — traits shuffle between arrivals. The script fights this with identity anchors in the arrival text and a standing cast note every turn, but on a ~4k-context model the chance never reaches zero. Summon **one or two at a time** for cleanest results; triple summons and `!portal party` work best on larger-context models. Tied companions ride along with their anchor and add to the cast note.
- If a meld happens anyway: hit **Retry**, or edit the paragraph — the cards themselves are correct, and later turns re-anchor from the cast note.
- **Pin the active cast's Story Cards** ("Pin to AI context"): pinned cards are sent every turn instead of waiting for a name trigger. Each card costs ~150 tokens/turn, so pin only the 2–3 characters in the scene — and don't pin the system cards (Bonds/Time/Key Moments/Settings); the script already injects compact versions.
- A crowded cast costs context. `!recall <name>` anyone not in the scene; 3–5 active characters is the sweet spot on ~4k.
