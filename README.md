# SPTS Hub (Matcha)

Hub for **Super Power Training Simulator** on the **Matcha** external executor. Works without Matcha Pro.

```lua
loadstring(httpget("https://raw.githubusercontent.com/Xeltic69/SPTS/refs/heads/main/SPTS"))()
```

## Features

**Stats**
- Live stats and multipliers
- Per-minute / per-hour growth rates

**Farm**
- Smart Farm: trains the stat you pick and walks to the best area for it
- Auto Select Area and Auto-Progression (moves up when your stat allows the next area, chain areas included)
- Auto equip of chains, dumbbells and leg weights, including tier selection
- Side training: leg weights (MS/JF) run while the dumbbell trains Fist Strength
- Anti-AFK (also in the background), stall watchdog, flee on low HP or when a player is near

**NPCs**
- Auto Kill with return to the safe spot

**Quests**
- Live quest reading and claiming

**Calculator**
- Set a goal (e.g. `50m`) and see the time left for every stat

**Teleport**
- Buttons for every training spot, grouped (chain areas in their own lists)

**Interface**
- Status banner (window focus, last click, gain rate and time to next area)
- Works on any monitor, scrollable tabs, config saving
- Closing the UI unloads everything

## Notes
- Needs Matcha. Tier menus are clicked with the mouse, so Roblox must be the active window (the hub can refocus it).
- Session stats are written to `workspace\spts_session_stats.txt`, debug log to `workspace\spts_hub_log.txt`.
- The webhook for stall alerts is off by default; you enter your own URL.
