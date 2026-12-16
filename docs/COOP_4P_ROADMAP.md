# Outlast Co-op 4P — Development Roadmap

This branch is a separate work area for the proposed four-player Outlast co-op mod.
The upstream OpenOL `main` branch is not modified.

## Audited starting point

- OpenOL already has a beta multiplayer client with an embedded or standalone relay.
- The client controller owns a `RemotePlayers` array and creates a dummy hero for each remote player in `AMultiplayerController::RegisterRemotePlayer`.
- Hero state replication currently sends transforms, movement/animation state, health, camcorder state, and related locomotion data. There is not yet a dedicated co-op inventory/item channel.
- The relay's pinned source revision is `69998e755e6143ef3fa67d8492db9b2459f9f1bb`.
- In that relay revision, `MAX_CLIENTS` is 128 (global relay capacity). `server_room_player_count` counts non-simulator players per room. No four-player room cap was found in the inspected join path.
- The relay's room-count helper already excludes the optional headless AI simulator, which is useful if a four-human-player limit is added later.
- `MultiplayerGame.uc` currently selects `MultiplayerController`, `OLHero`, and `MultiplayerHUD`. This must be checked before changing the pawn class; `MultiplayerHero.uc` exists but is not selected there.

## Constraints

- A licensed Outlast installation supplies game content, but it is not the full original Unreal Engine 3 / Outlast development source tree.
- The documented build requires the original source folders plus Visual Studio 2012 and DirectX SDK June 2010 on Windows, or the documented Wine/MSVC environment on Linux.
- No proprietary Outlast assets or game files will be copied into this repository.
- A 60 FPS target is a performance goal, not a result that can be promised without profiling on real machines.

## Planned implementation order

1. Confirm the current join/leave lifecycle and validate four simultaneous remote heroes.
2. Add an explicit four-human-player room limit, keeping the headless simulator separate from the human-player count.
3. Design a versioned item/inventory packet protocol with server-side validation and bounded packet sizes.
4. Add a three-slot inventory model and replicated pickup/use/drop events.
5. Add gameplay items one at a time (healing first, then bottle distraction/stun, then mines), using existing Outlast interactions where possible.
6. Add tests for packet parsing, room limits, reconnects, and item state consistency.
7. Build against the required original source tree and test with four licensed game clients.

## Current status

This is an audit and implementation plan only. No gameplay feature has been implemented or compiled yet. The next code change should be the four-player admission rule and its relay tests, followed by the client-side player lifecycle validation.
