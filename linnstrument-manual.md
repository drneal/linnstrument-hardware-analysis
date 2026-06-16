---
title: "LinnStrument Firmware: Technical Reference Manual"
subtitle: "v2.3.4 — Arduino Due (SAM3X8E)"
author: "Dr. Neal Aggarwal"
date: "June 2026"
toc: true
toc-depth: 3
numbersections: true
geometry: margin=1in
fontsize: 11pt
---

---

# Power-On / Entry

## Overview

The LinnStrument firmware runs on an Arduino Due (Atmel SAM3X8E ARM Cortex-M3 processor, 84 MHz). On power-on, the Arduino runtime calls `setup()` in `linnstrument-firmware.ino`, which is the single authoritative entry point for all hardware initialisation.

## Model Detection (pin 38)

The first action taken is reading digital pin 38 to determine which hardware model is present. This must happen before anything else because the number of columns, the Z-bias tables, the calibration defaults, and the LED column mapping all differ between models.

```cpp
// linnstrument-firmware.ino — inside setup(), the /*!*/ critical block
pinMode(38, INPUT);
if (digitalRead(38) == HIGH) {
  LINNMODEL = 200;
  NUMCOLS = 26;
  NUMROWS = 8;
}
else {
  LINNMODEL = 128;
  NUMCOLS = 17;
  NUMROWS = 8;
}
```

`LINNMODEL`, `NUMCOLS`, and `NUMROWS` are global `byte` variables that every other subsystem reads. **Never hard-code the column or row count**; always use these variables.

## SPI Bus Initialisation

Three independent SPI channels are configured immediately after model detection, all using `SPI_MODE0`:

| Pin | Purpose                   | Clock Divider | Speed     |
|-----|---------------------------|---------------|-----------|
| 10  | LED column driver         | 4             | ~21 MHz   |
| 4   | Touch sensor mux (74HC595)| 4             | ~21 MHz   |
| 52  | TI ADS7883 12-bit ADC     | 4             | ~21 MHz   |

```cpp
SPI.begin(SPI_LEDS);
SPI.setDataMode(SPI_LEDS, SPI_MODE0);
SPI.setClockDivider(SPI_LEDS, 4);

SPI.begin(SPI_SENSOR);
SPI.setDataMode(SPI_SENSOR, SPI_MODE0);
SPI.setClockDivider(SPI_SENSOR, 4);
selectSensorCell(0, 0, READ_Z);

SPI.begin(SPI_ADC);
SPI.setDataMode(SPI_ADC, SPI_MODE0);
SPI.setClockDivider(SPI_ADC, 4);
```

## MIDI / Serial and DIN / USB Pin Setup

Two output pins control hardware routing multiplexers:

- **Pin 35** HIGH = serial (OS-update) mode; LOW = MIDI mode.
- **Pin 36** HIGH = USB MIDI; LOW = DIN-5 MIDI.

```cpp
// From the /*!*/ critical block — DO NOT MODIFY
pinMode(35, OUTPUT);
digitalWrite(35, HIGH);   // start in serial mode

pinMode(36, OUTPUT);
digitalWrite(36, LOW);    // enable DIN first to avoid junk data on USB startup
pinMode(36, OUTPUT);
digitalWrite(36, HIGH);   // then switch to USB
```

> **Warning:** Incorrectly modifying pin 35 or 36 routing logic can brick the device by making it impossible to return to normal operation mode.

## LED Output-Enable

Pin 37 controls the output-enable line of the two LED shift-register chips.

```cpp
pinMode(37, OUTPUT);
digitalWrite(37, HIGH);
```

## Sensor and Calibration Bootstrap

```cpp
initializeSensors();      // load model-specific Z_BIAS table
initializeCalibration();  // set model-specific X/Y cal defaults
initializeLeds();         // load COL_INDEX mapping for this model
```

### Sensor Initialisation (`ls_sensor.ino`)

`initializeSensors()` copies one of three hard-coded `Z_BIAS` pressure-correction tables into the active `Z_BIAS[MAXROWS][MAXCOLS]` array:

```cpp
void initializeSensors() {
  if (LINNMODEL == 200) {
    for (byte r = 0; r < MAXROWS; ++r)
      for (byte c = 0; c < MAXCOLS; ++c)
        Z_BIAS[r][c] = Z_BIAS_200_SEPTEMBER2014[r][c];
  }
  else if (LINNMODEL == 128) {
    for (byte r = 0; r < MAXROWS; ++r)
      for (byte c = 0; c < MAXCOLS; ++c)
        Z_BIAS[r][c] = Z_BIAS_128_SEPTEMBER2019[r][c];
  }

  Device.sensorSensitivityZ = DEFAULT_SENSOR_SENSITIVITY_Z;  // 75%
  Device.sensorLoZ    = DEFAULT_SENSOR_LO_Z;                 // 120
  Device.sensorFeatherZ = DEFAULT_SENSOR_FEATHER_Z;          // 80
  Device.sensorRangeZ   = DEFAULT_SENSOR_RANGE_Z;            // 648
}
```

### LED Initialisation (`ls_leds.ino`)

The physical LED wiring does not follow a simple sequential column order. The `COL_INDEX` array translates logical column numbers (0–25) to physical wire positions:

```cpp
void initializeLeds() {
  if (LINNMODEL == 200)
    for (byte i = 0; i < MAXCOLS; ++i) COL_INDEX[i] = COL_INDEX_200[i];
  else if (LINNMODEL == 128)
    for (byte i = 0; i < MAXCOLS; ++i) COL_INDEX[i] = COL_INDEX_128[i];
}
```

---

# Startup Mode Selection

After the hardware is initialised, `setup()` reads the touch surface to determine which operating mode to enter. Row 0 (the leftmost column, column 0) is treated as a set of "switch" buttons whose pressed state at startup selects the mode.

## Startup Pressure Check

A helper function reads a single row's Z pressure three times to let the ADC settle, then checks if it exceeds a threshold:

```cpp
boolean switchPressAtStartup(byte switchRow) {
  sensorCol = 0;
  sensorRow = switchRow;
  updateSensorCell();
  readZ(); readZ();
  unsigned short switchZ = readZ();
  if (switchZ > Device.sensorLoZ + 128) {
    return true;
  }
  return false;
}
```

## Firmware Update Mode

If the Global Settings button (row 0) is pressed alone at startup, the device enters firmware update mode:

```cpp
if (switchPressAtStartup(0)) {
  if (!switchPressAtStartup(2)) {        // Global only — firmware update
    operatingMode = modeFirmware;
    pinMode(35, OUTPUT); digitalWrite(35, HIGH);  // serial mode
    pinMode(36, OUTPUT); digitalWrite(36, HIGH);  // USB
    clearDisplay();
    adaptfont_draw_string(1, 0, LINNMODEL == 200 ? "FWUP" : "FWU", COLOR_RED);
    return;  // skip the rest of setup()
  }
}
```

In `modeFirmware`, `loop()` only calls `checkRefreshLedColumn()` — all touch and MIDI processing is halted. The host PC uploads a new binary via the Arduino serial-over-USB bootloader.

