# AETHER RIM — Stealth Minimalist Digital Watch Face

> **Engineered for Samsung Galaxy Watch 4 (Wear OS 3 / 4 / 5)**  
> 4 Outer Rim Slots (Watch Battery) · Top Radial Fan · 3 Middle Circular Complications · Live HH:MM:SS + Day/Date Below

---

## Design Concept & Radial Architecture

**AETHER RIM** maximizes the 450 × 450 circular AMOLED canvas with 8 customizable complication slots (the Watch Face Format maximum) and a bottom time-and-date block:

1. **Expanded Concentric Outer Ring**:
   - **Curved Rim Typography (`R = 209`)**: Both top (`CLOCKWISE`) and bottom (`COUNTER_CLOCKWISE`) labels sit cleanly near the screen edge (`10.5pt`), sharing the exact radial centerline (`dominant-baseline="central"`) for 100% upright left-to-right readability.
   - **Progress Tracks (`R = 192`)**: Quadrant progress arcs sit cleanly inside the curved text ring with cardinal sector dividers at 12, 3, 6, and 9 (`R = 188–217`).
   - **Watch Battery (Q4)**: Top-left (`277°–353°`) shows the watch battery across the full quadrant (`BATT 84%`).
   - **Inner Frame Ring (`R = 178`)**: Subtle dashed boundary enclosing the expanded interior (`356px` usable diameter).
2. **Interior Layout (Top-to-Bottom)**:
   - **Top Radial Fan (Slot 104)**: Annular sector `R = 60–170`, `304°–56°`, filling the whole upper region above the circles, with a `100°` gauge arc at `R = 132`, a curved title on the outer edge, and a large centered value (`AIR QUALITY · 24 GOOD` in preview / `WORLD_CLOCK` default in WFF).
   - **3 Middle Circular Complications (`cy = 225`, vertically centered, `r = 54px`, spanning the full inner width)**: Three `108 × 108px` sub-dial gauges (`cx = 109, 225, 341`) with `270°` open-bottom progress arcs (`HUM 48%`, `UV 03`, `WIND 14` in preview).
   - **Single-Line Time with Seconds (`y = 319`)**: `60pt` `HH:MM` paired with `36pt` live `:SS` seconds in Active mode (cleanly hidden in AOD to preserve minute-level refresh efficiency).
   - **Day / Date Below Time (`y = 362`)**: `THU · 03 DEC` centered directly beneath the time.
3. **Stealth Hollow AOD (< 3% OPR)**:
   - Ambient mode drops circular disc fills, track backgrounds, ambient glow, and live seconds, transitioning `HH:MM` into crisp `2.2px` hollow vector strokes on pure AMOLED `#000000`.

---

## Complication Slot Limit

Watch Face Format allows at most **8** `ComplicationSlot`s per scene (every format version, 1–5). An earlier design split Q4 into watch + phone battery (9 slots); the phone battery slot was removed so the face passes validation.

---

## Live Interactive Prototype

Open [`preview.html`](preview.html) in any browser to test:

- **6 Curated AMOLED Themes**: *Arctic Cyan*, *Sapphire Blue*, *Titanium Champagne*, *Phosphor Amber*, *Stealth Monochrome*, and *Matrix Emerald*.
- **Active vs. AOD Stealth Toggle**: Inspect the `< 2.4%` OPR hollow vector ambient state (seconds hidden in AOD).
- **24H / 12H Clock Format & Time Presets**: Test Live system time or presets (`10:42`, `00:08`, `19:54`) with live seconds.
- **Telemetry Scenarios**: Preview *Nominal*, *Low PWR*, *Charge*, and *Night* states across all 8 slots.
- **Hardware Framing**: Galaxy Watch 4 lugs, angled 2/4 o'clock buttons, and toggleable *Sapphire Sheen* vs. *Raw OLED*.

---

## Complication Slots Specifications

| Slot ID | Slot Name | Position / Bounds | Preview / Default |
| :--- | :--- | :--- | :--- |
| `100` | **Rim Q4 (Watch Battery)** | `277° – 353°` (CW), Text `R209`, Track `R192` | `WATCH_BATTERY` (`BATT 84%`) |
| `101` | **Rim Q1 (Top-Right)** | `7° – 83°` (CW), Text `R209`, Track `R192` | `NEXT_EVENT` (`14:30 TEAM REVIEW · 45M`) |
| `102` | **Rim Q2 (Bottom-Right)** | `173° – 97°` (CCW, Upright), Text `R209`, Track `R192` | `SUNRISE_SUNSET` (`SUNSET 18:42 · 3H 14M`) |
| `103` | **Rim Q3 (Bottom-Left)** | `263° – 187°` (CCW, Upright), Text `R209`, Track `R192` | `WEATHER` (`21°C CLEAR · H24 L16`) |
| `104` | **Top Radial Fan** | Sector `R 60–170`, `304°–56°` (gauge `R 132`) | `WORLD_CLOCK` / `AQI 24 GOOD · 1016 hPa` |
| `105` | **Middle Left Circle** | Center `(109, 225)`, `108 × 108px` (`r = 54`) | `CHANCE_OF_PRECIPITATION` / `HUM 48%` |
| `106` | **Middle Center Circle** | Center `(225, 225)`, `108 × 108px` (`r = 54`) | `UNREAD_NOTIFICATION_COUNT` / `UV 03` |
| `107` | **Middle Right Circle** | Center `(341, 225)`, `108 × 108px` (`r = 54`) | `STEP_COUNT` / `WIND 14` |
| **Core** | **Bottom Time & Day/Date** | Time `(225, 319)` (`60pt` + `36pt :SS`) · Date `(225, 362)` | `10:42:18` / `THU · 03 DEC` |

---

## Variant: AETHER RIM Glacier

`glacier.xml` (Gradle module `:glacier`, package `com.aetherrim.glacier`) is a second watch face with the **same layout**, restyled after a blue Wear OS look:
radial navy gradient background, segmented tick-bar gauges on the rim, fan and circles, navy/steel panels, outlined seconds, and a bold `THU 03` date. Glacier Blue is the default theme.

```powershell
.\gradlew.bat :glacier:assembleRelease   # -> glacier\build\outputs\apk\release\glacier-release.apk
```
Both faces can be installed side by side.

---

## Build & Install

The repo root `watchface.xml` is the single source of truth; the Gradle build copies it into `res/raw` automatically.

**Requirements:** JDK 17, Android SDK with `platforms;android-34` and `build-tools;34.0.0`.

```powershell
.\gradlew.bat :app:assembleRelease     # -> app\build\outputs\apk\release\app-release.apk
.\gradlew.bat :app:assembleDebug       # -> app\build\outputs\apk\debug\app-debug.apk
```

**Install on a Wear OS 5+ watch (e.g. Galaxy Watch 4):**
1. Watch: Settings → About watch → Software information → tap *Software version* 5×.
2. Settings → Developer options → enable **ADB debugging** and **Wireless debugging**.
3. Wireless debugging → **Pair new device**, then on the PC:
   ```
   adb pair <ip>:<pair-port> <code>
   adb connect <ip>:<port>
   adb install app-release.apk
   ```
4. Long-press the current watch face → swipe to the end → **+** → **AETHER RIM**.

**Validate** against the official [WFF validator](https://github.com/google/watchface):
```
java -jar wff-validator.jar 2 watchface.xml
```
