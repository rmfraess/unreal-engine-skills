---
name: ue-materials-and-shaders
description: Use when authoring materials or setting params at runtime.
metadata:
  aliases: "material, materials, shader, shaders, HLSL, material instance, MID, custom node"
  engine-version: "5.9"
  category: content-assets
---

# Materials & shaders

For graph-specific effects, use `ue-material-graph-effects`. For reusable PBR graph structure and texture contracts, use `ue-master-material-authoring`. For terrain shading, use `ue-auto-landscape-materials` or `ue-landscape-rvt-and-grass` as appropriate.

For generated tissue or other large organic surfaces, see
organic surface projection and seam diagnosis in the `ue-importing-content` skill's
`references/organic-surfaces-and-material-sections.md`.
Distinguish UV seams, image-border wrapping and split mesh normals before changing
the shader; retain approved lighting and material appearance on unaffected assets.

UE materials are node graphs that compile to HLSL shaders. The central
workflow idea is **parameters + instances**: one parameterized base material,
cheap asset variants (constant instances), and runtime-tweakable copies
(dynamic instances). Understanding where to put logic — parameter vs. static
switch vs. separate material — determines both quality and compile cost.

## When to use this skill

- Creating a material or family of material variants from a shared base.
- Changing material parameters at runtime (damage tint, team color, wetness,
  dissolve amount).
- Choosing domain, shading model, or blend mode for a material.
- Fixing shader permutation counts or translucency overdraw performance issues.
- Setting world-wide values through a material parameter collection.
- Cross-referencing `UMaterial`, `UMaterialInstance`, `UMaterialInstanceDynamic`,
  or `UMaterialParameterCollection` in C++.

## The material class hierarchy

```
UObject
└── UMaterialInterface          (abstract base; common API for all material types)
    ├── UMaterial               (the base node-graph asset — "the shader")
    └── UMaterialInstance       (abstract; instance overriding a parent)
        ├── UMaterialInstanceConstant  (MIC — editor-authored static variants)
        └── UMaterialInstanceDynamic   (MID — runtime-writable copy)
```

Store and pass materials as `UMaterialInterface*` so any concrete type fits.

Source locations (UE 5.8 `Engine/Source/Runtime/Engine/Public/Materials/`):
- `MaterialInterface.h` — `UMaterialInterface`:375 (common interface, `GetMaterial`,
  `GetRenderProxy`, property getters).
- `Material.h` — `UMaterial`:450 (`MaterialDomain`:484, `BlendMode`:488,
  `ShadingModel`:513, `bUsedWithSkeletalMesh`:705, `GetDefaultMaterial`:1478).
- `MaterialInstance.h` — `UMaterialInstance`:675 (shared parameter storage and
  hierarchy traversal).
- `MaterialInstanceConstant.h` — `UMaterialInstanceConstant`:21 (editor-only setters;
  read-only at runtime).
- `MaterialInstanceDynamic.h` — `UMaterialInstanceDynamic`:15, `Create`:177,
  `SetScalarParameterValue`:25, `SetVectorParameterValue`:110,
  `SetTextureParameterValue`:66.
- `MaterialParameterCollection.h` — `UMaterialParameterCollection`:79.

See [references/material-instances-and-parameters.md](references/material-instances-and-parameters.md)
for a full parameter-type breakdown and a worked C++ example.

## Key material settings (UMaterial properties)

### Material domain (`EMaterialDomain`, `MaterialDomain.h`:13)

| Enum value | Use |
|---|---|
| `MD_Surface` | geometry surfaces — the default for meshes |
| `MD_DeferredDecal` | decal projectors on surfaces |
| `MD_LightFunction` | modifies a light's intensity/color pattern |
| `MD_PostProcess` | custom post-process pass |
| `MD_UI` | UMG/Slate widgets |
| `MD_Volume` | volumetric materials (Heterogeneous Volumes) |

### Blend mode (`EBlendMode`, `Engine/Classes/Engine/EngineTypes.h`:246)

| Enum value | Cost | Notes |
|---|---|---|
| `BLEND_Opaque` | cheapest | depth-writes; no sorting needed |
| `BLEND_Masked` | low | alpha-test cutout; no overdraw; uses clip instruction |
| `BLEND_Translucent` | expensive | no depth-write by default; sorting required |
| `BLEND_Additive` | moderate | adds to scene; good for glow/sparks |
| `BLEND_Modulate` | rare | multiplies into scene |