## Global Reset Mode

If both the Global Settings button (row 0) **and** the Switch 2 button (row 2) are pressed simultaneously at startup, a global reset is triggered:

```cpp
if (switchPressAtStartup(0) && switchPressAtStartup(2)) {
  globalReset = true;
  dueFlashStorage.write(0, 254);  // write sentinel byte to flash to signal reset
}
```

The actual reset happens later in `setup()`: `applySystemState()` detects the sentinel, erases all stored presets and projects, and restores factory defaults before saving them back to flash.

## Manufacturing Test Mode

Holding the Per-Split Settings button (row 7) at startup activates manufacturing test mode:

```cpp
if (switchPressAtStartup(7)) {
  operatingMode = modeManufacturingTest;
  Global.velocitySensitivity = velocityLow;
  Global.minForVelocity = 0;
  Global.maxForVelocity = 127;
  applyLimitsForVelocity();
  Global.pressureSensitivity = pressureLow;
  Device.serialMode = false;
  applySerialMode();
  Global.midiIO = 0;
  applyMidiIo();
  return;
}
```

In `modeManufacturingTest`, `loop()` calls `modeLoopManufacturingTest()` which lights up LEDs in response to raw sensor signals, enabling quality-control testing of each cell on the production line.

## Low Power Mode

Holding the Octave/Transpose button (row 4) at startup toggles low-power mode. The flag is stored persistently in flash:

```cpp
if (switchPressAtStartup(4)) {
  Device.operatingLowPower = true;
  Device.serialMode = false;
  storeSettings();
  cellTouched(0, 4, touchedCell);
}
```

Low-power mode adjusts three timing constants:

| Constant               | Normal | Low Power |
|------------------------|--------|-----------|
| `mainLoopDivider`      | 2      | 2         |
| `ledRefreshInterval`   | 333 µs | 250 µs    |
| `midiDecimateRate`     | 8000 µs| 12000 µs  |
| `midiMinimumInterval`  | 235 µs | 350 µs    |

## Normal Performance Mode

If no special button is held, `setup()` finishes, sets `operatingMode = modePerformance`, applies the stored configuration, and enables the main loop:

```cpp
operatingMode = modePerformance;
applyLedInterval();
applyMidiInterval();
applyMpeMode();
updateDisplay();
// ...
setupDone = true;
applySerialMode();
performContinuousTasks();
if (Device.sleepAnimationActive) playSleepAnimation();
```

---

# Main Loop

## Loop Dispatch (`linnstrument-firmware.ino`)

`loop()` is a simple dispatcher that selects among the three operating modes:

```cpp
void loop() {
  if (operatingMode == modePerformance) {
    modeLoopPerformance();
  }
  else if (operatingMode == modeManufacturingTest) {
    modeLoopManufacturingTest();
  }
  else if (operatingMode == modeFirmware) {
    checkRefreshLedColumn(micros());
  }
}
```

## Performance Mode Loop

`modeLoopPerformance()` is the heart of the firmware. It runs as fast as the processor allows, scanning one sensor cell per iteration and dispatching to touch handlers.

```cpp
inline void modeLoopPerformance() {
  if (displayMode == displayReset) {
    if (calcTimeDelta(millis(), lastReset) > 3000) {
      applySystemState();
      storeSettings();
      setDisplayMode(displayNormal);
      updateDisplay();
    }
  }
  else {
    TouchState previousTouch = sensorCell->touched;
    boolean canShortCircuit = false;

    if (previousTouch != touchedCell && previousTouch != ignoredCell &&
        sensorCell->isMeaningfulTouch()) {
      canShortCircuit = handleNewTouch();
    }
    else if (previousTouch == touchedCell && sensorCell->isActiveTouch()) {
      canShortCircuit = handleXYZupdate();
    }
    else if (previousTouch != untouchedCell && !sensorCell->isActiveTouch() &&
             sensorCell->isPastDebounceDelay()) {
      handleTouchRelease();
    }

    if (canShortCircuit) {
      sensorCell->shouldRefreshData();
      return;
    }
  }

  if (Device.operatingLowPower) delayUsec(25);

  if (cellCount % mainLoopDivider == 0) {
    performContinuousTasks();
  }

  nextSensorCell();
}
```

### Short-Circuit Optimisation

When `handleNewTouch()` or `handleXYZupdate()` return `true`, it means the touch is still evolving rapidly (e.g., velocity is still being calculated). The loop re-processes the same cell immediately by calling `shouldRefreshData()` and returning early, skipping `nextSensorCell()`. This reduces the per-note latency during the initial attack.

### Sensor Cell Scanning

The global variables `sensorCol`, `sensorRow`, `sensorCell`, and `sensorSplit` always point to the cell currently being processed. `nextSensorCell()` advances them in column-major order across the grid:

```cpp
// conveniently, the macro cell(col, row) expands to touchInfo[col][row]
#define cell(col, row)  touchInfo[col][row]
TouchInfo* sensorCell = &touchInfo[0][0];
```

### Time-Delta Macro

All timing comparisons use `calcTimeDelta` to correctly handle the 32-bit `micros()` counter overflow:

```cpp
#define calcTimeDelta(now, last)  (now < last ? now + ~last : now - last)
```

---

# Touch Processing

## Touch State Machine (`ls_handleTouches.ino`)

Each cell is represented by an entry in `TouchInfo touchInfo[MAXCOLS][MAXROWS]`. The `touched` field holds one of four states:

| State          | Meaning                              |
|----------------|--------------------------------------|
| `untouchedCell`  | No contact                          |
| `ignoredCell`    | Phantom touch — suppressed          |
| `transferCell`   | Cell being handed off in a slide    |
| `touchedCell`    | Active musical touch                |

### Registering Touch State Changes

`cellTouched()` updates the bitmask arrays that enable O(1) phantom and slide detection:

```cpp
void cellTouched(byte col, byte row, TouchState state) {
  if (state != untouchedCell && state != transferCell) {
    if (!(rowsInColsTouched[col] & (int32_t)(1 << row))) cellsTouched++;
    rowsInColsTouched[col] |= (int32_t)(1 << row);
    colsInRowsTouched[row] |= (int32_t)(1 << col);
  }
  else {
    if ((rowsInColsTouched[col] & (int32_t)(1 << row))) cellsTouched--;
    rowsInColsTouched[col] &= ~(int32_t)(1 << row);
    colsInRowsTouched[row] &= ~(int32_t)(1 << col);
  }
  cell(col, row).touched = state;
}
```

## Velocity Calculation (`ls_touchInfo.ino`)

Velocity is derived from the **slope of a linear regression** applied to the first four Z samples taken after initial contact. An artificial (0, 0) sample anchors the regression at the origin.

The regression constants that are known ahead of time:

