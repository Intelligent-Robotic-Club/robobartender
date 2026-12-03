# ROBOBARTENDER

*Serve Perfect Drinks Instantly. Efficiently. Every Time.*

![Platform](https://img.shields.io/badge/platform-Arduino%20Mega%202560-00979D)
![Language](https://img.shields.io/badge/language-C%2B%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Automated drink dispenser firmware for the **Arduino Mega 2560**. Pick a flavor with a button, press Start, and the machine moves the glass past three servo stations, runs the pump for the chosen flavor, and returns to idle — driven by servos on a PCA9685 PWM driver, relays for the pumps, and a 16x2 I2C LCD for feedback.

> **Board note.** Earlier versions of this README said ESP32. The pin map in `bartender.ino` (relays on 6–8, buttons on 33–39 with `INPUT_PULLUP`) only works on a Mega 2560. On an ESP32, GPIO 6–8 belong to the SPI flash (the board will crash) and GPIO 34–39 have no internal pull-ups. See [Porting to ESP32](#porting-to-esp32) if you need it.

---

## Table of Contents

- [Overview](#overview)
- [Hardware](#hardware)
  - [Wiring](#wiring)
  - [Pinout](#pinout)
- [Getting Started](#getting-started)
- [First-Time Setup (Calibration)](#first-time-setup-calibration)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Tuning](#tuning)
- [Known Limitations](#known-limitations)
- [Improving the Project](#improving-the-project)
- [Porting to ESP32](#porting-to-esp32)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Robobartender is a single-sketch Arduino project for a three-flavor drink machine:

- **On-device UI** — three flavor buttons, one Start button, a 16x2 LCD. No app or serial console needed.
- **Glass carriage** — one servo swings the glass between stations; it moves one degree at a time so drinks don't spill.
- **Three servo stations** — fire in a fixed order on every cycle, for every flavor.
- **Three pumps** — one per flavor, switched by relays. Only the chosen flavor's pump runs.
- **Single file** — everything is in `bartender.ino`.

The LCD text is in Indonesian: *Kelapa* = coconut, *Melon* = melon, *Jeruk* = orange.

---

## Hardware

| Component | Qty | Notes |
|---|---|---|
| Arduino Mega 2560 (or clone) | 1 | Target board for the current pin map |
| PCA9685 16-ch PWM servo driver | 1 | I2C, default address `0x40` |
| Servo — glass carriage | 1 | PCA9685 channel 0. Use a strong, smooth servo (e.g. MG996R class) |
| Servo — stations 1–3 | 3 | PCA9685 channels 1–3 |
| Relay module, 3-channel, active-LOW | 1 | Switches the pumps |
| Pump (e.g. 12 V DC diaphragm pump) | 3 | One per flavor, food-safe tubing |
| 16x2 LCD with I2C backpack (PCF8574) | 1 | Address `0x27` (some are `0x3F`) |
| Push buttons (momentary) | 4 | 3 flavor + 1 Start |
| 5–6 V power supply for servos | 1 | ≥ 3 A; more for metal-gear servos |
| Pump power supply (e.g. 12 V) | 1 | Rated for all pumps |
| 1N4007 diodes | 3 | Flyback diode across each DC pump |
| Power switch for the pump supply | 1 | Acts as your emergency stop (see [Usage](#usage)) |

### Wiring

| From | To |
|---|---|
| Mega 5V, GND, SDA 20, SCL 21 | LCD backpack VCC, GND, SDA, SCL |
| Mega 5V, GND, SDA 20, SCL 21 | PCA9685 VCC, GND, SDA, SCL |
| Servo PSU + / − (5–6 V) | PCA9685 `V+` / GND terminal block |
| Servos | PCA9685 headers 0–3 (brown/black = GND) |
| Mega 39, 37, 35, 33 | One leg of each button; other leg to GND |
| Mega 6, 7, 8 | Relay module IN1, IN2, IN3 |
| Mega 5V / GND (or a separate 5 V) | Relay module VCC / GND |
| Pump PSU + → relay COM; relay NO → pump + | Pump − → pump PSU − |

Rules that matter:

- **Common ground.** Mega GND, servo PSU GND, and relay module GND must be connected. Pump PSU ground only needs to meet the pumps (relay contacts isolate it).
- **Never power servos from the Mega 5 V pin.** Feed the PCA9685 `V+` terminal from the separate servo supply. Brown-outs from servos are the #1 cause of random resets.
- **Relays are assumed active-LOW** (most blue 5 V modules): `LOW` = pump on, `HIGH` = off. The firmware writes `HIGH` at boot.
- **Buttons** go between the pin and GND. No external resistors needed.
- Put a **flyback diode** (cathode to +) across each DC pump to reduce relay arcing and electrical noise.

### Pinout

| Signal | Mega pin | In code |
|---|---|---|
| Flavor 1 button — *Kelapa* | 39 | `btnRasa1` |
| Flavor 2 button — *Melon* | 37 | `btnRasa2` |
| Flavor 3 button — *Jeruk* | 35 | `btnRasa3` |
| Start button | 33 | `btnStart` |
| Relay 1 → pump 1 (Kelapa) | 6 | `relay1` |
| Relay 2 → pump 2 (Melon) | 7 | `relay2` |
| Relay 3 → pump 3 (Jeruk) | 8 | `relay3` |
| I2C SDA (LCD + PCA9685) | 20 | `Wire` |
| I2C SCL (LCD + PCA9685) | 21 | `Wire` |

| PCA9685 channel | Servo | Home angle |
|---|---|---|
| 0 | Glass carriage (`SERVO_GELAS`) | 90° |
| 1 | Station 1 (`SERVO_PUTAR1`) | 65° |
| 2 | Station 2 (`SERVO_PUTAR2`) | 10° |
| 3 | Station 3 (`SERVO_PUTAR3`) | 0° |

---

## Getting Started

### Prerequisites

- [Arduino IDE](https://www.arduino.cc/en/software) 2.x, or `arduino-cli`
- **Arduino AVR Boards** core (bundled with the IDE)
- Libraries (Library Manager):

| Library | Tested version | Purpose |
|---|---|---|
| `LiquidCrystal I2C` (Frank de Brabander) | 1.1.2 | LCD over I2C |
| `Adafruit PWM Servo Driver Library` | 3.0.2 | PCA9685 |
| `Adafruit BusIO` | 1.17.x | Dependency, installed automatically |

`Wire` ships with the core.

### Download

The Arduino IDE requires the folder name to match the sketch name (`bartender`), so clone into a folder called `bartender`:

```bash
git clone https://github.com/fathoni-tr/robobartender.git bartender
```

### Upload with the Arduino IDE

1. Open `bartender/bartender.ino`.
2. **Tools → Board → Arduino AVR Boards → Arduino Mega or Mega 2560**.
3. **Tools → Processor → ATmega2560 (Mega 2560)**.
4. **Tools → Port →** your board's COM port.
5. Click **Upload**.

### Upload with `arduino-cli`

```bash
arduino-cli core install arduino:avr
arduino-cli lib install "LiquidCrystal I2C" "Adafruit PWM Servo Driver Library"
arduino-cli compile --fqbn arduino:avr:mega bartender
arduino-cli upload  --fqbn arduino:avr:mega -p COM3 bartender   # change COM3
```

---

## First-Time Setup (Calibration)

Do this once per machine, **with water, not drinks**, before serving anyone.

1. **Check the I2C bus.** Upload the *I2C scanner* example (File → Examples → Wire). You should see `0x27` (or `0x3F`) for the LCD and `0x40` for the PCA9685 (plus `0x70`, the PCA9685 all-call address — that's normal). Fix the address in the sketch if your LCD differs.
2. **Check servos without load.** Remove the servo horns, power up, let the servos go to their home angles, then fit the horns so the home position is mechanically correct (carriage centered, stations at rest).
3. **Check the travel.** Run one cycle with an empty glass. Make sure the carriage stops exactly under each station and nothing hits an end stop. If a servo buzzes at the end of its travel, it is stalling — reduce the angle. Adjust angles in `mulaiProses()`.
4. **Check the relays.** Press each flavor + Start with the pump tubes in a cup of water and confirm the right pump runs. If a pump runs at boot and stops during the cycle, your relay module is active-HIGH (see [Troubleshooting](#troubleshooting)).
5. **Calibrate the pour.** Prime every tube, then run each flavor into a measuring cup. Flow (ml/s) = volume ÷ 10 s. Set the pour time for the volume you want (see [Tuning](#tuning)).
6. **Write your numbers down** (angles, pour time, ml) in your fork or PR so they survive the next upload.

---

## Usage

### Power-on order

1. Turn on the Mega and servo supply. The servos snap to their home positions and the LCD shows `Robot Bartender` / `Pilih Rasa...` (*choose a flavor*).
2. **Then** switch on the pump supply. Powering pumps last (and switching them off before uploading new code) guarantees nothing pours while the Mega is booting, resetting, or being flashed.

### Serving a drink

1. Place an empty glass in the carriage at the home (center) position.
2. Press a flavor button. The LCD shows e.g. `Rasa: Kelapa` / `Tekan Start...` (*press Start*). You can change your mind by pressing another flavor button before Start.
3. Press **Start**. The LCD shows `Tunggu Ya...` (*please wait*).
4. **Keep hands away** while the cycle runs. It takes about **19 seconds** and **cannot be cancelled** from the buttons.
5. When the LCD shows `Selesai!` / `Nikmati minuman` (*done / enjoy*), take the glass. After about 1 s the machine is back at the idle screen and the selection is cleared.

Start does nothing until a flavor has been chosen.

### Emergency stop

The firmware has no stop button. If something goes wrong, **switch off the pump supply** (stops liquid immediately) and then unplug the servo supply. Keep that switch within reach.

### After use

- Run each pump with clean water for a few seconds to flush syrup out of the tubes.
- Switch off pumps first, then the Mega and servos.
- Don't leave sugary liquids in the tubes overnight.

---

## How It Works

The sketch is a simple loop: `loop()` polls the four buttons; a flavor button stores `pilihan` (1–3) and updates the LCD; Start with a valid selection calls `mulaiProses()`, which runs a blocking sequence:

| Step | Action | Time |
|---|---|---|
| 1 | Carriage `90° → 144°` (smooth, 10 ms/°) | ~0.6 s |
| 2 | Station 1 servo `65° → 120° → 65°` | 0.9 s |
| 3 | Carriage `144° → 30°` (smooth) | ~1.2 s |
| 4 | Station 2 servo `10° → 65° → 10°` | 0.9 s |
| 5 | Carriage `30° → 90°` (back to center) | ~0.6 s |
| 6 | Station 3 servo `0° → 55°`, wait | 1.1 s |
| 7 | Relay for the chosen flavor ON (`LOW`) | **10 s** |
| 8 | All relays OFF, drip wait | 2 s |
| 9 | Station 3 servo `55° → 0°` (smooth), wait | ~1.1 s |
| 10 | LCD `Selesai!`, then back to idle, `pilihan = 0` | 1 s |

Stations 1–3 fire on **every** cycle, regardless of flavor; only step 7 depends on the selected flavor.

Helpers:

- `angleToPulse(angle)` maps 0–180° to PCA9685 ticks 102–512 (≈ 0.5–2.5 ms at 50 Hz).
- `smoothMove(ch, from, to, stepDelay)` moves one degree per `stepDelay` ms.

---

## Tuning

| What | Where | Notes |
|---|---|---|
| Pour time | `delay(10000)` in `mulaiProses()` | One value for all flavors. Calibrate with a measuring cup |
| Carriage stop angles | `smoothMove(SERVO_GELAS, …)` calls | 144° (station 1), 30° (station 2), 90° (center) |
| Station servo angles | `setServo(SERVO_PUTARx, …)` calls | Must match the home angles in `setup()` |
| Carriage speed | last argument of `smoothMove` | Larger = slower and gentler. 10 ms/° is the current value |
| Servo pulse range | `map(ang, 0, 180, 102, 512)` | Narrow it if servos buzz at 0° or 180° |
| PWM frequency | `pwm.setPWMFreq(50)` | Keep 50 Hz for analog servos |
| LCD address | `LiquidCrystal_I2C lcd(0x27, 16, 2)` | `0x27` or `0x3F` |
| PCA9685 address | `Adafruit_PWMServoDriver(0x40)` | Change only if you soldered the address pads |
| Flavor names | `tampilPilihan("…")` calls in `loop()` | ≤ 10 characters (fits after `Rasa: ` on 16 columns) |

Time-based pouring is only as accurate as your pump: volume changes with supply voltage, tube length, and how full the bottle is. Recheck after changing any of these.

---

## Known Limitations

These are real behaviors of the current `bartender.ino`. Read them before improving the code.

| # | Limitation | Effect |
|---|---|---|
| 1 | Relay pins are set to `OUTPUT` before they are written `HIGH` | Relay inputs are driven `LOW` (ON) for a few microseconds at boot. Usually too short to click, but it is the wrong order for a safety output |
| 2 | Whole cycle is blocking (`delay()`) | No cancel, no emergency stop, buttons are ignored for ~19 s |
| 3 | No debounce / edge detection | Holding a flavor button redraws the LCD every 300 ms (flicker) |
| 4 | One pour time for all flavors | Different syrups/pumps pour different volumes |
| 5 | No glass detection | Machine pours even if no glass is present |
| 6 | No maximum pump-on safeguard | A future code bug could leave a pump running |
| 7 | Servos jump to home at power-on | First movement is not smooth; keep the glass out during boot |
| 8 | Stale comments | Comments say `90 -> 160`, `160 -> 20`, `servo putar 30 derajat`; actual values are 144°, 30°, 55° |

---

## Improving the Project

### The right workflow

1. **Branch per change.** `git checkout -b fix/relay-boot-glitch`. One concern per branch.
2. **Change one thing at a time** and keep pin numbers / PCA9685 channels unchanged unless that *is* the change (people have wired machines).
3. **Compile** — `arduino-cli compile --fqbn arduino:avr:mega bartender` — before every commit.
4. **Bench test** with water, pump supply on a switch, glass empty first. Then with a full glass.
5. **Write down what you tested** (hardware, liquid, measured ml) in the PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

### Recommended order

Do safety first, then structure, then features. Each step makes the next one easier.

#### 1. Fix the relay boot glitch (5 minutes, safety)

Write `HIGH` **before** switching the pin to output. On AVR, writing `HIGH` to an input only enables the pull-up, then `pinMode(OUTPUT)` keeps the level, so the relay never sees `LOW`:

```cpp
digitalWrite(relay1, HIGH);
pinMode(relay1, OUTPUT);
digitalWrite(relay2, HIGH);
pinMode(relay2, OUTPUT);
digitalWrite(relay3, HIGH);
pinMode(relay3, OUTPUT);
```

#### 2. Move all tunable values into one place (structure)

Replace scattered magic numbers with a flavor table and named constants, so calibration never requires reading the sequence:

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

With this, `loop()` iterates over `FLAVORS`, the pump step becomes `digitalWrite(FLAVORS[pilihan - 1].relayPin, LOW)`, and adding a flavor is one new line plus wiring. It also fixes limitation #4 (per-flavor pour time).

#### 3. Debounce buttons and react to presses, not holds (UX)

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

This removes the LCD flicker and the `delay(300)` in `tampilPilihan()`.

#### 4. Make the pour cancellable (safety)

Smallest useful step, still blocking but abortable:

```cpp
unsigned long t0 = millis();
digitalWrite(relayPin, LOW);
while (millis() - t0 < pourMs) {
  if (digitalRead(btnStart) == LOW) break;  // press Start again to stop
}
digitalWrite(relayPin, HIGH);
```

A firmware cancel is a convenience, **not** an emergency stop. Keep the hardware switch on the pump supply.

#### 5. Rewrite the sequence as a non-blocking state machine (structure)

Once 1–4 are done, replace `delay()` with `millis()` timing so the machine can read buttons and sensors at all times:

```cpp
enum State { IDLE, SELECTED, MOVE_TO_S1, STATION1, MOVE_TO_S2, STATION2,
             MOVE_HOME, STATION3, POURING, DRIP, RESET_S3, DONE };
State state = IDLE;
unsigned long stateStart = 0;

void enter(State s) { state = s; stateStart = millis(); }
unsigned long inState() { return millis() - stateStart; }
```

Each `loop()` advances the current state a little (one servo degree, or a time check) and returns immediately. Add a hard limit there too: if any relay has been `LOW` longer than, say, 30 s, switch everything off and show an error (limitation #6).

#### 6. Pour by volume, not by time (accuracy)

- **Load cell + HX711** under the glass: stop the pump at a target weight. Also gives you glass detection for free (limitation #5).
- **Flow sensor** (e.g. YF-S401) per line: count pulses to ml.
- Cheaper option for glass detection only: IR obstacle sensor or limit switch in the carriage.

#### 7. Nice-to-have

- `Serial.begin(115200)` and log every state change — makes debugging much easier.
- Cleaning mode: hold Start for 3 s at idle to run all pumps with water.
- Calibrate the PCA9685 clock for more accurate angles: `pwm.setOscillatorFrequency(27000000);` before `setPWMFreq(50)` (measure your board for best results).
- Store calibrated pour times in EEPROM so they can be changed from the buttons without re-uploading.
- Fix the stale comments (limitation #8) whenever you touch those lines.

---

## Porting to ESP32

Not supported by the current pin map. If you port it:

- Do **not** use GPIO 6–11 (SPI flash) for anything.
- GPIO 34–39 are input-only **without** internal pull-ups; use external 10 kΩ pull-ups, or move buttons to e.g. GPIO 25, 26, 27, 33.
- Use free outputs for relays, e.g. GPIO 18, 19, 23.
- I2C is GPIO 21 (SDA) / 22 (SCL) by default.
- ESP32 logic is 3.3 V; many 5 V relay modules need an opto/transistor stage or a 3.3 V-compatible module.
- `LiquidCrystal I2C` 1.1.2 declares `architectures=avr`; it usually works on ESP32 with a warning, or use a fork with ESP32 support.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| LCD backlight on, no text | Wrong I2C address (try `0x3F`), or turn the contrast pot on the backpack |
| LCD and servos both dead | SDA/SCL swapped or not on pins 20/21; run the I2C scanner |
| Mega resets when servos move | Servos powered from the Mega; use a separate supply on PCA9685 `V+` and share GND |
| Servos jitter at rest | Weak servo supply, long thin wires, or missing common ground |
| Servo buzzes / gets hot at a stop | Angle beyond its mechanical range; reduce the angle or narrow the pulse range |
| Pump runs at boot, stops during the cycle | Relay module is active-HIGH; invert every relay `digitalWrite`, or set the module jumper to low-level trigger |
| Pump never runs | Relay clicks? If yes, check pump supply and COM/NO wiring. If no, check relay VCC/GND/IN |
| Button does nothing | Button not wired to GND, or wrong pin; buttons on the Mega are 39, 37, 35, 33 |
| Upload fails | Board not set to *Arduino Mega or Mega 2560*, wrong COM port, or clone needs a CH340 driver |
| IDE says the sketch must be in a folder named `bartender` | Clone with `git clone … bartender` |
| Wrong volume poured | Recalibrate the pour time; check supply voltage and tube priming |

---

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

MIT — see [LICENSE](LICENSE).
