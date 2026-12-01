# Demon Prince Combat Mod

Quality-of-life mod for **Disgaea PC** (Steam). It adds a **Mod Page** to the in-game Options menu:

**Options → Next Page → Mod Page**

| Option | Values | What it does |
|---|---|---|
| Cursor Speed | 1x / 2x | Faster map cursor when holding a direction (a tap still moves one tile) |
| Battle Speed | 1x / 2x / 3x | Speeds up walking, attacks, turn changes and the enemy turn. Your own menus are never sped up |
| Stat Colors | Original / Bright | Readable green/red stat changes in the Equip and shop stats panel |
| Boost EXP | 1x – 100x | Multiplies EXP from kills and the Bonus Gauge |
| Boost HL | 1x – 100x | Multiplies HL earned in battle (not shop sales) |

Settings are saved in `disgaea_qol.ini`. The game exe and your saves are never modified.

## Install (Windows)

1. Download the latest zip from [Releases](../../releases).
2. Copy `xinput9_1_0.dll` and `disgaea_qol.ini` into the game folder (the one containing `dis1_st.exe`), e.g.
   `C:\Program Files (x86)\Steam\steamapps\common\Disgaea PC`
3. Start the game from Steam.

To uninstall, delete `xinput9_1_0.dll`, `disgaea_qol.ini` and `disgaea_qol.log`.

## Steam Deck / Linux (Proton)

Install the files as above, then in Steam: **Disgaea PC → Properties → General → Launch Options**:

```
WINEDLLOVERRIDES="xinput9_1_0=n,b" %command%
```

Without this, Proton uses its own built-in `xinput9_1_0.dll` and the mod doesn't load.

## Notes

- Works only with the current Steam version of `dis1_st.exe`. On any other version the mod switches itself off and the game runs normally; `disgaea_qol.log` says why.
- If the Mod Page doesn't appear, check whether `disgaea_qol.log` was created in the game folder. If it wasn't, the DLL didn't load.
