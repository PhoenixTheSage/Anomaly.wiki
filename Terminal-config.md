# Terminal config

When [Rich HUD Master](https://steamcommunity.com/sharedfiles/filedetails/?id=1965654081) is in the world, Anomaly mirrors its Pulsar settings under the main terminal overlay as **Anomaly Shaders → Anomaly**. Packs and consumer plugins add their own pages beside that folder. Master is optional — the Pulsar MyGui dialog still works without it. Do not vendor a second Rich HUD client in a pack.

```
Anomaly Shaders
  ├── Anomaly
  │     ├── Settings            Pulsar options
  │     └── Velocity Debug      Visualization / probe page
  └── <your title>              One page per RequestPage(title)
```

> **Note — Reserved titles fail closed.** `Anomaly`, `Settings`, and `Velocity Debug` belong to the framework. Pick your pack or plugin display name so it sits beside **Anomaly**. The same title is idempotent (append more controls). Two packs should not share a title.

## Register without referencing Anomaly.dll

Call `RequestPage` from `LoadAssets` or `Init` on the **static** type. Instantiate order is not `DependencyIds`-sorted. Do not use `Plugin.Instance`.

```csharp
public void LoadAssets(IReadOnlyDictionary<string, string> assets)
{
    Type registry = null;
    foreach (var assembly in AppDomain.CurrentDomain.GetAssemblies())
    {
        registry = assembly.GetType("ClientPlugin.RichHud.TerminalConfigRegistry");
        if (registry != null)
            break;
    }

    var page = registry?.GetMethod("RequestPage")?.Invoke(null, new object[] { "My Shaders" });
    if (page == null)
        return;

    var t = page.GetType();
    t.GetMethod("Category")?.Invoke(page, new object[] { "Quality", "Runtime toggles" });
    t.GetMethod("Checkbox")?.Invoke(page, new object[]
    {
        "Enable bloom",
        (Func<bool>)(() => bloom),
        (Action<bool>)(v => { bloom = v; SaveMyConfig(); }),
        "Soft bloom after lighting.",
    });
    t.GetMethod("Dropdown")?.Invoke(page, new object[]
    {
        "Quality",
        typeof(Quality),
        (Func<object>)(() => quality),
        (Action<object>)(v => { quality = (Quality)v; SaveMyConfig(); }),
        "Preset for the fullscreen grade.",
    });
}
```

Use the non-generic `Dropdown(label, enumType, get, set, description)` from reflection. Persist your own config in the setter — Anomaly only saves `Config.Current`.

If Anomaly is missing, `GetType` is null and the pack is inert. If Master is not in the world, the page stays queued until the handshake succeeds.

## Builder

Well-known type: `ClientPlugin.RichHud.TerminalConfigRegistry`.

| Call | Role |
|------|------|
| `RequestPage(title)` | Create or return a sibling page on the **Anomaly Shaders** root. Empty / reserved titles return null (`LastError`). |
| `UnregisterPage(title)` | Hide a pack page. Reserved titles fail closed. Rich HUD cannot remove a page from the tree. |
| `RootName` | `"Anomaly Shaders"` |
| `FrameworkTitle` | `"Anomaly"` — folder that holds Settings and Velocity Debug |
| `StatusLine` | `pages=N (Settings, Velocity Debug, …)` |

`ITerminalConfigPage`: `Category`, `Checkbox`, `Slider`, `IntSlider`, `Dropdown` / `Dropdown<T>`, `Button`. Categories hold tiles of at most three controls.

## Do not

- Do not take a compile-time reference to Anomaly or RichHudFramework.
- Do not ship another Rich HUD client, or list Master as a Pulsar `DependencyId`, from a pack.
- Do not request `Anomaly`, `Settings`, or `Velocity Debug`.
- Do not hide the pack from Pulsar to “keep the list clean.” Packs are normal plugins that depend on Anomaly.

→ [[Your-first-pack|First pack]] · [[Compatibility]] · [[Troubleshooting]]