Prefer `BLEND_Masked` over `BLEND_Translucent` for foliage and fences. Use
translucency only where physically required.

### Shading model (`EMaterialShadingModel`, `EngineTypes.h`:708)

`MSM_DefaultLit`, `MSM_Unlit`, `MSM_Subsurface`, `MSM_SubsurfaceProfile`,
`MSM_ClearCoat`, `MSM_TwoSidedFoliage`, `MSM_Hair`, `MSM_Cloth`, `MSM_Eye`,
`MSM_SingleLayerWater`, `MSM_ThinTranslucent`.

Each shading model enables different material inputs; not all inputs are
meaningful for every model.

## Master material → instances — the authoring pattern

1. Author one `UMaterial` with **parameter nodes** (Scalar Parameter, Vector
   Parameter, Texture Parameter) for everything that varies across surfaces.
2. Create `UMaterialInstanceConstant` assets (child instances) in the Content
   Browser for static art variants — they share the compiled shader, adding no
   recompile cost and almost no memory overhead.
3. At runtime, call `CreateDynamicMaterialInstance` on a component to get a
   `UMaterialInstanceDynamic` when a value must change during play.

This limits shader permutations versus authoring many separate materials.

See [references/material-graph-and-domains.md](references/material-graph-and-domains.md)
for material graph authoring concepts: PBR inputs, material functions, material
attributes, static switches, and custom HLSL nodes.

## Runtime parameters (MID) in C++

```cpp
// PrimitiveComponent.h:1634 — creates a MID from SourceMaterial and assigns it
// to slot ElementIndex; returns the new MID.
UMaterialInstanceDynamic* MID =
    MeshComp->CreateDynamicMaterialInstance(0, BaseMaterial);

// MaterialInstanceDynamic.h — three core setters (thread-safe game-thread calls)
MID->SetScalarParameterValue(TEXT("DamageAmount"), 0.75f);
MID->SetVectorParameterValue(TEXT("TeamColor"), FLinearColor(0.f, 0.f, 1.f, 1.f));
MID->SetTextureParameterValue(TEXT("DetailTex"), MyTexture);
```

`CreateDynamicMaterialInstance` creates the MID **and** assigns it to the slot
in one call. Parameter names must match the Parameter nodes in the base material
exactly (case-sensitive `FName` comparison). Typos silently no-op.

To create a standalone MID without assigning it to a slot:

```cpp
UMaterialInstanceDynamic* MID =
    UMaterialInstanceDynamic::Create(BaseMaterial, this);
// Assign later with SetMaterial / CreateDynamicMaterialInstance
MeshComp->SetMaterial(0, MID);
```

High-frequency calls on the same MID can use the index-cache API
(`InitializeScalarParameterAndGetIndex` + `SetScalarParameterByIndex`) to
avoid repeated name lookups.

## Material parameter collections (global parameters)

`UMaterialParameterCollection` is a data asset holding up to 1024 scalar and
1024 vector parameters readable by **any** material in the project. One write
propagates to every referencing material in the same frame — useful for
world-state values (wetness, time-of-day tint, wind strength).

```cpp
// Kismet/KismetMaterialLibrary.h:30
// Set a scalar parameter on a collection from C++ game-thread code:
UKismetMaterialLibrary::SetScalarParameterValue(
    this, WetnessCollection, TEXT("GlobalWetness"), 0.8f);

UKismetMaterialLibrary::SetVectorParameterValue(
    this, TODCollection, TEXT("SunColor"),
    FLinearColor(1.f, 0.85f, 0.6f, 1.f));
```

A material can reference at most **two** collections. Adding parameters to a
collection re-triggers a recompile of all referencing materials; add parameters
in bulk in an empty map to avoid repeated hitching.

See [references/material-cpp-and-collections.md](references/material-cpp-and-collections.md)
for the `UKismetMaterialLibrary` API, `CopyScalarAndVectorParameters`, and
index-cache optimization.

## Usage flags

Each unique `UMaterial` must have its **"Used with ..."** flags enabled for every
content type it will be applied to (`bUsedWithSkeletalMesh`, `bUsedWithNiagaraSprites`,
`bUsedWithInstancedStaticMeshes`, etc.). Missing flags cause the engine to use a
default material instead. Each enabled flag adds one or more shader permutations.

