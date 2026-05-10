# ECO-SORTER — Hardware Setup Guide

## Prerequisites

- Arduino Uno board
- USB Type-A to Type-B cable
- 5 servo motors (SG90 or MG996R)
- 4-DOF robotic arm kit
- External 5V 3A power supply
- USB webcam (720p+)
- 3 sorting bins/containers
- PictoBlox v9.0.0+ installed

## Step 1: Assemble the Robotic Arm

Assemble your 4-DOF arm kit following the manufacturer's instructions. Ensure:
- Base servo allows 180° rotation
- Shoulder and elbow joints move freely without binding
- Wrist servo is securely mounted
- Gripper opens/closes smoothly

## Step 2: Wire the Servos

Connect each servo's **signal wire** (orange/yellow) to the Arduino:

| Servo | Arduino Pin | Wire Color |
|---|---|---|
| Base | Pin 3 | Signal (orange) |
| Shoulder | Pin 5 | Signal (orange) |
| Elbow | Pin 6 | Signal (orange) |
| Wrist | Pin 9 | Signal (orange) |
| Gripper | Pin 11 | Signal (orange) |

**Power wiring (CRITICAL):**
- Connect ALL servo **VCC wires** (red) to the external 5V supply positive (+)
- Connect ALL servo **GND wires** (brown/black) to the external 5V supply negative (-)
- Connect the external supply GND to Arduino GND (common ground)

> ⚠️ **WARNING:** Never power 5 servos directly from Arduino's 5V pin. This will cause voltage drops, erratic behavior, and may damage the Arduino.

## Step 3: Install PictoBlox

1. Download from [thestempedia.com/product/pictoblox/download-pictoblox/](https://thestempedia.com/product/pictoblox/download-pictoblox/)
2. Install and launch PictoBlox
3. Select **Arduino Uno** as your board
4. Connect via the correct COM port

## Step 4: Load the Project

1. Open PictoBlox
2. File → Open → select `ECO-SORTER-FIXED.sb3`
3. Ensure **Stage Mode** is selected (not Upload Mode)
4. Click the green flag to initialize

## Step 5: Calibrate Positions

1. Use manual controls (arrow keys, W/Z, E/Q) to move the arm
2. Position over the **object pickup area** → press `0` to save
3. Position over the **plastic bin** → press `1` to save
4. Position over the **paper bin** → press `2` to save
5. Position over the **organic bin** → press `3` to save

## Step 6: Test Auto Mode

1. Place a test item at the pickup location
2. Press `Space` to scan with the webcam
3. Verify the AI classification is correct on screen
4. Press `M` to execute the sort cycle
5. Observe the arm pick up and deposit the item

## Troubleshooting

| Problem | Solution |
|---|---|
| Servos jittering | Check power supply current (need 3A+) |
| Arm not moving | Verify COM port connection in PictoBlox |
| Wrong classification | Retrain Teachable Machine model with more samples |
| Servo buzzing at limits | The 0-180° clamping should prevent this; check wiring |
| "No scan data" message | Press Space before pressing M |
