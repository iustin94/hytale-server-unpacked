# Hytale World Generation - Graph Node System Analysis

## Overview

The world generation system uses a **density function graph** (a DAG of nodes) to define terrain shape. Each node computes a density value (float) at any 3D coordinate. The terrain surface is where density crosses 0.

This is a decompiled Java codebase. The actual JSON data files are loaded at runtime from asset directories — no JSON content files exist in this repo. The code defines the schema, type system, and processing pipeline for those JSON files.

## JSON Structure

Each node in JSON has a `"Type"` discriminator field. Example:

```json
{
  "Type": "SimplexNoise2D",
  "Lacunarity": 2.0,
  "Persistence": 0.5,
  "Scale": 100.0,
  "Octaves": 4,
  "Seed": "TerrainBase",
  "Inputs": [
    {
      "Type": "Constant",
      "Value": 0.5
    }
  ]
}
```

### Common Fields (all density nodes)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `Type` | string | yes | Node type discriminator |
| `Inputs` | array of nodes | no | Child input nodes (graph edges) |
| `Skip` | boolean | no | Disables this node (returns 0) |
| `ExportAs` | string | no | Names this node for cross-reference via `Imported` type |

## Density Node Types (48 types)

Registered in `AssetManager.java:497-564`.

### Noise Generators
| Type | Class | Key Fields |
|------|-------|------------|
| `SimplexNoise2D` | SimplexNoise2dDensityAsset | Lacunarity, Persistence, Scale, Octaves, Seed |
| `SimplexNoise3D` | SimplexNoise3DDensityAsset | Lacunarity, Persistence, Scale, Octaves, Seed |
| `CellNoise2D` | CellNoise2DDensityAsset | (cell noise parameters) |
| `CellNoise3D` | CellNoise3DDensityAsset | (cell noise parameters) |

### Math Operations
| Type | Class | Description |
|------|-------|-------------|
| `Sum` | SumDensityAsset | Adds all inputs |
| `Multiplier` | MultiplierDensityAsset | Multiplies inputs |
| `Offset` | OffsetDensityAsset | Adds offset value |
| `Clamp` | ClampDensityAsset | Clamps to range |
| `SmoothClamp` | SmoothClampDensityAsset | Smooth clamping |
| `Max` | MaxDensityAsset | Maximum of inputs |
| `Min` | MinDensityAsset | Minimum of inputs |
| `Floor` | FloorDensityAsset | Floor function |
| `Ceiling` | CeilingDensityAsset | Ceiling function |
| `SmoothMax` | SmoothMaxDensityAsset | Smooth maximum |
| `SmoothMin` | SmoothMinDensityAsset | Smooth minimum |
| `SmoothFloor` | SmoothFloorDensityAsset | Smooth floor |
| `SmoothCeiling` | SmoothCeilingDensityAsset | Smooth ceiling |
| `Abs` | AbsDensityAsset | Absolute value |
| `Inverter` | InverterDensityAsset | Negates value |
| `Sqrt` | SqrtDensityAsset | Square root |
| `Pow` | PowDensityAsset | Power function |
| `Normalizer` | NormalizerDensityAsset | Normalizes value |

### Constants
| Type | Class | Key Fields |
|------|-------|------------|
| `Constant` | ConstantDensityAsset | Value |
| `AmplitudeConstant` | AmplitudeConstantAsset | (amplitude value) |
| `OffsetConstant` | OffsetConstantAsset | (offset value) |
| `Amplitude` | AmplitudeDensityAsset | (amplitude params) |

### Coordinate Access
| Type | Description |
|------|-------------|
| `XValue` | Returns X coordinate |
| `YValue` | Returns Y coordinate |
| `ZValue` | Returns Z coordinate |
| `XOverride` | Overrides X for child evaluation |
| `YOverride` | Overrides Y for child evaluation |
| `ZOverride` | Overrides Z for child evaluation |
| `Axis` | Returns value along an axis |
| `Angle` | Returns angle value |

### Shape Primitives
| Type | Description |
|------|-------------|
| `Ellipsoid` | Ellipsoid SDF |
| `Cube` | Cube SDF |
| `Cuboid` | Cuboid SDF |
| `Cylinder` | Cylinder SDF |
| `Plane` | Plane SDF |
| `Shell` | Shell/hollow shape |
| `Gradient` | Linear gradient |
| `Distance` | Distance function |

### Transforms
| Type | Description |
|------|-------------|
| `Scale` | Scales coordinate space |
| `Rotator` | Rotates coordinate space |
| `GradientWarp` | Gradient-based warping |
| `FastGradientWarp` | Fast gradient warping |
| `VectorWarp` | Vector-based warping |
| `PositionsPinch` | Position pinching |
| `PositionsTwist` | Position twisting |