Enable only what the content actually uses; extra usages silently grow compile time.

**Keep parent usage flags minimal.** A flag set on the parent reaches every child
instance unless that instance overrides it, so each extra flag multiplies permutations
across the whole family.

- **Turn off automatic usage setting.** New materials copy
  `r.Material.DefaultAutoMaterialUsage` (default `1`, `EditorFactories.cpp:298`; Project
  Settings > Rendering, `RendererSettings.h:1389-1393`) into `bAutomaticallySetUsageInEditor`
  at creation (`EditorFactories.cpp:532`), so the editor silently enables a flag whenever the
  material is assigned to a new content type. Set the cvar to `0` for new materials and untick
  `bAutomaticallySetUsageInEditor` (`Material.h:944`) on existing masters.
- **Put rare usages (Cloth, Nanite, Niagara) on the instances that need them.**
  `MaterialEditingLibrary.set_material_usage_override(mic, usage, override=True, value=True)`
  and `has_material_usage_override(mic, usage)` take a `MaterialInstanceConstant`
  (`MaterialEditingLibrary.h:289-300`, `.cpp:1113-1168`). Passing `override=False` drops the
  override and re-reads the parent value. An instance's effective flags are the parent's, plus
  flags overridden on, minus flags overridden off, so a child can also switch an inherited parent flag
  off (`MaterialInstance.cpp:2722-2729`). `set_base_material_usage` takes a `UMaterial*` only
  (`MaterialEditingLibrary.cpp:1095`) and recompiles the master, so it cannot target an instance.
- **UI, Niagara and sprite materials:** turn off `Used With Static Mesh`
  (`MATUSAGE_StaticMesh`) unless the material is also applied to static meshes. For UI use
  Content Browser **Create UI Material**, which sets `MD_UI`, turns the flag and automatic
  usage setting off at creation (`UUIMaterialFactoryNew`, `EditorFactories.cpp:597-606`); see
  `ue-umg-and-slate`.
- **When you duplicate a master**, strip the inherited flags the new material does not use.

## Performance guidance

- **Prefer instances**: fewer base materials = fewer shader permutations = less
  compile time and PSO count.
- **Static Switch parameters**: feature toggles compiled per MIC — zero runtime
  branch cost. Minimize the total number of static switch combinations in use, and
  reserve them for branches that gate texture samples or heavy, rarely used math. For
  cheap logic use an `If` node with `A == B` unconnected, a scalar `Enumeration`
  parameter for mode dropdowns, and `ChannelMaskParameter` instead of
  `StaticComponentMaskParameter`; see
  [references/material-graph-and-domains.md](references/material-graph-and-domains.md).
- **Instruction count**: visible in the material stats panel; keep pixel shaders
  well under a few hundred instructions for mobile.
- **Texture samplers**: each material stage has a hard platform limit (typically
  16 per shader stage). Shared sampler nodes help.
- **Translucent overdraw**: large overlapping translucent surfaces stall the GPU.
  Consider `BLEND_Masked` for cutouts and dithered LOD transitions.
- Use the **Material Analyzer** (Windows → Material Analyzer) to find redundant
  materials and duplicate parameter overrides.

## Gotchas

- **Parameter name typos** in `Set*ParameterValue` silently no-op — verify names
  match the parameter nodes exactly.
- **Changing a `UMaterial` directly at runtime** (e.g. swapping its texture
  references) triggers a recompile and hitches. Create a MID instead.
- **Editing a `UMaterialInstanceConstant` at runtime** — MICs are editor assets;
  only `Set*EditorOnly` functions exist. Use MID for any runtime mutation.
- **Missing usage flag** — the mesh shows the default material with no error in
  the log by default. Enable the flag and re-save the material.
- **Two-collection limit**: a single material graph can reference at most two
  `UMaterialParameterCollection` assets.
- **Static switch combinations**: each unique combination is a separate compiled
  shader. With N static switches you can have 2^N permutations. Do not add a switch
  just to zero WPO, PDO, anisotropy or displacement (UE 5.8+ translates first).
- **Parent usage flags multiply across instances**: leave automatic usage setting off
  and use per-instance overrides for rare usages (see "Usage flags").
