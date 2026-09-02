# Troubleshooting

In-game: Anomaly settings → Show Status. Also `SpaceEngineers.log` and Anomaly’s debug log. Compile errors include `pack=id`.

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Compile intercept: not live | Hook failed or assets not loaded | Confirm `LoadAssets` ran; Shaders folder next to the DLL. |
| Depth / shadows broken | Pack overlay added a target or failed a sentinel | Status `rolled-back=N`. Remove exclusive GBuffer overlay or fix HLSL. |
| Pack missing from Status | Register used `Plugin.Instance` or ran before Anomaly loaded | Register on static `ShaderPackRegistry` from `LoadAssets`. |
| Magenta debug overlay | `HistoryValid` false | Look around one frame; avoid huge camera cuts; wait after resize. |
| `historyColor` unavailable | First frame or copy failed | Expected until one `DrawGameScene` postfix copy. |
| Lighting inject compiles but samples black | SRV not bound / wrong stage name | Use `Inject/Lighting.hlsli`; `RequestSrv` if you need a non-velocity catalog texture. |
| Aurora-class ghosting with DLSS | Color after `Scheduler.Done`, no MVs | Owned pass + `ContributeVelocity` / `Reactive`. Overlay Atmosphere alone cannot fix it. |
| Atmosphere extras sample black | Bound at t5 or after `RenderEnd` | Use t6. Anomaly rebinds per planet. |
| Overlay ignored | Unknown file under a stage name | Match a mapped basename or use Keen-relative escape hatch. |
| Two packs, neither applies | Same overlay key | Fail closed. Split files or pick one owner. |

## Status fields that matter

Compile intercept live + include path. Shader packs / rolled-back. GBuffer attachments. Pass binds. Owned passes. Frame temporal (jitter / history). Camera velocity live. Owned buffers sizes. Velocity buffer WxH, convention, history valid. Catalog debug mode.

→ [[Your-first-pack|Back to pack setup]]
