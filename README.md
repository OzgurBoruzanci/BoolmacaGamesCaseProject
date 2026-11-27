# Domino Game — Boolmaca Games Case

A Domino game made as a case study for Boolmaca Games.

## About
A Domino game with a table of cells, domino pieces that are placed from the left or right, light/dark mode and a full menu flow.

## What's inside
- Domino and table logic (`DominoManager`, `TableManager`, `TableCellManager`, `LeftDominoController`, `RightDominoController`, `DominoAreaManager`)
- Raycast based interaction (`MakeARayCastHit`)
- Light mode support across canvas, table and domino (`LightModeControl` scripts)
- UI screens: menu, mode, settings, game scene, game over (`MenuCanvas`, `ModeCanvas`, `SettingsCanvas`, `GameSceneCanvas`, `GameOverCanvas`)
- `EventManager` (Observer / event-driven communication)

## Tech
- Unity 2020.3.25f1
- C#
- Observer pattern, ScriptableObjects

## Run it
Open the project folder with Unity **2020.3.25f1** (Unity Hub → *Add project from disk*), then open the main scene in `Assets/Scenes` and press Play.

---
Part of my work as a Unity / game developer · [Portfolio](https://ozgurboruzanci.github.io) · [GitHub](https://github.com/OzgurBoruzanci) · [LinkedIn](https://www.linkedin.com/in/%C3%B6zg%C3%BCr-boruzanc%C4%B1-188005226/)
