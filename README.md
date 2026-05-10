# 🌍 ECO-SORTER — AI-Powered Robotic Waste Sorting System

<p align="center">
  <img src="assets/project_snapshot.png" alt="ECO-SORTER Project" width="400">
</p>

<p align="center">
  <strong>An intelligent robotic arm that classifies and sorts waste into Plastic, Paper, and Organic bins using AI image recognition.</strong>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-hardware-requirements">Hardware</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-usage">Usage</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="docs/CODE_REVIEW.md">Code Review</a>
</p>

---

## 📋 Overview

**ECO-SORTER** is an educational robotics project built with [PictoBlox](https://thestempedia.com/product/pictoblox/) (a Scratch 3.0-based coding platform) that demonstrates the intersection of **AI/Machine Learning** and **physical robotics**. 

The system uses a **4-DOF robotic arm** controlled by an **Arduino Uno** to physically pick up waste items, classify them using a **Google Teachable Machine** image classification model via webcam, and sort them into the correct recycling bin.

### How It Works

```
📷 Webcam captures item → 🧠 AI classifies (plastic/paper/organic) → 🤖 Arm picks & sorts → ♻️ Item in correct bin
```

## ✨ Features

| Feature | Description |
|---|---|
| 🧠 **AI Classification** | Google Teachable Machine model identifies waste as plastic, paper, or organic |
| 🤖 **4-DOF Robotic Arm** | Base rotation, shoulder, elbow, wrist + gripper servo control |
| 🎮 **Teach Mode** | Manual keyboard controls to calibrate arm positions |
| 🔄 **Auto Sort Mode** | One-press scanning and sorting with press-to-execute workflow |
| 📊 **Sort Counters** | Real-time tracking of items sorted per category |
| 🛡️ **Safety Clamping** | Servo angles clamped to 0°-180° to prevent hardware damage |
| 🏠 **Home Position** | Automatic return to safe rest position between sort cycles |

## 🔧 Hardware Requirements

### Components

| Component | Specification | Quantity |
|---|---|---|
| **Microcontroller** | Arduino Uno | 1 |
| **Servo Motors** | SG90 or MG996R (standard) | 5 |
| **Robotic Arm** | 4-DOF arm kit (3D printed or commercial) | 1 |
| **Webcam** | USB webcam (720p minimum) | 1 |
| **Power Supply** | 5V 3A external supply (for servos) | 1 |
| **USB Cable** | Type-A to Type-B (Arduino) | 1 |
| **Sorting Bins** | Small containers for plastic, paper, organic | 3 |

### Servo Pin Mapping

| Arduino Pin | Joint | Home Angle | Range |
|---|---|---|---|
| Pin 3 | Base Rotation | 90° | 0°-180° |
| Pin 5 | Shoulder Up/Down | 150° | 0°-180° |
| Pin 6 | Elbow Up/Down | 35° | 0°-180° |
| Pin 9 | Wrist Rotation | 85° | 0°-180° |
| Pin 11 | Gripper Open/Close | 110° open / 50° close | 0°-180° |

### Wiring Diagram

```
Arduino Uno
┌──────────────────┐
│  Pin 3  ────────── Base Servo (orange wire)
│  Pin 5  ────────── Shoulder Servo
│  Pin 6  ────────── Elbow Servo
│  Pin 9  ────────── Wrist Servo
│  Pin 11 ────────── Gripper Servo
│  5V     ────────── External 5V Supply (+)  ──── All Servo VCC (red)
│  GND    ────────── External 5V Supply (-)  ──── All Servo GND (brown)
└──────────────────┘
```

> ⚠️ **Important:** Do NOT power all 5 servos from the Arduino's 5V pin. Use an external 5V power supply with common ground.

## 📦 Installation

### Prerequisites

1. **PictoBlox** v9.0.0 or later — [Download here](https://thestempedia.com/product/pictoblox/download-pictoblox/)
2. **Arduino Uno** with USB cable
3. **Google Chrome** (for Teachable Machine webcam access)

### Setup Steps

1. **Clone this repository:**
   ```bash
   git clone https://github.com/<your-username>/ECO-SORTER.git
   cd ECO-SORTER
   ```

2. **Open the project in PictoBlox:**
   - Launch PictoBlox
   - Go to **File → Open**
   - Select `ECO-SORTER-FIXED.sb3`

3. **Connect Arduino:**
   - Plug in your Arduino Uno via USB
   - In PictoBlox, click **Board → Arduino Uno**
   - Click **Connect** and select the correct COM port
   - Ensure mode is set to **Stage Mode** (not Upload Mode)

4. **Verify Teachable Machine model:**
   - The AI model URL is pre-configured: `https://teachablemachine.withgoogle.com/models/K1m6_tiUM/`
   - Ensure you have internet access for the model to load
   - The model classifies: `plastic`, `paper`, `organic`

5. **Click the green flag** 🟢 to initialize all servos and variables.

## 🎮 Usage

### Step 1: Calibrate Positions (Teach Mode)

Use keyboard controls to manually position the arm at each location:

| Key | Action |
|---|---|
| `←` `→` | Rotate base left/right (±5°) |
| `↑` `↓` | Move shoulder up/down (±10°) |
| `W` / `Z` | Move elbow up/down (±10°) |
| `E` / `Q` | Rotate wrist up/down (±10°) |
| `A` / `D` | Open/close gripper (±10°) |

### Step 2: Save Positions

Move the arm to each position and save:

| Key | Saves Position For |
|---|---|
| `0` | 📍 Object pickup location |
| `1` | 🥤 Plastic bin drop-off |
| `2` | 📄 Paper bin drop-off |
| `3` | 🍎 Organic bin drop-off |

### Step 3: Auto Sort

1. Press **`Space`** — The arm goes home and the webcam scans the item
2. The AI classifies the item and displays the result
3. Press **`M`** — The arm executes the full sort cycle:
   - Goes to home position
   - Moves to object pickup location (with raised approach)
   - Opens gripper, lowers to grab, closes gripper
   - Lifts item, returns home
   - Carries to the correct bin
   - Lowers into bin, releases item
   - Returns home and increments counter

### On-Screen Monitors

The stage displays real-time variable monitors:
- `arm_base`, `arm_shoulder`, `arm_elbow` — current servo angles
- `organic_counter`, `paper_counter`, `plastic_counter` — items sorted
- `object_detected` — current AI classification result
- All calibrated bin positions

## 🏗️ Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full system architecture diagram.

### Key Components

```
┌─────────────────────────────────────────────────────────────────┐
│                      PictoBlox (Stage Mode)                     │
│                                                                  │
│  ┌──────────┐   ┌───────────┐   ┌──────────────────────────┐    │
│  │ Teachable│   │  Custom   │   │    Event Handlers         │    │
│  │ Machine  │──▶│ Blocks    │──▶│  • Green Flag (init)      │    │
│  │ AI Model │   │ • move arm│   │  • Key press (manual)     │    │
│  └──────────┘   │ • go home │   │  • Space (scan)           │    │
│                 │ • move    │   │  • M (sort)               │    │
│                 │   shoulder│   │  • 0-3 (save positions)   │    │
│                 └───────────┘   └──────────────────────────┘    │
│                        │                                         │
│                        ▼                                         │
│              ┌──────────────────┐                                │
│              │  Serial/USB      │                                │
│              │  Communication   │                                │
│              └──────────────────┘                                │
│                        │                                         │
└────────────────────────┼────────────────────────────────────────┘
                         │
                         ▼
              ┌──────────────────┐
              │   Arduino Uno    │
              │                  │
              │  Pin 3: Base     │
              │  Pin 5: Shoulder │
              │  Pin 6: Elbow    │
              │  Pin 9: Wrist    │
              │  Pin 11: Gripper │
              └──────────────────┘
```

## 📁 Repository Structure

```
ECO-SORTER/
├── ECO-SORTER-FIXED.sb3       # Main PictoBlox project file (bug-fixed)
├── README.md                   # This documentation
├── LICENSE                     # MIT License
├── .gitignore                  # Git ignore rules
├── docs/
│   ├── CODE_REVIEW.md          # Detailed code review & bug analysis
│   ├── ARCHITECTURE.md         # System architecture documentation
│   └── SETUP_GUIDE.md          # Step-by-step hardware setup guide
└── assets/
    └── project_snapshot.png    # Project screenshot
```

## 🐛 Bug Fixes Applied

This version includes the following fixes over the original:

| Fix | Description | Severity |
|---|---|---|
| **Servo Clamping** | All manual controls now clamp servo angles to 0°-180° range | 🔴 HIGH |
| **Base Direction** | Fixed inverted ←/→ base rotation controls | 🟡 LOW |
| **Sort Validation** | M key now validates scan data exists before sorting | 🟠 MEDIUM |
| **Object Reset** | `object_detected` cleared after each sort cycle | 🟠 MEDIUM |

See [docs/CODE_REVIEW.md](docs/CODE_REVIEW.md) for the full analysis.

## 🛠️ Customization

### Training Your Own AI Model

1. Go to [Teachable Machine](https://teachablemachine.withgoogle.com/)
2. Create an **Image Project**
3. Add classes for your waste categories
4. Train with webcam samples (50+ per class recommended)
5. Export and copy the model URL
6. In PictoBlox, update the Teachable Machine extension URL

### Adjusting Servo Parameters

Modify the green flag initialization block to change:
- `open_gripper` / `close_gripper` — gripper angles
- Home position angles (base: 90°, shoulder: 150°, elbow: 35°, wrist: 85°)
- Step size in the `move arm` block (currently 5° per step)

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 👥 Credits

- **AI Model**: [Google Teachable Machine](https://teachablemachine.withgoogle.com/)
- **Platform**: [PictoBlox by STEMpedia](https://thestempedia.com/product/pictoblox/)
- **Sprite**: Tobi character (PictoBlox built-in)

---

<p align="center">
  Made with ♻️ for a cleaner planet
</p>
