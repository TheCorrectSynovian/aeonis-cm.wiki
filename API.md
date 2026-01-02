# 📡 API & Networking

### 🌐 Internal Networking Tracks
- `isPlayerTransformed(uuid)`
- `getControlledEntityId(uuid)`
- `canMobFly(entity)`
- `broadcastControllingPlayers(server)`

### 📦 Entity Renderer Registry Includes
- Copper Stalker
- Player Body
- Herobrine (uses humanoid model + white-eye Steve skin)

### ⚡ Attribute Syncing
- Player `MAX_HEALTH` dynamically set to mob max health
- Health capped and restored on release
- Inventory backed up and returned safely

### TL;DR
Server remembers who you're possessing so the client doesn't start a civil war.
