# UObject GC — reachability cycle and root set

Deep dive for [../SKILL.md](../SKILL.md). Covers the garbage collection reachability cycle,
the root set, object clustering, incremental GC, GC pausing/resuming, and the destruction
callback sequence. Grounded in UE 5.9 (`Engine/Source/Runtime/CoreUObject/`, `Runtime/Engine/`).

## The reachability cycle

Unreal's GC runs on the game thread between frames (or spread across frames with incremental GC).
Each cycle has three phases:

1. **Mark** — Starting from the root set, the collector traverses all `UPROPERTY` references
   transitively, marking every reachable `UObject`. `TObjectPtr` members participate in a
   write-barrier protocol that tells the incremental marker when a reference changes mid-frame,
   keeping the mark phase consistent without pausing the game thread.

2. **Sweep / unhash** — Unreachable objects (those not marked) are identified. Their names are
   removed from the name table, and `ConditionalBeginDestroy` is called.

3. **Purge** — `FinishDestroy` is called and memory is returned to the allocator. In incremental
   mode this is spread across frames; in full-purge mode (`CollectGarbage` with
   `bPerformFullPurge=true`) it completes in one pass.

`CollectGarbage(EObjectFlags KeepFlags, bool bPerformFullPurge)` is the manual trigger:
`Runtime/CoreUObject/Public/UObject/UObjectGlobals.h`:953.
`TryCollectGarbage` (non-blocking version):
`Runtime/CoreUObject/Public/UObject/UObjectGlobals.h`:963.

## Root set

Objects in the root set are always reachable regardless of other references. Sources of root-set
membership:

| Source | How |
|---|---|
| `UEngine`, `UWorld`, loaded `UPackage`s | registered automatically at engine startup |
| `UObject::AddToRoot()` | explicit, global — must be paired with `RemoveFromRoot()` |
| `FGCObject::AddReferencedObjects` reporter | registered via `UGCObjectReferencer` |
| `TStrongObjectPtr<T>` | adds a ref-count entry via the same `UGCObjectReferencer` mechanism |
| `RF_Standalone` flag | objects with this flag are kept alive even without UPROPERTY references |

`AddToRoot` / `RemoveFromRoot` / `IsRooted` are declared in
`Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h`:231, 237, 247.

**`AddToRoot` is global and permanent until `RemoveFromRoot`** — the object survives every GC
cycle. Missing the matching `RemoveFromRoot` is a common permanent leak.

## Object clustering

The GC can group a UObject and its subobjects into a *cluster*. Only the cluster root needs to be
found unreachable before all members are collected together. This reduces per-object overhead and
speeds up reachability analysis.

Actors and components have clustering off by default (except static meshes and reflection capture
components). Toggle via `bCanBeInCluster` or override `CanBeInCluster()`. Configurable in
*Project Settings → Garbage Collection → Create Garbage Collector UObject Clusters*.

## Incremental GC

Incremental purge is on by default (`gc.IncrementalBeginDestroyEnabled=1`). Two additional phases
are opt-in (`0` by default in `Runtime/CoreUObject/Private/UObject/GarbageCollection.cpp`:305–356):

- **`gc.AllowIncrementalReachability=1`** — time-slices the mark phase across frames (budget
  controlled by `gc.IncrementalReachabilityTimeLimit`, default `0.005` s). Requires `TObjectPtr`
  write barriers **and** `UE_WITH_GC_BARRIER` compiled in. UBT's `bWithGCBarrier` defaults to
  **off** for non-editor targets (`GarbageCollectionGlobals.h`:12–26), so setting the CVar in
  `DefaultEngine.ini` works in Editor but logs a warning and does nothing in packaged builds
  unless `bWithGCBarrier = true` is set in `*.Target.cs`.
- **`gc.AllowIncrementalGather=1`** — time-slices gathering unreachable objects across frames.

Raw `T* UPROPERTY` members do not participate in the write barrier, which can cause objects to be
missed during incremental reachability and only collected on a later full pass. Measure in Unreal
Insights before enabling incremental reachability in shipping targets.

## Pausing & resuming GC (UE 5.8+)

