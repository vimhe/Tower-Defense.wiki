Welcome to the Tower-Defense wiki!

# TowerDefense Project: Resource Inventory and Game Configuration

**Project:** TD Floating Islands  
**Engine association:** Unreal Engine 5.5  
**Inventory snapshot:** 2026-10-24 (after the dead-code cleanup and the content move to `/Game/TowerDefense`)

This guide summarizes the checked-in project resources and the verified editor/code configuration points. Unreal asset counts are package-file counts, not counts of every object contained in a package.

## 1. Resource Inventory

### Content files

All content now lives under `Content/TowerDefense/` (matching the `/Game/TowerDefense/...` package root). Recursive file inventory under `Content/`:

| File type | Count | Notes |
|---|---:|---|
| `.uasset` | 216 | Unreal asset packages: Blueprints, materials, meshes, UI textures/fonts, VFX, audio and input assets |
| `.umap` | 1 | Unreal level package |
| `.wav` | 11 | Source audio for `Content/TowerDefense/Audio` (kept next to the imported assets for re-import) |
| **Total files** | **228** | |

The level is `Content/TowerDefense/Maps/L_TowerDefense.umap`. It is the only level in the project, and both `EditorStartupMap` and `GameDefaultMap` point at `/Game/TowerDefense/Maps/L_TowerDefense`.

There is no `Content/Data` folder any more: every DataTable (`DT_Tower`, `DT_Enemy`, `DT_EnemyWave`, `DT_Wave`, `DT_Card`, `DT_Relic`) has been removed. The `Content/Assets` source images and the widget-creation note are also gone.

### `.uasset` packages by folder

| Folder | Packages | Main contents |
|---|---:|---|
| `Content/TowerDefense/Audio` | 11 | `BGM_MainLoop` plus 10 synthesized sound effects (see "Audio" below) |
| `Content/TowerDefense/Input` | 11 | Enhanced Input actions and the `IMC_Game` mapping context |
| `Content/TowerDefense/Maps` | 1 | `L_TowerDefense` level (counted as the `.umap` above) |
| `Content/TowerDefense/Materials` | 56 | Environment master materials and instances |
| `Content/TowerDefense/Meshes` | 50 | Island, path, portal, build-pad and prop meshes |
| `Content/TowerDefense/TDDemo/Core` | 4 | `BP_TD_GameMode`, `BP_TD_PlayerController`, `BP_TD_CameraPawn`, `BP_TD_MapLayout` |
| `Content/TowerDefense/TDDemo/Enemies` | 5 | Enemy Blueprints derived from `AEnemyBase` |
| `Content/TowerDefense/TDDemo/Towers` | 4 | Tower Blueprints derived from `ATowerBase` |
| `Content/TowerDefense/TDDemo/UI` | 58 | `WBP_TD_HUD` (derived from `UWP_DemoHUD`), fonts and UI textures |
| `Content/TowerDefense/TDDemo/VFX` | 17 | Niagara system plus VFX materials and meshes |
| **Total** | **216** | Packages only; the `.umap` is counted separately |

`Content/Collections/` and `Content/Developers/` are present but contain no `.uasset` packages in this snapshot.

### Source, configuration and plugins

| Area | Files | Contents |
|---|---:|---|
| `Source/` | 62 | 29 headers, 28 `.cpp`, 3 `.cs` (module + target rules), 2 Python generator scripts |
| `Source/TowerDefense` | 28 | Core gameplay: game mode, player controller, camera pawn, map grid, tower/enemy, projectile, VFX, resource and wave systems, UI manager. Includes `TowerDefense.Build.cs` and the two `_gen*.py` generator scripts |
| `Source/TowerDefense/GAS` | 16 | Gameplay Ability System: abilities, attribute set, ability system component, gameplay tags |
| `Source/TowerDefense/UI` | 16 | Widget classes used by the UI manager and by enemies |
| `Config/` | 5 | Unreal `.ini` configuration files |
| Local plugins | 2 manifests | `Plugins/UnrealMCP/UnrealMCP.uplugin` and `Plugins/Developer/RiderLink/RiderLink.uplugin` |

Counts above exclude build output, caches and plugin vendored/dependency files. The plugin manifest count is not a count of all plugin source files.

### Hardcoded content paths in C++

These paths are compiled into the module, so moving the matching assets breaks them silently. Update them together with any content move:

