# Deckbound: Realms — Unity Source Package

This folder contains the importable Unity source package for **Deckbound: Realms**, Bryan Fontanez's IT265 project.

## Package contents

- `DeckboundUnityProject.unitypackage` — importable Unity package containing:
  - `Assets/Deckbound/Scripts/DeckboundGameManager.cs` — core game logic and runtime-generated board/UI.
  - `Assets/Deckbound/Scenes/Deckbound3D.unity` — the 3D prototype scene.
  - `Assets/Editor/Deckbound3DSceneBuilder.cs` — Editor-only scene builder, correctly placed under an Editor folder.

## Importing the package

1. Open a Unity 3D URP project using Unity `6000.6.12f1`.
2. Choose **Assets → Import Package → Custom Package...**.
3. Select `DeckboundUnityProject.unitypackage` and import the included files.
4. Open `Assets/Deckbound/Scenes/Deckbound3D.unity`.
5. Make sure the project has the Universal Render Pipeline and Input System packages installed.
6. For WebGL builds, assign the appropriate URP Asset in Graphics and the active WebGL Quality level. The development build also used a URP/Lit reference material under `Assets/Resources` to preserve the runtime-created URP/Lit shader. In a fresh project, create a Material in `Assets/Resources` and set its shader to **Universal Render Pipeline/Lit**.
7. Add the scene to the Web build profile's Scene List if it is not included automatically.

The Editor scene-builder menu is available under **Tools → Deckbound → Build 3D Prototype Scene**.

## Scope

This is an **exported Unity asset package**, not a complete standalone Unity project. It does not include the full `Packages/` manifest or all `ProjectSettings/`. The playable WebGL build is hosted separately at [itch.io](https://bryanfontanez.itch.io/deckboundrealms).
