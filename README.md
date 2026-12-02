# Party Animals — Server Region Reset Bug (Root Cause & Fix)

**Symptom:**  
On PC (Steam), selecting a non-NA server region (e.g., `Global_Asia`) in the Server Select UI does not persist across game restarts. On the next launch, the client either reverts to the previous remote login region or falls back to `Global_UsEast` (North America).

This report documents the exact root cause observed in `Party Animals` (`GameAssembly.dll`, Nov 26, 2026 build) and provides the C# fix.

---

## 1. Summary of Root Causes

There are **two compounding bugs** in the `GatewayRegionConfig` / `SelectServerPaneUi` / `TrailBlazer` startup flow:

### Bug A: `SelectServerPaneUi.OnApplyButtonClick()` never updates `LocalGatewayRegionTimestamp`
When the player manually selects a server (e.g., Asia) and clicks **Apply**:
- `SelectServerPaneUi.OnApplyButtonClick()` calls:
  1. `GatewayRegionConfig.singleton.SetActualGatewayRegion(selectedRegion)`
  2. `GatewayRegionConfig.singleton.SetExpectedGatewayRegion(selectedRegion, save: true)`
- `SetExpectedGatewayRegion(rgn, save: true)` writes `"GatewayRegion"` to `LocalPlayerData`, **but never updates `m_LocalGateRegionTsMs` or `"LocalGatewayRegionTimestamp"`**.
- Across the entire binary, `GatewayRegionConfig.SetLocalGatewayRegionTimestamp(long tsMs)` is only called in one place (`TrailBlazer`), never when the user changes the server in `SelectServerPaneUi`.

On the next launch, `TrailBlazer.TryWorldAsync()` compares `GatewayRegionConfig.m_LocalGateRegionTsMs` against `m_GatewayLastLoginInfo.tsMs` (fetched from the backend):

```csharp
// Observed logic in TrailBlazer.<TryWorldAsync>d__70.MoveNext()
var prevRegion = GatewayRegionConfig.singleton.GetExpectedGatewayRegion();

if (m_GatewayLastLoginInfoFilled)
{
    long localTs = GatewayRegionConfig.singleton.m_LocalGateRegionTsMs;
    long remoteTs = m_GatewayLastLoginInfo.tsMs;

    // Because OnApplyButtonClick() never updated localTs,
    // localTs <= 0 or localTs <= remoteTs evaluates true!
    if (localTs <= 0 || (remoteTs > 0 && localTs <= remoteTs))
    {
        prevRegion = m_GatewayLastLoginInfo.rgn; // Overwrites user's local selection!
    }
}
```

As a result, the user's new local selection (`GatewayRegion`) is silently overridden by the older remote `m_GatewayLastLoginInfo.rgn`.

---

### Bug B: Uninitialized / Reset `GatewayRegion` falls back to `Unknown (-1)` → `DetectGatewayRegion()` → `Global_UsEast`
When `GatewayRegionConfig.LoadGatewayRegion()` runs at startup:
- It checks `LocalPlayerData.singleton.Platform()` for `"GatewayRegion"` (prefixed via `PrependBetaNamePrefix`).
- Also, `GatewayRegionConfig.TryInitialize()` exits early without calling `LoadGatewayRegion()` if `LocalPlayerData` is not yet in the expected state.
- If `"GatewayRegion"` is missing, fails validation, or `TryWorldAsync()` resets `prevRegion = GatewayRegionEnum.Unknown (-1)` (e.g. when `ForceShowWorldOnLaunchKey` / launch state check triggers), `GetActualGatewayRegion()` returns `GatewayRegionEnum.Unknown (-1)`.
- `TrailBlazer.TryWorldAsync()` then calls:
  ```csharp
  GatewayRegionConfig.DetectGatewayRegion(hasTimeout: false)
    -> GatewayRegions.GetFastestGlobalRegion(hasTimeout: false)
  ```
- Under timeout/packet-loss/routing variance during launch ping checks, `GetFastestGlobalRegion` / fallback selects `Global_UsEast (4)` (North America) instead of preserving the user's last saved selection.

---

## 2. Relevant Classes & Fields Reference