- `Source/TowerDefense/UI/WP_DemoHUD.h` — `StyleTextureDir` (`/Game/TowerDefense/TDDemo/UI/Textures`), `TitleFontFacePath` and `BodyFontFacePath` (`/Game/TowerDefense/TDDemo/UI/Fonts/...`). `WP_DemoHUD::Tex()` builds `<StyleTextureDir>/<Name>.<Name>` and `LoadObject`s it, so the whole styled HUD depends on this directory.
- `Source/TowerDefense/TDAttackVFX.cpp` — 7 literal asset paths under `/Game/TowerDefense/TDDemo/VFX/` (ring/dome/shard/beam meshes, glow and soft materials, missile explosion Niagara system). `TDAttackVFX.h` exposes optional overrides for each of them.
- `Source/TowerDefense/TowerBase.cpp`, `TowerDefenseGameMode.cpp` and `TowerDefenseUIManager.cpp` — default audio references (`ConstructorHelpers::FObjectFinder`) under `/Game/TowerDefense/Audio/`. Every one of them has a matching `EditDefaultsOnly` `USoundBase*` property, so Blueprint overrides win over the compiled default.
- `Config/DefaultGame.ini` — `+DirectoriesToAlwaysCook=(Path="/Game/TowerDefense/TDDemo/UI")`.
- `Config/DefaultEngine.ini` — `EditorStartupMap` / `GameDefaultMap` = `/Game/TowerDefense/Maps/L_TowerDefense`.

### Active runtime chain

These are the classes the single level actually drives:

- `BP_TD_GameMode` (`ATowerDefenseGameMode`) at `/Game/TowerDefense/TDDemo/Core/` — the level's GameMode override. Its C++ constructor creates `UResourceSystem` and `UWaveManager`; it locates the grid, spawns/caches enemies and towers, and owns base health and gold.
- `BP_TD_PlayerController` (`ATowerDefensePlayerController`) — Enhanced Input, click-to-build and tower selection. The `UTowerDefenseUIManager` component lives on it and is looked up by the game mode with `FindComponentByClass`.
- `BP_TD_CameraPawn` (`AIsometricCameraPawn`) — spawned by the game mode.
- `BP_TD_MapLayout` (`AMapGridSystem`) — placed in the level; runs the fixed-layout path (paths plus `SM_BuildPad` build spots) and provides build/grid queries.
- `BP_Tower_*` (`ATowerBase`) and `BP_Enemy_*` (`AEnemyBase`) — resolved through `TowerClassMap` / `EnemyClassMap`.
- `WBP_TD_HUD` (`UWP_DemoHUD`) — created by the player controller from `HUDWidgetClass` at game start when `bUseSimpleControls` is enabled; the UI manager additionally creates `UWP_Main`, `UWP_BuildPanel`, `UWP_ContextPanel`, `UWP_TutorialOverlay`, `UWP_GameOver` and `UWP_PauseMenu` from Blueprint-assigned classes, and enemies use `UWP_EnemyHealthBar`.
- `AProjectileBase`, `ATDAttackVFX` and the `GAS` classes are used by towers for attacks.

### Audio

All music and sound effects are **synthesized from scratch** by `Tools/generate_audio.py` (oscillators + envelopes + noise, no sampled material), so there is no third-party license or attribution requirement. The script writes 11 `.wav` files into `Content/TowerDefense/Audio/`, which are imported as `SoundWave` assets; `BGM_MainLoop` has looping enabled.

| Asset | Trigger |
|---|---|
| `BGM_MainLoop` | Played once from `ATowerDefenseGameMode::BeginPlay`, looping (`BackgroundMusicVolume` default 0.45) |
| `SFX_Tower_Fire` | `ATowerBase::BroadcastTowerAttacked()` (GAS attack ability activated) |
| `SFX_Tower_Build` / `SFX_Tower_Upgrade` / `SFX_Tower_Sell` | `ATowerBase::PlayBuildSound/PlayUpgradeSound/PlaySellSound` |
| `SFX_Enemy_Death` | `ATowerDefenseGameMode::OnEnemyKilled`, throttled by `EnemyDeathSoundThrottle` (0.08 s) |
| `SFX_Wave_Start` / `SFX_Wave_Complete` | `HandleWaveStarted` / `HandleWaveCompleted` |
| `SFX_Victory` / `SFX_Defeat` | `ATowerDefenseGameMode::GameOver(bool bVictory)` |
| `SFX_UI_Click` | UI manager button handlers (build, upgrade, sell, speed toggle, pause) |

