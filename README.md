# Bond/Portal v77 — compact rebuild

Paste Library.txt into Library, Input.txt into Input, Context.txt into Context, Output.txt into Output. Keep `modifier(text);` as the last line of Input/Context/Output. All files must be the same version — mixing versions causes crashes.

Set `PLAYER_NAME` in the System: Portal Settings card (created on first use) to customize the player character name in bonds — set it before summoning anyone. `!bond` accepts You/Player/Me as aliases.

## What's new in v77
- **Size/context optimizations + queued live-test fixes:** Library.txt shrank 832,739 → 737,900 bytes — migration "new" strings are derived from the roster instead of stored twice (table 176,577 → 64,364 bytes), migrations run once per adventure behind a versioned state flag (re-armed when a new card title appears, manual edits preserved), recognition/notes are memoized per turn, summon-key lookup is indexed, and the pinned 🤝 Bonds card is capped to summoned+player pairs (top 20, "+N more (see !bonds)"; full list still via `!bonds`). Queued fixes: "surprise me" creator answers are never stored on the player card (role-only personality like "delver" rejected; existing Colm-style cards clean in place, real details preserved, later explicit narration fills the fields); Gender: Entity on existing Yoruichi/Yusuke-style cards migrates inline to Female (she/her)/Male (he/him) every turn; arrival instruction text no longer leaks into the story (rephrased in-fiction, exact leaked sentences stripped in Output, legit dialogue preserved); Yusuke's Spirit Gun is spirit energy fired from his fingertip — no physical firearm/holster, nothing to be disarmed of; re-summoning an already-present character or companion is graceful instead of a script error. Counts unchanged.
- **Appearance enrichment batch 1:** the 43 thinnest appearances (audit score 1–3) plus all 65 Blue Archive characters rewritten to 7–8 visual anchors at 180–240 chars — build/height, face/eyes, hair, outfit silhouette/colors, accessory, signature weapon/tool, marks/nonhuman traits, posture/expression, and not-X guards where drift is known. Blue Archive now carries halo + firearm on 65/65 (was halo 0/65, firearm 3/65), so summons read as Blue Archive rather than generic. Halo shape/color and some firearm types stay deliberately generic pending reference ground truth rather than invented; niche book/Phantom Dust/Freedom Wars entries use only stated form/role/posture anchors. Existing summoned cards with exact old generated appearance text migrate in place (manual edits preserved), otherwise recall/resummon refreshes. Counts unchanged.
- **Uniform adult-version framing:** every human/humanoid roster character is now explicitly an adult version in appearance (adult-marked 270 → 1,049 of 1,049; Blue Archive 0/65 → 65/65, Persona/Fire Emblem/Pokémon/Yu-Gi-Oh!/school-coded sets included). School/student/teen/young-girl/boy wording that contradicted that was replaced with adult tailored attire and roles, preserving the recognizable look, non-sexualized, with no invented exact ages. Nonhuman companions keep canonical form with no minor framing (adult talking cat Donut, adult compact owl Hootle, adult-presenting Grotto/Screenie, adult Croc/Puu). A build lint now fails on youth/school terms outside a justified allowlist (anti-minor guards, historical past, adults teaching/caring for children, family terms, proper names, quotes). Existing summoned cards with exact old generated text migrate in place, including cards summoned under v76; manual edits are preserved, otherwise recall/resummon refreshes.
- Counts unchanged: **1049 characters**, **2223 canonical directed relationships**, 6 tied companions.

