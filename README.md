# Arduino Based Digital Clock

A 24-hour digital clock, stopwatch, countdown timer, and alarm built on Arduino Uno using **K-Map–derived Boolean BCD logic**, an **SN74LS47N** BCD-to-7-segment driver, six multiplexed common-anode seven-segment displays, an **SSD1306 OLED** secondary display, a **touch sensor** for display ON/OFF control, and a **buzzer** for feedback and alerts.

For the full project report, K-Map derivations, transition tables, development diary, and complete photo log, see [`progress_log.pdf`](progress_log.pdf) (source: [`progress_log.tex`](progress_log.tex)). A video playlist documenting the build and demonstrations is available on YouTube. The URL is https://www.youtube.com/playlist?list=PLJr6fgl30GfY

![Final boxed prototype](images/13.jpg)

## Features

- **24-Hour Digital Clock:** Multiplexes 6 common-anode seven-segment displays at 333 Hz via a `Timer1` hardware interrupt (`ISR(TIMER1_COMPA_vect)`), with automatic rollover (`23:59:59 → 00:00:00`) and calendar date tracking (including leap years).
- **Boolean BCD Logic Engine:** Implements next-state increment and decrement transitions directly using simplified K-Map Boolean equations (MOD-10, MOD-6, MOD-4, and MOD-3 counters) instead of plain decimal arithmetic.
- **OLED Secondary Display (SSD1306, I2C `0x3C`):** Menu-driven interface covering **Clock**, **Stopwatch**, **Timer**, **Set Time**, **Set Date**, **Set Timer**, and **Set Alarm**.
- **Stopwatch:** Tracks minutes, seconds, and centiseconds up to `99:59.99`, displaying a `LIMIT REACHED!` alert at max capacity.
- **Countdown Timer:** Reverse BCD logic engine supporting hours, minutes, and seconds with a repeating alarm pattern when finished.
- **Alarm with Snooze:** Non-blocking alarm checking (`checkAlarm()`) and pattern playback (`serviceAlarm()`) with a 5-minute snooze option and automatic display wake-up.
- **Touch Display Toggle:** Capacitive touch sensor toggles the displays ON/OFF during idle use without stopping background timekeeping; displays are kept forced ON during active timers, stopwatches, or alarms.
- **Audio Feedback:** Non-blocking buzzer routines for debounced button clicks, minute chimes (single beep), hour chimes (double beep), and timer/alarm alerts.

## Hardware Components

| Component | Qty | Role |
| :--- | :---: | :--- |
| Arduino Uno | 1 | Main controller running timekeeping, Boolean logic, and UI |
| Common-anode 7-segment display | 6 | Primary `HH:MM:SS` / stopwatch / timer display |
| SN74LS47N BCD-to-7-segment driver | 1 | Decodes 4-bit BCD (`A–D`) to 7-segment outputs |
| 240 Ω resistors | 7 | Current limiting for LED segments |
| SSD1306 OLED display (128×64, I2C) | 1 | Menus, date, timer, stopwatch, and alarm status |
| Push buttons | 4 | Menu (`A`), Up (`B`), Down (`C`), and Select (`D`) |
| Capacitive touch sensor | 1 | Dynamic display ON/OFF control |
| Buzzer | 1 | Button clicks, hourly/minute chimes, and alarms |
| Breadboards & jumper wires | 2 / 80+ | Prototyping and internal wiring |
| Cardboard enclosure | — | Final housing with front panel cutouts |

## Pin Mapping (`source_code.cpp`)

| Function | Arduino Pin | Notes |
| :--- | :---: | :--- |
| SN74LS47N Inputs (`A`, `B`, `C`, `D`) | `D4` – `D7` | Shared 4-bit BCD bus (`PORTD` upper nibble) |
| Digit Enables (`sec1` → `hr10`) | `D8` – `D13` | Multiplexed via `PORTB` in `Timer1` ISR |
| `MENU_BTN` (`A`) | `A0` | `INPUT_PULLUP`, 18 ms debounce |
| `UP_BTN` (`B`) | `A1` | `INPUT_PULLUP`, 18 ms debounce |
| `DOWN_BTN` (`C`) | `A2` | `INPUT_PULLUP`, 18 ms debounce |
| `SELECT_BTN` (`D`) | `A3` | `INPUT_PULLUP`, 18 ms debounce |
| `BUZZER` | `D2` | Driven via `tone()` / `noTone()` |
| `TOUCH_SENSOR` | `D3` | Digital `INPUT` (active HIGH toggle) |
| OLED (`SDA` / `SCL`) | `A4` / `A5` | I2C at 400 kHz, address `0x3C` |

## Required Libraries

Install these via the Arduino IDE Library Manager before compiling `source_code.cpp`:
- `Wire` (built-in)
- `Adafruit GFX Library`
- `Adafruit SSD1306`

## Repository Structure

```text
digital_clock/
├── images/             # Build progression photos (1.jpg – 16.jpg)
├── progress_log.pdf    # Compiled project report & K-Map documentation
├── progress_log.tex    # LaTeX source for the project report
├── references.txt      # Datasheets, docs, and acknowledgements
├── source_code.cpp     # Main Arduino sketch
└── README.md           # Project overview and pinout
```

## Team & Credits
- Built by: T.P. Siddardha Reddy & Mudit Gupta
- Guided by: Vivek Kumar, Jnanesh, and Shubodeep
- Submitted to: Dr. G.V.V. Sharma
- Boolean clock logic adapted from gadepall/clock. Full references are listed in references.txt.

## Limitations
1. Requires a continuous external 5 V power source (USB adapter, laptop, or power bank).
2. The Arduino reset button sits inside the enclosure and requires opening the box to access.
3. Breadboard connections can loosen if moved frequently.