- **Python graph edits vs an open Material Editor tab**: `MaterialEditingLibrary` edits the
  asset, the open editor edits a preview copy, and saving from the editor overwrites the
  script's work. Close the tab first (see "Editing graphs from editor Python").
- **MID lifetime**: hold the returned `UMaterialInstanceDynamic*` in a
  `UPROPERTY()` member or it will be garbage-collected.

## Version notes — Substrate materials

UE 5.8 ships with the **Substrate** material framework (opt-in project setting).
Substrate replaces the single shading model and blend mode selectors with a layered
slab-based authoring model. The C++ instance API (`UMaterialInstanceDynamic`,
`Set*ParameterValue`) is unchanged. Some `EMaterialShadingModel` enum values
are Substrate-only (`MSM_Strata`, hidden from the non-Substrate editor). The
`BLEND_TranslucentColoredTransmittance` and `BLEND_ColoredTransmittanceOnly`
blend modes are also Substrate-only. Non-Substrate projects should ignore these.

See [references/material-graph-and-domains.md](references/material-graph-and-domains.md)
for a Substrate overview.

## Editing graphs from editor Python

`unreal.MaterialEditingLibrary` (UE 5.9) edits the asset directly. Full rules, with the
named-reroute API and orphan-parameter guard, in
[references/editor-python-graph-editing.md](references/editor-python-graph-editing.md);
the short version:

- **Close any open Material Editor tab first, and confirm it closed**
  (`AssetEditorSubsystem.close_all_editors_for_asset(mat)`). The open editor works on a
  preview copy; saving it overwrites script edits and `refresh_material_editor` discards
  its unsaved edits (`MaterialEditingLibrary.h:184-186,786-789`). A dirty tab prompts
  Yes/No/Cancel and the call counts a cancelled close anyway
  (`AssetEditorSubsystem.cpp:322-325`, `MaterialEditor.cpp:2416-2440`), so call it again and
  require `0`, and refuse to run on a dirty package. Batch edits idempotently
  with absolute coordinates, save (check the result), then verify after reload or export.
- **`recompile_material` blocks and returns the errors** (`MaterialEditingLibrary.cpp:1298-1343`),
  but only with a renderer; under `-nullrhi` it raises a script error instead.
- **Never pass `""` as a pin name to recover from a failed connect**: it selects input 0 /
  output 0. Use explicit pin names from `get_material_expression_input_names` /
  `get_material_expression_output_names`.
- **Create reroute usages with `create_named_reroute_usage`**, not `create_material_expression`.
- **Check parameter names before `delete_unused_expressions`**: deleting the last expression
  that defines a parameter name and type removes it, silently breaking instance overrides
  (`Material.cpp:5541-5553`). Compare typed parameters on a uniquely named scratch duplicate,
  and never delete a scratch path you did not create.

## Cross-references

- `ue-meshes-static-and-skeletal` — assigning materials to mesh components and
  slots; `UStaticMeshComponent::SetMaterial`, skeletal mesh material slots.
- `ue-actors-and-components` — component lifecycle; when to call
  `CreateDynamicMaterialInstance` (after component is registered / in `BeginPlay`).

## References & source material

Engine source (UE 5.9, `Engine/Source/Runtime/Engine/`):
- `Public/Materials/MaterialInterface.h` — `UMaterialInterface`:375.
- `Public/Materials/Material.h` — `UMaterial`:450; `MaterialDomain`:484;
  `BlendMode`:488; `ShadingModel`:513; usage flags from :704.
- `Public/Materials/MaterialInstance.h` — `UMaterialInstance`:675.
- `Public/Materials/MaterialInstanceConstant.h` — `UMaterialInstanceConstant`:21.
- `Public/Materials/MaterialInstanceDynamic.h` — `UMaterialInstanceDynamic`:15;
  `Create`:177; `SetScalarParameterValue`:25; `SetVectorParameterValue`:110;
  `SetTextureParameterValue`:66.
- `Public/Materials/MaterialParameterCollection.h` — `UMaterialParameterCollection`:79.
- `Public/MaterialDomain.h` — `EMaterialDomain`:13 (all domain enum values).
- `Classes/Engine/EngineTypes.h` — `EBlendMode`:246; `EMaterialShadingModel`:708.
- `Classes/Kismet/KismetMaterialLibrary.h` — `UKismetMaterialLibrary`:23;
  `SetScalarParameterValue`:31; `SetVectorParameterValue`:35.