## What's new in v76
- **Companion form/voice fix:** live v75 fixed Carl + Princess Donut recognition and cat form when the correct cards were pinned, but Donut stayed silent/preening like a normal cat. Tied companions now get explicit mandatory Form/Voice lines in arrival text, 🎭 Cast Identity, 🤝 Bonds, Portal World Rules, and generated/existing companion + anchor cards (appended once, manual card text preserved). Princess Donut is a talking tortoiseshell Persian cat — never a human woman or silent animal — speaking pompously/theatrically, addressing Carl as her bodyguard/person, and reacting verbally when addressed or when Carl is discussed. The same canon-mode rule covers Hootle (hoots/chirps, no human speech), Grotto (psychic orb), Screenie (snarky System AI screen/voice, it/its), Croc (talking mimic dog), and Puu (spirit-beast cries, no human speech): never silent props, never human/alternate forms unless the card says so. No Context tail was added — pinned Story Cards carry the rule, avoiding system text being copied into the story.
- **Arlo Xor'Drel correction (Johnny ground truth):** Arlo is a lot more sarcastic and flippant than his old card suggested — personality/voice revised to sarcastic, flippant, irreverent under pressure (analytical underneath, never stoic), retaining durable dimensional mage/protector/leader and Grotto bond. An existing summoned Arlo card with the exact old generated personality/voice text updates in place on the next turn; manual edits to those lines are preserved, otherwise recall/resummon refreshes him.
- **Pre-push roster audit batch:** fixed blank genders on Yoruichi + the Yu Yu Hakusho cast (cards rendered "Gender: Entity" with no pronouns) with build lint for blank gender/duplicate key tokens/leaked build notes; removed `(already tied)` build notes from relationship labels, duplicate key tokens, and franchise labels leaked into personalities; fixed adult-version vs student-uniform contradictions (Dimitri, Claude, Rei, Wang Ling cast) and aged-up half-casts (Marle, Kairi, Naminé, Rikku, Queen/Deuce/Cinque); corrected names/identities (Kayama Reijo, Fuuko Amicus, Sumire Yoshizawa, Marie (Persona), Haru Sawa, Elizabeth (Persona), Yugi distinct from Atem); fixed wrong relationship labels, removed the invented Fiore/Miki cross-era tie, and added the missing Amora/Asherah mother-daughter tie (counts unchanged); Elric era framing, appearance slips, Zero personality, and companion form/gender details corrected. Existing summoned cards with exact old generated text migrate in place (renames retitle and rekey bonds); manual edits are preserved, otherwise recall/resummon refreshes.
- Counts unchanged: **1049 characters**, **2223 canonical directed relationships**, 6 tied companions.

## What's new in v75
- **Companion/canonical recognition fix:** tied companions (e.g. Carl + Princess Donut) and canonical partners now get explicit mandatory never-strangers recognition lines in arrival text, 🎭 Cast Identity, 🤝 Bonds, Portal World Rules, and tied companion/anchor character cards. Existing summoned tied pairs get the Known Tie line appended once on the next turn, and a missing or stranger-level non-manual tied bond is restored to its canonical seed; manual bond overrides are preserved. Secret/hidden ties stay secret.
- **Player-card detection fix (folded into v75):** compound character-creator openings now fill the player card, e.g. "You are Colm, you are a male delver of above average build and height. ... You are methodical, earnest, courageous, faithful, peculiar, serious, and competitive. You are skilled in combat and survival, and you seek a way out of this place." Name/pronouns/role/build, trait-list personality, skills, and goals auto-fill explicit details only; an existing blank "Player: You" card retitles in place with no duplicate, manual edits are preserved, and quoted dialogue, negation, dreams/memories, hypotheticals, NPC descriptions, and transient states ("tired, hungry, and afraid") do not fill the card.
- Counts unchanged: **1049 characters**, **2223 canonical directed relationships**, 6 tied companions.

## What's new in v74
- **System notes moved to Story Cards:** Portal World Rules, current time/season/weather, cast identity, and bond/relationship/injury/conversation rules no longer appear as bracket blocks in the story or appended context text. They auto-update on System Story Cards instead: 🌐 Portal World Rules, 🕰️ Time & Memory, 🎭 Cast Identity, and 🤝 Bonds. Context returns clean story text only and strips old injected bracket blocks.
- **Pinning guidance changed:** for strongest effect on small models, pin 🌐 Portal World Rules and 🤝 Bonds (and 🕰️ Time & Memory if clock/weather drift); each pinned card costs context every turn. Unpinned, they trigger on player/summoned names. Card weighting is weaker than the old last-in-context injection, so pinning is the compensation.
- Counts unchanged: **1049 characters**, **2223 canonical directed relationships**, 6 tied companions.

## What's new in v73
- **Player-card detection fix:** second-person opening narration is now scanned (opening/history/context), e.g. "You are Lyra, [female, Jack of All Trades] ... You wear durable travel clothes and carry a multi-purpose tool kit. ... You seek information about this continent and a way to return to your home." Name, pronouns, role/skills, clothing/gear, and goals auto-fill explicit details only. Existing blank player cards update on the next turn; manual card edits are preserved, direct corrections overwrite, unknowns stay "not specified". Quoted dialogue, negation, dreams/memories, and hypotheticals do not fill the card.
- Counts unchanged: **1049 characters**, **2223 canonical directed relationships**, 6 tied companions.

