# Hytale Adventure Module Overview

## Architecture

**Location:** `com/hypixel/hytale/builtin/adventure/` — 228 Java files, 15 plugin sub-modules

All plugins extend `PluginBase` → `JavaPlugin` and follow the lifecycle: `setup()` → `start()` → ENABLED → `shutdown()`. The server uses an Entity-Component-System (ECS) pattern with Components, Systems, and Resources. Each plugin provides a static `get()` singleton accessor for cross-plugin calls.

---

## Module Dependency Tiers

### Tier 1 — Foundation (no cross-adventure dependencies)

| Module | Plugin Class | Files | Purpose |
|--------|-------------|-------|---------|
| `objectives/` | `ObjectivePlugin` | 87 | Core quest framework — task types, completions, markers, history tracking |
| `reputation/` | `ReputationPlugin` | 12 | Player reputation system with ranks and groups, per-player or per-world storage |
| `shop/` | `ShopPlugin` | 16 | Trading system with standard and barter shop support |
| `farming/` | `FarmingPlugin` | 24 | Crop growth stages, soil tilling, watering, fertilizing, animal coops |
| `memories/` | `MemoriesPlugin` | 22 | Player collectible/memory system, temple respawn mechanic |
| `teleporter/` | `TeleporterPlugin` | 10 | Warp point blocks and fast travel between locations |
| `stash/` | `StashPlugin` | 2 | Player container/banking storage population |
| `camera/` | `CameraPlugin` | 13 | Camera shake effects, view bobbing |
| `worldlocationcondition/` | `WorldLocationConditionPlugin` | 2 | Location-based trigger conditions (e.g., neighbour block tags) |

### Tier 2 — NPC Bridge (depend on Tier 1 + NPCPlugin)

| Module | Plugin Class | Files | Purpose |
|--------|-------------|-------|---------|
| `npcobjectives/` | `NPCObjectivesPlugin` | 22 | Kill tasks, bounties, NPC behavior tree nodes (`StartObjective`, `CompleteTask`, `HasTask`) |
| `npcreputation/` | `NPCReputationPlugin` | 3 | NPC attitude system driven by player reputation |
| `npcshop/` | `NPCShopPlugin` | 7 | NPC-initiated shop/barter interactions (`OpenShop`, `OpenBarterShop`) |

### Tier 3 — Cross-Domain Bridge (depend on 2+ Tier 1 modules)

| Module | Plugin Class | Files | Purpose |
|--------|-------------|-------|---------|
| `objectivereputation/` | `ObjectiveReputationPlugin` | 4 | Reputation as a quest completion reward |
| `objectiveshop/` | `ObjectiveShopPlugin` | 3 | Quest-gated shop elements, start objectives from shops |
| `shopreputation/` | `ShopReputationPlugin` | 1 | Asset load ordering so shops can reference reputation data |

---

## Gameplay Loop

1. **Player enters world** → `ObjectivePlayerSetupSystem` loads quest history, auto-starts per-world starter objectives on first spawn. `MemoriesPlugin` initializes. Camera effects begin ticking.
2. **Exploration** → `worldlocationcondition/` provides location-based triggers. `memories/` gathers NPC memories via proximity. `teleporter/` enables fast travel. `stash/` populates containers with loot on first chunk load.
3. **Quest engagement** → NPC behavior tree fires `StartObjective` → `ObjectivePlugin.startObjective()`. Tasks include gathering, crafting, killing, reaching locations, opening treasure chests, and interacting with NPCs.
4. **Reputation effects** → Quest completion fires `ReputationCompletion` → changes reputation values → `npcreputation/` updates NPC attitudes via `ReputationAttitudeSystem` writing to NPC blackboard.
5. **Commerce** → Base shops (`shop/`) + NPC shops (`npcshop/`) + reputation-gated availability (`shopreputation/`) + quest prerequisites (`objectiveshop/`).
6. **Farming** → Independent subsystem: till soil → plant → water → fertilize → growth stages tick → harvest. Animal coops for livestock.
7. **Persistence** → Objectives auto-save every 5 minutes + on shutdown. Memories save to `memories.json`. Barter shop state persists. Warps delegated to `TeleportPlugin`.

---

## Objective System Deep Dive

### Quest Structure (3 levels of nesting)

```
ObjectiveLine          — A chain of objectives played sequentially
  ├── Objective[0]     — Contains ordered TaskSets (phases) + completion handlers
  │     ├── TaskSet[0] — Multiple tasks, ALL must complete (AND logic)
  │     ├── TaskSet[1] — Next phase, unlocked after TaskSet[0] completes
  │     └── ...
  ├── Objective[1]     — Next objective in the line
  └── ...
  nextObjectiveLineIds[] — Branching: multiple possible follow-up lines
```