By default `UEngine::ConditionalCollectGarbage()` triggers a GC pass every `61.1s`
(`gc.TimeBetweenPurgingPendingKillObjects=61.1` in `Engine/Config/BaseEngine.ini`:1756), blind to
gameplay state. UE 5.8+ exposes pause/resume on `UEngine` (`Engine.h`:3064–3078,
`UnrealEngine.cpp`:1824–2024):

```cpp
GEngine->PauseGarbageCollection();
bool bWasPaused = GEngine->ResumeGarbageCollection();
bool bPaused    = GEngine->IsGarbageCollectionPaused();
```

### Engine behavior & safety CVars

`FGarbageCollectionPause` stores a single global `StartTime` timestamp on the game thread — **not
a reference count**:
- Calling `PauseGarbageCollection()` while already paused is a no-op (it does not reset the timer).
- Calling `ResumeGarbageCollection()` from any caller immediately unpauses GC globally. If
  multiple systems (e.g., combat and cinematics) pause GC, wrap it in a small event-driven reason
  counter rather than calling `GEngine` directly or polling on a `GameInstanceSubsystem` timer.

| CVar | Default | Effect |
|---|---|---|
| `gc.PauseGCTimeLimitSeconds` | `30.0` | Auto-resumes GC once paused longer than this (raise to e.g. `180`–`300` for long fights/cutscenes). |
| `gc.PauseGCFreeMemThresholdMB` | `300` | Auto-resumes GC if available physical memory falls below this threshold. |
| `gc.PauseGCDeferredMapLoadTrim` | `false` | When `true`, defers `LoadMap` `TrimMemory()` until GC resumes; when `false`, skips `TrimMemory` and queues a full purge on resume. |
| `gc.PauseGCForceNoFullPurgeOnResume` | `false` | When `true`, clears any pending `bFullPurgeTriggered` flag on resume so resuming does not immediately trigger a full-purge hitch. |

### Streaming & World Partition interaction

Unloading sublevels or World Partition cells calls `GEngine->ForceGarbageCollection(false/true)`
(`World.cpp`:5176–5198). While GC is paused, `ConditionalCollectGarbage()` skips both incremental
and full-purge passes: unloaded cells remain in memory until resume, and any queued full purge
runs on the first frame after resume unless `gc.PauseGCForceNoFullPurgeOnResume=1`. Resume GC on
safe beats (combat end, cutscene end, menus, fades).

## Destruction callbacks

When an object becomes unreachable and is scheduled for collection:

| Callback | What to do here |
|---|---|
| `UObject::BeginDestroy` | Release GPU/render resources; signal async work to stop. Most gameplay cleanup should have already happened in `EndPlay`. |
| `UObject::IsReadyForFinishDestroy` | Return `false` to defer the purge (e.g., while GPU work completes). GC re-checks each pass. |
| `UObject::FinishDestroy` | Last chance to free internal data. Memory is reclaimed immediately after. |

For actors, `EndPlay` is the correct place for gameplay cleanup (timers, delegates, handles). By
the time `BeginDestroy` is called, the actor has been removed from the world and gameplay has
already ended. See `ue-actors-and-components` for the full actor lifecycle.

## MarkAsGarbage and IsValid

`MarkAsGarbage()` sets the `RF_MirroredGarbage` flag and marks the object in the global object
array. The object is collected on the next GC pass. The object is *not* immediately destroyed —
gameplay code should stop using it, but raw pointers to it will not be nulled.

`IsValid(UObject* Test)` returns `true` if `Test` is non-null and has neither the garbage flag
nor the `RF_BeginDestroyed` flag set:
`Runtime/CoreUObject/Public/UObject/Object.h`:1891.

`MarkAsGarbage` asserts `!IsRooted()` — you must `RemoveFromRoot()` before marking rooted objects
as garbage:
`Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h`:207.

## Version note

In UE4, `MarkPendingKill()` (setting `RF_PendingKill`) auto-nulled `UPROPERTY` pointers to the
marked object. In UE5, this behavior is off by default (`gc.PendingKillEnabled=false`). The
replacement is `MarkAsGarbage()` (which sets the garbage flag, making `IsValid` return false)
plus manually clearing pointers in `EndPlay`/`OnDestroyed`. If you see `RF_PendingKill` in
older code, treat it as equivalent to the garbage flag for all practical purposes.