```cpp
#define VELOCITY_SAMPLES       4
#define VELOCITY_ZERO_POINTS   1
#define VELOCITY_N             (VELOCITY_SAMPLES + VELOCITY_ZERO_POINTS)  // = 5
#define VELOCITY_SUMX          10    // 1+2+3+4 = 10 (plus implicit 0)
#define VELOCITY_SUMXSQ        30    // 1²+2²+3²+4² = 30
const int VELOCITY_SXX = (VELOCITY_N * VELOCITY_SUMXSQ) - VELOCITY_SUMX * VELOCITY_SUMX;
```

The velocity samples accumulate across two phases (the loop short-circuits to the same cell while velocity is calculating):

```cpp
static byte vcount1; static unsigned short velSumY1, velSumXY1;
static byte vcount2; static unsigned short velSumY2, velSumXY2;
```

The Z value is scaled from the raw 0–1016 range to the 0–127 MIDI range by `scale1016to127()`:

```cpp
inline byte scale1016to127(int v, boolean allowZero) {
  return constrain(((v * 10) + 40) / 80, allowZero ? 0 : 1, 127);
}
```

### Pressure Curves

Three non-linear velocity response curves (`Z_CURVE_LOW`, `Z_CURVE_MEDIUM`, `Z_CURVE_HIGH`) are stored as 1017-entry lookup tables. The curve formula is:

```
v(x) = (x*(2 - x) + x^0.2) / 2  [High curve]
v(x) = (x*(2.3-x) + x^0.23)/2.3 [Medium curve]
v(x) = (x*(2.8-x) + x^0.28)/2.8 [Low curve]
```

The appropriate table is indexed by the raw Z value to produce a perceptually uniform velocity response.

## Phantom Touch Detection (`ls_touchInfo.ino`)

The capacitive sensor can generate phantom touches when three corners of a rectangle are simultaneously touched — the fourth corner sees crosstalk. The bitmask arrays enable fast detection:

```cpp
boolean hasImpossibleX() {
  return Device.calibrated &&
    (sensorCell->calibratedX() < FXD_TO_INT(Device.calRows[sensorCol][0].fxdReferenceX
                                            - FXD_CALX_PHANTOM_RANGE) ||
     sensorCell->calibratedX() > FXD_TO_INT(Device.calRows[sensorCol][0].fxdReferenceX
                                            + FXD_CALX_PHANTOM_RANGE));
}
```

A touch is suppressed (`ignoredCell`) when its calibrated X falls outside the physically possible range for its column, which happens precisely when it is a phantom induced by a rectangular touch pattern.

## Slide Transfer (`ls_handleTouches.ino`)

Legato pitch slides across adjacent cells in a row are handled by copying the full musical state (note, channel, velocity, X history) from the source cell to the destination cell atomically:

```cpp
void transferFromSameRowCell(byte col) {
  TouchInfo* fromCell = &cell(col, sensorRow);

  sensorCell->lastTouch    = fromCell->lastTouch;
  sensorCell->initialX     = fromCell->initialX;
  sensorCell->initialColumn= fromCell->initialColumn;
  sensorCell->quantizationOffsetX = 0;
  sensorCell->note         = fromCell->note;
  sensorCell->channel      = fromCell->channel;
  sensorCell->velocity     = fromCell->velocity;
  sensorCell->slideTransfer = true;
  // ... (all remaining fields)
  noteTouchMapping[sensorSplit].changeCell(sensorCell->note,
                                           sensorCell->channel,
                                           sensorCol, sensorRow);

  fromCell->note    = -1;
  fromCell->channel = -1;
  // ... (clear source cell)
}
```

The condition for triggering a slide transfer checks that:
1. The two cells are in the same row and the same split.
2. Pitch slides (`sendX`) are enabled.
3. The X distance between the two cells is below `TRANSFER_SLIDE_PROXIMITY` (100 raw units).
4. There is not more than one touch on the same MIDI channel.

## Low Row Handling (`ls_lowRow.ino`)

Row 0 can be configured in one of eight special modes. It is identified by `isLowRow()`:

```cpp
inline boolean isLowRow() {
  if (sensorRow != 0) return false;
  if (Split[sensorSplit].lowRowMode == lowRowNormal) return false;
  if (Split[sensorSplit].ccFaders)   return false;
  if (Split[sensorSplit].sequencer)  return false;
  if (isStrummingSplit(sensorSplit)) return false;
  return true;
}
```

The eight modes and their behaviours:

| Mode                | MIDI Output                                   |
|---------------------|-----------------------------------------------|
| `lowRowNormal`      | Regular note row (no special behaviour)       |
| `lowRowSustain`     | Sustain pedal (CC 64)                         |
| `lowRowRestrike`    | Re-triggers held notes                        |
| `lowRowStrum`       | Strums notes held in the upper rows           |
| `lowRowArpeggiator` | Triggers/controls the arpeggiator             |
| `lowRowBend`        | Pitch bend or transpose via X position        |
| `lowRowCCX`         | Single CC from X position (hold or fader)     |
| `lowRowCCXYZ`       | Three independent CCs from X, Y, Z           |

State is tracked per-column and per-split in `lowRowColumnState[]` and `lowRowSplitState[]`.

## Switch Handling (`ls_switches.ino`)

Panel switches (column 0, rows 0–7) and foot switches (Arduino pins 33 and 34) share the same assignment mechanism. Each of the five switch slots (`SWITCH_FOOT_L`, `SWITCH_FOOT_R`, `SWITCH_SWITCH_1`, `SWITCH_SWITCH_2`, `SWITCH_FOOT_B`) is assigned one of 20 actions defined by `ASSIGNED_*` constants.

```cpp
void initializeSwitches() {
  footSwitchOffState[SWITCH_FOOT_L] = digitalRead(FOOT_SW_LEFT);
  footSwitchOffState[SWITCH_FOOT_R] = digitalRead(FOOT_SW_RIGHT);
  // ... zero all state arrays
}
```

The off-state is read at startup to support both normally-open and normally-closed foot switches transparently.

Dispatch:

```cpp
void doSwitchPressed(byte whichSwitch) {
  byte assignment = Global.switchAssignment[whichSwitch];
  if (!Global.splitActive || assignment == ASSIGNED_ALTSPLIT
      || !Global.switchBothSplits[whichSwitch]) {
    doSwitchPressedForSplit(whichSwitch, assignment, Global.currentPerSplit);
  }
  else {
    doSwitchPressedForSplit(whichSwitch, assignment, LEFT);
    doSwitchPressedForSplit(whichSwitch, assignment, RIGHT);
  }
}
```

## Note-Touch Mapping (`ls_noteTouchMapping.ino`)

`NoteTouchMapping noteTouchMapping[NUMSPLITS]` provides a reverse lookup from (note, channel) pairs back to physical cell coordinates. This is essential for the arpeggiator, which needs to find the cell pressing each arpeggiator note in order to read its current velocity.

The mapping is a doubly-linked list threaded through `NoteEntry mapping[128][16]`:

```cpp
struct NoteEntry {
  byte colRow;               // packed col:5 / row:3
  signed char nextNote;
  signed char previousNote;
  byte nextPreviousChannel;  // packed next:4 / previous:4

  inline boolean hasColRow(byte, byte);
  inline void setColRow(byte, byte);
  inline byte getCol();
  inline byte getRow();
  inline boolean hasTouch();
};
```

