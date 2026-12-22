# 🌱 GROW WITH ME

> **An Interactive Horticultural Therapy-Based Wellbeing System for Young Adults**

[![Arduino](https://img.shields.io/badge/Arduino-ESP32-00979D?logo=Arduino&logoColor=white)](https://www.arduino.cc/)
[![MQTT](https://img.shields.io/badge/MQTT-BEMFA-660066?logo=mqtt&logoColor=white)](https://bemfa.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-success.svg)]()

---

## 📖 Overview

While researching the mental wellbeing of young adults, I became increasingly aware of how **academic pressure**, **career uncertainty**, and **social isolation** can affect their everyday lives. Although interacting with plants can provide a calming experience, many young people lack opportunities to connect with nature in their daily routines. Meanwhile, the responsibilities of plant care — such as understanding environmental conditions and maintaining regular care — can become an additional burden for beginners.

**GROW WITH ME** is an interactive **horticultural therapy-based wellbeing system** that combines a mobile application, a smartwatch, and an IoT-enabled plant device. By integrating environmental monitoring, plant-care guidance, and sensory activities such as **touch, smell, and deep breathing**, the system transforms everyday plant care into an accessible and engaging experience.

The project aims to encourage young people to:
- 🌿 Reconnect with nature
- 🧘 Develop mindful daily routines
- 💚 Explore the potential of horticultural therapy in supporting emotional wellbeing

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🌡️ **Environmental Monitoring** | Real-time tracking of temperature, humidity, light, soil moisture, and water level |
| 💧 **Automatic Watering** | Smart irrigation triggered by soil moisture thresholds |
| 💡 **Automatic Lighting** | Adaptive LED lighting based on ambient light levels |
| 🔔 **Alerts & Feedback** | Buzzer notifications when the water tank runs low |
| 📺 **Local Display** | Live sensor readings on a 16×2 I²C LCD |
| ☁️ **Cloud Connectivity** | WiFi + MQTT for remote data upload and control |
| 📱 **Mobile & Smartwatch Sync** | Companion apps for mindful care routines |
| 🧠 **Sensory Engagement** | Guided touch, smell, and deep-breathing activities |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    GROW WITH ME Ecosystem                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────┐      ┌──────────────┐     ┌───────────┐  │
│   │  Mobile App  │◄────►│   MQTT Cloud │◄───►│ Smartwatch│  │
│   └──────┬───────┘      │  (BEMFA)     │     └───────────┘  │
│          │              └──────┬───────┘                    │
│          │                     │                            │
│          ▼                     ▼                            │
│   ┌──────────────────────────────────────┐                  │
│   │      IoT Plant Device (ESP32)        │                  │
│   │  ┌──────────┐  ┌──────────┐  ┌────┐  │                  │
│   │  │ Sensors  │  │ Actuators│  │LCD │  │                  │
│   │  │ • DHT11  │  │ • Pump   │  │16x2│  │                  │
│   │  │ • Soil   │  │ • LED    │  └────┘  │                  │
│   │  │ • Light  │  │ • Buzzer │          │                  │
│   │  │ • Water  │  └──────────┘          │                  │
│   │  └──────────┘                        │                  │
│   └──────────────────────────────────────┘                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Hardware Requirements

| Component | Model / Spec | Purpose |
|-----------|-------------|---------|
| Microcontroller | ESP32 DevKit | Main controller |
| Temperature & Humidity | DHT11 | Ambient sensing |
| Soil Moisture Sensor | Analog capacitive | Soil hydration |
| Water Level Sensor | Analog | Tank monitoring |
| Light Sensor | Analog LDR | Ambient lighting |
| Display | 16×2 I²C LCD (0x27) | Local readout |
| Water Pump | DC pump + motor driver | Irrigation |
| LED | Grove LED | Supplemental lighting |
| Buzzer | Active buzzer | Audio alerts |

### 📌 Pin Mapping

| Function | ESP32 GPIO |
|----------|-----------|
| DHT11 Data | GPIO 4 |
| LED | GPIO 12 |
| Buzzer | GPIO 15 |
| Motor Driver INA | GPIO 18 |
| Motor Driver INB | GPIO 19 |
| Soil Moisture | GPIO 33 |
| Water Level | GPIO 34 |
| Light Sensor | GPIO 35 |

---

## 📚 Software Requirements

### Arduino Libraries

Install the following via the **Library Manager** in the Arduino IDE:

```text
- PubSubClient          (by Nick O'Leary)       → MQTT communication
- LiquidCrystal_I2C     (by Frank de Brabander) → LCD display
- DHT sensor library    (by Adafruit)           → DHT11 reading
- SimpleTimer           (by Marcello Romani)    → Non-blocking timers
```

> **Note:** `WiFi.h` is bundled with the ESP32 board package. Make sure to install the **ESP32 board support** via *Boards Manager*.

### Board Configuration

- **Board:** ESP32 Dev Module
- **Upload Speed:** 115200
- **Flash Frequency:** 80 MHz
- **Partition Scheme:** Default

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/grow-with-me.git
cd grow-with-me
```

### 2. Configure Credentials

Open the firmware file and update the following:

```cpp
// ⚠️ Replace with your own WiFi credentials
const char* ssid     = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// ⚠️ Replace with your own BEMFA UID
const String UID     = "YOUR_BEMFA_UID";
const char* UserName = "";
const char* PassWord = "";
```

> 🔐 **Security Tip:** Never commit real credentials to a public repository. Consider using a `secrets.h` file (add it to `.gitignore`) or platform-specific secure storage.

### 3. Flash the Firmware

1. Connect the ESP32 via USB.
2. Select the correct board and port in the Arduino IDE.
3. Click **Upload** and wait for confirmation.

### 4. Verify Operation

Open the **Serial Monitor** (9600 baud) and confirm:

```
Connecting to YOUR_WIFI_SSID
...
WiFi connected
IP address: 192.168.x.x
Connecting to MQTT...Connected
```

---

## ☁️ MQTT Topics (BEMFA)

### 📥 Subscribe (Device → receives commands)

| Topic | Payload | Action |
|-------|---------|--------|
| `pump` | `pump_on` / `pump_off` | Manual pump control |
| `auto` | `auto_on` / `auto_off` | Toggle automatic mode |

### 📤 Publish (Device → cloud, every 500 ms)

| Topic | Payload | Unit |
|-------|---------|------|
| `temperature` | `float` | °C |
| `moisture` | `float` | %RH |
| `light` | `int` | raw ADC |
| `soil` | `float` | % |
| `water` | `float` | cm |

---

## 🔄 System Logic

### Automatic Lighting
```text
IF ambient_light < 2500  → LED OFF
ELSE                     → LED ON
```

### Automatic Watering
```text
IF soil_moisture < 30%:
    IF water_level > 2 cm  → Pump ON,  Buzzer OFF
    ELSE                   → Pump OFF, Buzzer ON (low water alert)
ELSE:
    IF water_level > 2 cm  → Pump OFF, Buzzer OFF
    ELSE                   → Pump OFF, Buzzer ON
```

---

## 🗂️ Project Structure

```
grow-with-me/
├── firmware/
│   └── grow_with_me.ino        # ESP32 main firmware
├── docs/
│   ├── architecture.png
│   └── user_flow.pdf
├── mobile-app/                 # Mobile application (companion)
├── smartwatch/                 # Smartwatch integration
├── README.md
├── LICENSE
└── .gitignore                  # Excludes secrets.h
```

---

## 🗺️ Roadmap

- [x] IoT device with multi-sensor monitoring
- [x] MQTT cloud integration
- [x] Automatic watering & lighting
- [x] LCD local feedback
- [ ] 🚧 Mobile application UI (in progress)
- [ ] 🚧 Smartwatch companion (in progress)
- [ ] 📋 Guided sensory activities (touch / smell / breathing)
- [ ] 📊 Long-term wellbeing data dashboard
- [ ] 🔋 Low-power optimization (deep sleep)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a **Pull Request**

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- **BEMFA** for providing accessible IoT cloud services
- **Adafruit** for the DHT sensor library
- **Nick O'Leary** for PubSubClient
- All researchers and practitioners advancing **horticultural therapy** as a mental health intervention

---

## 📬 Contact

**Zachary** — Project Author

- 📧 Email: your.email@example.com
- 🔗 GitHub: [@your-username](https://github.com/your-username)

---

<p align="center">
  <i>🌱 Grow with Me — because caring for a plant is a small, gentle way of caring for yourself.</i>
</p >
