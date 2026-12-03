<div align="center">

# ROBOBARTENDER

**Serve perfect drinks. Instantly. Efficiently. Every time.**

A three-flavor drink machine on an Arduino Mega 2560 — pick a flavor, press Start, and it carries the glass, runs the pump, and serves.

[![Arduino Mega 2560](https://img.shields.io/badge/Arduino-Mega%202560-00979D?style=flat-square&logo=arduino&logoColor=white)](https://docs.arduino.cc/hardware/mega-2560/)
[![C++](https://img.shields.io/badge/C%2B%2B-single%20sketch-00599C?style=flat-square&logo=cplusplus&logoColor=white)](bartender.ino)
[![PCA9685](https://img.shields.io/badge/servo%20driver-PCA9685-555?style=flat-square)](https://www.adafruit.com/product/815)
[![License: MIT](https://img.shields.io/badge/license-MIT-2EA043?style=flat-square)](LICENSE)

</div>

> [!NOTE]
> Earlier versions of this README said **ESP32**. The pin map in `bartender.ino` (relays on 6–8, `INPUT_PULLUP` buttons on 33–39) only works on a **Mega 2560**. On an ESP32, GPIO 6–8 belong to the SPI flash and GPIO 34–39 have no internal pull-ups. See [Porting to ESP32](#porting-to-esp32).

## Highlights

|  |  |
|---|---|
| **On-device UI** | 3 flavor buttons, 1 Start button, 16x2 LCD. No app, no serial console. |
| **Spill-free carriage** | The glass servo moves one degree at a time instead of snapping. |
| **Three stations** | Three servo stations fire in a fixed order on every cycle. |
| **One pump per flavor** | Relays switch the pumps; only the chosen flavor runs. |
| **Single file** | All firmware lives in [`bartender.ino`](bartender.ino). |

The LCD speaks Indonesian: *Kelapa* = coconut, *Melon* = melon, *Jeruk* = orange.

## Quick Start

```bash
git clone https://github.com/fathoni-tr/robobartender.git bartender   # folder must be named "bartender"
arduino-cli core install arduino:avr
arduino-cli lib install "LiquidCrystal I2C" "Adafruit PWM Servo Driver Library"
arduino-cli compile --fqbn arduino:avr:mega bartender
arduino-cli upload  --fqbn arduino:avr:mega -p COM3 bartender      # change COM3
```

Prefer the Arduino IDE? Open `bartender/bartender.ino`, choose **Tools → Board → Arduino AVR Boards → Arduino Mega or Mega 2560**, **Processor → ATmega2560**, pick the port, and click **Upload**.

> [!IMPORTANT]
> Run the [first-time calibration](#first-time-setup) with water before serving real drinks.

## Hardware

```mermaid
flowchart LR
    BTN["4 buttons<br/>pins 39 · 37 · 35 · 33"] --> MEGA["Arduino Mega 2560"]
    MEGA -- "I2C · SDA 20 / SCL 21" --> LCD["LCD 16x2<br/>0x27"]
    MEGA -- "I2C · SDA 20 / SCL 21" --> PCA["PCA9685<br/>0x40"]
    PCA --> SG["ch 0 · glass carriage"]
    PCA --> ST["ch 1–3 · stations"]
    MEGA -- "pins 6 · 7 · 8" --> REL["3-ch relay<br/>active-LOW"]
    REL --> PUMP["3 pumps"]
    PSU1(["5–6 V servo supply"]) -.-> PCA
    PSU2(["pump supply, e.g. 12 V"]) -.-> REL
```

### Parts

| Component | Qty | Notes |
|---|:---:|---|
| Arduino Mega 2560 (or clone) | 1 | Target board for the current pin map |
| PCA9685 16-ch PWM servo driver | 1 | I2C, default address `0x40` |
| Servo — glass carriage | 1 | Channel 0. Strong, smooth servo (e.g. MG996R class) |
| Servo — stations 1–3 | 3 | Channels 1–3 |
| Relay module, 3-channel, active-LOW | 1 | Switches the pumps |
| Pump (e.g. 12 V DC diaphragm) | 3 | One per flavor, food-safe tubing |
| 16x2 LCD + I2C backpack (PCF8574) | 1 | Address `0x27` (some are `0x3F`) |
| Push buttons (momentary) | 4 | 3 flavor + 1 Start |
| Servo power supply, 5–6 V | 1 | ≥ 3 A, more for metal-gear servos |
| Pump power supply | 1 | Rated for all pumps together |
| 1N4007 diode | 3 | Flyback diode across each DC pump |
| Switch on the pump supply | 1 | Your emergency stop |

### Wiring

| From | To |
|---|---|
| Mega 5V · GND · SDA 20 · SCL 21 | LCD backpack VCC · GND · SDA · SCL |
| Mega 5V · GND · SDA 20 · SCL 21 | PCA9685 VCC · GND · SDA · SCL |
| Servo supply + / − | PCA9685 `V+` / GND terminal block |
| Servos | PCA9685 headers 0–3 (brown/black = GND) |
| Mega 39 · 37 · 35 · 33 | One leg of each button; other leg to GND |
| Mega 6 · 7 · 8 | Relay IN1 · IN2 · IN3 |
| Mega 5V / GND (or a separate 5 V) | Relay VCC / GND |
| Pump supply + → relay COM; relay NO → pump + | Pump − → pump supply − |

> [!WARNING]
> **Never power the servos from the Mega 5 V pin**, and **connect all grounds** (Mega, servo supply, relay module). Servo brown-outs are the #1 cause of random resets.

- Relays are assumed **active-LOW**: `LOW` = pump on, `HIGH` = off. The firmware writes `HIGH` at boot.
- Buttons use the internal pull-ups — no resistors needed. A press reads `LOW`.
- Put a flyback diode (cathode to +) across each DC pump to reduce arcing and noise.

### Pinout

<table>
<tr><th>Mega pins</th><th>PCA9685 channels</th></tr>
<tr valign="top"><td>

| Signal | Pin | Code |
|---|:---:|---|
| Kelapa button | 39 | `btnRasa1` |
| Melon button | 37 | `btnRasa2` |
| Jeruk button | 35 | `btnRasa3` |
| Start button | 33 | `btnStart` |
| Pump 1 relay | 6 | `relay1` |
| Pump 2 relay | 7 | `relay2` |
| Pump 3 relay | 8 | `relay3` |
| I2C SDA | 20 | `Wire` |
| I2C SCL | 21 | `Wire` |

</td><td>

| Ch | Servo | Home |
|:---:|---|:---:|
| 0 | Glass carriage `SERVO_GELAS` | 90° |
| 1 | Station 1 `SERVO_PUTAR1` | 65° |
| 2 | Station 2 `SERVO_PUTAR2` | 10° |
| 3 | Station 3 `SERVO_PUTAR3` | 0° |

</td></tr>
</table>

## First-Time Setup

Do this once per machine, **with water, not drinks**.

1. **Scan the I2C bus.** Upload *File → Examples → Wire → i2c_scanner*. Expect `0x27` (or `0x3F`) for the LCD and `0x40` for the PCA9685 — `0x70` also appears, that's normal. Fix the LCD address in the sketch if needed.
2. **Align the servos.** Remove the horns, power up so the servos go home, then fit the horns so the carriage is centered and the stations are at rest.
3. **Check travel.** Run one cycle with an empty glass. The carriage must stop exactly at each station. A servo that buzzes at a stop is stalling — reduce that angle in `mulaiProses()`.
4. **Check the relays.** Put the pump tubes in a cup of water and test each flavor. If a pump runs at boot and stops during the cycle, your relay module is active-HIGH (see [Troubleshooting](#troubleshooting)).
5. **Calibrate the pour.** Prime the tubes and pour each flavor into a measuring cup. Flow (ml/s) = volume ÷ 10 s. Set the pour time for the volume you want (see [Tuning](#tuning)).
6. **Record your numbers** (angles, pour time, ml) so they survive the next upload.

## Usage

<table>
<tr>
<th>1 · Idle</th>
<th>2 · Flavor chosen</th>
<th>3 · Running ~19 s</th>
<th>4 · Done</th>
</tr>
<tr>
<td><pre>Robot Bartender
Pilih Rasa...  </pre></td>
<td><pre>Rasa: Kelapa   
Tekan Start... </pre></td>
<td><pre>Tunggu Ya...   
               </pre></td>
<td><pre>Selesai!       
Nikmati minuman</pre></td>
</tr>
<tr>
<td>Machine ready.<br/><i>Choose a flavor.</i></td>
<td>Press another flavor to change.<br/><i>Press Start.</i></td>
<td>Hands off.<br/><i>Please wait.</i></td>
<td>Take the glass.<br/><i>Enjoy your drink.</i></td>
</tr>
</table>

1. **Power on** the Mega and servo supply first, **then** the pump supply. Switch pumps off before uploading new code, so nothing pours while the board boots or is being flashed.
2. **Place an empty glass** in the carriage at the center position.
3. **Press a flavor**, then **Start**. Start does nothing until a flavor is chosen.
4. **Wait** about 19 seconds. The cycle cannot be cancelled from the buttons.
5. **Take the glass** when the LCD shows `Selesai!`. After about a second the machine is idle again and the selection is cleared.

> [!CAUTION]
> The firmware has **no stop button**. If anything goes wrong, switch off the pump supply (liquid stops immediately), then unplug the servo supply. Keep that switch within reach.

> [!TIP]
> After use, run each pump with clean water for a few seconds, then switch off pumps first. Don't leave sugary liquids in the tubes overnight.

## How It Works

`loop()` polls the four buttons. A flavor button stores `pilihan` (1–3) and updates the LCD; Start with a valid selection calls `mulaiProses()`, which runs this blocking sequence:

| # | Action | Time |
|:---:|---|---:|
| 1 | Carriage `90° → 144°` (smooth, 10 ms/°) | ~0.6 s |
| 2 | Station 1 `65° → 120° → 65°` | 0.9 s |
| 3 | Carriage `144° → 30°` | ~1.2 s |
| 4 | Station 2 `10° → 65° → 10°` | 0.9 s |
| 5 | Carriage `30° → 90°` (center) | ~0.6 s |
| 6 | Station 3 `0° → 55°`, wait | 1.1 s |
| 7 | **Chosen flavor's relay ON** | **10 s** |
| 8 | All relays OFF, drip wait | 2 s |
| 9 | Station 3 `55° → 0°` (smooth), wait | ~1.1 s |
| 10 | LCD `Selesai!`, back to idle, `pilihan = 0` | 1 s |

Stations 1–3 fire on **every** cycle; only step 7 depends on the flavor.

- `angleToPulse(angle)` maps 0–180° to PCA9685 ticks 102–512 (≈ 0.5–2.5 ms at 50 Hz).
- `smoothMove(ch, from, to, stepDelay)` moves one degree per `stepDelay` ms.

## Tuning

| What | Where | Notes |
|---|---|---|
| Pour time | `delay(10000)` in `mulaiProses()` | One value for all flavors — calibrate with a measuring cup |
| Carriage stops | `smoothMove(SERVO_GELAS, …)` | 144° station 1 · 30° station 2 · 90° center |
| Station angles | `setServo(SERVO_PUTARx, …)` | Must match the home angles in `setup()` |
| Carriage speed | last argument of `smoothMove` | Larger = slower and gentler (now 10 ms/°) |
| Servo pulse range | `map(ang, 0, 180, 102, 512)` | Narrow it if servos buzz at 0° or 180° |
| PWM frequency | `pwm.setPWMFreq(50)` | Keep 50 Hz for analog servos |
| LCD address | `LiquidCrystal_I2C lcd(0x27, 16, 2)` | `0x27` or `0x3F` |
| PCA9685 address | `Adafruit_PWMServoDriver(0x40)` | Only if you soldered the address pads |
| Flavor names | `tampilPilihan("…")` in `loop()` | ≤ 10 characters to fit after `Rasa: ` |

Time-based pouring drifts with supply voltage, tube length, and bottle level — recheck after changing any of them.

## Known Limitations

Real behavior of the current `bartender.ino`, and which [roadmap](#improving-the-project) step fixes it.

| Limitation | Effect | Fixed by |
|---|---|:---:|
| Relay pins become `OUTPUT` before being written `HIGH` | Relays see `LOW` (ON) for microseconds at boot — wrong order for a safety output | 1 |
| One pour time for all flavors | Different syrups pour different volumes | 2 |
| No debounce / edge detection | Holding a flavor button redraws the LCD every 300 ms | 3 |
| Whole cycle uses `delay()` | No cancel, buttons ignored for ~19 s | 4 · 5 |
| No max pump-on time | A future bug could leave a pump running | 5 |
| No glass detection | Pours even without a glass | 6 |
| Servos jump to home at power-on | Keep the glass out during boot | — |
| Stale comments (`90 -> 160`, `160 -> 20`, `30 derajat`) | Actual values are 144°, 30°, 55° | 7 |

## Improving the Project

**Workflow:** one branch per change → change one thing → `arduino-cli compile --fqbn arduino:avr:mega bartender` → bench-test with water → describe the test in the PR. Don't renumber pins or PCA9685 channels unless that *is* the change. See [CONTRIBUTING.md](CONTRIBUTING.md).

| Step | Change | Why | Effort |
|:---:|---|---|:---:|
| 1 | Fix relay boot order | Safety | 5 min |
| 2 | Flavor table + named constants | Per-flavor pour time, easy calibration | 30 min |
| 3 | Debounced, edge-triggered buttons | No LCD flicker | 30 min |
| 4 | Cancellable pour | Stop a wrong pour | 15 min |
| 5 | `millis()` state machine + pump timeout | Responsive, safer | 2–3 h |
| 6 | Pour by volume (load cell / flow sensor) | Accurate, detects the glass | 1 day |
| 7 | Logging, cleaning mode, EEPROM, comments | Quality of life | varies |

Safety first, then structure, then features — each step makes the next easier.

<details>
<summary><b>Step 1 — Fix the relay boot order</b></summary>

Write `HIGH` before switching the pin to output. On AVR, `HIGH` on an input only enables the pull-up; `pinMode(OUTPUT)` then keeps that level, so the relay never sees `LOW`.

```cpp
digitalWrite(relay1, HIGH);
pinMode(relay1, OUTPUT);
digitalWrite(relay2, HIGH);
pinMode(relay2, OUTPUT);
digitalWrite(relay3, HIGH);
pinMode(relay3, OUTPUT);
```

</details>

<details>
<summary><b>Step 2 — Flavor table and named constants</b></summary>

```cpp
struct Flavor {
  const char *name;      // <= 10 chars for the LCD
  uint8_t buttonPin;
  uint8_t relayPin;
  unsigned long pourMs;  // calibrated per flavor
};

const Flavor FLAVORS[] = {
  {"Kelapa", 39, 6, 10000},
  {"Melon",  37, 7, 10000},
  {"Jeruk",  35, 8, 10000},
};
const uint8_t FLAVOR_COUNT = sizeof(FLAVORS) / sizeof(FLAVORS[0]);

const int CARRIAGE_HOME = 90;
const int CARRIAGE_STATION1 = 144;
const int CARRIAGE_STATION2 = 30;
const int CARRIAGE_STEP_MS = 10;
```

`loop()` then iterates over `FLAVORS`, the pump step becomes `digitalWrite(FLAVORS[pilihan - 1].relayPin, LOW)`, and adding a flavor is one line plus wiring.

</details>

<details>
<summary><b>Step 3 — Debounced, edge-triggered buttons</b></summary>

```cpp
struct Button {
  uint8_t pin;
  bool stable;           // debounced level
  bool lastRead;
  unsigned long changedAt;
};

// Returns true once per press (falling edge with INPUT_PULLUP).
bool justPressed(Button &b) {
  bool r = digitalRead(b.pin);
  if (r != b.lastRead) {
    b.lastRead = r;
    b.changedAt = millis();
  }
  if (millis() - b.changedAt > 30 && r != b.stable) {
    b.stable = r;
    return r == LOW;
  }
  return false;
}

Button startBtn = {33, HIGH, HIGH, 0};
```

Removes the LCD flicker and the `delay(300)` in `tampilPilihan()`.

</details>

<details>
<summary><b>Step 4 — Cancellable pour</b></summary>

```cpp
unsigned long t0 = millis();
digitalWrite(relayPin, LOW);
while (millis() - t0 < pourMs) {
  if (digitalRead(btnStart) == LOW) break;  // press Start again to stop
}
digitalWrite(relayPin, HIGH);
```

A firmware cancel is a convenience, **not** an emergency stop — keep the hardware switch.

</details>

<details>
<summary><b>Step 5 — Non-blocking state machine with pump timeout</b></summary>

```cpp
enum State { IDLE, SELECTED, MOVE_TO_S1, STATION1, MOVE_TO_S2, STATION2,
             MOVE_HOME, STATION3, POURING, DRIP, RESET_S3, DONE };
State state = IDLE;
unsigned long stateStart = 0;

void enter(State s) { state = s; stateStart = millis(); }
unsigned long inState() { return millis() - stateStart; }
```

Each `loop()` advances the current state a little (one servo degree, or a time check) and returns immediately. Add a hard limit: if any relay has been `LOW` longer than, say, 30 s, switch everything off and show an error.

</details>

<details>
<summary><b>Step 6 — Pour by volume</b></summary>

- **Load cell + HX711** under the glass: stop at a target weight, and detect a missing glass for free.
- **Flow sensor** (e.g. YF-S401) per line: count pulses to ml.
- **Glass detection only:** IR obstacle sensor or limit switch in the carriage.

</details>

<details>
<summary><b>Step 7 — Quality of life</b></summary>

- `Serial.begin(115200)` and log every state change.
- Cleaning mode: hold Start for 3 s at idle to run all pumps with water.
- More accurate angles: `pwm.setOscillatorFrequency(27000000);` before `setPWMFreq(50)` (measure your board for best results).
- Store calibrated pour times in EEPROM so they can be changed without re-uploading.
- Fix the stale comments whenever you touch those lines.

</details>

## Porting to ESP32

<details>
<summary>Not supported by the current pin map — notes if you port it</summary>

- Do **not** use GPIO 6–11 (SPI flash) for anything.
- GPIO 34–39 are input-only **without** internal pull-ups — add 10 kΩ pull-ups, or move buttons to e.g. GPIO 25, 26, 27, 33.
- Use free outputs for relays, e.g. GPIO 18, 19, 23.
- I2C defaults to GPIO 21 (SDA) / 22 (SCL).
- ESP32 logic is 3.3 V; many 5 V relay modules need a transistor/opto stage or a 3.3 V-compatible module.
- `LiquidCrystal I2C` 1.1.2 declares `architectures=avr`; it usually works on ESP32 with a warning, or use a fork with ESP32 support.

</details>

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| LCD backlight on, no text | Wrong I2C address (try `0x3F`), or adjust the contrast pot on the backpack |
| LCD and servos both dead | SDA/SCL swapped or not on pins 20/21 — run the I2C scanner |
| Mega resets when servos move | Servos powered from the Mega — use a separate supply on `V+` and share GND |
| Servos jitter at rest | Weak servo supply, long thin wires, or missing common ground |
| Servo buzzes / gets hot at a stop | Angle beyond its mechanical range — reduce it or narrow the pulse range |
| Pump runs at boot, stops during the cycle | Relay module is active-HIGH — invert the relay `digitalWrite`s, or set its jumper to low-level trigger |
| Pump never runs | Relay clicks → check pump supply and COM/NO. No click → check relay VCC/GND/IN |
| Button does nothing | Not wired to GND, or wrong pin (39, 37, 35, 33) |
| Upload fails | Board not *Arduino Mega or Mega 2560*, wrong port, or the clone needs a CH340 driver |
| IDE wants the sketch in a folder named `bartender` | Clone with `git clone … bartender` |
| Wrong volume poured | Recalibrate the pour time; check supply voltage and tube priming |

---

<div align="center">

[Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [MIT License](LICENSE)

</div>