---

# Expression Engine

## Fixed-Point Mathematics

Because the Arduino Due does not use the FPU for small fractional calculations in this firmware, all expression calculations use 32-bit fixed-point arithmetic with 8 fractional bits (`FXD_` macros) or 4 fractional bits (`FXD4_` macros for larger values):

```cpp
#define FXD_FBITS        8
#define FXD_FROM_INT(a)  (int32_t)((a) << FXD_FBITS)
#define FXD_MAKE(a)      (int32_t)((a*(1 << FXD_FBITS)))

inline int FXD_TO_INT(int32_t a) {
  a = a + ((a & (int32_t)1 << (FXD_FBITS-1)) << 1);  // round instead of truncate
  return ((a) >> FXD_FBITS);
}

inline int32_t FXD_MUL(int32_t a, int32_t b) {
  int32_t t = a * b;
  t = t + ((t & (int32_t)1 << (FXD_FBITS-1)) << 1);
  return t >> FXD_FBITS;
}

inline int32_t FXD_DIV(int32_t a, int32_t b) {
  return ((int32_t)a << FXD_FBITS) / (int32_t)b;
}
```

## X Axis — Pitch / Slide (`ls_sensor.ino`, `ls_touchInfo.ino`)

### Raw X Reading

The sensor mux is configured for X mode, then after a settling delay (which shortens as Z pressure increases), the ADC is read via SPI:

```cpp
inline short readX(byte zPct) {
  selectSensorCell(sensorCol, sensorRow, READ_X);

  short d;
  if (zPct <= READX_FLATZONE) {
    d = READX_MAX_DELAY;         // 250 µs flat zone
  } else {
    d = READX_MAX_DELAY - (READX_RANGE_DELAY *
        min(zPct - READX_FLATZONE, READX_RANGE) / READX_RANGE);
  }

  delayUsec(d);
  return spiAnalogRead();
}
```

The delay shortens at higher pressures (up to 100 µs shorter) because heavily pressed fingers stabilise the X position faster.

### Calibrated X

`calibratedX()` applies the per-column calibration ratio stored in `Device.calRows`:

```cpp
short TouchInfo::calibratedX() {
  refreshX();
  int32_t fxdRawX = FXD_FROM_INT(currentRawX);
  // apply the calibration ratio
  return FXD_TO_INT(FXD_MUL(fxdRawX - Device.calRows[sensorCol][0].fxdMeasuredX,
                             Device.calRows[sensorCol][0].fxdRatio)
                   + Device.calRows[sensorCol][0].fxdReferenceX);
}
```

### Pitch Correction and Quantisation

Two behaviours help players hit notes accurately:

- **Pitch correct quantize** (`pitchCorrectQuantize`): on the initial touch, the pitch is snapped to the nearest semitone before any bend data is sent.
- **Pitch correct hold** (`pitchCorrectHold`): while a note is sustained, if the X rate of change falls below `fxdRateXThreshold`, the pitch gradually locks to the nearest semitone. Speed is configurable (`pitchCorrectHoldOff`, `Medium`, `Fast`, `Slow`).

The rate of change is tracked using an exponential moving average:

```cpp
sensorCell->fxdRateX = FXD_MUL(sensorCell->fxdRateX, FXD_CONST_3)
                       + FXD_FROM_INT(abs(sensorCell->calibratedX() - sensorCell->lastMovedX));
sensorCell->fxdRateX = FXD_DIV(sensorCell->fxdRateX, FXD_CONST_4);
```

## Y Axis — Timbre / CC74 (`ls_sensor.ino`)

Y represents the finger position within a cell along the shorter (vertical) axis.

```cpp
inline short readY(byte zPct) {
  selectSensorCell(sensorCol, sensorRow, READ_Y);

  short d;
  if (zPct <= READY_FLATZONE) {
    d = READY_MAX_DELAY;         // 200 µs
  } else {
    d = READY_MAX_DELAY - (READY_RANGE_DELAY *
        min(zPct - READY_FLATZONE, READY_RANGE) / READY_RANGE);
  }

  delayUsec(d);
  return spiAnalogRead();
}
```

Y can be expressed as:

| `expressionForY` value  | MIDI output                  |
|-------------------------|------------------------------|
| `timbrePolyPressure`    | Polyphonic Aftertouch        |
| `timbreChannelPressure` | Channel Pressure             |
| `timbreCC1`             | CC 1 (Modulation)            |
| `timbreCC74`            | CC 74 (Brightness, MPE default)|

When `relativeY` is enabled, Y is measured relative to where the finger first landed rather than as an absolute position.

### Y Calibration

The top and bottom limits of the Y axis vary between cells due to manufacturing tolerances. During calibration, min/max are measured for each of 9 sample columns across all 8 rows, and a ratio is stored in `Device.calCols[][]` (type `CalibrationY`):

```cpp
struct __attribute__ ((packed)) CalibrationY {
  unsigned short minY:12;
  unsigned short maxY:12;
  int32_t fxdRatio;
};
```

Default values for uncalibrated instruments:

```cpp
const short CALY_DEFAULT_MIN[MAXROWS] = {243, 781, 1299, 1810, 2281, 2718, 3187, 3599};
const short CALY_DEFAULT_MAX[MAXROWS] = {473, 991, 1486, 1965, 2449, 2925, 3401, 3851};
```

## Z Axis — Loudness / Pressure (`ls_sensor.ino`)

Z (pressure) drives both loudness and velocity.

```cpp
inline unsigned short readZ() {
  selectSensorCell(sensorCol, sensorRow, READ_Z);

  short rawZ;
  if (controlModeActive) {
    delayUsec(READZ_DELAY_CONTROLMODE);    // 50 µs
    rawZ = 4095 - spiAnalogRead();
  }
  else {
    if (sensorCol == 0) {
      delayUsec(READZ_DELAY_SWITCH);       // 24 µs (panel switch column)
    }
    else if (rowsInColsTouched[sensorCol]) {
      delayUsec(READZ_DELAY_SENSOR);       // 15 µs
    }

    rawZ = 4095 - spiAnalogRead();

    // second read if above threshold but no active touch yet
    if (rowsInColsTouched[sensorCol] == 0 &&
        rawZ > READZ_SETTLING_PRESSURE_THRESHOLD) {
      delayUsec(READZ_DELAY_SENSORINITIAL); // 14 µs
      rawZ = 4095 - spiAnalogRead();
    }
  }

  rawZ = rawZ * Device.sensorSensitivityZ / 100;
  rawZ = applyRawZBias(rawZ);
  return rawZ;
}
```

### Z Bias Correction

Every cell has a factory-measured capacitive baseline. The Z bias table normalises readings so that equal finger pressure produces equal Z output regardless of cell position:

```cpp
inline short applyRawZBias(short rawZ) {
  return (rawZ * Z_BIAS_MULTIPLIER) / Z_BIAS[sensorRow][sensorCol];
}
```