To change the sound: edit the synthesis parameters in `Tools/generate_audio.py`, re-run `python Tools/generate_audio.py`, then re-import the `.wav` files in the editor (right-click **Reimport** or delete and re-import). Keeping the `.wav` sources in the folder makes that step repeatable.

To swap in a library instead: any CC0 pack works (for example Kenney.nl "Interface Sounds" / "Music Jingles", or Freesound filtered to CC0). Import the files over `Content/TowerDefense/Audio/`, keep the same asset names, and re-enable looping on the music asset. Verify the license of every file you add — the current synthesized set has none.

### Removed subsystems

The following C++ classes were deleted because the level no longer uses them: `URoguelikeManager`, `AGridTileActor`, `URelicManager`, `UShopManager`, `UEventManager`, `UHeroSystem`, `UMapNodeSystem`, `UProceduralMapGenerator`, `UAudioManager`, `UTowerDefenseGameInstance`, `UTowerDefenseSaveGame`, `UTDAssetScanner` and `UWP_WaveInfo` (plus the earlier card subsystem). Their data-table and Blueprint references are stale; see the note in section 2.

## 2. Where to Configure the Game

### Choose the active map and GameMode first

The project startup and default game map in `Config/DefaultEngine.ini` are both:

`/Game/TowerDefense/Maps/L_TowerDefense`

To confirm which rules actually run:

1. Open the map in Unreal Editor.
2. Check **World Settings → GameMode Override** (it is `BP_TD_GameMode`).
3. Check **Project Settings → Maps & Modes** for the default GameMode.
4. Edit the defaults of the GameMode Blueprint actually selected there. The project contains multiple GameMode Blueprint candidates; do not assume a similarly named Blueprint is active without checking the map and project settings.
5. Compile and save `BP_TD_GameMode`: it still contains variables and graph nodes pointing at removed components (relic, shop, event, hero, map-node, map-generator, roguelike, card). Clean those up, otherwise the Blueprint fails to compile or logs "unknown property" warnings.

Most gameplay configuration is exposed as editable Blueprint properties or class maps. `Config/DefaultEngine.ini` and `Config/DefaultInput.ini` control engine/platform-level settings; they are not substitutes for setting the active GameMode and component defaults.

### Configure the GameMode

`ATowerDefenseGameMode` exposes these editor-facing properties in `Source/TowerDefense/TowerDefenseGameMode.h`:

- **Data:** `TowerDataTable`, `EnemyDataTable`, `WaveDataTable` (all optional; currently unassigned), `DefaultTowerClass`, `TowerClassMap`, `EnemyClassMap`.
- **Game State:** `StartingGold`, `MaxBaseHealth`.
- **Wave System:** `bUseDemoLevelWaves`, `DemoInitialWaveDelay`, `DemoWaveInterval`.

Suggested workflow:

1. Fill `TowerClassMap` with the Blueprint class for each `ETowerType`; fill `EnemyClassMap` with the Blueprint class for each `EEnemyType` used by waves. This is the primary path now that the tables are gone.
2. Set `DefaultTowerClass` as the tower-class fallback.
3. Assign `TowerDataTable` / `EnemyDataTable` / `WaveDataTable` only if you re-add tables with the matching row structures (`FTowerData`, `FEnemyData`, `FWaveConfig`). With no table assigned, the code falls back to the class maps and the enemy Blueprint defaults.
4. Set `StartingGold` to a non-negative value to override the resource system's starting balance. Leave it at `-1` to retain the `ResourceSystem` default (currently 200 gold).
5. Set `MaxBaseHealth` for the level (the C++ default is 10).
6. Keep `bUseDemoLevelWaves` **off** to load `WaveDataTable`. Turn it **on** to use the built-in 8-wave demo configuration; this takes precedence over `WaveDataTable` and uses the demo timing properties.

Tower configuration has two separate precedence rules:

- **Tower class:** `TowerClassMap` → `TowerDataTable` row's `TowerBlueprint` → `DefaultTowerClass`.
- **Tower build cost:** `TowerDataTable` row's `BuildCost` → mapped tower Blueprint's `BuildCost` → default `FTowerData` cost (100).

For wave spawning, the wave manager uses `EnemyClassMap`. A mapped Blueprint's defaults are used for its enemy type; without a class-map entry, the manager can fall back to its default enemy class and built-in stats. If no wave table is assigned, or it has no valid rows, the wave manager generates its default 10-wave setup.

