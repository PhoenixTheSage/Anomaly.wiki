# Velocity contract

Typed convenience for motion vectors. Catalog `Active("velocity")` aliases the same producer as `VelocityRegistry.Active`. Prefer the registry if you need convention flags.

| Field | Meaning |
|-------|---------|
| `Srv` / `NativeResource` | Keen SRV or `ID3D11Resource*` |
| `Width` / `Height` | Internal (DRS) size |
| `Convention` | Unjittered, PixelSpace, MatchesRenderResolution |
| `HistoryValid` | False on first frame, camera cut (~80 m), or resize |

## Units

RG16F pixel delta at internal resolution. Y-down D3D (top of the RT is v = 0). Debug overlay: complementary-depth 0 (sky / uncleared GBuffer; Keen `IsDepthForeground` is `hw > 0`) is dark grey so still meshes silhouette; geometry rest is mid-gray (R/G signed delta around 0.5, B = 0.5 + speed); magenta is invalid history on geometry. The catalog texture still camera-fills sky; the overlay ignores those MVs.

## Settings (in-game proof)

Velocity source: GBuffer (object motion on Keen pixels, camera fill on sky / particles / foliage that never wrote Target3) or CameraOnly (fullscreen depth reprojection). The GPU never sees ActorIDs. CPU history is keyed by `MyInstance.ActorID` / `IMyActor.ID`. Stage 2 packs those worlds into t15 in instance-buffer order; the VS reads `t15[SV_InstanceID + InstanceBase]` (`InstanceBase` is the group's `OffsetInInstanceBuffer`). Player ships are old-pipeline cube instancing: VS b6 `HasPrevWorld` is CPU `currToPrev` from last **Main**-view object-CB rows (not `ViewId == 0`). Debug buffer overlays the catalog at the presented size. Debug scale (px) maps motion to color; 1 is most sensitive.

> **Note — NVIDIA consumer flags.** For DLSS-class APIs: MVJittered off, MVLowRes on. Those are consumer flags, not Anomaly create flags.

```csharp
var registry = assembly.GetType("ClientPlugin.Velocity.VelocityRegistry");
var active = registry?.GetProperty("Active")?.GetValue(null);
// IVelocityBuffer — if null or !IsAvailable, keep camera-only fallback
```

→ [[Owned-passes|When the pass runs]]
