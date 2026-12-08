# Discord Integration & Selective Sync API

The **Discord Selective Sync API** (`discordapi`) is a self-hosted microservice and frontend portal engineered to integrate Discord with Matrix Synapse, providing live Discord server inspection, ID extraction, and selective space/room bridging into Element.

---

## 1. System Architecture & Bridging Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as User / Browser (server-select.html)
    participant Service as Auto Setup Service (Python FastAPI :8089)
    participant Discord as Discord API (https://discord.com/api/v9)
    participant Matrix as Matrix Synapse & Mautrix Bridge (:8008)

    Client->>Service: POST /api/discord/fetch-account-guilds (User Token)
    Service->>Discord: GET /users/@me & /users/@me/guilds
    Discord-->>Service: Guild Catalog Array (IDs, Names, Icons, Permissions)
    Service-->>Client: Filterable Guild Grid UI

    Note over Client: User selects specific guilds to bridge into Element

    Client->>Service: POST /api/bridge-guilds { selected_guild_ids: [...] }
    Service->>Matrix: Double-Puppeting Auth & Space Creation
    Service->>Matrix: Instantiate Mautrix-Discord Portals for Selected Guilds
    Matrix-->>Client: Bridging Complete: Target Discord Channels Appear in Matrix Spaces
```

---

## 2. API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/status` | Microservice healthcheck and Matrix homeserver connectivity |
| `GET` | `/api/discord/guilds` | Returns cached and previously discovered guilds from local database |
| `POST` | `/api/discord/fetch-account-guilds` | Queries live Discord API using client token and returns user profile + servers |
| `POST` | `/api/bridge-guilds` | Bridges selected Discord server IDs to the user's Matrix account |
| `POST` | `/api/auto-setup` | Executes automated login, double-puppeting token link, and Space orchestration |

---

## 3. Reverse Proxy Configuration (`Caddyfile`)

```caddy
api.discord.protutech.vip {
    reverse_proxy /api/* localhost:8089
    root * /var/www/discordapi
    file_server
}
```