`Z_BIAS_MULTIPLIER` is 1400. Cells near the edges of the matrix have higher raw baseline values and are scaled down accordingly.

### Z Expression Modes

| `expressionForZ` value   | MIDI output            |
|--------------------------|------------------------|
| `loudnessPolyPressure`   | Polyphonic Aftertouch  |
| `loudnessChannelPressure`| Channel Pressure       |
| `loudnessCC11`           | CC 11 (Expression)     |

Z also supports 14-bit output when `ccForZ14Bit` is enabled and the selected CC number is in the range 0–31 (the MSB range), pairing with CC 32–63 for the LSB.

## Calibration System (`ls_calibration.ino`)

Calibration runs in two phases, interleaved with the main scan loop via `calibrationPhase`:

| Phase               | What is measured                                       |
|---------------------|--------------------------------------------------------|
| `calibrationRows`   | X positions across 4 horizontal rows at each column   |
| `calibrationCols`   | Y extremes in 9 sample columns                        |

The X calibration derives a ratio for each column that maps measured X positions to a theoretical uniform grid:

```cpp
int32_t calculateReferenceX(byte col) {
  if (col == 0) {
    return FXD_MUL(FXD_FROM_INT(-1), FXD_CALX_HALF_UNIT) + FXD_CALX_BORDER_OFFSET;
  }
  else if (col < NUMCOLS) {
    return FXD_MUL(FXD_CALX_FULL_UNIT, FXD_FROM_INT(col - 1));
  }
  else {
    return FXD_MUL(FXD_CALX_FULL_UNIT, FXD_FROM_INT(NUMCOLS - 1))
           - FXD_CALX_HALF_UNIT - FXD_CALX_BORDER_OFFSET;
  }
}
```

`FXD_CALX_FULL_UNIT` is 170.625 fixed-point (= 4095 / 24 columns), chosen so calibrated X values map directly to MIDI pitch bend at 48-semitone range.

Calibration data is CRC-verified on each boot:

```cpp
Device.calCrc;          // CRC32 of the calibration data block
Device.calCrcCalculated; // true if CRC has been calculated (absent in old firmware)
Device.calibrated;       // true if data came from an actual calibration run
Device.calibrationHealed;// true if the data was auto-corrected
```

---

# Continuous Background Tasks

## The `performContinuousTasks` Scheduler (`ls_rtos.ino`)

The firmware uses a cooperative micro-scheduler inside `performContinuousTasks()`. Every subsystem that needs periodic execution registers itself here. Static boolean guards prevent re-entrant calls:

```cpp
inline void performContinuousTasks(unsigned long nowMicros) {
  if (!setupDone || displayMode == displaySleep) return;

  static boolean continuousSerialIO = false;
  boolean ledsRefreshed = false;

  static boolean continuousRefreshLeds = false;
  if (!continuousRefreshLeds && !continuousSerialIO) {
    continuousRefreshLeds = true;
    ledsRefreshed = checkRefreshLedColumn(nowMicros);
    continuousRefreshLeds = false;
  }

  if (ledsRefreshed) {
    // piggy-back LED-rate tasks off of LED refresh tick
    checkStopBlinkingLeds(millis());
    checkTimeToRefreshTouchAnim(millis());
    checkLegendDisplayTimeout(millis());
    checkTimeToReadFootSwitches(nowMicros);
    checkRefreshGlobalSettingsDisplay(nowMicros);
    checkSleep(millis());
  }

  if (checkUpdateClock(nowMicros)) {
    performCheckAdvanceArpeggiator();
    performCheckAdvanceSequencer();
  }

  if (Device.serialMode) {
    handleSerialIO();
  }
  else {
    handleMidiInput(nowMicros);
    handlePendingMidi(nowMicros);
  }
}
```

### The `delayUsec` Replacement

Any code that needs a microsecond-precision delay **must** use `delayUsec()` instead of Arduino's `delayMicroseconds()`:

```cpp
inline void delayUsec(unsigned long delayTime) {
  unsigned long start = micros();
  unsigned long now = start;
  while (calcTimeDelta(now, start) < delayTime) {
    performContinuousTasks(now);
    now = micros();
  }
}
```

This ensures LEDs are refreshed and foot switches are polled even during the settling delays required between SPI reads.

## LED Refresh (`ls_leds.ino`)

### Multiplexed Column Refresh

LinnStrument's 208 RGB LEDs are arranged in a 26×8 matrix. Only one column of 8 RGB LEDs is powered at a time (duty cycle 1/26). The full refresh cycle therefore requires 26 SPI writes per frame.

Each column refresh sends 4 bytes over the LED SPI channel (pin 10):

```
Byte 0: column address (colAdr4Inv, colAdr4, colAdr3..0)
Byte 1: blue on/off bits for rows 7–0
Byte 2: green on/off bits for rows 7–0
Byte 3: red on/off bits for rows 7–0
```

The refresh timer fires at `ledRefreshInterval` (333 µs default; 250 µs low-power):

```cpp
inline boolean checkRefreshLedColumn(unsigned long now) {
  if (calcTimeDelta(now, prevLedTimerCount) > ledRefreshInterval) {
    refreshLedColumn(now);
    prevLedTimerCount = now;
    return true;
  }
  return false;
}
```

### LED Layer Compositing

Seven independent layers are composited on every refresh cycle:

| Layer index | `LED_LAYER_*` constant | Contents                        |
|-------------|------------------------|---------------------------------|
| 0           | `LED_LAYER_MAIN`       | Note lights, root, accent notes |
| 1           | `LED_LAYER_CUSTOM1`    | Custom LED pattern 1            |
| 2           | `LED_LAYER_CUSTOM2`    | Custom LED pattern 2            |
| 3           | `LED_LAYER_LOWROW`     | Low row CC/bend position        |
| 4           | `LED_LAYER_PLAYED`     | Touch animation overlays        |
| 5           | `LED_LAYER_SEQUENCER`  | Sequencer step indicators       |
| 6           | `LED_LAYER_COMBINED`   | Final composited output         |

Each cell's byte encodes both color and display state:
```
bits 6–4: color (0=off, 1=red, 2=yellow, 3=green, 4=cyan, 5=blue, 6=magenta, 7=black, 8=white...)
bits 2–0: CellDisplay (0=off, 1=on, 2=fastPulse, 3=slowPulse, 4=focusPulse)
```

Double-buffering prevents tearing:
```cpp
byte leds[2][LED_ARRAY_SIZE];
byte visibleLeds = 0;
byte bufferedLeds = 0;
#define ledBuffered(layer, col, row)  leds[bufferedLeds][layer*LED_LAYER_SIZE + row*MAXCOLS + col]
#define ledVisible(layer, col, row)   leds[visibleLeds] [layer*LED_LAYER_SIZE + row*MAXCOLS + col]
```

## Foot Switch Polling (`ls_switches.ino`)

Foot switches are polled every 20 ms (20,000 µs) via `checkTimeToReadFootSwitches()`:

