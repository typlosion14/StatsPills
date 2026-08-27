# StatsPills

A mod for **Voices of the Void** that adds two purchasable pills which permanently slow down
how fast you get hungry and tired.

Built for game version **a09n**.

## What it does

Two new items show up in the shop, **350 points each**:

| Pill | Effect |
|---|---|
| **Hunger Pill** | Reduces the rate at which you lose hunger by `0.2` per pill |
| **Sleep Pill** | Reduces the rate at which you get tired by `0.2` per pill |

The effect stacks up to **5 doses per pill type**: at 5 doses the corresponding drain rate reaches
`0`, so you stop losing hunger (or getting tired) entirely. Taking a 6th pill does nothing and
prints `Maximum number of pills taken`.

Doses are **persistent** — they are written to the save file (`Bp_PillSave`, keys
`hungerPillTaken` / `sleepPillTaken`) and re-applied on load by `ModActor`, so the bonus survives
quitting the game.

## Installation (players)

1. Voices of the Void **a09n**.
2. Install **Fusion** by *NynrahGhost* — required, the mod will not load without it.
3. Drop the mod's `.pak` file into:

   ```
   <VotV install>/VotV/Content/Paks/LogicMods/
   ```

   Create the `LogicMods` folder if it does not exist yet.
4. Launch the game — the two pills appear in the shop at 350 points each.