<div align="center">

# 🛞 Escape On Wheels

A first-person **survival-horror escape game** built in **Unity 6**. You're trapped in an abandoned
asylum — confined to a **wheelchair** — and something is hunting you. Explore, solve a dark ritual,
and find your way out before the ghost catches you.

![Unity](https://img.shields.io/badge/Unity-6000.2-000000.svg?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Game%20Logic-239120.svg?logo=csharp&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6.svg?logo=windows&logoColor=white)
![Genre](https://img.shields.io/badge/Genre-Horror-8b0000.svg)

</div>

---



## 🕯️ The premise

You wake up alone in a derelict asylum, unable to walk. Your only way out is the wheelchair beneath
you. As you roll through the dark corridors, locked doors, a creaking elevator, and a half-finished
ritual stand between you and freedom — and a ghost stalks the halls, ready to end your escape with a
single jumpscare. Keep moving, find what you need, and get out.

---

## ✨ Features

- 🛞 **Wheelchair movement** with a **boost** ability for those desperate moments
- 🏚️ **Atmospheric exploration** of an abandoned asylum and alchemist's house
- 🚪 **Interactive doors & a working elevator** to navigate the environment
- 🎒 **Inventory system** — pick up and use items as you progress
- 🩸 **Ritual puzzle** — perform a ritual sequence (with flickering-light effects) to advance
- 👻 **Ghost AI that hunts you** — it tracks the player and triggers a **jumpscare** if it catches you
- ☠️ **Game-over & escape states** — survive and escape, or get caught
- 🎛️ **Full menu** with video/audio settings and **rebindable key bindings**
- 🎬 **Cinematic presentation** — post-processing effects and dynamic cameras for mood

---

## 🎮 Controls

Controls are **rebindable in-game** under **Settings → Key Bindings**. Default layout:

| Action       | Key (default)        |
|--------------|----------------------|
| Move         | `W` `A` `S` `D`      |
| Boost        | `Shift`              |
| Interact     | `E`                  |
| Inventory    | `Tab`                |
| Pause / Menu | `Esc`                |


## ▶️ How to play (Windows)

1. Download the game build (see **Downloads** below).
2. Unzip it, keeping all files together in the same folder.
3. Run the executable (`Escape On Wheels.exe`).

> ⚠️ Keep the `.exe` next to its `_Data` folder, `UnityPlayer.dll`, and the other files — the game
> won't launch if they're separated.

---

## ⬇️ Downloads & hosting note

This repository contains a **Unity game**. A full Windows build is large (~770 MB, with one asset
file over 500 MB), and **GitHub rejects files larger than 100 MB in a normal repository.** So the
playable build is **not** committed directly. Recommended ways to share it:

- **GitHub Releases** — attach the zipped build to a Release (Releases allow files up to 2 GB).
- **itch.io** — purpose-built for distributing game builds; link it here.

If you want the **source project** on GitHub instead (recommended for a portfolio), commit the Unity
project folders — `Assets/`, `Packages/`, `ProjectSettings/` — and add a Unity `.gitignore` so the
`Library/`, `Temp/`, `Logs/`, and `Build/` folders are excluded.

---

## 🛠️ Built with

- **Unity 6** (`6000.2.10f1`) — game engine
- **C#** — gameplay scripting (wheelchair controller, ghost AI, ritual & door interactions, inventory, game-over manager)
- **Cinemachine** — dynamic cameras
- **Unity Input System** — rebindable controls
- **AI Navigation (NavMesh)** — ghost pathfinding / chase behavior
- **Post Processing** — visual atmosphere
- **ProBuilder** — in-engine level geometry

---

## 🙏 Credits & third-party assets

This project uses third-party assets from the Unity ecosystem. Please make sure each is credited per
its license. Assets detected in this build include:

- **SlimUI – Modern Menu** (UI / main menu & settings)
- **TextMesh Pro** (text rendering)
- A third-party **ghost** character asset (model/animations)
- Environment asset packs (asylum / alchemist-house themed)


## 📝 License

Your original code and content can be released under a license of your choice (e.g. MIT). **Note:**
third-party assets retain their own licenses — do not relicense them; credit and use them according
to their terms.
