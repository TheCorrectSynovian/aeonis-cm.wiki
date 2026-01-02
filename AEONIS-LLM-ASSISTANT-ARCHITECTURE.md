| Category | Component / Command | Details / Function |
| :--- | :--- | :--- |
| **COMMANDS** (Brigadier) | `/ai llm spawn` | Opens config GUI |
| | `/ai llm despawn` | Removes Aeonis fake player |
| | `/ai llm follow <p>` | Sets follow task |
| | `/ai llm walkTo <pos>` | Sets navigation task |
| | `/ai llm build <pres>` | Sets building task |
| | `/ai llm stop` | Cancels current task |
| **NETWORKING** (Fabric API) | **Client → Server** | `LlmConfigSubmitPayload` (provider, model, key) |
| | | `LlmTestConnectionPayload` (test request) |
| | | `LlmSpawnBotPayload` (spawn request) |
| | | `LlmTaskPayload` (task commands) |
| | **Server → Client** | `LlmConfigResponsePayload` (test result, status) |
| | | `LlmOpenGuiPayload` (open config screen) |
| | | `LlmStatusUpdatePayload` (bot status updates) |
| **GUI** (Client Screen) | `AeonisLlmConfigScreen` | Provider selection (OpenAI / Gemini / OpenRouter) |
| | | Model dropdown + custom text field |
| | | API key masked input |
| | | Temperature / Max tokens sliders |
| | | Buttons: `[Save]` `[Spawn]` `[Test]` `[Cancel]` |
| **STORAGE** (Server-Side) | `LlmConfigStorage` | Path: `<world>/aeonis/llm_config.json` |
| | | Encrypted/Hashed API keys (never logged raw) |
| | | Permission checks (OP level 2+) |
| **FAKE PLAYER** | `AeonisAssistant` | Extends `ServerPlayer` or `FakePlayer` |
| | | GameProfile: "Aeonis" |
| | | Spawned in player's world; ticked every server tick |
| | | Controlled by `AeonisBrain` |
| **AI BRAIN** (State Machine) | `AeonisBrain` | **States:** IDLE, FOLLOWING, NAVIGATING, BUILDING, CHATTING |
| | **Actions** | `Maps(pos)` (pathfinding) |
| | | `lookAt(entity/pos)` |
| | | `placeBlock(pos, block)` (rate limited) |
| | | `chat(message)` (sends as Aeonis) |
| | **Safety Limiter** | Max blocks/minute, max edit radius, grief protection |
| **LLM PROVIDERS** (Async HTTP) | `LlmProvider` Interface | Uses `java.net.http.HttpClient` with `CompletableFuture` |
| | `OpenAiProvider` | Endpoint: `api.openai.com` |
| | `GeminiProvider` | Endpoint: `generativelanguage.googleapis.com` |
| | `OpenRouterProvider` | Endpoint: `openrouter.ai` |