### Mixing / Selection
| Type | Class | Key Fields |
|------|-------|------------|
| `Mix` | MixDensityAsset | 3 inputs: A, B, blend factor |
| `MultiMix` | MultiMixDensityAsset | Multi-input mixing |
| `Selector` | SelectorDensityAsset | FromMin, FromMax, ToMin, ToMax, SmoothRange |
| `Switch` | SwitchDensityAsset | Conditional switching |
| `SwitchState` | SwitchStateDensityAsset | State-based switching |
| `Slider` | SliderDensityAsset | Slider interpolation |

### Pipeline
| Type | Class | Key Fields |
|------|-------|------------|
| `Pipeline` | PipelineDensityAsset | `Pipeline` array - chains nodes sequentially, feeding output of each as input to next |

### References (DAG edges)
| Type | Class | Key Fields |
|------|-------|------------|
| `Exported` | ExportedDensityAsset | `ExportAs` (inherited), `SingleInstance` - defines a named reusable subgraph |
| `Imported` | ImportedDensityAsset | `Name` - references an exported node by name |
| `Cache` | CacheDensityAsset | Caches evaluation results |

### Special
| Type | Description |
|------|-------------|
| `BaseHeight` | Returns base terrain height |
| `CurveMapper` | Maps through a curve function |
| `Anchor` | Anchor point reference |
| `Terrain` | References terrain density |
| `DistanceToBiomeEdge` | Distance to nearest biome edge |
| `YSampled` | Y-axis sampled density |

## Higher-Level Structures

### WorldStructure (the root)
- Loaded from `HytaleGenerator/WorldStructures/` directory
- Only one type: `"NoiseRange"` -> `BasicWorldStructureAsset`
- Contains: `Biomes[]`, `Density` (root graph), `DefaultBiome`, `Framework[]`, `SpawnPositions`

### Biome
- Loaded from `HytaleGenerator/Biomes/` directory
- Contains: `Terrain` (with its own `Density` graph), `FloatingFunctionNodes[]`, `MaterialProvider`, `Props[]`, `EnvironmentProvider`, `TintProvider`, `Name`

### Other Graph Systems (same pattern)
| System | Asset Path | Types Count |
|--------|-----------|-------------|
| MaterialProviders | (inline) | 12 types |
| PositionProviders | HytaleGenerator/Positions/ | 18 types |
| Props | HytaleGenerator/Props/ | 16 types |
| Patterns | (inline) | 14 types |
| Curves | (inline) | 16 types |
| Scanners | (inline) | 8 types |
| Assignments | HytaleGenerator/Assignments/ | 5 types |
| PropDistributions | HytaleGenerator/PropDistributions/ | 5 types |

## Key Source Files

| File | Purpose |
|------|---------|
| `builtin/hytalegenerator/assets/AssetManager.java` | Type registry, asset store paths, all codec registrations |
| `builtin/hytalegenerator/assets/density/DensityAsset.java` | Base density node class (Inputs, Skip, ExportAs) |
| `builtin/hytalegenerator/assets/worldstructures/basic/BasicWorldStructureAsset.java` | Root world structure |
| `builtin/hytalegenerator/assets/biomes/BiomeAsset.java` | Biome definition |
| `builtin/hytalegenerator/assets/terrains/DensityTerrainAsset.java` | Terrain = Density graph wrapper |
| `builtin/hytalegenerator/assets/density/PipelineDensityAsset.java` | Sequential node chaining |
| `builtin/hytalegenerator/assets/density/ImportedDensityAsset.java` | Named node reference (read) |
| `builtin/hytalegenerator/assets/density/ExportedDensityAsset.java` | Named node definition (write) |

## Graph Editor Considerations

### Graph Structure
- The graph is a **DAG** (Directed Acyclic Graph) due to `Exported`/`Imported` cross-references
- `Inputs` is the universal edge list for all node types
- `Pipeline` nodes have an additional `Pipeline` array (secondary edge list)
- `Mix` nodes expect exactly 3 inputs (A, B, blend)

### Serialization Safety
- The codec system (`BuilderCodec` / `AssetCodecMapCodec`) is **round-trippable**
- `AssetExtraInfo.Data` captures unknown/extra JSON fields, so they survive read-write cycles
- The `"Type"` discriminator field must be preserved exactly
- Field names are PascalCase (e.g., `"Lacunarity"`, `"FromMin"`)

### Rendering Hints
- Noise nodes are **source nodes** (no required inputs)
- Math nodes consume 1-N inputs
- `Mix` requires exactly 3 inputs
- `Selector` maps one range to another (like a remap node)
- `Pipeline` is a sequential chain (output of node N feeds into node N+1)
- `Exported`/`Imported` are like "port" nodes for named connections