- **ObjectiveLine** chains objectives sequentially. After completion, `nextObjectiveLineIds[]` enables branching to multiple possible follow-up lines.
- **Objective** contains ordered **TaskSets** (phases). Each phase must complete before the next unlocks.
- **TaskSet** contains multiple tasks with **AND logic** — all must complete.
- No depth limit on chains. Quests are replayable (`timesCompleted` increments).

### 9 Built-in Task Types

| Type | Codec Name | Tracking | Key Parameters |
|------|-----------|----------|----------------|
| Gather | `"Gather"` | Count items in inventory | `BlockTagOrItemId` (tag or specific ID), `Count` |
| Craft | `"Craft"` | Count `PlayerCraftEvent`s | `ItemId`, `Count` |
| Use Block | `"UseBlock"` | Count `LivingEntityUseBlockEvent`s | `BlockTagOrItemId`, `Count` |
| Use Entity | `"UseEntity"` | Unique NPC UUIDs interacted with | `TaskId`, `Count`, `AnimationIdToPlay`, `Dialog` |
| Reach Location | `"ReachLocation"` | Binary (reached or not) | `TargetLocation` → ReachLocationMarkerAsset |
| Treasure Map | `"TreasureMap"` | Count chests opened | `Chests[]` with `MinRadius`, `MaxRadius`, `DropList`, `ChestBlockTypeKey` |
| Kill NPC | `"KillNPC"` | Count kills matching NPC group | `NpcGroupId`, `Count` (via `npcobjectives/`) |
| Kill Spawn Marker | `"KillSpawnMarker"` | Count kills + trigger spawn markers | `NpcGroupId`, `Count`, `SpawnMarkerIds[]`, `Radius` |
| Bounty | `"Bounty"` | Binary (spawned target killed) | `NpcId`, `WorldLocationCondition` |

### Condition System (2 layers)

**Trigger Conditions** — gate when objectives can start at location markers:
- `HourRangeTriggerCondition` — time-of-day gating (`MinHour`/`MaxHour`, supports wrap-around)
- `WeatherTriggerCondition` — weather-based gating (`WeatherIds` array)

**Task Conditions** — gate individual task progress:
- `SoloInventoryCondition` — require item in inventory or held in hand
  - `BlockTagOrItemId`, `Quantity`, `ConsumeOnCompletion`, `HoldInHand`

### Completion Handlers (reward pipeline)

Multiple handlers execute in sequence on objective completion:

| Type | Codec Name | Effect |
|------|-----------|--------|
| Give Items | `"GiveItems"` | Award random items from `DropList` (ItemDropList asset), per-player |
| Clear Items | `"ClearObjectiveItems"` | Remove quest-starter items from inventory |
| Reputation | `"Reputation"` | Award reputation points (via `objectivereputation/` bridge) |

### UseEntity Animation & Dialog

**Animation**: `AnimationIdToPlay` (optional String) on `UseEntityObjectiveTaskAsset`. When the NPC behavior tree calls `NPCObjectivesPlugin.updateTaskCompletion()`, the animation ID is returned to the caller, which plays it on the NPC entity. The animation pipeline is handled by the NPC system, not the objectives plugin.

**Dialog**: `DialogOptions` with `EntityNameKey` + `DialogKey` (localization keys). Triggered in `UseEntityObjectiveTask.increaseTaskCompletion()` when the task completes (all unique NPCs visited):
1. Sends chat message: `"{NPC Name}: {Dialog Text}"` via `Message.translation()`
2. Opens `DialogPage` custom UI (`Pages/DialogPage.ui`) with `#EntityName.Text` and `#Dialog.Text` bound to translated strings
3. UI has a `#CloseButton`; lifetime is `CanDismissOrCloseThroughInteraction`

Key files: `UseEntityObjectiveTaskAsset.java` (config + `DialogOptions` inner class), `UseEntityObjectiveTask.java:79-90` (trigger), `DialogPage.java` (UI rendering), `NPCObjectivesPlugin.java:146` (animation return).

### Multi-Player Support

- Objectives track `playerUUIDs` (all enrolled) and `activePlayerUUIDs` (currently online)
- Progress is shared across all participants
- Per-player history via `ObjectiveHistoryComponent`: `timesCompleted`, `lastCompletionTimestamp`, per-player reward records
- `ObjectivePlayerSetupSystem` restores active objectives when player joins, auto-starts starter quests on first spawn

### Location & Marker System

**Area detection types:**
- `ObjectiveLocationAreaBox` — rectangular entry/exit zones
- `ObjectiveLocationAreaRadius` — circular radius-based zones
- `ObjectiveLocationMarker` — entity component with area, trigger conditions, environment filtering

