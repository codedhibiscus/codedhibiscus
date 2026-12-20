<img width="2560" height="428" alt="Pink Playful GitHub Banner" src="https://github.com/user-attachments/assets/59ee644d-32d4-4c76-a1d1-5d5e0990f955" />

<h1 align="center">Hi there. Below are my ongoing/past projects, enjoy! 🌺</h1> 

## Campus Chaos (Personal Project)
<details>
  
  ***In progress...***

  A multiplayer college-themed party game inspired by Mario Party and Epic Minigames, featuring fast-paced competitive minigames, matchmaking, and player rankings.

  - **Tech Stack:** C#, Unity, Git
  - **Current Progress & Key Features:**
    - **Multiplayer & Networking**: Implemented player network synchronization and a multiplayer connection menu UI.
    - **Dining Hall Dash Minigame:** Built modular prefab architecture, dining hall layouts, and station grouping logic, alongside dynamic order ticket generation, a live ticket HUD, and multi-seat dirty tray mechanics.
    - **Planned Additions:** Campus scooter races, rhythm/music minigames, matchmaking, and ranking systems.
</details>

## The Legend of Zelda Recreation (Class Project)
<details>
A 2D action-adventure game recreation built in C# using object-oriented design patterns. Source code is kept private per university academic integrity policies, with a full gameplay walkthrough below.

- **Tech Stack:** C#, MonoGame, Git
- **My Contributions:**
  - **Game State Management:** Architected a state machine supporting 8 distinct game states (StartMenu, Gameplay, Pause, Inventory, Transitioning, GameOver, GameWon, and a secret combo state) and their transition logic.
  - **HUD System:** Built a modular HUD using the **Composite Pattern** (HUDManager coordinating IUIElement components like health, counters, and the dungeon minimap) with lambda expressions for low-latency data binding decoupled from inventory logic.
  - **Collision Handlers & Hitboxes:** Implemented dedicated object-pair collision handlers with entity state guard clauses for high cohesion and low coupling, along with dynamic, compound bounding boxes (ICollidable using IEnumerable<Rectangle>) to separate hitboxes such as Link's body and shield.
  - **Special Moves & Input Combos:** Engineered input sequence detection and custom ability mechanics, including:
    - **Konami Code:** Grants 99 bombs, rupees, and keys upon entering the classic cheat sequence.
    - **Kamehameha Beam:** Implemented a Dragon Ball Z-inspired energy beam attack with custom projectile and collision behavior.
    - **Fight Fighters Secret Combo:** Created a multi-input combo sequence referencing Gravity Falls ("Fight Fighters"), triggering a custom state transition modeled after Rumble McSkirmish's extended combo attack.

  https://github.com/user-attachments/assets/a6be77b9-d004-4e87-ab04-8598e1f11e4e
</details>