## What's new in v72
- Roster grows to **1049 characters** with **2223 canonical directed relationships** across 12 pools. Added Yoruichi Shihouin and Yu Yu Hakusho cast: Yusuke Urameshi, Kazuma Kuwabara, Kurama, Hiei, Botan, Keiko Yukimura, Yukina, Genkai (alive elderly mentor), Younger Toguro, and Shinobu Sensui.
- **Puu** is a tied companion of Yusuke Urameshi: arrives/recalls only with Yusuke, own bonds, listed under his anchor, not counted in roster total. Six tied companions total: Princess Donut, Hootle, Grotto, Screenie, Croc, Puu.
- **Natural Relationships (in-built, original):** bond cap raised 250 → **500**, floor −200, milestones 50/140/240/340/440. Per-pair axes familiarity/trust/affection/attraction/respect/conflict, asymmetric relationship types, pacing rules (fast chemistry allowed; deep trust/love/commitment require shared experience), conversation anchor automatic + `!talk` override, anti-exposition, preferences/boundaries, player agency. Commands `!relationship <name>`, `!talk <name>[: topic]`, `!boundaries <name>[: text]`; `!bonds` shows axes/type.
- **Weather:** deterministic daily weather seeded by date, season-aware, climate inferred from world setting with temperate fallback. Settings `WEATHER`, `CLIMATE: infer|temperate|tropical|desert|arctic`. `!weather` reports, `!weather rain` overrides today. Shown on the Time & Memory card, not in story text.
- **Injury tracking:** NPC, player, and companions. Severity/body/healing days, auto-detect from prose with negation/memory/dream guards, card-based limits on severe/critical injuries, healing over days/timeskip, care affects bonds. Commands `!injuries [name]`, `!injure Name | severity | description`, `!heal Name [| description]`.
- **Player card:** auto-created on start, auto-fills explicit player details only (name/pronouns/appearance/personality/goals/preferences/boundaries), unknowns stay "not specified", corrections overwrite. Script updates injuries/relationships sections only. `!player` shows it; `!player appearance: ...` etc. edits fields.
- **Timeskip fix:** bare morning/evening/night no longer prompts; 10-turn cooldown after accept/decline; no consecutive prompts; prompt shows exact from → to date/time.

## Migration from v76
- Replace all four script tabs together (Library, Input, Context, Output) with v77. Existing summoned cards with exact old generated text migrate in place for the audit/adult/appearance batches (renames retitle and rekey bonds, Gender: Entity lines correct inline, manual edits preserved); otherwise recall/resummon refreshes. Player cards with literal "surprise me" fields clean in place. Pin 🌐 Portal World Rules + 🎭 Cast Identity + 🤝 Bonds on small models.

## Migration from v75
- Replace all four script tabs together (Library, Input, Context, Output) with v77. Existing summoned cards with exact old generated appearance/personality/voice text gain the explicit adult-version framing in place (manual edits preserved). Existing tied companion and anchor cards gain one Form/Voice line next to the Known Tie line on the next turn (manual edits preserved, no duplicates on re-run). Pin 🌐 Portal World Rules + 🎭 Cast Identity + 🤝 Bonds on small models; retry the scene where the companion stayed silent.

## Migration from v74
- Replace all four script tabs together (Library, Input, Context, Output) with v77. Existing Cast/Bonds/World Rules cards update in place; existing tied companion and anchor cards gain one Known Tie line. An existing blank/partial player card fills from the opening and retitles in place on the next turn (manual edits preserved). Pin 🌐 Portal World Rules + 🎭 Cast Identity + 🤝 Bonds on small models if recognition still drifts.

## Migration from v73
- Replace all four script tabs together (Library, Input, Context, Output) with v77. On the next turn the new 🌐 Portal World Rules and 🎭 Cast Identity cards are created and 🕰️ Time & Memory / 🤝 Bonds update in place; old bracket blocks already printed in past story text cannot be edited by the script, but new turns strip them. Pin the system cards listed above if rules feel weaker.

## Migration from v72
- Replace all four script tabs together (Library, Input, Context, Output) with v77. Existing blank player cards fill from the opening on the next turn; manual edits are preserved.

## Migration from v71
- Replace all four script tabs together (Library, Input, Context, Output) with v77. Roster.txt and this README are reference files.
- Existing bond scores migrate once: doubled and clamped to −200..500, manual overrides preserved, relationship axes seeded from labels/scores. Do not downgrade after migration or scores will be out of scale.
- Existing summoned character cards do not auto-update appearance/personality/voice. Recall and resummon to refresh. If Yusuke Urameshi is already summoned, Puu auto-adds once.
- Player card auto-creates on first turn; explicit opening/history/story details seed it, blanks stay unspecified until stated or set with `!player`.
- Existing clock, events, settings, key moments carry over. New settings lines append automatically.

