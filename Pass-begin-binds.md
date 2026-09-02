# Pass-begin binds

Compile intercept is not enough. Extra SRVs and CBs must be bound when Keen draws lighting or post. Anomaly owns those Harmony prefixes and the unbind.

| Where | Slot | What |
|-------|------|------|
| Geometry GBuffer | b6 | Anomaly velocity CB — **VS only**. Pass begin writes a default; old-pipeline cube/deformed draws bind Keen `GetObjectCB` after `BindShaderBundle` with CPU `currToPrev` from last Main-view object-CB rows (`HasPrevWorld`) |
| Geometry GBuffer | t15 / t16 | Previous worlds / previous bones — **VS only**. t15 is instance-buffer order; each Stage 2 group rebinds VS b6 `InstanceBase` to `OffsetInInstanceBuffer` so `t15[SV_InstanceID + InstanceBase]` matches Keen's VB fetch |
| Lighting / post | t5 | Catalog velocity (`AnomalyVelocityBuffer`) |
| Lighting | t6–t9 | Extra GBuffer color attachments, then `RequestSrv` leftovers |
| Atmosphere | t5 | Keen `DensityLut` — never steal this slot |
| Atmosphere | t6 | Catalog velocity |
| Atmosphere | t7–t9 | `RequestSrv` leftovers |
| Lighting / post / atmosphere | b6 | `AnomalyLightingExtras` CB — a different object from geometry b6. Includes jitter + unjittered VP. |

```csharp
// ClientPlugin.Shaders.ShaderBindRegistry
RequestSrv("Lighting", "linearDepth");          // next free t6–t9
RequestSrv("Post.Tonemap", "historyColor", 6);  // explicit slot
RequestSrv("Atmosphere", "linearDepth");        // t7+ (t5 DensityLut, t6 velocity)
```

> **Caution — Unbind.** Anomaly clears extra RT/SRV after each pass. If you write your own Harmony anyway, you will leak state into Rich HUD. Don’t.

→ [[HLSL-cookbook|Sample velocity in lighting HLSL]]
