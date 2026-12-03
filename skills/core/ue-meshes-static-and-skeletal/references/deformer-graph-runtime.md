# Driving a Deformer Graph from game code (UE 5.9)

Use when a region of a skeletal mesh must be replaced or corrected every frame by positions computed on the CPU (a donor rig evaluated on another mesh's pose, a solver, a cache) and an editor-Python prototype has to become something that ships.

Shape that worked: a `UDataAsset` holding the constants and a pure `Evaluate` function, a saved Deformer Graph asset holding the kernel and its routing tables, and a `UActorComponent` that reads the pose, calls `Evaluate` and uploads one array per frame. Nothing is stored on the mesh, so rollback is clearing one reference.

## Project setup

- `Build.cs`: add `OptimusCore` (runtime module of the DeformerGraph plugin). Enable `DeformerGraph` explicitly in the `.uproject`: other plugins pull it in today, but the module dependency should not rest on that.
- Also build the Game target once: the Editor target does not prove the runtime module set links.

## Build the graph by script, save it as an asset

`unreal.DeformerGraphScriptingSubsystem` (editor subsystem) edits a graph: `get_graph_info`, `add_kernel`, `add_kernel_binding`, `add_link`, `add_variable`, `add_node(..., 'Variable/<Name>', ...)`, `set_kernel_source`, `compile` (returns a request: poll `is_complete`, then `value.succeeded` / `value.diagnostics`).

1. Duplicate an engine graph (for example `/DeformerGraph/Deformers/DG_LinearBlendSkin_Morph_Cloth_RecomputeNormals`) into `/Engine/Transient` with `SystemLibrary.duplicate_object`, under a unique name.
2. Insert the kernel between the skin node's `OutPosition` and the normals node's `Position`.
3. Add the variables. **Constant tables go in as variable defaults** (`add_variable(graph, name, 'TArray<IntProperty>' | 'TArray<DoubleProperty>', '(1,2,3)')`), so the saved asset is self-contained and game code uploads only the per-frame array. Format floats in fixed notation (`f'{x:.12f}'`): the default parser rejects exponents (`1e-05`) and the call raises `InvalidArgument:DefaultValue`.
4. Compile, and only then publish: `AssetToolsHelpers.get_asset_tools().duplicate_asset(name, folder, transient_graph)`, compile the published asset, `save_asset`. Building directly on a `/Game` asset leaves a half-built, unsaved asset behind when a later step raises, and an "already exists" check then returns it as finished.
5. Give the kernel a guard on the thread count and array sizes (`if (n == <LOD0 vertex count> && route.size >= ... && coords.size >= ...)`) and pass the skinned position through otherwise. Other LODs and other meshes then render as authored instead of reading out of range.

## Fill a data asset from Python

A bare `UPROPERTY()` serializes but is invisible to Python. `UPROPERTY(meta = (PythonReadWrite))` exposes it as a plain attribute (`asset.name = list`, not `set_editor_property`) without `EditAnywhere`, which would put multi-megabyte arrays in the Details panel. Have the builder script range-check every index it stores, because the runtime evaluator and the kernel trust them.

## The component

```cpp
// constructor
PrimaryComponentTick.bCanEverTick = true;
PrimaryComponentTick.TickGroup = TG_PostPhysics;      // with the prerequisites below: after this frame's animation
// first tick
AddTickPrerequisiteComponent(Body);  AddTickPrerequisiteComponent(Face);
// every tick
UOptimusDeformerInstance* Inst = Cast<UOptimusDeformerInstance>(Face->GetMeshDeformerInstance());
if (!Inst || Inst != Mine.Get()) { Face->SetMeshDeformer(Data->Deformer); Inst = Cast<UOptimusDeformerInstance>(Face->GetMeshDeformerInstance()); Mine = Inst; }
Data->Evaluate(BodyRotations, Curves, InputWorld, Coords);
if (all finite) Inst->SetFloatArrayVariable(TEXT("Coords"), Coords);   // TArray<double>
```

- Call `SetMeshDeformer` only when the instance is missing or not the one you attached, never every tick: it replaces the component's deformer instances. Anything else that replaces them (re-registration, a construction script rerun) is then repaired by the same identity check on the next tick.
- Detach (`UnsetMeshDeformer`) in `EndPlay` and whenever the inputs are unusable, and only if the current instance is the one you attached.
- Refuse to attach unless `Mesh->GetResourceForRendering()->LODRenderData[0].GetNumVertices()` equals the count the tables were built for. Routing is by render vertex index; a rebuilt mesh with a different count would scramble the surface.
- Read bones with `GetSocketTransform(Bone, RTS_ParentBoneSpace)` / `GetBoneTransform(Index, FTransform::Identity)` (component space) and check `GetBoneIndex != INDEX_NONE` first: a missing bone returns the component transform silently.
- Keep the last good array when a value is not finite; one NaN tears the mesh.
- Converting `FMatrix` (row vectors) to a column-vector 3x4 is a transpose: `Out[Row][Col] = M.M[Col][Row]`.

## Port and verify in this order

Keep the prototype's Python evaluator as the oracle the whole way.

1. **Offline, no editor:** fold the prototype's constants into one file and write a plain-loop reference of the port (same steps, same order as the C++). It must equal the prototype evaluator on every recorded pose to rounding error. Save a few poses with their answers as a fixture.
2. **In the editor:** call the C++ `Evaluate` (a `BlueprintCallable`) on the fixture from the builder script and assert the difference; also assert that wrong input sizes return nothing.
3. **PIE, held poses, on a disposable copy:** component points against the Python evaluator on the live pose; `DumpGPU` readback of the kernel's uploaded array against the component's array, and of the kernel output against the saved operator applied to the kernel input; vertices moved, movement outside the region and on the seam. Add the component with `AddComponentByClass` and assign its data as a plain attribute, not `set_editor_property`, which reruns the copy's construction script.
4. **PIE, in motion:** install a world-timer callback, and in it run the Python evaluator on the live pose and read the component's array. Equality while the points move millimetres per frame shows the component evaluates this frame's pose. A quantity that already varies with pose (an offset between the two surfaces) cannot show a one-frame lag; do not use it. This proves the evaluation, not the upload: whether the array reaches the GPU in the same frame needs a dump taken during motion and compared with that frame's array, and stays an open item until done.
5. Clear the data reference, set it again, destroy the component: the instance must go, return, go, and the skin must equal the untouched mesh.
6. Restart the editor and rerun step 2 on the saved assets, then build the Game target.

## Switch it on for the real character

1. Before wiring, compare the production mesh with the mesh the approved take wore: positions and triangles at the source LOD and every render LOD, and the morph name sets. Carry each difference (for example an extra morph and its driver) or measure the result without it.
2. Put a carried morph on the production mesh with a repo script that validates vertex count, topology hash and rest positions first, and hook the same script into whatever rebuilds that mesh, or the next rebuild silently drops it. Drive the morph from the component and set it to 0 on detach.
3. Prove the wiring on a disposable copy that wears the production mesh with no harness driver at all: its GPU buffers at the held poses and LODs must equal the approved captures. Do this before touching the character Blueprint.
4. Add the component with `EditorToolset.ActorToolset.AddComponent(owner=<blueprint>, componentType=<class>, name=...)`; it returns the template (`..._C:<Name>_GEN_VARIABLE`). Set the data reference on that template, compile, save, and confirm the data asset's only referencer is that Blueprint.
5. Restart the editor, start PIE and read the real possessed pawn through its own camera: instance attached in every sample, one kernel pass, output against the tables, untouched vertices identical. Record which LOD the default camera shows; it may be a low one, so the lower-LOD tables are what ordinary play displays. Use the game's own zoom input to check LOD0.
6. On a moving character, do not compare the dumped upload array with the component's array read afterwards: they are different frames and differ by the idle motion.
7. Injected input is not a play session. Say so, and leave the owner's own play as the last gate.

Report what is still open: LODs other than the one built, real facial animation, GPU cost, and anything the approved take depended on that the production mesh lacks (an extra morph and its driver, a swapped mesh).

## Engine facts behind the pitfalls

- A `DumpGPU` taken right after a CPU-skin readback of the same component (GeometryScript `copy_mesh_from_component`) showed two kernel passes with identical data instead of one; `SkinnedMeshComponent.cpp` enqueues deformer work both when the render state is created and when dynamic data is sent. Wait about 0.2 s between such a readback and a dump, and count the kernel passes in every dump (one is normal).

Source: `Engine/Plugins/Animation/DeformerGraph/Source/OptimusCore/Public/OptimusDeformerInstance.h`, `.../OptimusScripting/Public/DeformerGraphScriptingSubsystem.h`, `Engine/Source/Runtime/Engine/Private/Components/SkinnedMeshComponent.cpp` (`SetMeshDeformer`, `CreateMeshDeformerInstances`, the two `EnqueueWork` calls), `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyGenUtil.cpp` (`PythonReadWrite`).
