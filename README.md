 Arduino-30-day-challenge (each day is really two days first day is doing the challenge and code, the second is learning why it works and memorizing it.)

Welcome to my learning log! My goal is to complete one circuit challenge every day to build hands-on skills in embedded software, electronics, and robotics—working.
WILL BE UPDATED EVERY DAY I CAN 
🛠️ Tools & Technologies
Language: C++  MAYBE PYTHON after I get decent at C++
 Simulation: Tinkercad Circuits(might buy a physical kit)
Using this controller: Arduino Uno R3

📅 Daily Progress Log

### Day 1: LED Blink & Timing
Goal: Configure digital pins and understand basic program flow.
Main stuff : `pinMode(OUTPUT)`, `digitalWrite()`, `delay()`, `setup()` vs `loop()`.
Outcome: Successfully programmed an LED to blink on a timed interval.
DAY 1 CHALLENGE CODE? CIRCUIT        IGNORE THE STRAY LED I WAS SCHANGING THIS AROUND AND FORGOT TO FIX IT.
<img width="2924" height="1070" alt="image" src="https://github.com/user-attachments/assets/eed9c2a4-e3a6-46c7-b643-d93292868972" />



Day 2: Pushbutton Digital Input & Conditionals
Goal: Read input from a physical switch to control an LED.
Key Concepts: 
  * `pinMode(INPUT)` and `digitalRead()`
  * Conditionals: `if (buttonState == HIGH) { ... } else { ... }`
  * Understanding pull-down resistors (preventing "floating pins"). STILL kind of stuck on this part going to pick it back up tomorrow. 
  * C++ case sensitivity (`pinMode` vs `pinmode`). ( this is what lead to most of my errors)
* **Outcome:** Circuit turns on LED only when the button is held down.


<DAY 2 CIRCUIT CHALLENGE CODE"
<img width="2918" height="1085" alt="image" src="https://github.com/user-attachments/assets/0f4d32cc-05d9-4f62-a553-2cff593c89fd" />



### Day 3: Analog Input, PWM Dimming & Serial Telemetry
* **Goal:** Use a potentiometer (voltage divider) to smoothly control LED brightness via PWM and read live data on the Serial Monitor.
* **Key Concepts:**
  * `analogRead()` (10-bit ADC: 0–1023) vs. `analogWrite()` (8-bit PWM: 0–255).
  * Pulse Width Modulation (PWM) duty cycle on pins with `~`.
  * Linear range scaling with `map()`.
  * Serial communication setup with `Serial.begin(9600)` and `Serial.println()`.
* **Outcome:** Dial smoothly fades LED brightness while reporting live 0–255 values back to the computer.

#### Circuit Layout:
https://github.com/user-attachments/assets/32875ce5-5a2f-4061-8f2b-743595cf912f
Putting all I learned together into one circuit---<img width="2913" height="1335" alt="image" src="https://github.com/user-attachments/assets/f692452f-c6ef-44d0-b674-54316decfa36" />


---
### Day 4: Multi-LED Traffic Light Sequencing & State Timing
* **Goal:** Coordinate multiple digital outputs in a synchronized state-timing loop to simulate a real-world traffic intersection.
* **Key Concepts:**
  * Multi-pin management (`pinMode` and `digitalWrite` across multiple independent channels).
  * State transitions and explicit pin clearing (ensuring previous outputs turn `LOW` before entering the next state).
  * Variable hold-time intervals using `delay()`.
  * Serial telemetry for real-time system state monitoring.
* **Outcome:** Green (4s) → Yellow (1.5s) → Red (4s) cycling indefinitely with live status reporting in the Serial Monitor.

#### Circuit Layout:
<img width="2915" height="1345" alt="image" src="https://github.com/user-attachments/assets/0d30256d-123d-43b1-93ae-2aa5c850f1d6" />

Second challenge: <img width="2919" height="1348" alt="image" src="https://github.com/user-attachments/assets/4237e639-9f36-41ee-9ad9-b1d0107d5baf" />



## 🎯 30-Day Engineering Roadmap

