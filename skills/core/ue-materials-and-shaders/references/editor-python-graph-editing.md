# Editor Python graph editing — `MaterialEditingLibrary` safety rules

Deep dive for [../SKILL.md](../SKILL.md). Covers editing a `UMaterial` graph from editor
Python in UE 5.9: the open-editor preview-copy hazard, recompiling, pin names,
named reroutes, and the orphan-parameter guard. Python names are the snake_case of the C++
ones (`MaterialEditingLibrary.h`, `unreal.MaterialEditingLibrary`). For the general Python
setup, see `ue-editor-scripting-and-python`.

## An open Material Editor tab works on a copy

`MaterialEditingLibrary` mutates the **asset**. A Material Editor tab open on that asset
edits a **preview copy**, so the two diverge (`MaterialEditingLibrary.h:184-186,786-789,874,906-907`):

- Saving from the editor tab later **overwrites** the script's edits.
- `refresh_material_editor(mat)` re-syncs the tab from the asset and **discards** any
  edits in the tab that were not yet applied.

Rules for scripts that edit a graph:

1. **Close the tab first, and confirm it closed.**
   `unreal.get_editor_subsystem(unreal.AssetEditorSubsystem).close_all_editors_for_asset(mat)`
   (`AssetEditorSubsystem.h:171`) is only a request. A Material Editor with unsaved edits asks
   Yes / No / Cancel (`MaterialEditor.cpp:2406-2444`, prompt at `:2416-2440`): Yes copies the tab's
   edits onto the asset, No discards them, **Cancel keeps the tab open**. The call still counts a
   cancelled editor as closed (`AssetEditorSubsystem.cpp:322-325`, and `FAssetEditorToolkit::CloseWindow`
   returns `true` even when `OnRequestClose` refuses, `AssetEditorToolkit.cpp:527-543`), so its return
   value does not prove the tab is gone. `GetAllEditedAssets` and `FindEditorsForAsset` are not
   Python-callable (`AssetEditorSubsystem.h:164,187`), so confirm by calling
   `close_all_editors_for_asset` a second time: `0` means no editor remains (a cancelled one counts again
   and prompts again). Also refuse to run if the asset's package is already dirty
   (`unreal.EditorLoadingAndSavingUtils.get_dirty_content_packages()`, `FileHelpers.h:144-145`), which
   would mix script edits with someone's unsaved work. Call `refresh_material_editor` only to
   make an open tab pick up script edits when nothing unsaved lives in it.
2. **Make large edits idempotent.** Pass absolute node positions, and look an existing
   node up (by class, parameter name or reroute name) before creating it, so a re-run after a
   failure does not duplicate nodes.
3. **Save, then verify from disk state**, not from the same call's in-memory reads: reload
   the asset or export it and recount expressions and parameters.

The same applies to `AddCommentBox`-style, named-reroute and function-call edits, which all
touch the asset itself. Material Functions have parallel `*_in_function` calls and
`refresh_material_function_editor`; `delete_material_expression` takes a `UMaterial` only.

## Recompile and read the errors

`recompile_material(mat)` (`MaterialEditingLibrary.cpp:1298-1343`) **blocks until shader
compilation finishes** (`FinishCompilation()`) and returns the compiler errors as a list of
strings; an empty list means it compiled. Pair it with `get_material_error_expressions(mat)`,
which is index-aligned with that call's error list (an entry is `None` for a material-level
error). Edits such as connecting pins or creating nodes do **not** recompile, so call it after a
batch.

It needs a renderer. Under `-nullrhi` (or a commandlet without `-AllowCommandletRendering`)
the graph edits still apply, but `recompile_material` and `get_material_error_expressions` raise
a script error (`RequireRenderer`, `.cpp:483-491`). Do not read an empty result from such a
run as success.

## Pin names: always explicit

`connect_material_expressions(from, from_output_name, to, to_input_name)` returns `False`
and connects nothing when either name does not exist (`MaterialEditingLibrary.h:315-328`).