```cpp
inline void checkTimeToReadFootSwitches(unsigned long now) {
  if (calcTimeDelta(now, prevFootSwitchTimerCount) > 20000) {
    checkFootSwitches();
    prevFootSwitchTimerCount = now;
  }
}
```

`checkFootSwitches()` reads the physical pins, compares against the startup off-state saved in `footSwitchOffState[]`, and calls `doSwitchPressed()` / `doSwitchReleased()` on state transitions.

## Arpeggiator (`ls_arpeggiator.ino`)

The arpeggiator advances one step per clock tick. The direction modes are:

| `ArpeggiatorDirection` | Behaviour                                      |
|------------------------|------------------------------------------------|
| `ArpUp`                | Ascending by pitch                             |
| `ArpDown`              | Descending by pitch                            |
| `ArpUpDown`            | Ascending then descending (ping-pong)          |
| `ArpRandom`            | Random note from the held set                  |
| `ArpReplayAll`         | All held notes simultaneously                  |

```cpp
void handleArpeggiatorNoteOff(byte split, byte notenum, byte channel) {
  if (Global.arpDirection == ArpReplayAll) {
    if (playingArpNote[split] != -1) {
      for (byte octave = 0; octave <= Global.arpOctave; ++octave) {
        midiSendNoteOff(split, getOctaveNote(octave, notenum), channel);
      }
    }
  }
  else if (isStrummedSplit(split)) {
    for (byte octave = 0; octave <= Global.arpOctave; ++octave) {
      midiSendNoteOff(split, getOctaveNote(octave, notenum), channel);
    }
  }
  else if (playingArpNote[split] == notenum && playingArpChannel[split] == channel) {
    midiSendNoteOff(split, getArpeggiatorNote(split, notenum), channel);
  }

  if (noteTouchMapping[split].noteCount == 0) {
    resetArpeggiatorState(split);
  }
}
```

The arpeggiator step tempo is a multiplier of the current clock rate (available values: 1/4, 1/8, 1/8 triplet, 1/16, 1/16 swing, 1/16 triplet, 1/32, 1/32 triplet, 1/64 triplet).

## Step Sequencer (`ls_sequencer.ino`)

Each split has an independent step sequencer. Data model:

```
SequencerProject
  └── StepSequencer sequencer[MAX_SEQUENCERS]     (2 sequencers)
        ├── SequencerPattern patterns[4]
        │     ├── StepData steps[32]
        │     │     └── StepEvent events[4]        (4 events per step)
        │     ├── SequencerStepSize stepSize
        │     ├── SequencerDirection direction
        │     ├── byte length (1–32 steps)
        │     ├── boolean swing
        │     └── boolean loopScreen
        └── byte seqDrumNotes[14]
```

`StepEvent` packs 6 bytes using manual bit manipulation to avoid compiler padding:

```
byte note:7;             // 0–127
byte duration:10;        // 1–768 in 24 PPQ ticks
byte velocity:7;         // 1–127
signed char pitchOffset:8; // ±96 semitones
byte timbre:7;           // 0–127
byte row:3;              // 1–7
```

Three view modes are available per split (`SequencerView`): `sequencerNotes`, `sequencerScales`, `sequencerDrums`.

## MIDI Clock (`ls_clock.ino`)

The clock subsystem maintains a 24 PPQ counter (`clock24PPQ`) sourced from either incoming MIDI or the internal timer:

```cpp
inline boolean checkUpdateClock(unsigned long now) {
  if (isSyncedToMidiClock()) {
    clockCount = getMidiClockCount();
    if (previousMidiClockCount == clockCount) return false;
    previousMidiClockCount = clockCount;
  }
  else {
    if (calcTimeDelta(now, prevClockTimerCount) <= 500) return false;
    prevClockTimerCount = now;

    unsigned long internalClockDelta = calcTimeDelta(now, lastInternalClockMoment);
    unsigned long clockUnit = INTERNAL_CLOCK_UNIT_BASE / FXD4_TO_INT(fxd4CurrentTempo);

    if (internalClockDelta >= clockUnit &&
        (internalClockDelta % clockUnit) < 10000) {
      lastInternalClockCount = (lastInternalClockCount + 1) % 24;
      lastInternalClockMoment += ((now - lastInternalClockMoment) / clockUnit) * clockUnit;
      updateGlobalSettingsFlashTempo(now);
      // ...
    }
  }
  // ...
}
```

`INTERNAL_CLOCK_UNIT_BASE = 2,500,000` µs (= 60,000,000 µs/min ÷ 24 PPQ). At 120 BPM, one tick = 20,833 µs.

Incoming MIDI clock averaging uses a fixed-point moving average over 6 samples to prevent jitter:

```cpp
const byte MIDI_CLOCK_SAMPLES = 6;
const int32_t FXD4_MIDI_CLOCK_SAMPLES = FXD4_FROM_INT(MIDI_CLOCK_SAMPLES);
```

## Serial I/O (`ls_serial.ino`)

When `Device.serialMode` is `true`, `handleSerialIO()` replaces MIDI I/O with a binary framing protocol used by the LinnStrument firmware upgrader tool. The protocol exchanges configuration structs between the host PC and the device, allowing settings to be preserved across firmware upgrades. This path is active only during OS updates and is never combined with normal MIDI operation.

---

# MIDI Output

## MIDI Transport Selection (`ls_midi.ino`)

```cpp
boolean isMidiUsingDIN() {
  return Global.midiIO == 0;
}

void applyMidiIo() {
  if (Device.serialMode) return;  // don't touch serial during OS update

  if (isMidiUsingDIN()) {
    digitalWrite(36, LOW);
    Serial.begin(31250);
    Serial.flush();
  }
  else {
    digitalWrite(36, HIGH);
    Serial.begin(115200);
    Serial.flush();
  }
  applyMidiInterval();
}
```

All MIDI bytes are queued in `midiOutQueue` (a 4096-byte ring buffer) and flushed by `handlePendingMidi()` which enforces the minimum inter-byte interval (`midiMinimumInterval`).

## MIDI Status Codes (`ls_midi.h`)

```cpp
enum MIDIStatus {
  MIDINoteOff            = B10000000,
  MIDINoteOn             = B10010000,
  MIDIPolyphonicPressure = B10100000,
  MIDIControlChange      = B10110000,
  MIDIProgramChange      = B11000000,
  MIDIChannelPressure    = B11010000,
  MIDIPitchBend          = B11100000,
  MIDISystemExclusive    = B11110000,
  MIDITimingClock        = B11111000,
  MIDIStart              = B11111010,
  MIDIContinue           = B11111011,
  MIDIStop               = B11111100,
  MIDIActiveSensing      = B11111110,
  MIDIReset              = B11111111
};
```

## Note On / Note Off

Notes are sent with duplicate-suppression: `lastValueMidiNotesOn[split][note][channel]` tracks whether a note is currently on, preventing duplicate note-ons and orphaned note-offs:

```cpp
byte lastValueMidiNotesOn[NUMSPLITS][128][16];
```

## Pitch Bend

