# Motion Sensor System

## Problem Statement

In environments such as homes, offices, warehouses, and public spaces, detecting unauthorized or unexpected movement is critical for safety and automation. Manual surveillance is costly, unreliable, and cannot operate continuously without human effort.

There is a need for an automated system that can detect motion in real time and immediately trigger visual and audio alerts when movement is sensed — enabling fast response to intrusions or enabling smart automation like automatic lighting and alarms.

---

## Project Description

The **Motion Sensor System** is an embedded system built using Arduino that reads digital input from a PIR motion sensor and triggers multiple outputs when motion is detected. On detection, a **green LED turns ON**, a **buzzer sounds**, and the **red LED turns OFF**. When no motion is present, the system returns to its idle state — green LED OFF, red LED ON as a standby indicator.

---

## Features

- Real-time motion detection using a PIR sensor
- Dual LED indication — Green LED (motion) and Red LED (standby/idle)
- Buzzer alert with a defined tone when motion is detected
- Serial monitor output for live sensor state logging
- Threshold-based trigger — outputs fire only when sensor goes HIGH
- Simulated and tested on Tinkercad Circuits

---

## Components Used

| Component | Pin | Description |
|---|---|---|
| Arduino Uno | — | Microcontroller board |
| PIR Motion Sensor | Pin 2 | Detects infrared movement (Digital INPUT) |
| Green LED | Pin 11 | Turns ON when motion is detected |
| Red LED | Pin 12 | Turns ON in idle/no-motion state |
| Buzzer | Pin 7 | Emits tone (D4, 294 Hz) on motion |
| Connecting Wires | — | Circuit connections |
| Tinkercad | — | Simulation environment |

---

## Working

1. The PIR sensor continuously monitors the surrounding area for infrared (body heat) movement.
2. The Arduino reads the sensor state from **Pin 2** using `digitalRead()`.
3. **When motion is detected (sensor = HIGH / 1):**
   - Green LED (Pin 11) turns **ON**
   - Red LED (Pin 12) turns **OFF**
   - Buzzer (Pin 7) plays a **D4 tone at 294 Hz** for 100ms as an audio alert
4. **When no motion is detected (sensor = LOW / 0):**
   - Green LED (Pin 11) turns **OFF**
   - Red LED (Pin 12) turns **ON** (standby indicator)
   - Buzzer (Pin 7) is silenced
5. The current sensor value is continuously printed to the Serial Monitor for debugging.

---

## Circuit Diagram / Simulation

View the live simulation on Tinkercad:
[Motion Sensor System - Tinkercad](https://www.tinkercad.com/things/kt6R3Fab3Ul-smashing-densor-jaiks?sharecode=xTDsWSA9d9M_0k5h7dncGpO9iKUfDMo4r6eyDDuXhlg)

---

## Code

```cpp
int pir_sensor = 0;

void setup()
{
  pinMode(2, INPUT);   // PIR Sensor
  Serial.begin(9600);
  pinMode(11, OUTPUT); // Green LED
  pinMode(12, OUTPUT); // Red LED
  pinMode(7, OUTPUT);  // Buzzer
}

void loop()
{
  pir_sensor = digitalRead(2);
  Serial.println(pir_sensor);

  if (pir_sensor == 1) {
    // Motion Detected
    digitalWrite(11, HIGH);          // Green LED ON
    digitalWrite(12, LOW);           // Red LED OFF
    tone(7, 294, 100);               // Buzzer: D4 tone (294 Hz) for 100ms
  } else {
    // No Motion
    digitalWrite(11, LOW);           // Green LED OFF
    digitalWrite(12, HIGH);          // Red LED ON (standby)
    digitalWrite(7, LOW);            // Buzzer OFF
  }

  delay(10); // Small delay for simulation stability
}
```

---

## Flow of Execution

```
START
  |
  +--> Setup: PIR = INPUT | Green LED, Red LED, Buzzer = OUTPUT
  |
  +--> Loop:
          |
          +--> Read PIR Sensor (Pin 2)
          |
          +--> sensor == 1 (Motion Detected)?
                  |
                  YES --> Green LED ON | Red LED OFF | Buzzer ON (294 Hz)
                  |
                  NO  --> Green LED OFF | Red LED ON  | Buzzer OFF
```

---

## Output Summary

| Sensor State | Green LED (Pin 11) | Red LED (Pin 12) | Buzzer (Pin 7) |
|---|---|---|---|
| Motion Detected (HIGH) | ON | OFF | Tone ON (294 Hz) |
| No Motion (LOW) | OFF | ON | OFF |

---

## Future Scope

- Add an LCD to display "Motion Detected" / "All Clear" messages in real time
- Connect to IoT platforms (Wi-Fi/Bluetooth) for remote mobile notifications
- Add a camera module to capture images or video on motion trigger
- Implement a hold timer so the alert stays ON for a few seconds after motion stops
- Multi-sensor setup for wider area or multi-zone coverage
- Log timestamps of motion events for security auditing

---

## Conclusion

The Motion Sensor System demonstrates a core concept in embedded systems — reading a digital sensor input and triggering multiple real-time outputs based on a threshold condition. With dual LED indicators and an audio buzzer, the system provides both visual and audio feedback, making it a strong foundation for smart security systems, automated lighting, and intelligent surveillance solutions.