- **An empty name selects the first pin.** `""` for the input resolves to input 0
  (`MaterialEditingLibrary.cpp:81-84`) and for the output to output 0 (`:147-150`), whose
  mask is copied onto the connection (`MaterialExpressions.cpp:2127-2138`). `TextureSample`
  output 0 is the masked `RGB` output (`:2614`).
- **Never retry a failed named connect with `""`.** It does not "try the default": it
  overwrites input 0 with whatever was wired there. Treat `False` as an error and stop.
- **Use `""` only when you mean the first or unnamed output** (a `Constant`'s single output,
  say), never for a secondary or channel output (`R`, `G`, `B`, `A`) of a multi-output node.
- **Read names, do not guess them:** `get_material_expression_input_names(expr)` and
  `get_material_expression_output_names(expr)` list what `connect_material_expressions`
  accepts.
- **Rewire consumer pins by index alignment.** For one consumer expression these three
  lists are the same length and the same order (`MaterialEditingLibrary.h:445,459-467`):
  `get_material_expression_input_names(expr)` (pin names),
  `get_inputs_for_material_expression(mat, expr)` (producers) and
  `get_input_node_output_names_for_material_expression(expr)` (the producer output name on each
  pin). An unwired pin and a pin wired to an unnamed output both report `""` as the output name;
  the producer list tells them apart (`None` when unwired).

## Named reroutes (UE 5.9)

The API is in `MaterialEditingLibrary.h:900-957`, Python-callable:

| Call | Does |
|---|---|
| `create_named_reroute_declaration(mat, name, color, x, y)` | Adds a declaration; a duplicate `name` gets a number, so read the final name with `get_editor_property("name")`. Wire a value into it with `connect_material_expressions`. |
| `update_named_reroute_declaration(decl, name, color)` | Renames or recolours it and its usages **without recompiling**; `set_editor_property` on either recompiles. |
| `create_named_reroute_usage(decl, x, y)` | Adds a usage bound to `decl`. A usage made with `create_material_expression` has no declaration and **fails to compile** until bound. |
| `set_named_reroute_declaration(usage, decl)` | Rebinds one usage to another declaration. |
| `get_named_reroute_declaration(usage)` / `get_named_reroute_usages(decl)` | Read the binding in either direction. |

A declaration holds one connection, whose output index and mask are copied from the producer.
So create **one declaration per `(producer, output index, mask)`**, fed by the explicit output
pin name: `Texture.RGB` and `Texture.R` need separate declarations. Read the declaration's
input pin name from `get_material_expression_input_names(decl)` rather than assuming one.

