## The Maze Runner Game

### Overview
The Maze Runner is an exploration game where the player is set in first-person perspective mode and navigates the 3D maze while encountering monsters, 2D mini-games and the chance to collect power-ups. The player’s choices determine if they can progress through the levels and ultimately escape the maze

This project is created by a team of 4 Drexel University students for Computing and Informatics Design I, II courses.

### Features
- #### 3D First-Person Gameplay 
  - Smooth movement, sprinting, collision, and immersive camera
- #### Player Model
  - Human body with visible arm movement when running 
- #### Multiple Levels
  - Five levels with distinct visual themes and sound effects
- #### 2D Mini-Games Integrated
  - Pathways can trigger any of the three mini-game events. Winning progresses player to next level, losing respawns player to current level
    - Memory Card: Flip and match 10 pairs of matching cards to progress
    - Flappy Bird: Navigate through obstacles and reach a score of 5
    - Tic-Tac-Toe: Play against a computer opponent and win 5 matches 
- #### Revive Power-Up
  - Power-up randomly spawns in the first level. Player can collect and use to skip mini-games
- #### The Griever Monster
  - Pathways can trigger the 3D monster which runs to the player and kills them, respawning player to current level
- #### Full Audio Integration
  - Background music and sound effects based on player input and event triggers 

### My Contributions

**The Maze Runner (3D Survival Game)**
-Served as the Lead Gameplay Programmer, architecting the core 3D mechanics and player-world interactions in Godot using GDScript.
-Engineered the 3D player controller, implementing smooth first-person movement, look mechanics and camera positioning.
-Developed the spatial navigation and collision systems, utilizing kinematic bodies, raycasting, and fine-tuning collision layers/masks to -ensure flawless player movement through the 3D maze environment.
-Programmed the core gameplay loop and state management, including level transition triggers, win/loss conditions, and player spawning logic across multiple script files.
-Managed the team's version control workflow, leading repository management (Git/GitHub) to seamlessly integrate assets, scripts, and collaborative features from multiple team members.

**Flappy Bird Arcade Minigame**

-Developed and scripted a complete 2D Flappy Bird clone within the engine as a standalone arcade feature.
-Programmed precise 2D physics and collision logic for the player character and moving obstacles.
-Implemented custom UI and progression systems, including a real-time scoring system, a defined 5-point win condition, and smooth automated scene transitions upon completion.

### Instructions on how to run the game
1. Install Godot Game Engine (latest version is Godot 4) 
2. Clone or download this repository
3. Launch Godot and click import
4. Navigate to the Maze-Runner-Game project folder and import the file “project.godot”
5. Press F5 or click the Play button in the top-right corner 
