# Spatial Ambient Effects: Soundscapes, Lightscapes & Cinematic Orchestration

> **Purpose**: Architecture overview of how the Hytale server handles spatial ambient effects, and a proposal for a **CinematicPlugin** to orchestrate gameplay/narrative storytelling sequences using the existing primitives.

---

## Table of Contents

1. [Spatial Foundation Layer](#1-spatial-foundation-layer)
2. [Zone & Environment Architecture](#2-zone--environment-architecture)
3. [Soundscape System (AmbienceFX)](#3-soundscape-system-ambiencefx)
4. [Lightscape System](#4-lightscape-system)
5. [Cinematic Primitives (What Exists Today)](#5-cinematic-primitives-what-exists-today)
6. [Gap Analysis: What's Missing](#6-gap-analysis-whats-missing)
7. [Proposal: CinematicPlugin](#7-proposal-cinematicplugin)
8. [Key File Reference](#8-key-file-reference)

---

## 1. Spatial Foundation Layer

Every ambient system in Hytale ultimately relies on a **KD-Tree spatial indexing** architecture that answers proximity queries each tick.

### Core Components

| Class | Path | Role |
|-------|------|------|
| `SpatialSystem<T>` | `component/spatial/SpatialSystem.java` | Abstract ECS ticking system; rebuilds spatial index each tick |
| `SpatialData<T>` | `component/spatial/SpatialData.java` | Position array with Morton-code sorting for cache locality |
| `SpatialStructure<T>` | `component/spatial/SpatialStructure.java` | Query interface: `closest()`, `collect()`, `collectCylinder()`, `collectBox()`, `ordered()` |
| `KDTree<T>` | `component/spatial/KDTree.java` | Production implementation with node pooling and recursive binary splits |

### Specialized Spatial Systems

Multiple systems extend `SpatialSystem` to track different entity types:

- **`PlayerSpatialSystem`** - All players with `TransformComponent`
- **`EntitySpatialSystem`** - All tangible (non-player) entities
- **`NPCSpatialSystem`** - NPC entities for AI proximity checks
- **`BeaconSpatialSystem`** / **`SpawnMarkerSpatialSystem`** - Spawn system markers
- **`ItemSpatialSystem`** - Items for merge proximity detection
- **`PathSpatialSystem`** - Path nodes for NPC navigation

### Objective Marker Areas

The adventure system adds spatial trigger zones for objectives:

- **`ObjectiveLocationAreaRadius`** - Spherical entry/exit zones using `VectorSphereUtil.isInside()`
- **`ObjectiveLocationAreaBox`** - AABB trigger zones with 90-degree rotation snapping

Both query the `PlayerSpatialSystem` to detect players entering/exiting areas.

---

## 2. Zone & Environment Architecture

### Hierarchical Model

```
Zone (world generation region)
  └── Biome (terrain type)
       └── EnvironmentContainer
            └── Environment (ambient context)
                 └── EnvironmentChunk (per-chunk, per-column, per-height tracking)
```

- **Zone** (`server/worldgen/zone/Zone.java`) - Top-level region with `ZoneDiscoveryConfig` defining display, sound event, icon, and fade durations
- **Biome** (`server/worldgen/biome/Biome.java`) - Contains an `EnvironmentContainer` plus tint, layer definitions, water properties
- **Environment** (`server/core/asset/type/environment/config/Environment.java`) - Defines water tint, fluid particles, weather forecasts (probabilistic, hour-based, 24h cycle), spawn density

### Zone Discovery Flow

1. `BiomeDataSystem` ticks on each player's position (1.0s delay)
2. Calls `ChunkGenerator.getZoneBiomeResultAt(seed, x, z)` to determine current zone/biome
3. `WorldMapTracker.updateCurrentZoneAndBiome()` compares with previous zone
4. On change, fires **`DiscoverZoneEvent.Display`** (cancellable `ICancellableEcsEvent`)
5. `ZoneDiscoveryInfo` carries: `zoneName`, `regionName`, `discoverySoundEventId`, `icon`, `duration`, `fadeInDuration`, `fadeOutDuration`

---

## 3. Soundscape System (AmbienceFX)

### Core Asset: `AmbienceFX`

**Path**: `server/core/asset/type/ambiencefx/config/AmbienceFX.java`

Each `AmbienceFX` definition bundles four audio layers:

| Layer | Class | Description |
|-------|-------|-------------|
| **Spatial Sounds** | `AmbienceFXSound[]` | 3D point-source sounds. Configurable frequency (1-10 Hz), radius (0-24 blocks), Play3D mode (Random / LocationName / LocationNameRandom), max bodies per emitter (8) |
| **Music** | `AmbienceFXMusic` | Background music with random track pool selection, volume in dB |
| **Ambient Bed** | `AmbienceFXAmbientBed` | Continuous stereo background track. Transition speed: Default / Slow / Medium / Fast |
| **Sound Effect** | `AmbienceFXSoundEffect` | Audio post-processing: `ReverbEffect` + `EqualizerEffect`. Optional instant application |

Plus system-level controls:
- **Priority** (int, 0+) - Higher = wins when multiple AmbienceFX compete
- **BlockedAmbienceFxIds** (string[]) - Explicitly blocks named lower-priority ambiences
- **AudioCategory** (string) - Routes ambient bed and music through hierarchical audio bus

### Condition System (`AmbienceFXConditions`)

**Path**: `server/core/asset/type/ambiencefx/config/AmbienceFXConditions.java`

AmbienceFX triggers are evaluated against a rich condition set:

| Category | Parameters | Defaults |
|----------|-----------|----------|
| **Environment** | `EnvironmentIds[]`, `EnvironmentTagPattern` | - |
| **Weather** | `WeatherIds[]`, `WeatherTagPattern` | - |
| **Fluid** | `FluidFXIds[]` | - |
| **Altitude** | `Range` (0-512 blocks) | 0-512 |
| **Geometry** | `Walls` (Rangeb 0-4), `Roof` (bool + `RoofMaterialTagPattern`), `Floor` (bool) | walls 0-4 |
| **Lighting** | `SunLightLevel` (0-15), `TorchLightLevel` (0-15), `GlobalLightLevel` (0-15) | all 0-15 |
| **Time** | `DayTime` (Rangef 0.0-24.0 hour cycle) | 0.0-24.0 |
| **Blocks** | `SurroundingBlockSoundSets[]` | - |
| **Never** | `boolean` - prevents conditional trigger (but can still be forced server-side) | false |

### Sound Event Architecture

**Path**: `server/core/asset/type/soundevent/config/SoundEvent.java`

Each `SoundEvent` supports:
- **Up to 8 layers** (`SoundEventLayer[]`), each with independent volume, pitch, delay, loop, probability
- **Spatial audio**: `startAttenuationDistance`, `maxDistance` (blocks), `spatialBlend` (0.0 = diffuse, 1.0 = full 3D point source)
- **Ducking**: `musicDuckingVolume` and `ambientDuckingVolume` (dB) to reduce other audio when playing
- **Per-layer randomization**: min/max volume (-100 to 10 dB), min/max pitch (-12 to 12 semitones)
- **Round-robin history** (0-32) to prevent repetition

### Audio Post-Processing

| Asset | Key Parameters |
|-------|---------------|
| **ReverbEffect** | DryGain, ModalDensity, Diffusion, DecayTime (0.1-20s), HF DecayRatio, ReflectionGain |
| **EqualizerEffect** | 4-band parametric EQ: Low (50-800Hz), Low-Mid (200-3kHz), High-Mid (1-8kHz), High (4-16kHz), each +/-18dB |

### Runtime: AmbiencePlugin

**Path**: `builtin/ambience/AmbiencePlugin.java`

Registers:
- `AmbienceTracker` component (per-player ambience state, forced music index)
- `AmbientEmitterComponent` (spatial sound emitter with `SoundEventId`)
- `AmbienceResource` (world-level forced music state)
- Systems for emitter lifecycle, forced music propagation, player initialization

**Commands**: `/ambience emitter add <SoundEventId>`, `/ambience setmusic <AmbienceFXId>`, `/ambience clear`

---

## 4. Lightscape System

### Dynamic Entity Lighting

**Path**: `server/core/modules/entity/dynamiclight/`

- `DynamicLight` component attached to light-emitting entities
- `ColorLight` protocol: `radius` (byte) + `red`, `green`, `blue` (bytes) - compact 4-byte representation
- `DynamicLightSystems` manages state changes and sends `DynamicLightUpdate` packets only when `isNetworkOutdated`

### Chunk-Level Lighting

**Path**: `server/core/universe/world/lighting/`

- `ChunkLightingManager` - Runs on dedicated thread, manages light calculations per chunk
- `FloodLightCalculation` - Flood-fill propagation algorithm for block-level light
- `ChunkLightData` / `ChunkLightDataBuilder` - Per-block-section light storage
- Light invalidation triggers recalculation on block changes

### Environmental Lighting & Atmosphere

| Packet | Key Parameters |
|--------|---------------|
| `UpdatePostFxSettings` | `globalIntensity`, `power`, `sunshaftScale`, `sunIntensity`, `sunshaftIntensity` |
| `UpdateSunSettings` | `heightPercentage`, `angleRadians` |
| `SetChunkTintmap` | Per-chunk compressed color tint data |
| `UpdateWeather` | `weatherIndex`, `transitionSeconds` |

**Weather** assets define: sunlight damping multipliers, sun/ambient/skybox colors, fog options, screen effects, particle systems, cloud settings.

**FogOptions**: `ignoreFogLimits`, `effectiveViewDistanceMultiplier`, `fogFarViewDistance`, `fogHeightCameraOffset`, `fogHeightCameraFixed`

### Light-Conditioned Ambience

The `AmbienceFXConditions` system creates a direct bridge between lighting and soundscapes. Example: a cave AmbienceFX can trigger when `sunLightLevel` is in range 0-3, automatically playing dripping water sounds and applying reverb when a player enters a dark area.

---

## 5. Cinematic Primitives (What Exists Today)

### Interaction Composition Engine

**Path**: `server/core/modules/interaction/interaction/config/`

The server has a **declarative interaction engine** with composable primitives:

| Interaction Type | Path (under `config/none/`) | Purpose |
|-----------------|----------------------------|---------|
| `SerialInteraction` | `SerialInteraction.java` | Execute child interactions sequentially |
| `ParallelInteraction` | `ParallelInteraction.java` | Fork multiple `RootInteraction`s concurrently |
| `RepeatInteraction` | `RepeatInteraction.java` | Loop with fork management (-1 = infinite) |
| `SelectInteraction` | `SelectInteraction.java` | Conditional branching via area hit detection |
| `CameraInteraction` | `CameraInteraction.java` | Camera control: ForcePerspective / Orbit / Transition |
| `ConditionInteraction` | `ConditionInteraction.java` | Branch on game state conditions |
| `ApplyEffectInteraction` | `ApplyEffectInteraction.java` | Apply visual/gameplay effects |
| `CommandInteraction` | `CommandInteraction.java` | Execute server commands |
| `SendMessageInteraction` | `SendMessageInteraction.java` | Display text/dialog |

### Camera System

- **`CameraInteraction`**: `CameraActionType` (ForcePerspective, Orbit, Transition) + `CameraPerspectiveType` (First, Third)
- **`InteractionCameraSettings`**: Keyframe arrays with `InteractionCamera` entries: `time` (seconds), `position` (Vector3f), `rotation` (yaw/pitch/roll)
- **`CameraShakeInteraction`** / **`CameraShakeEffect`**: Noise-based intensity with `EasingConfig` curves
- **`CameraPlugin`** (built-in): Only registers CameraShake assets, ViewBobbing assets, and the CameraEffectSystem (damage-triggered shakes)

### Execution Model

- `RootInteraction` = entry point containing ordered interaction ID array
- `InteractionContext` manages: `fork()` for concurrency, `jump()` for flow control, `getMetaStore()` for arbitrary state
- `InteractionChain` tracks execution across ticks, returning `InteractionState` (NotFinished / Finished / Failed)
- `SimpleInteraction` base provides `next` (success) and `failed` (failure) chaining

### Objective System

- `ObjectiveAsset` with `TaskSet[]` for multi-stage quest progression
- Task types: `ReachLocationTask`, `GatherObjectiveTask`, `UseEntityObjectiveTask`, `CraftObjectiveTask`, `TreasureMapObjectiveTask`
- `StartObjectiveInteraction` bridges the interaction engine to the objective system
- `DialogPage` for text-based narrative display

---

## 6. Gap Analysis: What's Missing

### No Cinematic Orchestration Plugin

The existing `CameraPlugin` **only** handles:
- Camera shake effects (triggered by damage events)
- View bobbing (movement-based)

There is **no built-in plugin** that:

1. **Composes interaction primitives into cinematic sequences** - SerialInteraction, ParallelInteraction, and CameraInteraction exist as raw building blocks, but there's no higher-level "cinematic" asset type or editor workflow
2. **Coordinates audio + visual + camera as a unified timeline** - Today, combining `/ambience setmusic` with camera transitions and particle effects requires manually wiring individual interactions by ID
3. **Provides spatial cinematic triggers** - ObjectiveLocationMarkerArea supports enter/exit detection, but there's no dedicated "cinematic trigger zone" that fires a composed sequence
4. **Manages cinematic state** - No component tracks "player is in a cinematic" to handle things like disabling input, HUD hiding, or preventing interruption
5. **Supports timeline-based keyframing** - InteractionCameraSettings has keyframes, but there's no unified timeline that synchronizes camera, audio, lighting, and effects at specific timestamps

### What Does Exist as Foundation

- Spatial trigger zones (`ObjectiveLocationMarkerArea` with radius/box variants)
- Camera keyframing (`InteractionCameraSettings` with position + rotation over time)
- Interaction sequencing (`Serial`, `Parallel`, `Repeat`, `Select`)
- Forced ambience (`/ambience setmusic`, `AmbienceResource`)
- Dynamic lighting (`DynamicLight` with `ColorLight`)
- Post-FX control (`UpdatePostFxSettings`, `UpdateSunSettings`)
- Particle spawning (`SpawnParticleSystem` packet)
- NPC action sequences (`MotionSequence`, `ActionSequence`, `StateTransitionController`)

---

## 7. Proposal: CinematicPlugin

### Overview

A new `CinematicPlugin` would sit in `builtin/adventure/cinematic/` and provide a unified layer for composing spatial ambient effects, camera work, and narrative elements into orchestrated cinematic sequences.

### Proposed Architecture

```
CinematicPlugin
  ├── Assets
  │   ├── CinematicAsset         - Top-level cinematic definition
  │   ├── CinematicTimeline      - Unified timeline with keyframed tracks
  │   ├── CinematicTriggerZone   - Spatial trigger (radius/box) that starts a cinematic
  │   └── CinematicTrack         - Individual track types (camera, audio, lighting, effects)
  │
  ├── Components
  │   ├── CinematicStateComponent  - Per-player: active cinematic, progress, input lock
  │   └── CinematicTriggerComponent - Per-entity: trigger zone definition
  │
  ├── Systems
  │   ├── CinematicTriggerSystem   - Spatial queries to detect player entry into trigger zones
  │   ├── CinematicPlaybackSystem  - Ticks active cinematics, advances timeline, dispatches effects
  │   └── CinematicCleanupSystem   - Restores player state when cinematic ends/is interrupted
  │
  └── Commands
      ├── /cinematic play <id> [player]
      ├── /cinematic stop [player]
      └── /cinematic list
```

### Timeline Track Types

| Track | Dispatches To | Parameters |
|-------|--------------|------------|
| **CameraTrack** | `CameraInteraction` | Keyframed position, rotation, perspective, easing |
| **AmbienceTrack** | `AmbienceResource` / `SoundUtil` | AmbienceFX ID, sound events, music crossfades |
| **LightingTrack** | `UpdatePostFxSettings`, `UpdateSunSettings` | Post-FX intensity, sun angle, fog, tint transitions |
| **ParticleTrack** | `SpawnParticleSystem` packet | Particle system ID, position, rotation, scale, color |
| **DialogTrack** | `SendMessageInteraction` | Dialog pages, text display timing |
| **EffectTrack** | `ApplyEffectInteraction` | Entity effects, screen effects |

### Key Design Decisions

1. **Reuse existing primitives** - The plugin should compose `InteractionContext.fork()`, `SoundUtil.playSoundEvent3d()`, and the existing packet types rather than reimplementing them
2. **Timeline-first** - Each cinematic is a timeline (measured in seconds) with parallel tracks, rather than a tree of nested interactions
3. **Spatial triggering** - Leverage `PlayerSpatialSystem.collect()` for trigger zone detection, similar to `ObjectiveLocationMarkerArea`
4. **Player state isolation** - `CinematicStateComponent` should handle input locking, HUD visibility, and guaranteed cleanup on disconnect
5. **Priority and interruption** - Cinematics should have priority levels and rules for whether they can be interrupted or queued

### Integration Points

- **AmbiencePlugin**: Use `AmbienceResource` forced music for cinematic music, restore previous state on completion
- **CameraPlugin**: Extend with cinematic-specific camera modes (dolly, crane, path-follow)
- **ObjectivePlugin**: `StartCinematicInteraction` to bridge objectives to cinematics
- **WeatherPlugin**: Coordinate weather transitions with cinematic timeline
- **NPC systems**: Synchronize NPC `MotionSequence` / `ActionSequence` with cinematic timeline

---

## 8. Key File Reference

| System | Path (relative to `com/hypixel/hytale/`) |
|--------|-------------------------------------------|
| Spatial core | `component/spatial/SpatialSystem.java`, `KDTree.java` |
| AmbienceFX asset | `server/core/asset/type/ambiencefx/config/AmbienceFX.java` |
| AmbienceFX conditions | `server/core/asset/type/ambiencefx/config/AmbienceFXConditions.java` |
| AmbienceFX sounds | `server/core/asset/type/ambiencefx/config/AmbienceFXSound.java` |
| Sound events | `server/core/asset/type/soundevent/config/SoundEvent.java` |
| Reverb effect | `server/core/asset/type/reverbeffect/config/ReverbEffect.java` |
| Equalizer effect | `server/core/asset/type/equalizereffect/config/EqualizerEffect.java` |
| Ambience plugin | `builtin/ambience/AmbiencePlugin.java` |
| Dynamic lighting | `server/core/modules/entity/dynamiclight/DynamicLight.java` |
| Chunk lighting | `server/core/universe/world/lighting/ChunkLightingManager.java` |
| Weather asset | `server/core/asset/type/weather/config/Weather.java` |
| Weather plugin | `builtin/weather/WeatherPlugin.java` |
| Camera plugin | `builtin/adventure/camera/CameraPlugin.java` |
| Camera interaction | `server/core/modules/interaction/interaction/config/none/CameraInteraction.java` |
| Camera settings | `server/core/modules/interaction/interaction/config/none/InteractionCameraSettings.java` |
| Serial interaction | `server/core/modules/interaction/interaction/config/none/SerialInteraction.java` |
| Parallel interaction | `server/core/modules/interaction/interaction/config/none/ParallelInteraction.java` |
| Repeat interaction | `server/core/modules/interaction/interaction/config/none/RepeatInteraction.java` |
| Interaction context | `server/core/entity/InteractionContext.java` |
| Objective asset | `builtin/adventure/objectives/config/ObjectiveAsset.java` |
| Objective marker area | `builtin/adventure/objectives/config/markerarea/ObjectiveLocationMarkerArea.java` |
| Zone discovery | `server/worldgen/zone/Zone.java` |
| Zone discovery config | `server/worldgen/zone/ZoneDiscoveryConfig.java` |
| Biome data system | `server/worldgen/BiomeDataSystem.java` |
| Environment asset | `server/core/asset/type/environment/config/Environment.java` |
| Environment chunk | `server/core/universe/world/chunk/environment/EnvironmentChunk.java` |
| Post-FX packet | `protocol/packets/world/UpdatePostFxSettings.java` |
| Sun settings packet | `protocol/packets/world/UpdateSunSettings.java` |
| Sound util | `server/core/universe/world/SoundUtil.java` |
| Particle packet | `protocol/packets/world/SpawnParticleSystem.java` |
| NPC motion sequence | `server/npc/corecomponents/utility/MotionSequence.java` |
| NPC action sequence | `server/npc/corecomponents/utility/ActionSequence.java` |
| Plugin base class | `server/core/plugin/JavaPlugin.java` |