```python
import unreal
mel = unreal.MaterialEditingLibrary
eas = unreal.get_editor_subsystem(unreal.AssetEditorSubsystem)
assets = unreal.get_editor_subsystem(unreal.EditorAssetSubsystem)

MAT_PATH = "/Game/Materials/M_Master"
TEX_PATH = "/Game/Textures/T_Base"           # a real texture; a sample with no texture fails to compile
mat = unreal.load_asset(MAT_PATH)
tex_asset = unreal.load_asset(TEX_PATH)
if mat is None or tex_asset is None:
    raise RuntimeError("load_asset returned None")

# Close the tab, then confirm: a Cancel on the save prompt still returns a non-zero count.
eas.close_all_editors_for_asset(mat)
if eas.close_all_editors_for_asset(mat) != 0:
    raise RuntimeError("Material Editor still open (close cancelled?)")
dirty = {p.get_name() for p in unreal.EditorLoadingAndSavingUtils.get_dirty_content_packages()}
if mat.get_outermost().get_name() in dirty:
    raise RuntimeError("asset has unsaved changes; save or revert them first")

def find(cls, pred=lambda e: True):          # exact class, so subclasses are not matched
    return next((e for e in mel.get_material_expressions(mat) if type(e) is cls and pred(e)), None)

# Reuse existing nodes so a re-run does not duplicate them.
tex = find(unreal.MaterialExpressionTextureSample, lambda e: e.get_editor_property("texture") == tex_asset)
if tex is None:
    tex = mel.create_material_expression(mat, unreal.MaterialExpressionTextureSample, -900, 0)
    tex.set_editor_property("texture", tex_asset)
if "RGB" not in mel.get_material_expression_output_names(tex):
    raise RuntimeError("no RGB output on the texture sample")

decl = find(unreal.MaterialExpressionNamedRerouteDeclaration, lambda e: str(e.get_editor_property("name")) == "BaseTint")
if decl is None:
    decl = mel.create_named_reroute_declaration(mat, "BaseTint", unreal.LinearColor(0.2, 0.6, 1.0, 1.0), -600, 0)
    pin = mel.get_material_expression_input_names(decl)[0]
    if not mel.connect_material_expressions(tex, "RGB", decl, pin):
        raise RuntimeError("connect failed; do not retry with an empty pin name")
else:
    # A same-named declaration may feed something else; never silently rewire it to Base Color.
    producers = mel.get_inputs_for_material_expression(mat, decl)
    out_names = mel.get_input_node_output_names_for_material_expression(decl)
    if not producers or producers[0] != tex or out_names[0] != "RGB":
        raise RuntimeError("'BaseTint' exists but is not fed by (texture sample, 'RGB'); inspect it first")

# A usage must come from create_named_reroute_usage (bound), not create_material_expression.
use = next(iter(mel.get_named_reroute_usages(decl)), None) or mel.create_named_reroute_usage(decl, -300, 0)
# "" is right here: a usage has one unnamed output. Reconnecting overwrites the same input.
if not mel.connect_material_property(use, "", unreal.MaterialProperty.MP_BASE_COLOR):
    raise RuntimeError("could not connect the usage to Base Color")

errors = mel.recompile_material(mat)         # blocks; needs a renderer
if errors:
    raise RuntimeError(list(errors))
if not assets.save_asset(MAT_PATH, only_if_is_dirty=False):
    raise RuntimeError("save_asset failed")
```

## Deleting expressions without losing parameters

- `delete_material_expression(mat, expr)` returns `None` (void) and, besides unlinking the
  node, calls `RemoveExpressionParameter` on it (`MaterialEditingLibrary.cpp:855-882`, `:872`).
  That removes the expression from the material's list for its parameter name
  (`Material.cpp:5541-5553`), so deleting the **last** expression that defines a given
  parameter name and type means **instance overrides of it stop matching**, with no error.
  Deleting one of several duplicate definitions does not. Verify a deletion by recounting
  `get_material_expressions(mat)` (top-level expressions only, `.h:215-217`; it excludes
  expressions nested in Material Functions or subgraphs and editor comment boxes, `.h:835`).
- `delete_unused_expressions(mat)` deletes everything not reachable from a material output
  (`.cpp:884-896`; `UMaterialGraph::GetUnusedMaterialExpressions`, `MaterialGraph.cpp:692-757`).
  The reachability walk hops from a `NamedRerouteUsage` to its declaration and always keeps
  `CustomOutput` expressions, so a reroute-fed graph is not wrongly emptied. It still removes
  any parameter that is **only** on unreachable nodes. It silently accepts a null material
  (`.cpp:886-889`), so check the asset you pass.
- **Before calling it, check that no parameter name exists solely on orphans.** Compare typed
  parameter identities before and after a dry run on a scratch duplicate. A bare name set is not
  enough: a surviving vector parameter would hide the loss of a same-named scalar one.
  - **Typed getters** (`get_scalar_parameter_names` and the vector, texture and static-switch
    versions, `.h:661-675`) also see parameters that come from Material Functions. They read
    `GetCachedExpressionData()` (`MaterialEditingLibrary.cpp:2282-2344` via
    `MaterialInterface.cpp:1574-1589`), which is only refreshed when the material compiles
    (`Material.cpp:5491-5494`), so right after `delete_unused_expressions` they still list the
    deleted parameters. **Recompile before reading them** (`recompile_material`, renderer required).
  - **Expression scan** covers the remaining parameter classes among **top-level** expressions
    only. Do not use `getattr(e, "parameter_name", None)`: `ParameterName` is `EditAnywhere` without
    Blueprint visibility (for example `MaterialExpressionFontSampleParameter.h:23-24`,
    `MaterialExpressionCollectionParameter.h:28-29`), and Python only generates attributes for
    script-exposed properties (`PyGenUtil.cpp:2084-2088`); editable-only properties are reachable
    through `get_editor_property` alone (`PyGenUtil.cpp:2417-2427`, `PyWrapperTypeRegistry.cpp:1824-1834`).
    So test `isinstance(e, PARAM_CLASSES)` first, then read the property.