Pitch bend is sent as a 14-bit value derived from calibrated X. The range is set by `bendRangeOption`:

| `BendRangeOption` | Semitones |
|-------------------|-----------|
| `bendRange2`      | ±2        |
| `bendRange3`      | ±3        |
| `bendRange12`     | ±12       |
| `bendRange24`     | ±24       |

A custom range (1–96 semitones) is also supported via `customBendRange`.

## MPE Support

When `Split[s].mpe` is `true`, the firmware follows the MPE specification. On activation, it sends:
1. An MPE Configuration message (RPN 6 on the master channel) declaring polyphony.
2. A pitch bend sensitivity RPN (RPN 0) on each member channel.

```cpp
void applyMpeMode() {
  for (byte s = 0; s < NUMSPLITS; ++s) {
    if (Split[s].mpe) {
      if (Split[s].midiChanMainEnabled) {
        midiSendMpeState(Split[s].midiChanMain, countMpePolyphony(s));
      }
      midiSendMpePitchBendRange(s);
    }
  }
}
```

## MIDI Channel Modes

Each split independently configures one of three channel allocation modes:

| `MidiMode`        | Behaviour                                                  |
|-------------------|------------------------------------------------------------|
| `oneChannel`      | All notes on one channel; only the focused cell sends XYZ  |
| `channelPerNote`  | Each new note gets its own channel from `ChannelBucket`    |
| `channelPerRow`   | Each row sends on a fixed channel (`midiChanPerRow` base)  |

`ChannelBucket` (in `ls_channelbucket.h`) implements a round-robin allocator that avoids reusing a channel until the note on that channel has been released.

## RPN and NRPN Handling

Incoming RPN and NRPN messages are decoded from the CC 6/38 (data entry) / CC 100/101 (RPN) / CC 98/99 (NRPN) sequence. The last received MSB/LSB pair is tracked:

```cpp
byte lastRpnMsb  = 127; byte lastRpnLsb  = 127;
byte lastNrpnMsb = 127; byte lastNrpnLsb = 127;
byte lastDataMsb = 0;   byte lastDataLsb = 0;
```

NRPN 245 specifically activates/deactivates User Firmware Mode.

## CC Fader Mode (`ls_faders.ino`)

When `Split[s].ccFaders` is `true`, the 8 rows become horizontal CC faders. Each row maps to `Split[s].ccForFader[row]`.

```cpp
void handleFaderTouch(boolean newVelocity, byte faderLeft, byte faderLength) {
  if (sensorCell->velocity) {
    unsigned short ccForFader = Split[sensorSplit].ccForFader[sensorRow];
    if (ccForFader > 128) return;

    short value = -1;
    if (faderLength == 0) {
      // single-cell toggle
      if (newVelocity) value = (ccFaderValues[sensorSplit][ccForFader] > 0) ? 0 : 127;
    }
    else {
      value = calculateFaderValue(sensorCell->calibratedX(), faderLeft, faderLength);
    }

    if (value >= 0) {
      ccFaderValues[sensorSplit][ccForFader] = value;
      preSendControlChange(sensorSplit, ccForFader, value, false);
      paintCCFaderDisplayRow(sensorSplit, sensorRow, faderLeft, faderLength);
    }
  }
}
```

---

# Display and Settings

## Display Mode Controller (`ls_displayModes.ino`)

The firmware defines over 40 display modes via the `DisplayMode` enum. The active mode is stored in the global `displayMode` variable.

```cpp
void setDisplayMode(DisplayMode mode) {
  boolean refresh = (displayMode != mode);
  if (refresh || displayModeStart == 0) {
    displayModeStart = millis();
  }
  displayMode = mode;
  if (refresh) updateDisplay();
}

void exitDisplayMode(DisplayMode mode) {
  if (displayMode == mode) {
    setDisplayMode(displayNormal);
  }
}
```

`updateDisplay()` dispatches to the appropriate painting function based on `displayMode`. Selected display modes:

| `DisplayMode` value            | Description                            |
|--------------------------------|----------------------------------------|
| `displayNormal`                | Live performance view                  |
| `displayPerSplit`              | Per-split settings panel               |
| `displayGlobal`                | Global settings panel                  |
| `displayCalibration`           | Calibration in progress                |
| `displaySequencerProjects`     | Sequencer project selection            |
| `displaySequencerDrum0107`     | Drum sequencer rows 1–7                |
| `displaySequencerColors`       | Sequencer color selection              |
| `displayCustomLedsEditor`      | Custom LED pattern editor              |
| `displaySleep`                 | Sleep/screensaver mode                 |
| `displayAnimation`             | Promo/Christmas animation              |

## Settings Panel (`ls_settings.ino`)

All settings changes flow through `ls_settings.ino`. The default audience messages illustrate the data structure:

```cpp
const char* defaultAudienceMessages[16] = {
  "LINNSTRUMENT", "APPLAUSE", "HA HA HA", "SINGER SUCKS",
  "WRONG NOTE",   "SMELLY NIGHTCLUB", "HELLO", "HELLO NEW YORK",
  "HELLO LOS ANGELES", "HELLO SAN FRANCISCO", "HELLO LONDON",
  "HELLO MUNICH", "HELLO BRUSSELS", "HELLO PARIS",
  "HELLO TOKYO",  "HELLO BARCELONA"
};
```

The settings hierarchy mirrors the on-device panel layout:

| Row in Global Settings | Setting Category       |
|------------------------|------------------------|
| 0 (`GLOBAL_SETTINGS_ROW`) | Global settings     |
| 1 (`SPLIT_ROW`)        | Split selection        |
| 2 (`SWITCH_2_ROW`)     | Switch 2 assignment    |
| 3 (`SWITCH_1_ROW`)     | Switch 1 assignment    |
| 4 (`OCTAVE_ROW`)       | Octave / transpose     |
| 5 (`VOLUME_ROW`)       | Volume / CC faders     |
| 6 (`PRESET_ROW`)       | Preset selection       |
| 7 (`PER_SPLIT_ROW`)    | Per-split settings     |

## Numeric Value Changes (`ls_numericDataChange.ino`)

Generic increment/decrement of numeric settings is handled by `numericDataChange()`. This function reads the X position of a touch and maps it to a change rate, enabling fine control at slow slide speeds and coarser changes at fast slides. It is called by the per-split and global settings displays whenever a setting cell is slid.

## Font and Animations

### Character Font (`ls_font.ino`)

A 4×7-pixel bitmap font is used to render text on the LED grid. Characters are encoded as 4 bytes per glyph (one per column). The `adaptfont_draw_string()` function renders an ASCII string at a given column and color.

### Touch Animations (`ls_touchanim.ino`)

When a note is played, one of several animation patterns can be displayed as `PlayedTouchMode`:

| Mode              | Pattern                          |
|-------------------|----------------------------------|
| `playedCell`      | Single cell lights               |
| `playedCrosses`   | Cross (+) pattern around touch   |
| `playedCircles`   | Ring around touch                |
| `playedStars`     | Star burst                       |
| `playedCurtains`  | Column wipe                      |
| `playedBlinds`    | Row wipe                         |
| `playedTargets`   | Expanding ring                   |
| `playedOrbits`    | Rotating dots                    |
| `playedUp/Down/Left/Right` | Directional sweep       |

