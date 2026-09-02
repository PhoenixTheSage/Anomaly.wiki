# Troubleshooting

In-game: Anomaly settings → Show Status. Also `SpaceEngineers.log` and Anomaly’s debug log. Compile errors include `pack=id`.

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Pulsar `-sources` / PluginHub CS0122 on `nameof(Type.Method)` | Pulsar Roslyn skips publicizing virtual methods; Krafs used to hide that in IDE builds | Use a string Harmony target (`"Begin"`). Local Publicizer matches Pulsar (`IncludeVirtualMembers=false`). |
| Compile intercept: not live | Hook failed or assets not loaded | Confirm `LoadAssets` ran; Shaders folder next to the DLL. |
| Crash finishing world load (`construct_matrix_43`) | GBuffer PS compiled Keen’s VS-only helper | Rebuild Anomaly so `Anomaly.hlsli` deploys. Velocity reconstruct is VS-only (`ANOMALY_PIXEL_STAGE`). |
| Crash finishing world load (`AnomalyInitAttachments` / X3508) | Empty `inout GbufferOutput` — FXC requires every `SV_Target` field written | Rebuild so `GBufferWrite` / generated `GBufferAttachmentInit.hlsli` zero the struct. Hits old pipeline, Decals, Foliage, Sprites. |
| Crash finishing world load (`Destination array was not long enough` in `ActorHistory`) | Stage 2 and old-pipeline snapshots both wrote `Current` on Parallel.Scheduler | Rebuild. Snapshots share a lock; once-per-frame flags do not serialize the two pipelines. |
| Thread CPU Load ~5–11 ms above vanilla | `Thread CPU Load` is `Parallel.Scheduler` (all workers), not the GPU. A Harmony **Prefix** on `MyGBufferPass.RecordCommandsInternal` ran for every voxel proxy; a forked `Begin` `MapDiscard`ed the velocity CB under a lock. | Rebuild this slice (transpiler skips voxels; velocity CB is Keen `GetObjectCB` per deferred context). A/B **CameraOnly** if leftover is the 4th GBuffer MRT. |
| Depth / shadows broken | Pack overlay added a target or failed a sentinel | Status `rolled-back=N`. Remove exclusive GBuffer overlay or fix HLSL. |
| Pack missing from Status | Register used `Plugin.Instance` or ran before Anomaly loaded | Register on static `ShaderPackRegistry` from `LoadAssets`. |
| Magenta debug overlay (geometry, full screen) | `HistoryValid` false | First frame, camera cut (~80 m), or a real resize. Status reports it. Sky stays dark grey. |
| Debug velocity flashes magenta and light blue/white when looking around | Camera-from-depth on complementary-zero sky saturates the colormap (+X → magenta, +Y → cyan, both → white) | Rebuild and restart so `CatalogDebug.hlsl` recompiles. Overlay paints complementary-depth 0 dark grey; the catalog texture still holds those sky MVs for consumers. |
| Debug velocity paints ships as sky (dark, no silhouettes) | Overlay used `hw < 1e-5` as sky. Complementary geometry is `hw > 0`; distant hulls are smaller than 1e-5. | Rebuild and restart. Sky is complementary 0 only (`IsDepthForeground`). |
| Moving ships stay mid-gray in debug velocity (character in chase-cam may stay grey) | Old-pipeline `HasPrevWorld` rows were a previous world matrix; the VS inverted `local_matrix` again (or never stored Main-view `m_row0–2` because `ViewId==0` is not Main). Target3 stayed ~0. | Rebuild and restart. Status `local-rows` and `Old-pipeline GBuffer: N/M` should be nonzero. Debug scale 1 is most sensitive. Third-person chase-cam keeps the suit grey; the grid should tint. |
| Character / Stage 2 props stay mid-gray while the camera tracks them; a nearby mover should tint and does not | CPU history is keyed by ActorID, but t15 was indexed with 0-based `SV_InstanceID`. Keen `StartInstanceLocation` only offsets the instance VB, so only the first instance group could ever hit history. Status `groups=0 V=0` from the menu was also wiping last-drawn counts. | Rebuild and restart. Status is last-drawn: `visible=` / `prepare=` / `groups=` / `V/S`. The suit can stay grey in chase-cam; the drone / other model should tint. If `visible=0`, those actors are old-pipeline. |
| Debug velocity is a solid olive / yellow-green wash | Rest was `(0.5, 0.5, 0)` — blue was speed with no 0.5 bias. Paused + still camera is all zeros. | Rebuild. Geometry rest is mid-gray; sky is dark grey (GBuffer depth), not olive. |
| Debug overlay is a small rectangle with DLSS | Backbuffer `Size` follows internal `ResolutionI` after `SetDRS` | Rebuild this slice. Overlay viewport is `ViewportResolution` (output). |
| Geometry mid-gray, sky has MVs in the catalog | Composite kept GBuffer clear-zero on depth pixels | Rebuild. Composite camera-fills pixels that never wrote Target3. Debug vis hides those sky MVs (dark grey) so still meshes silhouette. |
| `historyColor` unavailable | First frame or copy failed | Expected until one `DrawGameScene` postfix copy. |
| Lighting inject compiles but samples black | SRV not bound / wrong stage name | Use `Inject/Lighting.hlsli`; `RequestSrv` if you need a non-velocity catalog texture. |
| Aurora-class ghosting with DLSS | Color after `Scheduler.Done`, no MVs | Owned pass + `ContributeVelocity` / `Reactive`. Overlay Atmosphere alone cannot fix it. |
| Atmosphere extras sample black | Bound at t5 or after `RenderEnd` | Use t6. Anomaly rebinds per planet. |
| Overlay ignored | Unknown file under a stage name | Match a mapped basename or use Keen-relative escape hatch. |
| Two packs, neither applies | Same overlay key | Fail closed. Split files or pick one owner. |
| Fullscreen: none | No `Fullscreen/<Slot>/*.hlsl` or unknown slot | One level: `Fullscreen/AfterAtmosphere/Name.hlsl`. Check Status `Fullscreen:`. |
| Two Replace, nothing draws | Two Replace on one slot | Fail closed. One Replace owner, or IsolatedAdd. |
| Isolated curtain ghosts with DLSS | InColor after Done, no MVs | `temporal` Reactive / ContributeVelocity. Overlay Atmosphere cannot fix it. |
| Fullscreen PS cannot include pack helpers | File not on the include path | Put shared `.hlsli` in `Inject/`. |

## Status fields that matter

Compile intercept live + include path. Shader packs / rolled-back. GBuffer attachments. Pass binds. Owned passes. Fullscreen programs. Frame temporal (jitter / history). Camera velocity live. Owned buffers sizes. Velocity buffer WxH, convention, history valid. Old-pipeline GBuffer prev-world draw counts (`hook=` / `voxel=` / `id0=` / `miss=`). Stage 2 t15 packed-valid / groups (`prepare=` / `visible=`). Catalog debug mode. `hook=0` means the old-pipeline transpiler never ran. Stage 2 Status is last-drawn (menu frames do not wipe it).

`visible=0` means no Stage 2 instances on Main (character/drone are old-pipeline — read the Old-pipeline line). `visible>0` and `prepare=0` means GBuffer `DoWork` never ran. `prepare>0` and `V=0` is an ActorID history miss at pack. `groups=0` with `prepare>0` means the draw transpiler did not run. `V/S` nonzero and still grey is HLSL / Target3 / composite / scale.

→ [[Your-first-pack|Back to pack setup]]