```python
# `mel`, `assets`, `mat` and MAT_PATH as above; the tab is already closed.
import uuid

# `ParameterName` is EditAnywhere only, so no Python attribute exists; read it with get_editor_property
# on classes known to have it. Each base class below also covers its subclasses (Scalar, Vector,
# StaticSwitch, ChannelMask, Texture*Parameter2D/Cube/Volume/SubUV, SparseVolume object, ...).
PARAM_CLASS_NAMES = (
    "MaterialExpressionParameter",
    "MaterialExpressionTextureSampleParameter",
    "MaterialExpressionFontSampleParameter",
    "MaterialExpressionRuntimeVirtualTextureSampleParameter",
    "MaterialExpressionSparseVolumeTextureSampleParameter",
    "MaterialExpressionCollectionParameter",
    "MaterialExpressionTextureCollectionParameter",
    "MaterialExpressionSubstrateToonProfileParameter",
)
PARAM_CLASSES = tuple(c for c in (getattr(unreal, n, None) for n in PARAM_CLASS_NAMES) if c is not None)

def param_snapshot(m):
    snap = set()
    for kind, getter in (("scalar", mel.get_scalar_parameter_names),
                         ("vector", mel.get_vector_parameter_names),
                         ("texture", mel.get_texture_parameter_names),
                         ("static_switch", mel.get_static_switch_parameter_names)):
        snap.update((kind, str(n)) for n in getter(m))   # cached data: recompile first (see prose)
    for e in mel.get_material_expressions(m):            # top-level expressions only
        if isinstance(e, PARAM_CLASSES):
            snap.add((e.get_class().get_name(), str(e.get_editor_property("parameter_name"))))
    return snap

scratch_path = f"/Game/Temp/M_DryRun_{uuid.uuid4().hex[:8]}"
if assets.does_asset_exist(scratch_path):
    raise RuntimeError(f"{scratch_path} already exists; refusing to reuse or delete it")
scratch = assets.duplicate_asset(MAT_PATH, scratch_path)   # returns None on failure
if scratch is None:
    raise RuntimeError("duplicate_asset failed")
try:                                                       # only now is deleting scratch_path safe
    mel.delete_unused_expressions(scratch)
    # The typed getters read cached expression data that only a recompile refreshes. Recompile both
    # assets (needs a renderer) so before and after reflect the current graphs.
    for m in (mat, scratch):
        errors = mel.recompile_material(m)
        if errors:
            raise RuntimeError(f"{m.get_path_name()} has compile errors: {list(errors)}")
    lost = param_snapshot(mat) - param_snapshot(scratch)
finally:
    if not assets.delete_asset(scratch_path):
        unreal.log_warning(f"could not delete {scratch_path}; remove it by hand")
if lost:
    print("parameters only on orphans, instance overrides may break:", sorted(lost))
```

  Use a unique scratch path and never delete it unless this run created it: `duplicate_asset`
  returns `None` if the destination already exists (`EditorAssetSubsystem.cpp:988-993`), and
  `delete_asset` is a **force delete** with no reference check (`EditorAssetSubsystem.h:159-168`).
  If `lost` is not empty, reconnect those parameters or accept the loss deliberately (check which
  instances override them) before running `delete_unused_expressions(mat)` on the real asset.

## References & source material

