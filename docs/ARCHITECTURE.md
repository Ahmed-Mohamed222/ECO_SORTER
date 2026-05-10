# ECO-SORTER — System Architecture

## System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                     PictoBlox (Stage Mode)                           │
│                                                                      │
│  ┌─────────────┐     ┌──────────────┐     ┌───────────────────────┐  │
│  │  Teachable   │     │   Custom     │     │   Event Handlers      │  │
│  │  Machine AI  │────▶│   Blocks     │────▶│                       │  │
│  │  (webcam)    │     │  • move arm  │     │  🟢 Green Flag (init) │  │
│  └─────────────┘     │  • go home   │     │  ⬅➡⬆⬇ Manual ctrl    │  │
│                      │  • move      │     │  0-3 Save positions   │  │
│                      │    shoulder  │     │  Space = Scan         │  │
│                      └──────────────┘     │  M = Sort             │  │
│                             │             └───────────────────────┘  │
│                             ▼                                        │
│                    ┌────────────────┐                                 │
│                    │ Serial / USB   │                                 │
│                    └────────────────┘                                 │
└─────────────────────────────┬────────────────────────────────────────┘
                              │
                              ▼
                    ┌────────────────┐
                    │  Arduino Uno   │
                    │                │
                    │  Pin 3: Base   │
                    │  Pin 5: Shldr  │
                    │  Pin 6: Elbow  │
                    │  Pin 9: Wrist  │
                    │  Pin 11: Grip  │
                    └────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │ Plastic  │   │  Paper   │   │ Organic  │
        │   Bin    │   │   Bin    │   │   Bin    │
        └──────────┘   └──────────┘   └──────────┘
```

## Data Flow

### Scan Phase (Space key)
```
Webcam → Teachable Machine API → Class Label → object_detected variable
```

### Sort Phase (M key)
```
object_detected → if/else chain → select bin coordinates → move arm sequence
```

### Move Arm Sequence (per joint)
```
repeat until arm_joint = target_joint:
    if arm < target → change by +5 (clamp if overshoot)
    else            → change by -5 (clamp if overshoot)
    set servo to arm_joint angle
```

## Variable Map

### Position Variables (4 per location × 5 locations = 20)

| Location | Base | Shoulder | Elbow | Wrist |
|---|---|---|---|---|
| **Current Arm** | arm_base | arm_shoulder | arm_elbow | arm_wrist |
| **Target** | target_base | target_shoulder | target_elbow | target_wrist |
| **Object Pickup** | object_base | object_shoulder | object_elbow | object_wrist |
| **Plastic Bin** | plastic_base | plastic_shoulder | plastic_elbow | plastic_wrist |
| **Paper Bin** | paper_base | paper_shoulder | paper_elbow | paper_wrist |
| **Organic Bin** | organic_base | organic_shoulder | organic_elbow | organic_wrist |

### Control Variables

| Variable | Purpose | Default |
|---|---|---|
| open_gripper | Angle for open position | 110° |
| close_gripper | Angle for closed position | 50° |
| gripper_angle | Current manual gripper angle | 110° |
| object_detected | AI classification result | "" |
| organic_counter | Items sorted to organic | 0 |
| paper_counter | Items sorted to paper | 0 |
| plastic_counter | Items sorted to plastic | 0 |

## Custom Blocks (Procedures)

### `move arm (base, shoulder, elbow, wrist)`
Moves all 4 joints sequentially to target angles using ±5° steps with overshoot clamping. Joint order: shoulder → elbow → wrist → base.

### `move shoulder (angle)`
Moves only the shoulder joint to a target angle. Used for lowering/lifting during pick-and-place operations.

### `go home`
Returns arm to default rest position (90°, 150°, 35°, 85°) by calling `move arm`.

## Sort Cycle State Machine

```
START → go home → move to object (raised) → open gripper
  → lower shoulder to object → close gripper → wait 0.4s
  → lift shoulder (raised) → go home
  → move to bin (raised) → lower shoulder into bin
  → wait 0.4s → open gripper → wait 0.4s
  → lift shoulder (raised) → go home → increment counter
  → clear object_detected → END
```
