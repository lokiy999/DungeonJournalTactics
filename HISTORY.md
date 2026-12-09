# DungeonJournalTactics – development history

Real changes: a numbered section per change (`## N. What changed — YYYY-MM-DD`), and "Still open" at the end.
Minor changes (no code change) go in `MINOR.md`. Earlier: its tactics were first written with DungeonJournal (its HISTORY.md, section 3).

## Still open

Checked against `DungeonJournalTactics.lua` and DungeonJournal's raid keys on 2026-12-09 (every tactics key
matches a journal entry).

- **No tactics yet** for Blackwing Lair (Ebonroc & Flamegor has recommended resistances only, `lines` is empty),
  Zul'Gurub, Scarlet Monastery (Loksey, Brigitte, Vishas, Herod, Brother Michael, Fairbanks so far; Doan and Mograine & Whitemane in progress with Lokiy), LBRS, UBRS and the Emerald Dragons. The current text comes from
  Peach's guide (`Tips_Tricks about 40-man content for RL.docx`, on the PC), which covers the world bosses,
  Onyxia and MC: new raids need a source from Lokiy (more of the guide, or Lokiy's own notes).
- **Trash sections inside a boss entry:** Baron Geddon's "Trash - Fireguard" section was kept there because
  MC.lua had no key for it; MC.lua now has `flameguard`, so it can become its own entry (check whether
  "Fireguard" and Flameguard are the same mob). Onyxia's "Trash" section could move to `onyxian_warder` the same way.
- **Broadcast sections:** only Baron Geddon and Ragnaros have a `bsep()` section (and Geddon the only `rw()`
  line); every other entry broadcasts the auto-summary. Curated lines for the other bosses need Lokiy's picks.
- **Recommended resistances** exist only for Ragnaros (FR 200 buffed) and Ebonroc & Flamegor (FR / SR 200).
  Others the guide implies (e.g. Onyxia FR, Azuregos FrR, Hederine NR) need Lokiy's numbers.
- **Brigitte placeholders:** her melee yell (X), the charge interval (X), when the melee add packs spawn and
  whom they go for; Close Quarters Combat Experience: how to see it's active. Herod: the ~10 yd pull-in range
  and Tranquilizing Shot on Enrage are unconfirmed. Vishas: whether Pummel hits casters.
- **Unverified line:** Hederine's Bloating Toxins targeting says "(assumption; might be highest/2nd highest)".
- **Merge `raid-tactics-content` into `main`** (8 commits ahead) together with DungeonJournal's merge.