**World Location Providers** (dynamic placement for treasure chests, bounty NPCs):
- `LookBlocksBelowProvider` — scan downward for valid block types
- `LocationRadiusProvider` — fixed radius from center point
- `CheckTagWorldHeightRadiusProvider` — height-based radius with block tag validation

### Transaction System

Tasks create `TransactionRecord` objects for reversible world changes:
- `SpawnEntityTransactionRecord` — entity spawning (reverts on failure)
- `SpawnTreasureChestTransactionRecord` — chest block placement
- `RegistrationTransactionRecord` — event registrations
- `KillTaskTransaction` — kill tracking registrations

All-or-nothing: if any transaction fails during setup, all prior ones revert.

### Admin Commands

- `/objective start <id>` — admin-start a quest
- `/objective complete` — admin-complete current quest
- `/objective panel` — show quest UI
- `/objective history` — view completion history
- `/objective locationmarker` — manage location markers
- `/objective reachlocation` — manage reach markers

---

## Localization & Dialog System

Dialog text is defined in `.lang` files stored in `Server/Languages/{language}/` within asset packs:

```properties
npc.herbalist.name=Herbalist
quest.gather_herbs.dialog_thanks=Thank you for gathering those herbs!
questline.herbalism.title=The Herbalist's Request
```

**Resolution chain:**
1. `.lang` files parsed by `LangFileParser` → loaded by `I18nModule` into `Map<String, String>`
2. Translations sent to clients via `UpdateTranslations` packets
3. NPC role configs define `NameTranslationKey` (e.g., `"npc.herbalist.name"`) via `BuilderRole.java` → applied as `DisplayNameComponent` by `RoleBuilderSystem`
4. Dialog keys in `UseEntityObjectiveTaskAsset.DialogOptions` reference the same translation system
5. At runtime, `Message.translation(key)` wraps the key; client resolves against its translation map

NPCs do not define their own dialog — dialog is configured on the **objective task asset**, pointing into shared `.lang` files.

---

## Worked Example: Quest Line with NPC, Animation, Dialog

### 1. ObjectiveLineAsset — quest chain definition

```json
{
  "id": "questline_herbalism",
  "Category": "main_quest",
  "ObjectiveIds": ["objective_gather_herbs", "objective_deliver_herbs"],
  "NextObjectiveLineIds": ["questline_alchemy"],
  "TitleId": "questline.herbalism.title",
  "DescriptionId": "questline.herbalism.desc"
}
```

### 2. ObjectiveAsset (phase 1) — gather herbs with inventory condition

```json
{
  "id": "objective_gather_herbs",
  "Category": "main_quest",
  "TaskSets": [
    {
      "Tasks": [
        {
          "Type": "Gather",
          "Count": 5,
          "BlockTagOrItemId": { "ItemId": "herb_moonflower" },
          "TaskConditions": [
            {
              "Type": "SoloInventory",
              "BlockTagOrItemId": { "ItemId": "herb_gathering_bag" },
              "Quantity": 1,
              "HoldInHand": false,
              "ConsumeOnCompletion": false
            }
          ],
          "MapMarkerPositions": [[100, 64, 200]]
        }
      ]
    }
  ],
  "Completions": []
}
```

### 3. ObjectiveAsset (phase 2) — return to NPC with animation + dialog

```json
{
  "id": "objective_deliver_herbs",
  "Category": "main_quest",
  "TaskSets": [
    {
      "Tasks": [
        {
          "Type": "UseEntity",
          "TaskId": "herbalist_delivery",
          "Count": 1,
          "AnimationIdToPlay": "herbalist_receive_herbs",
          "Dialog": {
            "EntityNameKey": "npc.herbalist.name",
            "DialogKey": "npc.herbalist.thanks_dialog"
          }
        }
      ]
    }
  ],
  "Completions": [
    { "Type": "GiveItems", "DropList": "herbalist_reward_items" },
    { "Type": "ClearObjectiveItems" }
  ]
}
```

### 4. NPC Behavior Tree — herbalist NPC actions

Start the quest when player interacts:
```json
{ "Type": "StartObjective", "Objective": "objective_gather_herbs" }
```

Complete the UseEntity task (returns animation ID to play on NPC):
```json
{ "Type": "CompleteTask", "PlayAnimation": true }
```

Sensor to check if player has an active task:
```json
{ "Type": "HasTask" }
```

### 5. Translation definitions — `.lang` file

```properties
npc.herbalist.name=Herbalist
npc.herbalist.thanks_dialog=Thank you for gathering those herbs! These moonflowers are exactly what I needed.
questline.herbalism.title=The Herbalist's Request
questline.herbalism.desc=Help the herbalist gather rare herbs
objective_gather_herbs.title=Gather Moonflowers
objective_gather_herbs.desc=Collect 5 moonflowers for the herbalist
objective_deliver_herbs.title=Deliver the Herbs
objective_deliver_herbs.desc=Return the moonflowers to the herbalist
```

