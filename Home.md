Perfect, I can see the structure of your repo now. Based on the files and your description, here’s a **fully fleshed-out wiki entry draft** for Ordinary Defense 2:

---

# Welcome to the Ordinary-Defense-2 Wiki

**Ordinary Defense 2** is a 3D FPS tower defense game created by **Damion**, with assistance from AI for boilerplate coding. This project is a **fork and evolution of Ordinary Defense 1**, which featured a 2.5D isometric perspective. In OD2, the game transitions to a **full 3D first-person perspective**, focusing on **building, scavenging, and strategic defense** rather than conventional shooting.

---

## Game Overview

* **Perspective:** First-Person (FPS, not a shooter)
* **Core Gameplay:** Build towers, scavenge resources, manage defenses against waves of enemies.
* **Visual Style:** Minimalist, shader-driven, black-and-white inspired aesthetic.
* **Easter Eggs:** Hidden interactive elements and surprises throughout the world.
* **Development Status:** Active development; this is the second installment in the series, with a third in progress. Potential Steam release in the future.

---

## Features

### Towers & Defenses

* Build and upgrade a variety of towers.
* Towers interact with the environment and enemies in dynamic ways.
* Some towers are influenced by shaders for visual feedback and effects.

### Enemies

* Multiple enemy types implemented in `enemy.js`.
* Some enemies have AI that adapts to player strategies.
* Unique boss encounters (e.g., `tentacle_orb.js`, `ufo.js`) add variety.

### Player Abilities

* First-person exploration and tower management via `player.js`.
* Resource collection, scavenging, and strategic placement are key.
* Player can influence battlefield in real-time.

### Environment & World

* Dynamic weather systems (`weather.js`, `weather2.js`) affect gameplay.
* Interactive world objects, plants, and other life forms (`plantlife.js`) enhance immersion.
* Skybox and lighting effects (`skybox.js`) contribute to the game’s unique visual aesthetic.

### Interface

* HUD and menu systems implemented with `hud.css` and `mainmenu.js`.
* Objectives tracked in `objectives.js`.

---

## Technical Details

* **Languages & Tools:** JavaScript, HTML, CSS, Babylon.js (WebGL engine).
* **Structure Highlights:**

  * `game.js` – Core game loop and mechanics.
  * `colony.js` – Manages player-built structures and defenses.
  * `enemy.js` – Enemy AI and spawning logic.
  * `player.js` – Player movement, actions, and interactions.
  * `skybox.js` – Visual sky environment.
  * `tentacle_orb.js` & `ufo.js` – Special enemy entities.
  * `weather.js` / `weather2.js` – Environmental effects.

---

## Easter Eggs & Secrets

* Shader-driven elements hide surprises in plain sight.
* Some objects react to player presence or actions.
* Exploration rewards players with unique interactions.

---

## Development Notes

* Built with help from AI for boilerplate code, but all core mechanics, gameplay design, and world-building were implemented by **Damion**.
* Focused on building a **3D, immersive experience** while maintaining minimalist visual clarity.
* Future plans include **OD3**, potential Steam deployment, and additional experimental gameplay systems.


## Community & Contribution

* Feedback and suggestions are welcome via GitHub Issues or Discussions.
* Forking and personal projects based on OD2 are encouraged, provided credit is given.
* Keep an eye on updates for **new towers, enemies, and interactive world features**.