| Type | Member | Offset / Type | Notes |
|---|---|---|---|
| `GatewayRegionEnum` | `Cn = 0`, `Global_Asia = 1`, `Global_Europe = 2`, `Global_SouthAmerica = 3`, `Global_UsEast = 4`, `Global_Australia = 5`, `Unknown = -1` | `enum int` | Region identifiers |
| `GatewayRegionConfig` | `m_ActualRegion` | `0x14` (`GatewayRegionEnum`) | Active runtime region |
| `GatewayRegionConfig` | `m_ExpectedRegion` | `0x18` (`GatewayRegionEnum`) | Saved/expected region |
| `GatewayRegionConfig` | `m_LastSuccessLoginRegion` | `0x1C` (`GatewayRegionEnum`) | Last successful login region |
| `GatewayRegionConfig` | `m_LocalGateRegionTsMs` | `0x20` (`long`) | Local timestamp (`"LocalGatewayRegionTimestamp"`) |
| `SelectServerPaneUi` | `OnApplyButtonClick()` | — | Calls `SetActualGatewayRegion` & `SetExpectedGatewayRegion(..., true)`, omits `SetLocalGatewayRegionTimestamp` |
| `TrailBlazer` | `m_GatewayLastLoginInfoFilled` | `0x49` (`bool`) | Remote last-login info ready flag |
| `TrailBlazer` | `m_GatewayLastLoginInfo` | `0x50` (`(GatewayRegionEnum rgn, long tsMs)`) | Remote last-login tuple |
| `TrailBlazer` | `TryWorldAsync(bool manualSelectWorld)` | — | Overrides `prevRegion` with `m_GatewayLastLoginInfo.rgn` when `localTs <= remoteTs` |

---

## 3. Recommended Fix (C#)

### Fix 1: Update `LocalGatewayRegionTimestamp` whenever the user selects a server
In `GatewayRegionConfig.SetExpectedGatewayRegion(GatewayRegionEnum rgn, bool save = true)` (or inside `SelectServerPaneUi.OnApplyButtonClick()`), update and persist `LocalGatewayRegionTimestamp` with the current UTC Unix timestamp in milliseconds whenever `save == true`:

```csharp
public void SetExpectedGatewayRegion(GatewayRegionEnum rgn, bool save = true)
{
    m_ExpectedRegion = rgn;
    if (save && CheckInitialization())
    {
        var platformData = LocalPlayerData.singleton.Platform();
        platformData.SetString(PrependBetaNamePrefix(kGatewayRegionKey), rgn.ToString());

        // FIX: Record the local selection timestamp so TrailBlazer.TryWorldAsync()
        // recognizes that this local choice is newer than m_GatewayLastLoginInfo.tsMs.
        long nowMs = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
        SetLocalGatewayRegionTimestamp(nowMs);
    }
}
```

### Fix 2: Do not overwrite an explicit user-saved region with `m_GatewayLastLoginInfo` if `kGatewayRegionKey` exists
In `TrailBlazer.TryWorldAsync()`, only fall back to `m_GatewayLastLoginInfo.rgn` when no valid local region has been saved (`prevRegion == GatewayRegionEnum.Unknown`), or when `m_LocalGateRegionTsMs > 0` is strictly older than `m_GatewayLastLoginInfo.tsMs` (never treat `localTs == 0` as older than a remote record if `prevRegion != Unknown`):

```csharp
if (m_GatewayLastLoginInfoFilled && m_GatewayLastLoginInfo.rgn != GatewayRegionEnum.Unknown)
{
    long localTs = GatewayRegionConfig.singleton.GetLocalGatewayRegionTimestamp();
    if (prevRegion == GatewayRegionEnum.Unknown ||
        (localTs > 0 && m_GatewayLastLoginInfo.tsMs > localTs))
    {
        prevRegion = m_GatewayLastLoginInfo.rgn;
    }
}
```

### Fix 3: Ensure `GatewayRegionConfig.TryInitialize()` / `LoadGatewayRegion()` runs before `TryWorldAsync()`
Ensure `LocalPlayerData.singleton.Platform()` is initialized prior to `TrailBlazer.TryWorldAsync()` reading `GetExpectedGatewayRegion()`, so `LoadGatewayRegion()` never leaves `m_ExpectedRegion` as `Unknown (-1)` on startup.

---

## 4. Verification Checklist
1. Select **Asia** in Server Select and click **Apply** → verify `"GatewayRegion"` = `"Global_Asia"` and `"LocalGatewayRegionTimestamp"` > `0` in `LocalPlayerData`.
2. Restart the game → verify `TryWorldAsync()` keeps `Global_Asia` even if `m_GatewayLastLoginInfo` on another backend region has an older timestamp.
3. Verify switching from **Asia** to **Europe** (or **NA**) and restarting also persists the newly chosen region.
