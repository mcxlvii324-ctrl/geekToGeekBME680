# geekToGeekBME680
Waveshare geek to BME680.Weather full conditions.
# 🌡️ Waveshare ESP32-C6-GEEK + BME680 All-in-One Weather & Air Quality Station

A complete, dual-screen weather and indoor air quality monitoring station built on the **Waveshare ESP32-C6-GEEK** paired with a **Bosch BME680** environmental sensor.

Designed with **LCD Wizard**, featuring live weather updates, real-time clock, indoor telemetry (Temperature, Humidity, Pressure, Gas Resistance, Air Quality %), animated fire graphics, and instant screen switching via the onboard **BOOT** button.

[![Watch the Demo on YouTube Shorts](https://shields.io)](https://www.youtube.com/shorts/c0tEjcB36Eg)

---

## ✨ Features

* **Dual-Screen LVGL Interface**:
  * **Screen 1 (Outdoor Weather & Time):** Live clock, current temperature, weather conditions, and forecast for any target city.
  * **Screen 2 (Indoor BME680 Telemetry):** Real-time Temperature (°C), Relative Humidity (%), Barometric Pressure (hPa), Gas Resistance (kOhm), and dynamic Air Quality percentage/status (`Poor` / `Good` / `Excellent`) alongside a cozy animated fireplace.
* **Hardware Button Page Toggle:** Seamless switching between Screen 1 and Screen 2 using the onboard **BOOT button (GPIO 9)** with hardware debounce.
* **Smart Heater Stabilization & Baseline Tracking:** Proper forced-mode heating profile (`300°C` for `100ms`) with initial warm-up stabilization and adaptive clean-air baseline calculation (no heavy BSEC blob required).
* **Full 16MB Flash Utilization:** Configured properly for the ESP32-C6-GEEK's 16MB (128Mb) onboard Flash.

---

## 🛠️ Hardware & Pinout

| Component | Pin / Parameter | Notes |
| :--- | :--- | :--- |
| **Board** | Waveshare ESP32-C6-GEEK | 1.14" ST7789 IPS Display (`135x240`), 16MB Flash |
| **Sensor** | Bosch BME680 | I2C Address: `0x77` (`BME68X_I2C_ADDR_HIGH`) |
| **I2C SDA** | `GPIO 7` | Connected via onboard Grove/I2C header |
| **I2C SCL** | `GPIO 8` | Connected via onboard Grove/I2C header |
| **Page Switch** | `GPIO 9` | Onboard `BOOT` button (`Active LOW`, `INPUT_PULLUP`) |
| **Display SPI** | `SCK: 1`, `MOSI: 2`, `DC: 3`, `RST: 4`, `CS: 5`, `BL: 6` | ST7789 hardware SPI routing |

---

## 🚀 Flashing & Build Settings

### Option A: Flashing Pre-compiled Firmware (`.bin`)
If you are flashing the complete merged binary (`0x0`), use **SerialWizard** or `esptool.py`:

```bash
esptool.py --chip esp32c6 write_flash 0x0 firmware.bin
```
*(Tip: Hold the **BOOT** button while plugging the ESP32-C6-GEEK into USB if it does not enter download mode automatically).*

### Option B: Building from Source (Arduino IDE)
Make sure your **Tools** menu matches the exact hardware specs of the ESP32-C6-GEEK:
* **Board:** `ESP32C6 Dev Module`
* **Flash Size:** `16MB (128Mb)` *(⚠️ Do not leave at 2MB/4MB or custom partition tables will fail to boot)*
* **USB CDC On Boot:** `Enabled`

---

## 🧠 How the BME680 Air Quality & Warm-Up Works

Unlike basic temperature sensors, the BME680's MOX gas sensor requires thermal stabilization before producing reliable VOC resistance readings:
1. **Heater Profile:** Configured via Bosch's `bme68x` library at `300°C` for `100ms` in `BME68X_FORCED_MODE`.
2. **Warm-Up Phase:** Upon boot, the sensor runs initial stabilization cycles so the hotplate reaches thermal equilibrium before locking in the baseline.
3. **Dynamic Air Quality (%):** Compares live gas resistance (`kOhm`) against the highest clean-air baseline observed since startup, classifying air quality into **Excellent**, **Good**, or **Poor**.

---

## 🎥 Video Demo

Check out the hardware in action switching screens via the BOOT button:  
👉 **[Waveshare C6-GEEK to BME680 Demo (YouTube Shorts)](https://www.youtube.com/shorts/c0tEjcB36Eg)**

---

## 🙌 Credits

* UI & Automation logic built with **[LCD Wizard](https://lcdwizard.com)**
* Tested & debugged on the **Waveshare ESP32-C6-GEEK**