Animations are advanced every 33 ms from `checkTimeToRefreshTouchAnim()`.

### Sleep Animation (`ls_promo.ino`)

Three sleep animation types are available (`SleepAnimationType`):

- `animationNone`: Black screen (display off).
- `animationStore`: Scrolling promo animation (used in store demos).
- `animationChristmas`: Christmas tree animation (7-frame LED sprite sequence).

```cpp
void playSleepAnimation() {
  switch (Device.sleepAnimationType) {
    case animationNone:      activateSleepMode();      break;
    case animationStore:     playPromoAnimation();     break;
    case animationChristmas: playChristmasAnimation(); break;
  }
}
```

Sleep is triggered by `checkSleep()` after `Device.sleepDelay` minutes of no touch activity:

```cpp
inline void checkSleep(unsigned long now) {
  if (Device.sleepActive && Device.sleepDelay > 0 &&
      displayMode != displayAnimation && displayMode != displaySleep &&
      calcTimeDelta(now, lastTouchMoment) > Device.sleepDelay * 60000) {
    playSleepAnimation();
  }
}
```

---

# Flash Persistence

## Storage Layout (`ls_extstorage.ino`)

Configuration is stored in the on-chip flash of the SAM3X8E via the `DueFlashStorage` library. The layout is:

```
Offset 0:          [1 byte] boot sentinel (254 = global reset requested)
Offset 4 (PROJECTS_OFFSET):
  [PROJECTS_MARKERS_SIZE bytes] version marker + 2×20 project index arrays
  [MAX_PROJECTS+1 × SINGLE_PROJECT_SIZE] up to 16 sequencer projects
Offset SETTINGS_OFFSET:
  [sizeof(Configuration)] full device + settings + 6 presets
```

The offsets are computed at compile time:

```cpp
const int PROJECTS_OFFSET = 4;
const int PROJECT_VERSION_MARKER_SIZE = 4;
const int PROJECT_INDEXES_COUNT = 20;
const int PROJECTS_MARKERS_SIZE = alignToByteBoundary(
    PROJECT_VERSION_MARKER_SIZE + 2 * PROJECT_INDEXES_COUNT);
const int SINGLE_PROJECT_SIZE = alignToByteBoundary(sizeof(SequencerProject));
const int ALL_PROJECTS_SIZE = PROJECTS_MARKERS_SIZE
    + (MAX_PROJECTS + 1) * SINGLE_PROJECT_SIZE;
const int SETTINGS_OFFSET = PROJECTS_OFFSET + alignToByteBoundary(ALL_PROJECTS_SIZE);
```

All sizes are aligned to 4-byte boundaries via `alignToByteBoundary()`.

## Configuration Struct

```cpp
struct Configuration {
  DeviceSettings device;           // calibration, sleep, serial mode, etc.
  PresetSettings settings;         // active global + both split settings
  PresetSettings preset[NUMPRESETS]; // 6 saved presets
  SequencerProject project;        // active sequencer project
};
Configuration config;
```

The convenience macros alias into this struct:

```cpp
#define Device   config.device
#define Global   config.settings.global
#define Split    config.settings.split
#define Project  config.project
```

## Versioned Migration

`ls_extstorage.ino` contains struct definitions for every historical firmware version (V1 through the current version). When loading from flash, the `version` byte in `DeviceSettings` determines which migration path to apply. This ensures settings are preserved across firmware upgrades.

Configuration history includes at least 14 versioned layouts, each adding or restructuring fields. The migration code applies transforms sequentially — V1 → V2 → ... → current.

## Saving and Loading

```cpp
void storeSettings();   // writes config to SETTINGS_OFFSET in flash
void loadSettings();    // reads config from flash, migrates if needed
void applyConfiguration(); // applies loaded config to runtime state
```

Calibration data integrity is verified with CRC32 on each load:

```cpp
uint32_t calCrc;           // stored CRC value
boolean calCrcCalculated;  // false on firmware versions before CRC was introduced
boolean calibrated;        // true only if calibration has been performed
```

---

# User Firmware Mode

## Overview (`ls_playbook.ino`)

User Firmware Mode exposes calibrated, normalised sensor data over MIDI, enabling custom software to treat LinnStrument as a 200-cell (or 128-cell) 3D controller without modifying the firmware. It is activated by sending NRPN 245 with value 1 on any MIDI channel.

```cpp
boolean userFirmwareActive = false;
boolean userFirmwareSlideMode[MAXROWS];
boolean userFirmwareXActive[MAXROWS];
boolean userFirmwareYActive[MAXROWS];
boolean userFirmwareZActive[MAXROWS];
```

When active, all standard firmware features (MIDI note mapping, pitch bend, arpeggiator, sequencer) are suspended. Only the Global Settings panel remains operable with a reduced feature set.

## Coordinate System

| Axis    | MIDI mapping                                                |
|---------|-------------------------------------------------------------|
| Rows    | MIDI channels 1–8 (row 1 = bottom = channel 1)             |
| Columns | Notes / CC numbers 0–25                                     |

## Cell Presses

```
Note On  → cell down, Note = column, Channel = row, Velocity = strike velocity
Note Off → cell up,   Note = column, Channel = row, Velocity = 0
```

## 3D Touch Data

Enabled per-row via MIDI CC:

```
CC 10 ch=row, value=1  → enable X data for that row
CC 11 ch=row, value=1  → enable Y data for that row
CC 12 ch=row, value=1  → enable Z data for that row
```

Data messages:

| Expression | MIDI message                                    | Range       |
|------------|-------------------------------------------------|-------------|
| Z          | Polyphonic Pressure, Note=col, Ch=row           | 0–127       |
| X MSB      | CC 0–25, Ch=row                                 | 14-bit MSB  |
| X LSB      | CC 32–57, Ch=row                                | 14-bit LSB  |
| Y          | CC 64–89, Ch=row                                | 0–127       |

The X 14-bit range maps from 0 (left edge) to 4265 (right edge).

## Slide Mode

Per-row slide tracking is enabled via `CC 9 ch=row, value=1`. When a finger slides between cells, the sequence is:

```
CC 119 value=source_col  → transition starting
Note On  target_col      → new cell
Note Off source_col, velocity=target_col  → old cell released
```

## Configuration Summary

```
NRPN 245    Enable/disable User Mode (0=off, 1=on)
CC 9        Slide mode per row
CC 10       X data per row
CC 11       Y data per row
CC 12       Z data per row
CC 13       Decimation rate in ms
CC 20       Column for LED color change
CC 21       Row for LED color change
CC 22       LED color value (0–6 = colors, 7+ = default)
```

## LED Control from User Mode

While in User Firmware Mode, an external application can control individual cell colors using the CC 20/21/22 triplet. This allows building custom UIs entirely from the host application without firmware modifications.