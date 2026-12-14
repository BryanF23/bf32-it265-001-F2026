# Deckbound: Realms

A two-player, turn-based fantasy board game developed for **IT265 – Game Architecture and Design** at NJIT.

## Project links

- **Playable game:** [Deckbound: Realms on itch.io](https://bryanfontanez.itch.io/deckboundrealms)
- **Final Game Design Document:** [Read the GDD on GitHub Pages](https://bryanf23.github.io/bf32-it265-001-F2026/gdd.html)
- **Showcase recording:** [Watch the complete gameplay presentation](https://www.youtube.com/watch?v=te-TBX_tDt8)
- **Source repository:** [View this GitHub repository](https://github.com/BryanF23/bf32-it265-001-F2026)
- **Unity source package:** [Open the DeckboundUnityProject folder](DeckboundUnityProject/)

## About the game

Deckbound: Realms is a two-player fantasy board game. Players travel through four different realms, roll a six-sided die to move across a 50-space board, fight enemies, collect rewards, and use special abilities.

## Gameplay

- Each player starts with 100 HP.
- Players take turns rolling a six-sided die, moving along the board, resolving the space they land on, and ending their turn.
- Board spaces can trigger battles, rewards, traps, healing, or special events.
- Players use cards, healing items, shields, and abilities during encounters.
- Collect three Rift Points to unlock one of four Rift Powers.
- A player wins by reaching the final space or reducing the opponent's HP to zero.

## Realms

The board contains four themed areas:

- Castle
- Caves
- Forest
- Graveyard

## Game features

- Turn-based movement and a 50-space board.
- Local two-player gameplay on one device.
- Enemy encounters and card-based combat.
- Board spaces with different effects.
- Four Rift Powers.
- A comeback system for players who fall behind.
- Main menu, instructions, Rift Powers Guide, and victory screen.

## Unity source package

The `DeckboundUnityProject/` folder contains an importable Unity asset package and instructions. The `.unitypackage` includes the main game manager, prototype scene, and Editor scene builder. It is an exported asset package, not a complete standalone Unity project; the full `Packages/` manifest and all `ProjectSettings/` files are not included.

## Development

- **Engine:** Unity 6000.6.12f1
- **Language:** C#
- **Target:** PC / WebGL
- **Distribution:** itch.io

The current prototype focuses on the core board-game experience. Online multiplayer, a computer-controlled player, permanent match saving, expanded content, and more advanced audio and animation remain possible future improvements.
