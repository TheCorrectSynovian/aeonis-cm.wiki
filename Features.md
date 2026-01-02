# 🧩 Features & Mechanics

### 👤 Mob Possession System
- Activated via **Soul item interaction**
- Supports **LivingEntity mobs only**
- Creates a **BodyEntity** to store player position and state
- Player becomes:
  - `isInvisible = true`
  - `noPhysics = true` (collision disabled)
  - `mayFly = true` if mob can fly
- Mob becomes:
  - Teleported to player position
  - Rotations synced
  - Equipment mirrored from player
  - Health redirected to player

### 🏛️ Shrine System
- Breaking special shrine blocks can trigger Herobrine interaction cycles
- Detection runs in `PlayerBlockBreakEvents.BEFORE`

### 🎬 AI Override Modes
- **Actor Mode** → replaces mob goals
- **Chaotic Mode** → gives mobs silly infinite tasks
- **Thunder Dome** → spawns wave-based mob fights
- **Vex Pets** → AI gets hijacked for companionship

### TL;DR
You become ghost. Mob becomes you. AI loses sanity. End of mechanics.