### 🟢 Week 1: Core I/O, Analog Signals & PWM (Days 1–7)
* [x] **Day 1:** Digital Output — Timed LED Blink & Hardware Structure (`pinMode`, `digitalWrite`, `delay`).
* [x] **Day 2:** Digital Input — Pushbutton & Pull-Down Resistor Logic (`digitalRead`, `if`/`else`).
* [x] **Day 3:** Analog Input & PWM Dimming — Potentiometer, `map()`, and Serial Telemetry.
* [x] **Day 4:** Multi-LED Traffic Light System — Timing sequences and state machines.
* [ ] **Day 5:** Analog Light Sensing — Photoresistor (LDR) voltage divider & automatic nightlight.
* [ ] **Day 6:** RGB LED Color Synthesis — Mixing colors using 3-channel PWM analog writes.
* [ ] **Day 7:** Sound & Frequencies — Piezo buzzer audio generation (`tone()` & `noTone()`).

---

### 🟡 Week 2: Environmental Sensors & Interactive Controls (Days 8–14)
* [ ] **Day 8:** Ultrasonic Distance Ranging — HC-SR04 pulse timing (`pulseIn()`) & speed-of-sound math.
* [ ] **Day 9:** Proximity Warning System — Distance-triggered audio/visual parking sensor.
* [ ] **Day 10:** PIR Infrared Motion Detection — Security tripwire & warm-up delay states.
* [ ] **Day 11:** Precision Temperature Sensing — TMP36 analog voltage-to-Celsius/Fahrenheit conversion.
* [ ] **Day 12:** Motor Actuation Basics — Servo motor position control (`<Servo.h>` library & angles).
* [ ] **Day 13:** Sensor-to-Actuator Loop — Dial or distance-controlled robotic servo arm.
* [ ] **Day 14:** C++ Optimization — Ditching `delay()` for Non-Blocking Timing with `millis()`.

---

### 🟠 Week 3: Complex Displays, Data Structures & Logic (Days 15–21)
* [ ] **Day 15:** Multi-Pin Iteration — `for` loops & integer arrays for Knight Rider LED chaser.
* [ ] **Day 16:** Digital Debouncing — Solving mechanical switch contact bounce in software.
* [ ] **Day 17:** Toggle State Tracking — Converting a momentary push button into an ON/OFF latch.
* [ ] **Day 18:** 7-Segment Single Digit Display — Binary pin decoding for numbers 0–9.
* [ ] **Day 19:** I2C 16x2 LCD Display — Bus protocol wiring (SDA/SCL) and string printing.
* [ ] **Day 20:** Live Environmental Dashboard — Temperature & light metrics rendered on LCD.
* [ ] **Day 21:** Multi-Sensor Logic Gates — Using boolean operators (`&&`, `||`, `!`) for safety cutoffs.

---

### 🔴 Week 4: Systems Integration & Showcase Capstones (Days 22–30)
* [ ] **Day 22:** High-Power DC Motors — Transistor/MOSFET switching and PWM speed control.
* [ ] **Day 23:** Bi-Directional Motor Driving — L293D H-Bridge control (forward, reverse, brake).
* [ ] **Day 24:** 4x4 Matrix Keypad — Row/column matrix scanning and password entry logic.
* [ ] **Day 25:** Analog Joysticks — Dual-axis (X/Y) analog reads + pushbutton center click.
* [ ] **Day 26:** Custom C++ Functions — Modularizing code with return values and parameter passing.
* [ ] **Day 27:** Capstone Project Pt. 1: Architecture & Circuit Schematic Design.
* [ ] **Day 28:** Capstone Project Pt. 2: Sensor Calibration & State Machine Coding.
* [ ] **Day 29:** Capstone Project Pt. 3: Hardware Integration & System Stress-Testing.
* [ ] **Day 30:** Capstone Showcase & Code Review — Complete documentation, schematic, and demo video.

---

## 🏆 Long-Term Milestones
- [x] **Milestone 1:** Complete basic digital & analog I/O (Days 1–3)
- [ ] **Milestone 2:** Finish 30-Day Tinkercad Embedded Systems Curriculum (Days 1–30)
- [ ] **Milestone 3:** Procure physical Arduino Uno Rev3 / Elegoo Hardware Starter Kit (Month 2)
- [ ] **Milestone 4:** Replicate top 5 simulation projects on real physical breadboards
- [ ] **Milestone 5:** Build independent robotics/sensor prototype for Georgia Tech GTRI internship application
