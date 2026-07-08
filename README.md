# Automated Farm Monitor & Control

Two parts:

1. **`esp32-firmware/`** — Arduino sketch that reads sensors, runs the automation
   algorithm (hysteresis control for irrigation, ventilation, and grow lights),
   and exposes a JSON REST API over WiFi.
2. **`android-app/`** — Native Kotlin Android Studio project that polls the
   ESP32 and shows live readings, a soil-moisture trend chart, and manual
   override switches.

## 1. ESP32 firmware setup

**Wiring**

| Component              | ESP32 Pin |
|-------------------------|-----------|
| Soil moisture sensor    | GPIO 34 (analog) |
| Photoresistor / LDR     | GPIO 35 (analog) |
| DHT22 temp/humidity     | GPIO 4   |
| Pump relay              | GPIO 25  |
| Fan relay               | GPIO 26  |
| Grow light relay        | GPIO 27  |

Use relay modules (not the sensors/actuators directly) to switch the pump,
fan, and lights — the ESP32 GPIO pins can't drive them directly.

**Software**

1. Install the Arduino IDE (or PlatformIO) and add ESP32 board support.
2. Install libraries via Library Manager: `ArduinoJson`, `DHT sensor library`
   (Adafruit), `Adafruit Unified Sensor`.
3. Open `esp32-firmware/esp32-firmware.ino`.
4. Edit `WIFI_SSID` and `WIFI_PASSWORD` at the top of the file.
5. Optionally recalibrate `soilDryRaw` / `soilWetRaw` for your specific
   soil sensor (dip it in dry air vs. water and read the raw ADC values
   over Serial).
6. Upload to the ESP32. Open the Serial Monitor at 115200 baud — it will
   print the IP address once connected.

**API exposed by the ESP32** (all JSON):

- `GET /status` — current sensor readings, actuator states, and a short
  soil-moisture history for the chart.
- `GET /config` / `POST /config` — read/write automation thresholds and
  auto/manual mode.
- `POST /control` — manual on/off for pump, fan, grow light (only takes
  effect while auto mode is off).

## 2. Android app setup

1. Open `android-app/` in Android Studio (Giraffe or newer).
2. Let Gradle sync — it will pull in Retrofit, OkHttp, and MPAndroidChart.
3. Build and run on a phone connected to the **same WiFi network** as the
   ESP32.
4. On first launch, tap **Automation Settings** and enter the ESP32's IP
   address (printed in the Serial Monitor) or try `farm.local`.
5. Back on the main screen, readings refresh automatically every 4 seconds.
   Pull down to refresh manually. Toggle **Automatic Mode** off to reveal
   manual switches for the pump, fan, and grow light.

## Notes

- The automation logic runs on the ESP32 itself, so irrigation/ventilation/
  lighting keep working even if the phone is off or out of range.
- The app talks to the ESP32 over plain HTTP on your local network, which
  is why `network_security_config.xml` allows cleartext traffic — it isn't
  used for any internet-facing connection.
- Soil moisture history is kept in RAM on the ESP32 (last ~3 minutes at
  3-second intervals) purely for the trend chart; it resets on reboot.
