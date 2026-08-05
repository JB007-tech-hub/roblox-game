# Roblox PvP Game — roblox-game

This repository will hold a Roblox PvP game with:

- Core PvP gameplay (arena, health, respawn, weapons)
- Robux item shop (Game Passes or Developer Products integration)
- In-game currency (earn in matches) and an in-game shop
- Basic anti-cheat considerations, security rules, and server-authoritative economy

What's in this initial commit
- Project plan and feature list
- Folder layout for Roblox studio (Server scripts, Client scripts, Modules)
- Next steps and development tasks

Folder layout (suggested)
- src/
  - ServerScriptService/
    - CurrencyManager.lua  -- server-side currency handling and persistence
    - ShopManager.lua      -- handle purchases (Robux + in-game currency)
    - MatchManager.lua     -- manage lobbies, matches, respawning
  - ReplicatedStorage/
    - RemoteEvents.lua     -- RemoteEvent/RemoteFunction names and helper module
    - Items/               -- item definitions and metadata
  - StarterPlayerScripts/
    - ClientShop.lua       -- client UI + requests for shop actions
  - Modules/
    - Inventory.lua        -- player inventory API

High-level design notes
- Robux shop: implement via Developer Products (ServerPurchase, ProcessReceipt) or Game Passes; Server will validate purchases and grant items or in-game currency.
- In-game currency: server-side integer per player; increment on match results and allow spending via ShopManager with RemoteEvents validated on the server.
- Persistence: use DataStoreService (DataStore2 or built-in DataStore) with rate-limit handling and backups.
- Security: keep all authoritative logic on server; validate client requests and use RemoteFunctions/RemoteEvents carefully.

Next steps I will take once you confirm:
1. Create feature branch `feature/pvp-init`.
2. Add starter server and client scripts (CurrencyManager, ShopManager, RemoteEvents, simple weapon/respawn flow).
3. Provide a Roblox Studio testing checklist and instructions to configure Developer Product IDs and Game Passes.

If you'd like any changes to the plan (different shop model, non-Robux monetization, or specific PvP modes), tell me now and I'll adjust before scaffolding code.