- `Classes/Components/PrimitiveComponent.h` — `SetMaterial`:1605;
  `CreateDynamicMaterialInstance`:1634.
- `Public/Materials/MaterialExpressionScalarParameter.h` — `EMaterialScalarParameterControlType`:
  `ControlType`/`Enumeration`:18-53 (enum dropdown for instances).
- `Private/Materials/HLSLMaterialTranslator.cpp` — `If` compilation:6654-6705;
  `IsMaterialPropertyUsed`:2789-2810 (WPO/PDO/displacement count as used unless the translated
  output is its constant default, except that `Return Material Attributes` always counts as
  used, `:2794-2798`; Displacement's default is `-1`, `:1748-1751`).
- `Private/Materials/MaterialExpressions.cpp` — `UMaterialExpressionChannelMaskParameter::Compile`:8637-8651.
- `Private/Materials/MaterialShared.cpp` — `r.Material.UseShaderCompilationParameters`:165-169,
  `InitializeShaderLayoutParamsFromCompOutput`:6360-6365, `:6386-6394`.
- `Private/Materials/MaterialInstance.cpp` — usage-flag merge of parent and overrides:2722-2729.
- `Classes/Engine/RendererSettings.h` — `bAutomaticallySetMaterialUsageInEditorDefault`:1389-1393.
- `Public/Materials/Material.h` — `bAutomaticallySetUsageInEditor`:944.
- Editor module sources (`Engine/Source/Editor/`): `MaterialEditor/Public/MaterialEditingLibrary.h`
  (`HasMaterialUsageOverride`/`SetMaterialUsageOverride`:289-300, `RecompileMaterial`:357, named
  reroutes:900-957) and `MaterialEditor/Private/MaterialEditingLibrary.cpp` (`SetBaseMaterialUsage`:1095,
  usage overrides:1113-1168); `UnrealEd/Private/Factories/EditorFactories.cpp`
  (`r.Material.DefaultAutoMaterialUsage`:298, `UMaterialFactoryNew`:532, `UUIMaterialFactoryNew`:597-606).

Official docs (UE 5.8):
- Materials overview —
  <https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-materials>
- Material Properties (domain, blend mode, shading model) —
  <https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-material-properties>
- Instanced Materials (MIC / MID concepts) —
  <https://dev.epicgames.com/documentation/unreal-engine/instanced-materials-in-unreal-engine>
- Material Parameter Collections —
  <https://dev.epicgames.com/documentation/unreal-engine/using-material-parameter-collections-in-unreal-engine>
- Material Functions —
  <https://dev.epicgames.com/documentation/unreal-engine/material-functions-in-unreal-engine>
- Substrate Materials —
  <https://dev.epicgames.com/documentation/unreal-engine/substrate-materials-in-unreal-engine>
- Designing Visuals, Rendering, and Graphics —
  <https://dev.epicgames.com/documentation/unreal-engine/designing-visuals-rendering-and-graphics-with-unreal-engine>

Deep-dive references in this skill:
- [references/material-instances-and-parameters.md](references/material-instances-and-parameters.md) —
  parameter types, MIC vs MID in detail, C++ worked example, index-cache API.
- [references/material-graph-and-domains.md](references/material-graph-and-domains.md) —
  PBR inputs, material functions, static switches and their cheaper alternatives (`If`,
  scalar `Enumeration`, `ChannelMaskParameter`), material attributes, custom HLSL,
  Substrate overview.
- [references/material-cpp-and-collections.md](references/material-cpp-and-collections.md) —
  full C++ API reference: `UKismetMaterialLibrary`, `CopyScalarAndVectorParameters`,
  MID gotchas, collection constraints.
- [references/editor-python-graph-editing.md](references/editor-python-graph-editing.md) —
  `MaterialEditingLibrary` graph edits from Python: open-editor preview-copy hazard,
  `recompile_material`, named reroutes, pin-name and index-alignment rules, orphan-parameter
  guard before `delete_unused_expressions`.

Shader-permutation and Python graph-editing rules adapted from
[@SpankySully, *unreal-skills*](https://github.com/spankysully/unreal-skills), licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Rewritten and re-checked against
UE 5.9 source; where the source repo and UE 5.9 differ, the engine source wins.
