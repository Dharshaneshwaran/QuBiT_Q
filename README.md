# QuBiT_Q: QBIT OLED desk companion

<p align="center">
  <img src="docs/images/qbit-front.jpg" alt="Printed QBIT case with the OLED face showing two round eyes" width="70%">
</p>

QBIT is a small desk companion with an animated face on a 128×64 OLED screen. The face reacts to your laptop: battery level, charging, CPU/RAM/GPU load, weather, reminders and alarms. This build puts the OLED in a 3D-printed case based on the original [QBIT](https://github.com/SeanChangX/QBIT) by Sean Chang ([credits](#credits)). The repository has three parts:

* **Firmware** for an AI-Thinker **ESP32-CAM** (Bluetooth) or an **Arduino Uno** (USB), driving an SSD1306 OLED with the U8g2 library.
* **Desktop apps** (Electron + React + TypeScript): a floating QBIT face with a Control Center, and **QBIT Hub** (`desktop-v2`), which also connects to the ESP32-CAM over Bluetooth and mirrors its mood, battery and weather to the OLED.
* **Python tools** that send laptop data (battery, weather, clipboard, music, notifications) to the board over a serial port.

Everything runs locally. There are no accounts or API keys: weather comes from [Open-Meteo](https://open-meteo.com/).

## Gallery

| | |
| --- | --- |
| ![QBIT next to a laptop keyboard](docs/images/qbit-on-desk.jpg) | ![Sleepy face with the battery indicator at 100 %](docs/images/qbit-sleepy-face.jpg) |
| On the desk, connected over USB | Sleepy face and battery indicator |
| ![Sunny weather animation](docs/images/qbit-sunny-weather.jpg) | ![Side view of the printed case](docs/images/qbit-side-view.jpg) |
| `W1` sunny weather animation | Side view of the printed case |
| ![OLED wired on a breadboard](docs/images/qbit-breadboard-prototype.jpg) | |
| Breadboard prototype before going into the case | |

## Repository layout

```
firmware_esp32cam/   ESP32-CAM firmware: Bluetooth SPP "QBIT-Hub" + USB serial, 14 expressions (used by desktop-v2)
firmware_uno/        Arduino Uno firmware: USB serial, 10 emotions, weather and charging animations
firmware/            Earlier combined firmware with both [env:uno] and [env:esp32cam] (USB serial, 10 emotions)
desktop/             QBIT Desktop Companion: floating face widget, Control Center, reminders, tray, system stats
desktop-v2/          QBIT Hub: desktop app with Time & Focus, Weather, System, Device (Bluetooth), Face editor
  connect-device.sh  Linux helper: binds the paired QBIT-Hub to /dev/rfcomm0 and starts the app
  rfcomm-bind.c      Replacement for `rfcomm bind`, which BlueZ 5.87+ removed
tools/               Python serial scripts for the OLED (see the table below)
docs/images/         Photos used in this README
  oled_receiver/     Separate Arduino sketch (Adafruit SSD1306) used by some of the Python tools
```

Each firmware folder is its own PlatformIO project. Flash one of them.

## Hardware

| | ESP32-CAM (`firmware_esp32cam`) | Arduino Uno (`firmware_uno`) |
| --- | --- | --- |
| Board | AI-Thinker ESP32-CAM (camera not used) | Arduino Uno (ATmega328P) |
| OLED | SSD1306 128×64, I2C address `0x3C` | SSD1306 128×64, I2C address `0x3C` |
| OLED SDA | **GPIO14** | **A4** |
| OLED SCL | **GPIO15** | **A5** |
| OLED power | 3.3 V and GND | VCC and GND (check your module's voltage) |
| Link to laptop | Classic Bluetooth SPP (`QBIT-Hub`) and USB-UART, 9600 baud | USB serial, 9600 baud |

On the ESP32-CAM the default I2C pins (21/22) are camera pins, so the OLED uses the free GPIO14/15.

## 3D-printed case

The case in the photos is the QBIT enclosure designed by Sean Chang, printed in black. Download the print files from the original listing:

* [MakerWorld: QBIT - Your IoT Desk Robot (ESP32-C3)](https://makerworld.com/en/models/2400803-qbit-your-iot-desk-robot-esp32-c3), linked from the [QBIT README](https://github.com/SeanChangX/QBIT#3d-printed-case-stl)

The original case is made for an ESP32-C3 Super Mini and an SSD1306 128×64 OLED (I2C). This repository uses an ESP32-CAM or an Arduino Uno instead, so the board sits outside the case or needs a modified base.

## 1. Flash the firmware

Install [PlatformIO](https://platformio.org/) (CLI or the VS Code extension), then:

```bash
# ESP32-CAM
cd firmware_esp32cam
pio run -t upload
pio device monitor        # 9600 baud; prints READY after boot

# or Arduino Uno
cd firmware_uno
pio run -t upload
```

The ESP32-CAM has no USB chip. Flash it through an external USB-UART adapter on UART0 (board `TX=GPIO1` → adapter RX, `RX=GPIO3` → adapter TX, GND → GND) with **GPIO0 pulled to GND** while flashing, or use an ESP32-CAM-MB base. The ESP32 build uses the `huge_app.csv` partition table, because classic Bluetooth and U8g2 do not fit the default one.

The ESP32 firmware turns off the brown-out detector. Classic Bluetooth draws current spikes when a client connects, and on weak USB power that reset the board ("connect, then drop"). Give the board a solid 5 V supply.

After boot the OLED shows **"QBIT Hub / Bluetooth / Pair: QBIT-Hub"** and the board prints `READY` on USB and Bluetooth.

## 2. Run a desktop app

Both apps need [Node.js](https://nodejs.org/) and npm (Node.js 22 LTS is recommended in `desktop/README.md`).

### QBIT Hub (`desktop-v2`), with the ESP32-CAM over Bluetooth

```bash
cd desktop-v2
npm install
npm run dev          # Vite + Electron in watch mode
npm run build        # type-check and build
npm start            # run the built app
npm run dist         # portable Windows .exe in release/
```

Tabs: **Overview, Time & Focus** (clock, calendar, alarms, countdown, Pomodoro), **Weather** (search a city; current conditions and a 5-day forecast from Open-Meteo), **System** (CPU, RAM, GPU, battery), **Device**, **Face** (eye size, roundness, spacing and mouth for the resting face), **Reminders** and **Settings**.

Pair the board first:

1. Power the flashed ESP32-CAM and pair **QBIT-Hub** in your operating system's Bluetooth settings. Pairing creates a serial port: `COMx` on Windows, `/dev/rfcomm0` on Linux, `/dev/cu.*` on macOS.
2. On Linux with BlueZ 5.87 or newer, run `./connect-device.sh <MAC> [channel]`. It builds `rfcomm-bind` if needed, binds `/dev/rfcomm0` (asks for sudo) and starts the app. Pass your own board's MAC address; the default in the script is the developer's board.
3. In the app, open **Device → Scan ports**, then **Connect** on the Bluetooth port. **Auto-connect** (on by default in Settings) reconnects to the last port on the next start.

While connected, the app sends only values that changed, because the link runs at 9600 baud:

| Desktop state | Sent to the board | Setting |
| --- | --- | --- |
| Current expression | `E0`–`E13` | Send moods to device |
| Battery percent and charging | `B<percent>,<0\|1>` | always |
| Weather: rain / clear | `R1`/`R0` and `W2` (monsoon) / `W1` (sunny) | Send weather to device |
| Reminder or alarm fires | `A<text>` | always |
| Link up / down | `BT1` / `BT0` | always |

If the board was already running when the app connected, it does not print `READY` again. The Device tab then shows "No READY handshake"; press the board's reset button if you need a fresh handshake.

`serialport` is a native module. If it fails to load, see the rebuild commands in [desktop-v2/README.md](desktop-v2/README.md).

### QBIT Desktop Companion (`desktop`), Windows widget only

```bash
cd desktop
npm install
npm run dev
npm test             # build + expression, smoke and upgrade checks (interactive Windows session)
npm run test:drag    # real mouse drag and position restore
npm run test:hardware
```

A floating, draggable QBIT face with eye tracking, 14 SVG expressions, reminders that keep running in the tray, sound, and CPU/RAM/GPU/battery monitoring. On Windows, `Start-QBIT.cmd` installs, builds and starts it. Details are in [desktop/README.md](desktop/README.md). This app does not talk to the board.

## How QBIT chooses its mood

Both desktop apps share one expression engine (`electron/expressionEngine.ts`):

* Activity score = CPU × 0.45 + RAM × 0.25 + GPU × 0.30. Without a valid GPU reading, CPU and RAM are re-weighted to 100 %. RAM alone cannot make QBIT stressed.
* Moods are smoothed over 5 samples with 4 points of hysteresis and stay for at least 8 seconds, so the face does not flicker.
* Priority, highest first: battery at or below 5 % while discharging (exhausted), reminder or alarm (alert, 12 s), click (playful, 3 s), charger plugged in (charging, 4 s), battery at or below 20 % (worried), hardware activity, then the resting expression from Settings.

The 14 expressions, with their index for the `E<n>` command on the ESP32-CAM firmware:

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| idle | happy | curious | sleepy | focused | excited | surprised | worried | stressed | exhausted | playful | alert | charging | thinking |

The Uno firmware and `firmware/` use 10 emotions instead: 0 Happy, 1 Normal, 2 Sad, 3 Angry, 4 Charging, 5 Sleepy, 6 Excited, 7 Worried, 8 Cool, 9 Alert.

## Serial protocol

One command per line, newline-terminated, 9600 baud. On the ESP32-CAM the same parser reads USB serial and Bluetooth.

| Command | Effect |
| --- | --- |
| `BT1` / `BT0` | Bluetooth icon on / off |
| `B<percent>,<0\|1>` | Battery level and charging flag; plugging in shows the charging face |
| `R1` / `R0` | Rain on / off (rain sets the worried face) |
| `C<text>` | Scrolling clipboard text, 10 s |
| `M<text>` | Scrolling text with the focused face, 10 s |
| `A<text>` | Alert text with the alert face, 5 s |
| `D<text>` | Dashboard text, 8 s |
| `W1` / `W2` | Sunny / monsoon animation, up to 5 minutes |
| `E<n>` | Set the expression directly (`E0`–`E13` on ESP32-CAM, `E0`–`E9` on Uno) |
| `P` | Demo: cycle through every expression |

Quick test from a serial monitor: send `E1`, then `B45,1`, then `AHello QBIT`.

## Python tools

```bash
cd tools
python -m pip install -r requirments.txt
```

Most scripts have the serial port written at the top of the file (`SERIAL_PORT` / `PORT`). Change it to your board's port before running.

| Script | What it does | Port / baud in the file |
| --- | --- | --- |
| `oled_smart.py` | Main hub: battery, weather (Coimbatore), music, clipboard; `python oled_smart.py notify "text"` sends one alert | COM4, 9600 |
| `oled_auto.py` | Auto-cycling dashboard | COM3, 9600 |
| `oled_dashboard.py` | Weather, battery, CPU/RAM, music visualiser, notifications, calendar | COM4, 9600 |
| `oled_hub.py` | Auto-cycles battery, weather, CPU, brightness, time; clipboard and brightness changes | COM3, 9600 |
| `oled_notify.py` | Ctrl+Shift+O sends the clipboard; console messages; Windows notifications | COM3, 9600 |
| `clipboard_oled.py` | Copied text appears on the OLED | COM3, 9600 |
| `notify_listener.py` | Watches the foreground window and Phone Link for notifications | |
| `allow_clicker.py` | Shows "Allow?" dialogs on the OLED; a button on the board clicks Allow / Decline | COM3, 9600 |
| `trackpad_oled.py` | Moves a cursor on the OLED with the laptop trackpad | COM3, 115200 |
| `send_time.py` | Sends `THH:MM:SS` every second (for `oled_receiver.ino`) | COM3, 9600 |
| `server.py` | Web dashboard that streams frames to the board (`--port`, `--baud`, default 2,000,000) | argument |

`send_time.py` and some older scripts use commands (`T…`, `NOTIFY|…`) that only the separate sketch in `tools/oled_receiver/` understands, not the PlatformIO firmware.

## Known issues

* `desktop-v2` sends `FG<eyeW>,<eyeH>,<radius>,<gap>,<mouth>` (Face tab) and `T<hh:mm>|<date>` (Device tab), but `firmware_esp32cam` does not handle these commands yet, so they have no effect on the OLED.
* The emotion table in `desktop-v2/README.md` (10 emotions, `E0`–`E9`) is out of date. The code sends `E0`–`E13`, matching `firmware_esp32cam`. Do not use `desktop-v2` with the Uno firmware: its emotion numbers differ.
* `server.py` reads `dashboard.html` and `include/sys_idle.h`, which are not in the repository. `sys_idle.h` is the idle animation from the original [QBIT firmware](https://github.com/SeanChangX/QBIT/tree/main/firmware/include) (CC BY-NC-SA 4.0).
* The Python requirements file is spelled `requirments.txt`.
* `desktop-v2/rfcomm-bind` is a compiled Linux binary; `connect-device.sh` rebuilds it from `rfcomm-bind.c` when it is missing.

## Credits

* **QBIT** by **Sean Chang** ([@SeanChangX](https://github.com/SeanChangX)): the original open-source ESP32-C3 desk companion robot, its retro-computer enclosure, and the QBIT name and idle animation. Repository: [SeanChangX/QBIT](https://github.com/SeanChangX/QBIT). Website: [qbit.labxcloud.com](https://qbit.labxcloud.com). Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
* **Enclosure:** [QBIT - Your IoT Desk Robot (ESP32-C3)](https://makerworld.com/en/models/2400803-qbit-your-iot-desk-robot-esp32-c3) on MakerWorld, by Sean Chang.
* **Libraries:** [U8g2](https://github.com/olikraus/u8g2) by olikraus, [serialport](https://serialport.io/), [systeminformation](https://systeminformation.io/), [electron-store](https://github.com/sindresorhus/electron-store), [Lucide](https://lucide.dev/) icons, [Open-Meteo](https://open-meteo.com/) weather API.

### This repository

From the commit history:

* [Dharshaneshwaran](https://github.com/Dharshaneshwaran): ESP32-CAM and Uno firmware, Python tools, QBIT Hub (desktop-v2), Bluetooth link
* VIPranav: QBIT Desktop Companion (desktop)

## License

The original QBIT project is licensed under CC BY-NC-SA 4.0: you must credit the author, you may not use it commercially without the author's permission, and adaptations must be shared under the same licence. Parts of this repository that adapt QBIT (the case, the name, the idle animation used by `server.py`) are covered by those terms.

This repository does not have its own `LICENSE` file yet. Until one is added, the original code here is all rights reserved by its authors.