## Settings (System: Portal Settings card)
- `PLAYER_NAME: You` — name used for player bonds; set before summoning.
- `MAX_MULTI_PULL: 3` — max characters per random pull.
- `AGE_DISCLAIMER: true` — age disclaimer toggle.
- `RESET_POOL: false` — pool reset toggle.
- `ADAPT_TO_WORLD: false` — rewrite summoned characters to belong in the adventure setting.
- `WORLD_SETTING:` — blank infers setting/climate from adventure, or type one to force it.
- `PORTAL_INSTABILITY: false` — rare random portal events.
- `TIME_PACE: slow` — slow = 2 min/turn, normal = 5, fast = 15, off = 0.
- `CONFIRM_TIMESKIP: true` — explicit prose time cues prompt y/n; bare morning/evening/night do not.
- `WEATHER: true` — daily weather system.
- `CLIMATE: infer` — infer|temperate|tropical|desert|arctic.
- `NATURAL_RELATIONSHIPS: true` — axes/types/anchor/pacing layer.
- `INJURY_TRACKING: true` — injury state and context limits.
- `PLAYER_CARD: true` — auto-create/update player Story Card.

## Commands
- `!portal [count] [franchise] [female|male]` | `!portal <name>` | `!portal <name>, <name>` | `!pool` | `!recall <name|all>` | `!portal party` | `!who` | `!bonds` | `!undo` | `!portal reunion` | `!portal rival` | `!portal duo` | `!relationships <name>` | `!companions` | `!timeskip 1 week`
- `!relationship <name>` | `!talk <name>[: topic]` | `!boundaries <name>[: text]`
- `!weather [condition]` | `!injuries [name]` | `!injure Name | severity | description` | `!heal Name [| description]` | `!player [field: value]`
- `!bond A + B | score | label` — manual override on −200..500 scale, protected from auto-adjustment
- `!time` | `!time 3h "the party finally arrives"` / `!time 30m` / `!time 2h30m` | `!time day 3 14:00`
- `!remember <event>` | `!events` | `!moment Name: text`

## Bonds
- Player ↔ summoned and summoned ↔ summoned. Every summon seeds a player bond at +20 ("Newly summoned"); canonical ties seed when the second character arrives. Tied companions seed their own player and anchor bonds.
- Dynamic event-weighted scoring, cap 500: rescue +18, affection +14, fighting together +10, thoughtful gift +12, generosity +8, gratitude +6, warmth +4, shared scene +2; deception −8, conflict −10, violence −18, betrayal −40. Gains diminish near cap; falls from high trust hit harder. Milestones 50/140/240/340/440.
- Relationship axes/types are directional: A can crush on B while B sees a friend. Attraction is gated for family/professional/rival/enemy/companion labels. NPCs may disagree, refuse, or lose interest; player feelings/consent are never invented.

## Key moments, time, weather & memory
- Milestone crossings and manual `!moment` entries lock into character cards (12 recent per card); 🔒 Key Moments keeps 40 recent, singular shifts ±40 or ±40 within 5 turns.
- Clock starts Year 1, May 1, Day 1, 8:00 AM. Current time, season/holiday, weather, and last 8 events live on the 🕰️ Time & Memory Story Card (60 events kept); Context returns clean story text only, no bracket blocks.
- Injuries heal by clock days/timeskip; severe/critical injuries limit fighting/running and color dialogue until healed or treated in-story.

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
- Anime, Books & Film: 134

- Single CHARACTERS table, 1049 rows, 12 pools, plus 6 tied companions listed under anchors in Roster.txt and not counted.
- Duplicate names disambiguated with qualified summon keys. Bare `yusuke` remains Yusuke Kitagawa; use `Urameshi` / `Yusuke YYH` for Yusuke Urameshi.
- Pool availability derives from summoned Story Cards; recall returns characters automatically. Injuries and relationship state persist on recall/resummon.

## Tips for small-context models (~4k)
- Summon one or two at a time for cleanest results; triple summons/party can meld traits on ~4k despite identity anchors and cast note. Retry/edit if melding happens.
- Pin only 2–3 active cast Story Cards. Since v74 system notes live on cards: pin 🌐 Portal World Rules + 🎭 Cast Identity + 🤝 Bonds for strongest rule/recognition weighting (🕰️ Time & Memory optional); each pinned card costs context every turn. Player card pinning is optional.
- Recall anyone off-scene; 3–5 active characters is the sweet spot.