Engine source (UE 5.9, `Engine/Source/`):
- `Editor/MaterialEditor/Public/MaterialEditingLibrary.h` — `RefreshMaterialEditor`:184-190;
  `DeleteMaterialExpression`:230; `DeleteUnusedExpressions`:234; `ConnectMaterialExpressions`:315-328;
  `RecompileMaterial`:348-357; `GetMaterialErrorExpressions`:359-366; `GetMaterialExpressionInputNames`/
  `OutputNames`:423-441; `GetInputsForMaterialExpression`:445;
  `GetInputNodeOutputNamesForMaterialExpression`:459-467; open-editor notes:786-789,874,906-907;
  named reroutes:900-957.
- `Editor/MaterialEditor/Private/MaterialEditingLibrary.cpp` — `GetExpressionInputByName`:76-84;
  output-name resolution:147-150; `DeleteMaterialExpression`:855-882 (`RemoveExpressionParameter`:872);
  `DeleteUnusedExpressions`:884-896; `RecompileMaterial`:1298-1343; `RequireRenderer`:483-491.
- `Editor/UnrealEd/Private/MaterialGraph.cpp` — `UMaterialGraph::GetUnusedMaterialExpressions`:692-757.
- `Editor/UnrealEd/Public/Subsystems/AssetEditorSubsystem.h` — `FindEditorsForAsset`:164 and
  `GetAllEditedAssets`:187 (no `UFUNCTION`, so not Python-callable), `CloseAllEditorsForAsset`:170-171
  (`UFUNCTION`); `Private/Subsystems/AssetEditorSubsystem.cpp` `CloseAllEditorsForAsset`:313-332;
  `Editor/UnrealEd/Private/Toolkits/AssetEditorToolkit.cpp` `FAssetEditorToolkit::CloseWindow`:527-543.
- `Editor/MaterialEditor/Private/MaterialEditor.cpp` — `FMaterialEditor::OnRequestClose`:2406-2444.
- `Editor/UnrealEd/Public/Subsystems/EditorAssetSubsystem.h` — `DoesAssetExist`:88, `DeleteAsset`:159-168,
  `DuplicateAsset`:197-198, `SaveAsset`:309; `Private/Subsystems/EditorAssetSubsystem.cpp:982-993`.
- `Editor/UnrealEd/Public/FileHelpers.h` — `UEditorLoadingAndSavingUtils::GetDirtyContentPackages`:144-145.
- `Runtime/Engine/Private/Materials/Material.cpp` — `UMaterial::RemoveExpressionParameter`:5541-5553.
- `Runtime/Engine/Private/Materials/Material.cpp` — `PostEditChangeProperty` refreshes cached expression data
  (`UpdateCachedExpressionData`) only on the compile path:5491-5494.
- `Runtime/Engine/Private/Materials/MaterialInterface.cpp` — `GetAllParameterInfoOfType` reads
  `GetCachedExpressionData()`:1574-1589; typed getters in `MaterialEditingLibrary.cpp`:2282-2344.
- Parameter expression classes (`Runtime/Engine/Public/Materials/`): `MaterialExpressionParameter.h`,
  `...TextureSampleParameter.h`, `...FontSampleParameter.h`:23-24, `...CollectionParameter.h`:28-29,
  `...RuntimeVirtualTextureSampleParameter.h`:18, `...SparseVolumeTextureSample.h`:81-87,
  `...TextureCollectionParameter.h`:16, `MaterialExpressionSubstrate.h`:1512-1522.
- `Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyGenUtil.cpp`:2084-2088,2417-2427 and
  `PyWrapperTypeRegistry.cpp`:1824-1834 — which properties get a Python attribute versus `get_editor_property` only.
- `Runtime/Engine/Private/Materials/MaterialExpressions.cpp` — `UMaterialExpression::ConnectExpression`:2127-2138;
  `UMaterialExpressionTextureSample` outputs:2614, `Compile` ("Missing input texture" when no texture):2809-2813,2963-2965.

Rules adapted from [@SpankySully, *unreal-skills*](https://github.com/spankysully/unreal-skills)
(`material-graph-organization.md`), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Rewritten and re-checked against UE 5.9 source; UE 5.9-specific API behavior and safety rules win where the two differ.