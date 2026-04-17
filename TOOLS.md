# TOOLS.md
- GitHub CLI: gh (authenticated as ollieb89)
- Node.js: ~/.nvm/versions/node/v22.21.1/bin
- Projects dir: ~/Development/Projects/

## Supermemory (Long-Term Memory)

Supermemory provides persistent long-term memory across all sessions.

- **Auto-recall:** Relevant memories are injected before every AI turn automatically
- **Auto-capture:** Conversations are stored after every turn automatically
- **Container:** `openclaw_ml_server` (shared across all agents)

### Tools (available to use directly)
- `supermemory_store` — Save information to memory
- `supermemory_search` — Search memories by query
- `supermemory_forget` — Delete a memory by query or ID
- `supermemory_profile` — View user profile (persistent facts + recent context)

### Slash Commands
- `/remember <text>` — Manually save something to memory
- `/recall <query>` — Search memories with similarity scores

