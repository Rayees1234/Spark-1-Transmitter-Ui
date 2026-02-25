# 🎮 Spark 1 — Transmitter UI Designs

> Collection of custom-designed drone transmitter interfaces built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies.

[![Tech](https://img.shields.io/badge/Built_With-HTML%2FCSS%2FJS-f7df1e?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web)
[![Protocol](https://img.shields.io/badge/Protocol-WebSocket-010101?logo=websocket&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
[![Responsive](https://img.shields.io/badge/Optimized-Mobile_Landscape-blue)](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)

---

## 🎯 Overview

These are the **standalone transmitter interface prototypes** for the [Spark 1 Drone Controller](https://github.com/Rayees1234/Spark-1-Controller). Each HTML file is a fully self-contained, mobile-optimized drone control interface that communicates with the ESP32 via WebSocket.

All interfaces are designed for **landscape mode** on mobile devices, with touch-optimized controls and real-time telemetry display.

---

## 🎮 Transmitter Interfaces

| File | Mode | Control Method | Key Features |
|------|------|---------------|--------------|
| `transmitter1.html` | **Joystick** | Dual virtual joysticks (nipple.js) | Classic RC layout, throttle + yaw (left), pitch + roll (right) |
| `transmitter2.html` | **Button** | Discrete directional buttons | Increment/decrement per press, adjustable step size |
| `Transmitter3.html` | **KINETIC LINK** | Sci-fi themed interface | Built-in failsafe, auto-landing, connection monitoring |
| `transmitter4.html` | **Elite** | Premium joystick UI | Full telemetry overlay, glassmorphism design |
| `transmitter5.html` | **Enhanced** | Advanced joystick + trim | Trim controls, sensitivity slider, multi-rate |

---

## ✨ Common Features

- 📱 **Mobile-first** — Optimized for landscape touch screens
- 🔌 **WebSocket** — Real-time bidirectional data at up to 50Hz
- 📊 **Live Telemetry** — Throttle, Yaw, Roll, Pitch values displayed in real-time
- 🛡️ **Arm/Disarm** — Safety controls for motor activation
- ⚙️ **Configurable** — Send rate (20-50Hz), sensitivity, and control response
- 🎨 **Dark Theme** — Sleek aerospace-inspired dark UI with gradient accents
- 🔒 **Landscape Lock** — Auto-hides content in portrait mode with rotation prompt

---

## 🏗️ Architecture

```
┌────────────────────┐     WebSocket      ┌──────────────────┐
│  Transmitter HTML  │◄──────────────────►│    ESP32 Drone   │
│                    │  ws://192.168.4.1   │                  │
│  • Touch Input     │                    │  • WiFi AP       │
│  • Joystick/Button │  JSON payload:     │  • SBUS output   │
│  • Telemetry UI    │  {throttle, yaw,   │  • MSP telemetry │
│  • Failsafe Logic  │   roll, pitch,     │  • Failsafe      │
│                    │   aux1, aux2}      │                  │
└────────────────────┘                    └──────────────────┘
```

---

## 🚀 Usage

Each file is **self-contained** — just open in a browser:

1. Connect your phone to the drone's WiFi AP (`DroneAP`)
2. Open any transmitter HTML file in your mobile browser
3. Rotate to landscape mode
4. Fly! 🚁

### For Development
```bash
# Serve locally
npx http-server -p 8080
# Open http://localhost:8080/transmitter1.html on your phone
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic structure with mobile meta tags
- **CSS3** — Glassmorphism, gradients, `vh`/`vw` responsive units, CSS Grid
- **JavaScript** — Vanilla JS, WebSocket API, Touch Events
- **nipple.js** — Virtual joystick library (CDN)

---

## 📜 License

MIT License

## 👨‍💻 Author

**Rayees** — Part of the [Spark 1 Drone Project](https://github.com/Rayees1234/Spark-1-Controller)
