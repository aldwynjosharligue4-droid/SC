# ⚡ Surge Client

A refined, lightweight PvP client mod for **Minecraft Java Edition 1.21.1** built on [Fabric](https://fabricmc.net/).

---

## Features

| Feature | Description |
|---|---|
| **Keystrokes HUD** | On-screen WASD, Space, LMB, RMB overlay — keys light up when pressed |
| **Performance HUD** | Real-time FPS (colour-coded) + frame-time in milliseconds |
| **CPS Counter** | Clicks-per-second via 1-second sliding window |
| **Combo Tracker** | Consecutive-hit counter with 3-second timeout |
| **Hit Flash** | Brief translucent red screen overlay on successful hit |
| **Custom Crosshair** | DOT / CROSS (gap) / CIRCLE styles replacing vanilla crosshair |
| **Toggle Sprint** | Press `R` to enable permanent sprint — no double-tap required |

---

## Requirements

| Tool | Version |
|---|---|
| Java JDK | 21+ |
| Gradle | 8.8+ (or use the bundled wrapper) |
| Minecraft | 1.21.1 |
| Fabric Loader | 0.16.5+ |
| Fabric API | 0.102.0+1.21.1 |

---

## Build Instructions

### 1. Prerequisites
Install **Java 21** (e.g. [Adoptium](https://adoptium.net/)) and ensure `java -version` reports 21.

### 2. Generate Gradle Wrapper (first-time only)
```bash
gradle wrapper
```

### 3. Build the Mod
```bash
# macOS / Linux
./gradlew build

# Windows
gradlew.bat build
```

The compiled `.jar` will be at:
```
build/libs/surge-client-1.0.0.jar
```

### 4. Install
Copy `surge-client-1.0.0.jar` into your Minecraft `mods/` folder alongside:
- `fabric-api-*.jar` ([download](https://modrinth.com/mod/fabric-api))

Launch Minecraft with the **Fabric** profile.

---

## Using IntelliJ IDEA (recommended)

1. Open the project folder in IntelliJ.
2. IntelliJ will auto-detect the Gradle project — click **Import**.
3. Run the `build` Gradle task from the Gradle panel, or open a terminal and run `./gradlew build`.

---

## Configuration

All feature flags live in `SurgeConfig.java`.  
Runtime keybindings are registered automatically — check **Options → Controls → Surge Client** in-game.

| Setting | Default | Description |
|---|---|---|
| `showKeystrokes` | `true` | Keystrokes overlay |
| `showPerformance` | `true` | FPS + frame-time HUD |
| `showComboCps` | `true` | CPS and combo counter |
| `toggleSprint` | `true` | Toggle-sprint enabled |
| `hitFlash` | `true` | Red screen flash on hit |
| `crosshairStyle` | `CROSS` | `VANILLA` / `DOT` / `CROSS` / `CIRCLE` |

---

## Version Note

> Minecraft Java Edition does not have a version numbered `1.21.10`.
> This mod targets **1.21.1** (the latest stable 1.21 release).
> To target a different version, update `minecraft_version`, `yarn_mappings`,
> and `fabric_version` in `gradle.properties`, then re-run `./gradlew build`.

---

## License
MIT
