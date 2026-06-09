# Summer School Robotics with Arduino — Implementation Guide

A complete, step-by-step build guide for a six-week high-school robotics program.
By the end, each team will have built and programmed an autonomous Arduino robot car
that can avoid obstacles, follow a line, and (optionally) be driven over Bluetooth.

This document is written to be followed by an **instructor** preparing and running the
program, and is detailed enough that a motivated student could follow it too.

---

## Table of Contents

1. [Who this is for & how to use it](#1-who-this-is-for--how-to-use-it)
2. [Bill of Materials (BOM)](#2-bill-of-materials-bom)
3. [Software setup](#3-software-setup)
4. [Safety rules](#4-safety-rules)
5. [How to read the wiring diagrams](#5-how-to-read-the-wiring-diagrams)
6. [Master pin map (for the robot)](#6-master-pin-map-for-the-robot)
7. [Week 1 — Foundations](#week-1--foundations)
8. [Week 2 — Inputs & Sensors](#week-2--inputs--sensors)
9. [Week 3 — Motion & Actuators](#week-3--motion--actuators)
10. [Week 4 — Building the Robot](#week-4--building-the-robot)
11. [Week 5 — Making it Smart](#week-5--making-it-smart)
12. [Week 6 — Capstone & Showcase](#week-6--capstone--showcase)
13. [Troubleshooting appendix](#13-troubleshooting-appendix)
14. [Instructor notes](#14-instructor-notes)
15. [Glossary](#15-glossary)

---

## 1. Who this is for & how to use it

- **Format:** 6 weeks · 3 sessions/week · ~2 hours/session (~36 contact hours).
- **Cohort:** up to 24 students working in teams of two (12 robot kits).
- **Progression:** each week builds on the last. Weeks 1–3 teach the building blocks on
  a breadboard; Weeks 4–6 assemble those blocks into a working robot.
- **Each project below includes:** learning goals → components → a wiring table →
  an ASCII circuit diagram → the full Arduino sketch → expected behaviour → exercises.

> **Tip for the instructor:** copy each code block into the Arduino IDE and save it as a
> `.ino` file with the suggested name. Keep one folder per week.

---

## 2. Bill of Materials (BOM)

### Per-team build kit (one per team of two)

| # | Component | Qty | Notes |
|---|-----------|-----|-------|
| 1 | Arduino Uno R3 (or compatible) + USB-B cable | 1 | The "brain" |
| 2 | Solderless breadboard (half or full) | 1 | For Weeks 1–3 |
| 3 | Jumper wires (M-M and M-F) | ~40 | Assorted |
| 4 | LEDs (red/yellow/green) | 4–6 | 5 mm |
| 5 | Resistors 220 Ω | 6 | For LEDs |
| 6 | Resistors 10 kΩ | 2 | Pull-downs / dividers |
| 7 | Push buttons (tactile) | 2 | |
| 8 | Potentiometer 10 kΩ | 1 | |
| 9 | Ultrasonic sensor HC-SR04 | 1 | Distance |
| 10 | IR line-tracking sensor module | 2 | Line following |
| 11 | Servo motor SG90 | 1 | Sensor scanning |
| 12 | DC gear motors + wheels | 2 | "TT" motors |
| 13 | L298N motor driver board | 1 | Drives the 2 motors |
| 14 | 2-wheel (2WD) robot chassis + caster | 1 | |
| 15 | Battery holder + batteries (e.g. 4×AA or 2× 18650) | 1 | Motor power |
| 16 | HC-05 Bluetooth module *(optional)* | 1 | Remote control |

### Shared classroom equipment

Computers/laptops · 2–3 multimeters · screwdriver & tool kits · soldering iron
(supervised) · spare-parts box · labelled storage bins · projector.

---

## 3. Software setup

Do this once, on every computer, **before Week 1**.

1. **Download the Arduino IDE 2.x** from `https://www.arduino.cc/en/software` and install it.
2. **Connect the Arduino Uno** with the USB cable. The board's power LED should light up.
3. **Driver note (clones):** many low-cost Uno clones use a CH340 USB chip. If the board
   does not appear as a port, install the **CH340 driver** for your operating system.
4. In the IDE, select the board and port:
   - **Tools → Board → Arduino AVR Boards → Arduino Uno**
   - **Tools → Port →** the COM/`/dev/ttyUSB*`/`/dev/ttyACM*` that appears.
5. **Test it:** open **File → Examples → 01.Basics → Blink**, click **Upload (→)**.
   The tiny on-board LED should blink. ✅ Setup complete.

> **Libraries used in this guide:** `Servo` and `SoftwareSerial` are **built in** to the
> Arduino IDE — no extra downloads are required.

---

## 4. Safety rules

Post these on the wall and review them on Day 1.

- **Low voltage only.** We use 5 V logic and battery packs of ~5–8 V. Never connect
  Arduino projects to mains/wall electricity.
- **Power off before rewiring.** Disconnect USB and battery before changing connections.
- **Mind polarity.** Match **+** and **−** and **VCC/GND** exactly. Reversed power can
  destroy a board.
- **Soldering** (if used) is done only at the supervised station, with eye protection,
  on a heat-proof mat, in a ventilated area. Wash hands afterwards.
- **No short circuits.** Never connect **5V** directly to **GND**.
- **Motors can pinch.** Keep fingers, hair and cables away from wheels and gears when
  powered.
- **Tidy bench, safe bench.** Return components to labelled bins at the end of each session.

---

## 5. How to read the wiring diagrams

Each project gives a **connection table** (the source of truth) plus an **ASCII diagram**
as a quick visual. Symbols used:

```
 ───        wire
 ──[220Ω]── resistor (value labelled)
 ──►|──     LED  (the ►| points from + (anode) to − (cathode))
  ┬          junction / connection point
 GND        ground (0 V, the common "minus")
 5V         five-volt supply from the Arduino
```

**Golden rule:** every circuit needs a **common ground** — all the GND points
(Arduino, sensors, motor driver, battery) must be joined together.

---

## 6. Master pin map (for the robot)

These pins are used consistently across Weeks 4–6. Keep this table handy.

| Function | Arduino pin | Connects to |
|----------|-------------|-------------|
| Left motor speed (PWM)  | **D5 (ENA)** | L298N ENA |
| Left motor direction 1  | **D2 (IN1)** | L298N IN1 |
| Left motor direction 2  | **D4 (IN2)** | L298N IN2 |
| Right motor speed (PWM) | **D6 (ENB)** | L298N ENB |
| Right motor direction 1 | **D7 (IN3)** | L298N IN3 |
| Right motor direction 2 | **D8 (IN4)** | L298N IN4 |
| Ultrasonic trigger      | **D9 (TRIG)** | HC-SR04 TRIG |
| Ultrasonic echo         | **D10 (ECHO)** | HC-SR04 ECHO |
| Servo signal            | **D11** | SG90 signal (orange) |
| Left line sensor        | **A0** | IR module OUT |
| Right line sensor       | **A1** | IR module OUT |
| Bluetooth (optional)    | **D10/D11** | HC-05 (only when ultrasonic/servo not used) |

> PWM (analog-write capable) pins on the Uno are **3, 5, 6, 9, 10, 11**. We use **D5/D6**
> for motor speed so the others stay free.

---

# Week 1 — Foundations

**Learning goals:** understand a circuit, use a breadboard, navigate the Arduino IDE,
write and upload your first programs, and control digital outputs (LEDs).

**Key concepts:** voltage, current, ground, a complete circuit, `pinMode`,
`digitalWrite`, `delay`, why LEDs need a resistor.

---

## Project 1.1 — Blink (no wiring)

The classic first program. Uses the LED already built into the Uno (pin 13).

**Wiring:** none — just the USB cable.

```cpp
// 1.1_blink.ino — blink the on-board LED
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);   // LED_BUILTIN is pin 13 on the Uno
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH); // LED on
  delay(1000);                     // wait 1 second (1000 ms)
  digitalWrite(LED_BUILTIN, LOW);  // LED off
  delay(1000);                     // wait 1 second
}
```

**Expected behaviour:** the on-board LED blinks on/off every second.
**Exercise:** make it blink twice as fast, then make an SOS pattern (· · · — — — · · ·).

---

## Project 1.2 — External LED

Now we light an LED we wired ourselves. **The resistor is essential** — it limits current
so the LED is not destroyed.

**Components:** 1 LED, 1 × 220 Ω resistor, 2 jumper wires.

**Connection table**

| From (Arduino) | To | Then to |
|----------------|----|---------|
| D8 | 220 Ω resistor | LED long leg (anode, +) |
| LED short leg (cathode, −) | — | GND |

**Circuit diagram**

```
  Arduino
    D8 ──[220Ω]──►|──┐
                  LED │
   GND ───────────────┘
```

```cpp
// 1.2_external_led.ino
const int LED_PIN = 8;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(500);
  digitalWrite(LED_PIN, LOW);
  delay(500);
}
```

**Expected behaviour:** your external LED blinks every half-second.
**Troubleshooting:** if it never lights, the LED is probably reversed — swap its legs
(current only flows from anode to cathode).

---

## Project 1.3 — Traffic light

Three LEDs in sequence — an intro to ordering events in `loop()`.

**Components:** red/yellow/green LEDs, 3 × 220 Ω resistors.

**Connection table**

| LED | Arduino pin (via 220 Ω) | Cathode |
|-----|--------------------------|---------|
| Red | D8 | GND |
| Yellow | D9 | GND |
| Green | D10 | GND |

**Circuit diagram**

```
  D8  ──[220Ω]──►|── GND     (RED)
  D9  ──[220Ω]──►|── GND     (YELLOW)
  D10 ──[220Ω]──►|── GND     (GREEN)
```

```cpp
// 1.3_traffic_light.ino
const int RED = 8, YELLOW = 9, GREEN = 10;

void setup() {
  pinMode(RED, OUTPUT);
  pinMode(YELLOW, OUTPUT);
  pinMode(GREEN, OUTPUT);
}

void loop() {
  digitalWrite(GREEN, HIGH);  delay(3000); digitalWrite(GREEN, LOW);   // go
  digitalWrite(YELLOW, HIGH); delay(1000); digitalWrite(YELLOW, LOW);  // slow down
  digitalWrite(RED, HIGH);    delay(3000); digitalWrite(RED, LOW);     // stop
}
```

**Exercise:** add a flashing-yellow "night mode," or a pedestrian button (after Week 2).

---

# Week 2 — Inputs & Sensors

**Learning goals:** read the world *into* the Arduino — buttons, a potentiometer, an
ultrasonic distance sensor, and an IR line sensor — and watch values on the Serial Monitor.

**Key concepts:** `digitalRead`, `analogRead` (0–1023), `INPUT_PULLUP`,
`Serial.begin/print`, `map()`, PWM with `analogWrite` (0–255).

> **Open the Serial Monitor** with the magnifying-glass icon (top-right) and set the baud
> rate to **9600** to match `Serial.begin(9600)`.

---

## Project 2.1 — Push button controls an LED

We use `INPUT_PULLUP` so no extra resistor is needed. With pull-up, an **unpressed**
button reads **HIGH** and a **pressed** button reads **LOW**.

**Components:** 1 push button, 1 LED + 220 Ω, jumper wires.

**Connection table**

| Component | Pin |
|-----------|-----|
| Button leg A | D2 |
| Button leg B (diagonal) | GND |
| LED (via 220 Ω) | D8 → LED → GND |

**Circuit diagram**

```
   D2 ───┐                         D8 ──[220Ω]──►|── GND
         │  [BUTTON]                              (LED)
  GND ───┘
   (internal pull-up enabled in code — no external resistor needed)
```

```cpp
// 2.1_button_led.ino
const int BUTTON_PIN = 2;
const int LED_PIN    = 8;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP); // built-in pull-up resistor
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  int pressed = (digitalRead(BUTTON_PIN) == LOW); // LOW = pressed
  digitalWrite(LED_PIN, pressed ? HIGH : LOW);
}
```

**Exercise:** make the button *toggle* the LED (press once = on, press again = off).
Hint: detect the moment the reading changes from HIGH to LOW.

---

## Project 2.2 — Potentiometer (analog input + PWM)

A potentiometer is a knob that outputs a voltage between 0 V and 5 V. We read it, print it,
and use it to dim an LED.

**Components:** 10 kΩ potentiometer, 1 LED + 220 Ω.

**Connection table**

| Potentiometer pin | Arduino |
|-------------------|---------|
| Left | 5V |
| Middle (wiper) | A0 |
| Right | GND |
| LED (via 220 Ω) | D9 (PWM) → LED → GND |

**Circuit diagram**

```
   5V ──┬─[ POT ]─┬── GND
        |  wiper  |
        └──> A0 <─┘

   D9 ──[220Ω]──►|── GND   (LED, dimmed by analogWrite)
```

```cpp
// 2.2_potentiometer.ino
const int POT_PIN = A0;
const int LED_PIN = 9;          // must be a PWM pin (~)

void setup() {
  Serial.begin(9600);
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  int raw = analogRead(POT_PIN);              // 0..1023
  int brightness = map(raw, 0, 1023, 0, 255); // scale to 0..255
  analogWrite(LED_PIN, brightness);

  Serial.print("Pot: ");        Serial.print(raw);
  Serial.print("   Brightness: "); Serial.println(brightness);
  delay(100);
}
```

**Expected behaviour:** turning the knob smoothly dims/brightens the LED; values stream in
the Serial Monitor.

---

## Project 2.3 — Ultrasonic distance sensor (HC-SR04)

The HC-SR04 sends an ultrasonic pulse and times the echo. We convert that time into
distance (sound travels ~343 m/s, i.e. 0.0343 cm/µs; we divide by 2 for the round trip).

**Components:** HC-SR04.

**Connection table**

| HC-SR04 | Arduino |
|---------|---------|
| VCC | 5V |
| TRIG | D9 |
| ECHO | D10 |
| GND | GND |

**Circuit diagram**

```
   HC-SR04            Arduino
   +-------+
   | VCC   |────────── 5V
   | TRIG  |────────── D9
   | ECHO  |────────── D10
   | GND   |────────── GND
   +-------+
```

```cpp
// 2.3_ultrasonic.ino
const int TRIG_PIN = 9;
const int ECHO_PIN = 10;

void setup() {
  Serial.begin(9600);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
}

void loop() {
  // send a 10 microsecond pulse
  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000); // microseconds, 30 ms timeout
  if (duration == 0) {
    Serial.println("Out of range");
  } else {
    float distanceCm = duration * 0.0343 / 2.0;
    Serial.print(distanceCm); Serial.println(" cm");
  }
  delay(200);
}
```

**Exercise:** light an LED (or sound a buzzer) when something comes within 15 cm.

---

## Project 2.4 — IR line sensor

An IR module shines infrared light down and detects reflection. A **white** surface
reflects (output usually **HIGH**); a **black** line absorbs (output usually **LOW**).
Most modules have a small trimmer **potentiometer** to adjust sensitivity.

**Components:** 1 IR line-tracking module.

**Connection table**

| IR module | Arduino |
|-----------|---------|
| VCC | 5V |
| GND | GND |
| OUT | D7 |

**Circuit diagram**

```
   IR MODULE          Arduino
   +-------+
   | VCC   |────────── 5V
   | GND   |────────── GND
   | OUT   |────────── D7
   +-------+
```

```cpp
// 2.4_ir_sensor.ino
const int IR_PIN = 7;

void setup() {
  Serial.begin(9600);
  pinMode(IR_PIN, INPUT);
}

void loop() {
  int v = digitalRead(IR_PIN);
  if (v == LOW) Serial.println("DARK surface / line detected");
  else          Serial.println("LIGHT surface");
  delay(150);
}
```

> **Calibrate:** hold the module ~1 cm above the surface and turn its trimmer until the
> on-board indicator LED switches cleanly between black tape and white paper.
> If your module reads the opposite way, that's fine — just remember which is which.

---

# Week 3 — Motion & Actuators

**Learning goals:** make things *move* — control a servo precisely, and drive a DC motor
forward/backward at different speeds through the L298N driver.

**Key concepts:** the `Servo` library, why motors need a **driver** (Arduino pins can't
supply enough current), H-bridge direction control, separate **motor power** vs **logic power**.

---

## Project 3.1 — Servo sweep

A servo moves to an exact angle (0°–180°). The SG90 has three wires: brown = GND,
red = 5V, orange = signal.

**Components:** SG90 servo.

**Connection table**

| SG90 wire | Arduino |
|-----------|---------|
| Brown (GND) | GND |
| Red (VCC) | 5V |
| Orange (signal) | D11 |

**Circuit diagram**

```
   SG90 SERVO        Arduino
   brown  ────────── GND
   red    ────────── 5V
   orange ────────── D11
```

```cpp
// 3.1_servo_sweep.ino
#include <Servo.h>

Servo myServo;
const int SERVO_PIN = 11;

void setup() {
  myServo.attach(SERVO_PIN);
}

void loop() {
  for (int angle = 0; angle <= 180; angle++) { myServo.write(angle); delay(15); }
  for (int angle = 180; angle >= 0; angle--) { myServo.write(angle); delay(15); }
}
```

> **Note:** one small servo can run off the Arduino 5V for testing. Several servos, or
> servos under load, need their **own 5V supply** with a shared ground.

---

## Project 3.2 — Drive one DC motor with the L298N

The L298N is an **H-bridge**: by setting IN1/IN2 it chooses the motor's direction, and the
**ENA** pin (PWM) sets the speed.

**Components:** L298N, 1 DC motor, battery pack (e.g. 4×AA).

**Power & jumpers on the L298N:**
- Battery **+** → L298N **+12V** terminal; battery **−** → L298N **GND**.
- Leave the **5V-EN jumper ON** so the board's regulator produces 5 V (valid for ~7–12 V in).
- L298N **GND must also connect to Arduino GND** (common ground).
- The board's **+5V** output can power the Arduino's 5V pin *(only with the jumper on and a
  battery ≥ ~7 V — otherwise power the Arduino separately by USB)*.

**Connection table**

| L298N | Connects to |
|-------|-------------|
| +12V | Battery + |
| GND | Battery − **and** Arduino GND |
| +5V | Arduino 5V (optional, see note above) |
| ENA | Arduino D5 (PWM) |
| IN1 | Arduino D2 |
| IN2 | Arduino D4 |
| OUT1, OUT2 | the two motor terminals |

**Circuit diagram**

```
   Battery (+) ── +12V  ┌────────────┐
   Battery (−) ── GND ──┤   L298N     ├── OUT1 ──┐
   Arduino GND ── GND ──┤  (H-bridge) ├── OUT2 ──┴── [DC MOTOR]
   Arduino D5  ── ENA ──┤             │
   Arduino D2  ── IN1 ──┤             │
   Arduino D4  ── IN2 ──┤             │
                        └────────────┘
```

```cpp
// 3.2_one_dc_motor.ino
const int ENA = 5;   // speed (PWM)
const int IN1 = 2;   // direction
const int IN2 = 4;

void setup() {
  pinMode(ENA, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
}

void loop() {
  // forward at ~80% speed
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  analogWrite(ENA, 200);
  delay(2000);

  // stop
  analogWrite(ENA, 0);
  delay(1000);

  // reverse
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  analogWrite(ENA, 200);
  delay(2000);

  // stop
  analogWrite(ENA, 0);
  delay(1000);
}
```

**Troubleshooting:** if the motor only buzzes, the battery is too weak or `ENA` speed is
too low — raise it toward 255 or use fresher batteries.

---

# Week 4 — Building the Robot

**Learning goals:** assemble the chassis, wire **both** motors to the L298N, manage power,
and write clean movement functions (`forward`, `backward`, `turnLeft`, `turnRight`, `stop`).

**Key concepts:** modular code with functions, "left/right" motor convention, mechanical
assembly, cable management.

---

## Step 4.1 — Mechanical assembly checklist

1. Mount the two DC gear motors to the chassis; attach a wheel to each.
2. Fit the caster wheel (or ball caster) at the front/back for balance.
3. Mount the Arduino and L298N on the top plate (double-sided tape or standoffs).
4. Mount the battery holder where it's easy to switch off; keep it low for stability.
5. Route motor wires to the L298N **OUT** terminals; keep wires clear of the wheels.

## Step 4.2 — Full two-motor wiring

We follow the [master pin map](#6-master-pin-map-for-the-robot). **Left motor = Motor A**,
**Right motor = Motor B**.

**Connection table**

| L298N | Connects to |
|-------|-------------|
| +12V | Battery + |
| GND  | Battery − **and** Arduino GND |
| +5V  | Arduino 5V (optional) |
| ENA  | D5 (left speed, PWM) |
| IN1  | D2 (left dir) |
| IN2  | D4 (left dir) |
| IN3  | D7 (right dir) |
| IN4  | D8 (right dir) |
| ENB  | D6 (right speed, PWM) |
| OUT1/OUT2 | Left motor |
| OUT3/OUT4 | Right motor |

**Circuit diagram (whole drive system)**

```
        +-------------------+
        |  Battery  +    -  |
        +------+---------+--+
               |         |
            +12V        GND ─────────────┐ (common ground)
               |         |               |
        +------v---------v------+        |
        |        L298N          |        |
        |  ENA IN1 IN2  IN3 IN4 ENB      |
        |   |   |   |    |   |   |        |
        | OUT1 OUT2    OUT3 OUT4|        |
        +--|----|-------|----|--+        |
           |    |       |    |           |
        [ Left motor ] [ Right motor ]   |
                                         |
   Arduino:  D5  D2 D4   D7 D8  D6        |
             ENA IN1 IN2 IN3 IN4 ENB     |
             GND ─────────────────────────┘
```

```cpp
// 4.2_robot_drive.ino — movement function library + a test routine
// Left motor  = A (ENA/IN1/IN2),  Right motor = B (ENB/IN3/IN4)
const int ENA = 5, IN1 = 2, IN2 = 4;   // left
const int ENB = 6, IN3 = 7, IN4 = 8;   // right
const int SPEED = 180;                 // 0..255

void setup() {
  pinMode(ENA, OUTPUT); pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(ENB, OUTPUT); pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  stopMotors();
}

void forward() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);   // left fwd
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);   // right fwd
  analogWrite(ENA, SPEED); analogWrite(ENB, SPEED);
}
void backward() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
  analogWrite(ENA, SPEED); analogWrite(ENB, SPEED);
}
void turnLeft() {   // left wheel back, right wheel forward = spin left
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
  analogWrite(ENA, SPEED); analogWrite(ENB, SPEED);
}
void turnRight() {  // left forward, right back = spin right
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
  analogWrite(ENA, SPEED); analogWrite(ENB, SPEED);
}
void stopMotors() {
  analogWrite(ENA, 0); analogWrite(ENB, 0);
}

void loop() {
  forward();   delay(1500);
  stopMotors(); delay(500);
  turnRight(); delay(600);
  stopMotors(); delay(500);
}
```

> **First-drive checklist:** put the robot **on a box** so the wheels spin freely first.
> Confirm both wheels go *forward* on `forward()`. If one spins backward, swap that
> motor's two **OUT** wires (or its IN1/IN2 pair). Only then test it on the floor.

**Exercise:** make the robot drive a square — `forward` then `turnRight` × 4. Tune the
turn `delay` until the corners are ~90°.

---

# Week 5 — Making it Smart

**Learning goals:** add decision-making. The robot reads sensors and chooses what to do —
**obstacle avoidance**, **line following**, and optional **Bluetooth control**.

**Key concepts:** `if/else` logic, combining sensing + actuation, simple state behaviour.

---

## Project 5.1 — Obstacle-avoidance robot

Mount the HC-SR04 on the servo so the robot can "look" left and right before deciding
which way to turn.

**Adds to the robot:** HC-SR04 (TRIG→D9, ECHO→D10, VCC→5V, GND→GND) and the servo
(signal→D11, VCC→5V, GND→GND). Motors stay as in Week 4.

**Sensor/servo wiring table**

| Device | Pin |
|--------|-----|
| HC-SR04 VCC | 5V |
| HC-SR04 TRIG | D9 |
| HC-SR04 ECHO | D10 |
| HC-SR04 GND | GND |
| Servo signal | D11 |
| Servo VCC / GND | 5V / GND |

**Circuit diagram (sensors on top of the Week-4 drive base)**

```
            ┌──────── D9  (TRIG)
   HC-SR04 ─┤──────── D10 (ECHO)
            └─5V / GND

   SERVO  ───────────  D11 (signal), 5V, GND

   (motors + L298N exactly as Week 4)
```

```cpp
// 5.1_obstacle_avoider.ino
#include <Servo.h>

// --- motors (from Week 4) ---
const int ENA = 5, IN1 = 2, IN2 = 4;
const int ENB = 6, IN3 = 7, IN4 = 8;
const int SPEED = 170;

// --- ultrasonic + servo ---
const int TRIG = 9, ECHO = 10, SERVO_PIN = 11;
const int SAFE_CM = 20;            // turn if something is closer than this
Servo scanServo;

void setup() {
  pinMode(ENA, OUTPUT); pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(ENB, OUTPUT); pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  pinMode(TRIG, OUTPUT); pinMode(ECHO, INPUT);
  scanServo.attach(SERVO_PIN); scanServo.write(90);  // look straight ahead
  Serial.begin(9600);
  stopMotors();
  delay(500);
}

long readDistance() {
  digitalWrite(TRIG, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG, LOW);
  long d = pulseIn(ECHO, HIGH, 30000);
  if (d == 0) return 999;                 // nothing within range
  return d * 0.0343 / 2;
}

void loop() {
  long ahead = readDistance();
  if (ahead > SAFE_CM) {
    forward();
  } else {
    stopMotors(); delay(150);
    scanServo.write(20);  delay(400); long right = readDistance(); // look right
    scanServo.write(160); delay(500); long left  = readDistance(); // look left
    scanServo.write(90);  delay(300);                              // recentre
    if (left >= right) turnLeft(); else turnRight();
    delay(450);          // length of the turn
    stopMotors();
  }
  delay(60);
}

// --- movement functions (same as Week 4) ---
void forward()  { digitalWrite(IN1,HIGH);digitalWrite(IN2,LOW); digitalWrite(IN3,HIGH);digitalWrite(IN4,LOW);  analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void turnLeft() { digitalWrite(IN1,LOW); digitalWrite(IN2,HIGH);digitalWrite(IN3,HIGH);digitalWrite(IN4,LOW);  analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void turnRight(){ digitalWrite(IN1,HIGH);digitalWrite(IN2,LOW); digitalWrite(IN3,LOW); digitalWrite(IN4,HIGH); analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void stopMotors(){ analogWrite(ENA,0); analogWrite(ENB,0); }
```

**Tuning:** adjust `SAFE_CM` (how early it reacts) and the turn `delay(450)` (how far it
turns). Lower `SPEED` makes behaviour calmer and easier to debug.

---

## Project 5.2 — Line-following robot

Two IR sensors straddle a black line on a light floor. If the robot drifts so that one
sensor sees the line, it steers back toward it.

**Adds to the robot:** two IR modules. Left OUT → **A0**, Right OUT → **A1**
(both VCC→5V, GND→GND). Mount them at the front, pointing down, ~1–1.5 cm above the floor,
spaced just wider than the line.

**Sensor wiring table**

| Device | Pin |
|--------|-----|
| Left IR OUT | A0 |
| Right IR OUT | A1 |
| Both VCC / GND | 5V / GND |

**Circuit diagram**

```
   LEFT IR  ── OUT ── A0     (5V, GND shared)
   RIGHT IR ── OUT ── A1
        \           /
         [ black line on the floor ]
   (motors + L298N exactly as Week 4)
```

```cpp
// 5.2_line_follower.ino
const int ENA = 5, IN1 = 2, IN2 = 4;
const int ENB = 6, IN3 = 7, IN4 = 8;
const int SPEED = 150;

const int IR_LEFT  = A0;
const int IR_RIGHT = A1;
// Assume LOW = sensor over the BLACK line (calibrate your modules first!)

void setup() {
  pinMode(ENA, OUTPUT); pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(ENB, OUTPUT); pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  pinMode(IR_LEFT, INPUT); pinMode(IR_RIGHT, INPUT);
  stopMotors();
}

void loop() {
  int left  = digitalRead(IR_LEFT);
  int right = digitalRead(IR_RIGHT);

  if (left == HIGH && right == HIGH) {        // both on light floor -> go straight
    forward();
  } else if (left == LOW && right == HIGH) {  // left found the line -> steer left
    turnLeft();
  } else if (left == HIGH && right == LOW) {  // right found the line -> steer right
    turnRight();
  } else {                                    // both on line (e.g. junction)
    forward();
  }
}

void forward()  { digitalWrite(IN1,HIGH);digitalWrite(IN2,LOW); digitalWrite(IN3,HIGH);digitalWrite(IN4,LOW);  analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void turnLeft() { digitalWrite(IN1,LOW); digitalWrite(IN2,HIGH);digitalWrite(IN3,HIGH);digitalWrite(IN4,LOW);  analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void turnRight(){ digitalWrite(IN1,HIGH);digitalWrite(IN2,LOW); digitalWrite(IN3,LOW); digitalWrite(IN4,HIGH); analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void stopMotors(){ analogWrite(ENA,0); analogWrite(ENB,0); }
```

> **If it does the opposite of what you expect:** your IR modules likely output the
> reverse logic, or the sensors are swapped. Either flip the `LOW`/`HIGH` tests, or swap
> which module is "left." A slower `SPEED` makes line-following far more reliable.

---

## Project 5.3 — Bluetooth control *(optional)*

Drive the robot from a phone using an HC-05 module and a free "Bluetooth RC car" app that
sends single letters: **F**orward, **B**ack, **L**eft, **R**ight, **S**top.

> ⚠️ The HC-05 **RX** pin is 5 V-tolerant on many breakout boards, but to be safe, feed it
> through a simple voltage divider (1 kΩ + 2 kΩ) to drop Arduino's 5 V TX to ~3.3 V.
> The HC-05 **TX → Arduino RX** direction needs no divider.
> Use the HC-05 only when the **servo/ultrasonic are not** in use (pins D10/D11 are shared).

**Connection table (use `SoftwareSerial`, not the USB pins)**

| HC-05 | Arduino |
|-------|---------|
| VCC | 5V |
| GND | GND |
| TXD | D10 (Arduino RX in software serial) |
| RXD | D11 via voltage divider (Arduino TX) |

**Circuit diagram**

```
   HC-05 TXD ───────────────► D10
   HC-05 RXD ◄──[1kΩ]──┬── D11
                       [2kΩ]
                        │
                       GND
   VCC ── 5V     GND ── GND
```

```cpp
// 5.3_bluetooth_car.ino  (optional)
#include <SoftwareSerial.h>
SoftwareSerial bt(10, 11);   // RX, TX

const int ENA = 5, IN1 = 2, IN2 = 4;
const int ENB = 6, IN3 = 7, IN4 = 8;
const int SPEED = 180;

void setup() {
  pinMode(ENA, OUTPUT); pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(ENB, OUTPUT); pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  bt.begin(9600);
  stopMotors();
}

void loop() {
  if (bt.available()) {
    char c = bt.read();
    switch (c) {
      case 'F': forward();    break;
      case 'B': backward();   break;
      case 'L': turnLeft();   break;
      case 'R': turnRight();  break;
      case 'S': stopMotors(); break;
    }
  }
}

void forward()  { digitalWrite(IN1,HIGH);digitalWrite(IN2,LOW); digitalWrite(IN3,HIGH);digitalWrite(IN4,LOW);  analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void backward() { digitalWrite(IN1,LOW); digitalWrite(IN2,HIGH);digitalWrite(IN3,LOW); digitalWrite(IN4,HIGH); analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void turnLeft() { digitalWrite(IN1,LOW); digitalWrite(IN2,HIGH);digitalWrite(IN3,HIGH);digitalWrite(IN4,LOW);  analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void turnRight(){ digitalWrite(IN1,HIGH);digitalWrite(IN2,LOW); digitalWrite(IN3,LOW); digitalWrite(IN4,HIGH); analogWrite(ENA,SPEED);analogWrite(ENB,SPEED); }
void stopMotors(){ analogWrite(ENA,0); analogWrite(ENB,0); }
```

> **Upload tip:** unplug the HC-05's TXD/RXD wires while uploading code, then reconnect —
> `SoftwareSerial` avoids the USB pins, but disconnecting prevents any confusion.

---

# Week 6 — Capstone & Showcase

**Learning goals:** teams customise, integrate, test and present their robot.

## Step 6.1 — Choose a capstone

Each team picks (or combines) one of:
- **Obstacle-avoidance explorer** (Project 5.1) — tune it to navigate a small maze.
- **Line-following racer** (Project 5.2) — fastest clean lap on the track.
- **Bluetooth rover** (Project 5.3) — driver-controlled obstacle course.
- **Open project** — e.g. add a buzzer that beeps near walls, or an LED "indicator."

## Step 6.2 — Integration & testing checklist

- [ ] All grounds common (Arduino, L298N, sensors, battery).
- [ ] Wheels both turn the correct way on `forward()`.
- [ ] Sensors calibrated (IR trimmers; ultrasonic reads sensible cm).
- [ ] Battery fresh/charged; robot behaves the same as on USB power.
- [ ] Code uploads cleanly with no errors; pin numbers match the wiring.
- [ ] Cables tied back; nothing can catch in the wheels.

## Step 6.3 — Demo Day

- **Challenge run:** a line-following race and an obstacle course (per the deck's Demo Day).
- **Team presentation:** 2–3 minutes — what they built, how it works, what went wrong and
  how they fixed it.
- **Certificates** for every participant.

**Suggested rubric (100 pts):** robot works as intended (40) · code quality & comments (20)
· problem-solving/debugging shown (20) · teamwork (10) · presentation (10).

---

## 13. Troubleshooting appendix

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Board not found / no port | Missing CH340 driver, bad cable | Install driver; try a data-capable USB cable |
| Code won't upload ("port busy") | Serial Monitor open, or HC-05 on D0/D1 | Close monitor; use `SoftwareSerial`, not USB pins |
| LED never lights | LED reversed, no resistor, wrong pin | Flip LED legs; check 220 Ω; verify pin number |
| Motor only buzzes | Weak battery / low PWM | Fresh batteries; raise `analogWrite` value |
| One wheel spins backward | Motor wires reversed | Swap that motor's two OUT wires |
| Ultrasonic always 0 / 999 | Wrong TRIG/ECHO pins, no 5V | Recheck wiring; ensure common ground |
| Robot ignores sensors | Forgot common ground; wrong pin | Join all GNDs; verify against master pin map |
| Line follower goes wrong way | IR logic inverted / sensors swapped | Flip HIGH/LOW tests or swap left/right |
| Arduino resets when motors start | Motors browning out the logic supply | Power Arduino separately; don't share weak USB power with motors |

---

## 14. Instructor notes

- **Pre-build 2–3 kits** before Week 1 so you can demo each step live.
- **Pair stronger with newer students**; rotate who codes and who wires each session.
- **Save working sketches per week** in a shared folder so no team is ever fully stuck.
- **Keep a spares box** (extra LEDs, jumpers, one spare Uno and L298N) — failures happen.
- **Label every kit box**; do a component count at the end of each session.
- **Buffer time:** Weeks 4–5 are the hardest — leave a catch-up session before Demo Day.
- **Reusability:** all hardware returns to the school for future cohorts and clubs.

---

## 15. Glossary

- **Arduino Uno** — the microcontroller board running the program ("the brain").
- **Sketch** — an Arduino program (`.ino` file).
- **`setup()` / `loop()`** — runs once at start / repeats forever.
- **Digital** — two states: `HIGH` (5 V) or `LOW` (0 V).
- **Analog (`analogRead`)** — a value 0–1023 representing 0–5 V.
- **PWM (`analogWrite`)** — fakes an in-between voltage by switching fast; value 0–255.
- **GND (ground)** — the common 0 V reference; all parts must share it.
- **Resistor** — limits current (protects LEDs).
- **H-bridge / L298N** — a circuit that switches a motor's direction and speed.
- **Pull-up (`INPUT_PULLUP`)** — keeps an input at a known HIGH until a button pulls it LOW.
- **Servo** — a motor that moves to a precise angle (0°–180°).
- **HC-SR04** — ultrasonic distance sensor.
- **IR sensor** — detects reflected infrared (used to see a line).
- **HC-05** — a Bluetooth module for wireless control.

---

*Built to accompany the Summer Robotics Program proposal. Adjust pin numbers, speeds and
timings to match your exact hardware — every chassis and motor is a little different.*