### Flow

Player talks to NPC → `StartObjective` fires → **Phase 1**: gather 5 moonflowers (requires gathering bag in inventory) → **Phase 2**: return to NPC → `CompleteTask` triggers → animation `herbalist_receive_herbs` plays on NPC → dialog page opens showing "Herbalist: Thank you for gathering those herbs!..." → `GiveItems` awards loot from drop list → `ClearObjectiveItems` removes quest items → quest line advances to `questline_alchemy`.

---

## NPC Support Infrastructure

Located at `com/hypixel/hytale/server/npc/role/support/`:

| Class | Purpose |
|-------|---------|
| `WorldSupport` | NPC world interaction — attitude caching/overrides, block sensor targets, environment/weather state, block placement, group membership |
| `EntitySupport` | NPC entity management — display name randomization, body/head motion queuing, sensor scope creation, target player task tracking |
| `CombatSupport` | Combat mechanics — attack chain tracking, friendly damage control, damage group disabling, attack override sequences |
| `StateSupport` | State machine management — state mapping, substate tracking, local state machines, interactable/interacted player tracking, busy state |
| `DebugSupport` | Debug visualization and logging |
| `MarkedEntitySupport` | Entity marking system for targeting |
| `BuilderSupport` | Central support for NPC role building — slot mapping (flags, beacons, targets, positions, timers, search rays), instruction management, event slot mapping, state machine building |

NPC messaging support at `com/hypixel/hytale/server/npc/components/messaging/`:
- `EventSupport` — event notification with range-based message posting (2.0s default lifespan)
- `MessageSupport` — base message slot management
- Specialized: `PlayerEntityEventSupport`, `NPCEntityEventSupport`, `EntityEventSupport`, `PlayerBlockEventSupport`, `NPCBlockEventSupport`, `BeaconSupport`

---

## Key Extension Patterns

1. **Task Registration**: `ObjectivePlugin.registerTask(name, assetClass, assetCodec, taskClass, taskCodec, constructor)` — used by `npcobjectives/` to add Kill, KillSpawnMarker, KillSpawnBeacon, Bounty, KillNPC tasks
2. **Completion Registration**: `ObjectivePlugin.registerCompletion(name, assetClass, assetCodec, constructor)` — used by `objectivereputation/` to add Reputation completion type
3. **NPC Behavior Tree**: `NPCPlugin.get().registerCoreComponentType(name, constructor)` — used by `npcobjectives/` (CompleteTask, StartObjective, HasTask) and `npcshop/` (OpenShop, OpenBarterShop)
4. **Asset Load Ordering**: `AssetRegistry.getAssetStore(X.class).injectLoadsAfter(Y.class)` — bridge plugins ensure cross-module asset references resolve correctly
5. **Codec Registry Extension**: Polymorphic types like `Interaction.CODEC`, `ChoiceRequirement.CODEC`, `GameplayConfig.PLUGIN_CODEC` extended by multiple plugins registering named subtypes
6. **Singleton Access**: `static instance` + `get()` accessor on every plugin for cross-plugin method calls

---

## Key File Reference

| File | Purpose |
|------|---------|
| `objectives/ObjectivePlugin.java` | Central hub — task/completion registration APIs, asset stores, systems, events |
| `objectives/Objective.java` | Quest instance lifecycle — setup, task progression, completion |
| `objectives/ObjectiveDataStore.java` | Runtime quest storage, persistence, task ref tracking |
| `objectives/config/ObjectiveAsset.java` | Quest definition asset (TaskSets, Completions, title/description) |
| `objectives/config/ObjectiveLineAsset.java` | Quest chain definition (sequential objectives, branching) |
| `objectives/config/task/ObjectiveTaskAsset.java` | Base task asset (polymorphic via codec) |
| `objectives/task/ObjectiveTask.java` | Base runtime task (abstract: checkCompletion, setup0, toPacket) |
| `reputation/ReputationPlugin.java` | Reputation management — ranks, groups, per-player/per-world storage |
| `shop/ShopPlugin.java` | Shop/barter system — asset stores, codec extensions, state persistence |
| `farming/FarmingPlugin.java` | Farming system — growth modifiers, interactions, chunk/entity systems |
| `npcobjectives/NPCObjectivesPlugin.java` | NPC quest bridge — kill tasks, behavior tree nodes, asset load injection |
| `server/npc/role/support/*.java` | NPC behavioral support classes |
| `server/core/plugin/PluginBase.java` | Plugin lifecycle framework and all registry accessors |
| `server/core/Constants.java` | Core plugin registration list (35 core modules) |