### Edit tower and enemy classes

Because `Content/Data` has been removed, tower and enemy stats come from the Blueprint defaults plus these row structures in `Source/TowerDefense/TowerDefenseDataTypes.h`:

- **Tower — `FTowerData`:** tower type, display name, build cost, base damage, attack range, attack speed and optional tower Blueprint.
- **Enemy — `FEnemyData`:** enemy type, display name, health, movement speed, gold reward, base damage, flying and boss flags.

Ensure every entry in `TowerClassMap` is a child of `ATowerBase` and every entry in `EnemyClassMap` is a child of `AEnemyBase`. If you reintroduce a `DT_Tower`-style table, the GameMode accepts row names matching either the qualified enum name (for example `ETowerType::BottleCannon`) or the short enum name (`BottleCannon`); keep row names and enum values aligned.

### Configure the map layout

`BP_TD_MapLayout` (parent `AMapGridSystem`) is placed in the level and drives the fixed-layout path:

- `bUseFixedLayout` — enable it to use `FixedPathPoints` and the level's build pads instead of a random grid.
- `FixedPathPoints` — enemy movement path; the first point is the spawn and the last point is the base.
- `FixedBuildSpots` — manual build positions; with `bAutoCollectBuildPads` enabled, level StaticMeshActors whose mesh name contains `BuildPadMeshKeyword` (`SM_BuildPad` by default) are collected automatically.
- `BuildSpotSnapRadius` — maximum distance for snapping a click to a build position.

### Configure input

`Content/TowerDefense/Input/IMC_Game.uasset` (asset path `/Game/TowerDefense/Input/IMC_Game`) is the project's Enhanced Input Mapping Context. The player controller exposes `DefaultInputMappingContext` and individual `UInputAction` references in `TowerDefensePlayerController.h`; these references are initialized to null in C++. Assign `IMC_Game` and the matching action assets on the active player-controller Blueprint defaults for the Enhanced Input path to work.

`Config/DefaultInput.ini` also contains legacy axis/action mappings and the Enhanced Input component class settings. When changing controls, keep the mapping context, actions and controller references in sync; editing the legacy mappings alone does not populate the controller's Enhanced Input properties.

### Configure the UI

The UI manager creates its widgets from Blueprint-assigned classes (`MainHUDClass`, `BuildPanelClass`, `ContextPanelClass`, `TutorialOverlayClass`, `GameOverClass`, `PauseMenuClass`), and the player controller creates the HUD from `HUDWidgetClass` (`WBP_TD_HUD`). Assign the matching widget Blueprints on the active GameMode/Controller defaults; nothing is hardcoded in C++ beyond the styled-texture and font paths listed above.

### Engine and packaging settings

- `Config/DefaultEngine.ini` selects the startup/default map and contains Windows rendering settings. The current project enables mesh distance fields and uses DX12/SM6 settings; changing renderer settings can affect hardware requirements, shaders and lighting.
- `Config/DefaultGame.ini` includes `/Game/TowerDefense/TDDemo/UI` in **Directories to Always Cook**. If runtime-loaded assets are added outside that directory, review the packaging/cook rules so they are included in builds.
- Enabled project plugins and the engine association are listed in `TowerDefense.uproject`. Online subsystem and Steam integration have been removed from the code, project configuration and plugin list.

## 3. Validation Checklist

After editing configuration:

1. Compile and save the active GameMode/Controller/Pawn/MapLayout Blueprints; remove any node or variable still pointing at a deleted subsystem.
2. Confirm every `TowerClassMap` entry derives from `ATowerBase` and every `EnemyClassMap` entry derives from `AEnemyBase`.
3. Open the configured default map and inspect its World Settings GameMode override and the `BP_TD_MapLayout` build pads/paths.
4. Run the level in PIE; verify the starting gold/base health, tower class and build cost, enemy class mapping, wave count/timing/rewards, build-spot snapping, the styled HUD textures/fonts, audio (background loop plus the trigger table above) and input bindings.
5. Check the Output Log for missing Blueprint-class, Input Mapping Context, UI texture/font, audio asset or "MapGridSystem not found" warnings.

The inventory and counts in this guide describe the workspace snapshot on 2026-10-24 after the dead-code cleanup and the content move; update them after adding or removing project assets or source files.

