# NeewerLite Command Pattern Guide

---

## Why Add the Command Pattern Subsystem?

Smart lights and similar devices often use different ways to communicate, even between models from the same brand.  
Hard-coding every possible command for every device makes the app hard to update and extend.  
The **command pattern subsystem** lets you describe how commands are built for your device in a flexible, editable way—no code changes needed.

**Benefits:**
- Easily support new devices or firmware updates.
- Fix or tweak commands without waiting for an app update.
- See and edit how commands are built, making troubleshooting easier.

---

## What Is a Command Pattern?

A **command pattern** is a recipe that tells the app how to build the data it sends to your light over Bluetooth.  
It’s like a template: you fill in the blanks with the values you want (like brightness, color, or power state), and the app turns that into the exact bytes your light expects.

**Example:**  
Suppose your light expects a command like:  
`0x78 0x81 0x01 0xFA`  
A command pattern describes how to build this from pieces like “power on”, “mode”, or “color”.

---

## How Does It Work?

1. **You define a pattern** for each command (like power on/off, set color, etc.).
2. **The app fills in the values** (like which color or brightness you want).
3. **The pattern is translated** into the exact bytes sent over Bluetooth.

**In short:**  
- You write a pattern.
- The app uses it to build the command.
- Your light gets the right data.

---

## Command Pattern Syntax

A command pattern is a string made of tokens, each describing a part of the command.  
Tokens are separated by spaces.  
Each token can be a variable (inside `{}`), a fixed value (like `0x78`), or a special field.

### Basic Token Types

- **Variable:** `{name}`  
  Represents a value that changes (like brightness or color).
- **Variable with type:** `{name:type}`  
  Specifies how the value should be encoded (like as an 8-bit number).
- **Variable with type and options:** `{name:type:enum(...)}` or `{name:type:range(min,max)}`  
  Limits the value to certain choices or a range.
- **Fixed value:** `0xNN`  
  A constant byte (hexadecimal).
- **Special fields:** `{cmdtag}`, `{powertag}`, `{size}`, `{checksum}`  
  These are handled specially by the app.

### Example Pattern

```
{cmdtag} {powertag} {state:uint8:enum(1=on,2=off)} {checksum}
```

- `{cmdtag}`: Command type (fixed for your device)
- `{powertag}`: Power mode (fixed for your device)
- `{state:uint8:enum(1=on,2=off)}`: State, encoded as an 8-bit number, only allows 1 (on) or 2 (off)
- `{checksum}`: Automatically calculated by the app

### Supported Types

- `uint8`: 8-bit number
- `uint16_le`: 16-bit number, little-endian
- `uint16_be`: 16-bit number, big-endian
- `hex`: Raw hexadecimal value

### Supported Options

- `enum(...)`: List of allowed values, e.g. `enum(1=on,2=off)`
- `range(min,max)`: Allowed range, e.g. `range(0,255)`

### Special Fields

- `{cmdtag}`: The command’s main type (usually fixed for your device)
- `{powertag}`: Power mode (usually fixed)
- `{size}`: The total size of the command (auto-calculated)
- `{checksum}`: A simple sum of all previous bytes (auto-calculated)

---

## How Patterns Translate to Bluetooth Data

1. The app reads your pattern and fills in values from your settings.
2. Each token is converted to bytes:
    - Variables become numbers or codes.
    - Fixed values are added as-is.
    - Special fields are calculated.
3. The final byte array is sent to your light.

**Example:**  
Pattern: `{cmdtag} {powertag} {state:uint8:enum(1=on,2=off)} {checksum}`  
Values: `state = 1` (on)  
Result: `0x78 0x81 0x01 0xFA`  
- `0x78` and `0x81` are fixed for your device.
- `0x01` is the value for "on".
- `0xFA` is the checksum.

---

## Tips for Writing Patterns

- Always start with `{cmdtag}` and end with `{checksum}` for most commands.
- Use types (`uint8`, `uint16_le`, etc.) to match your device’s expectations.
- Use `enum` or `range` to restrict values and avoid mistakes.
- Use fixed values (`0xNN`) for bytes that never change.
- If you’re not sure, check your device’s documentation or existing patterns.

---

## Bluetooth Device Control Background

### How Do Apps Control Bluetooth Devices?

Most smart lights, speakers, and other gadgets use **Bluetooth Low Energy (BLE)** to communicate with your phone or computer.  
BLE is designed for simple, fast, and energy-efficient control—perfect for things like turning a light on or changing its color.

When you use an app to control a device, the app sends **commands** over Bluetooth.  
These commands are usually sent as small packets of data, which the device understands and reacts to.

---

### What Is an ATT Send Packet?

**ATT** stands for **Attribute Protocol**, which is a core part of BLE.  
It’s the way your app reads and writes data to a device’s “attributes” (like settings or controls).

- **ATT Send** means the app is sending a packet to the device.
- Each packet contains a command or data for the device to process.
- The packet is sent to a specific “handle” (like an address for a feature on the device).

**Example:**  
When you tap “Power On” in the app, it might send an ATT packet to the device’s power control handle, telling it to turn on.

---

### How Are Bluetooth Devices Commonly Controlled?

1. **Connect:** The app connects to the device over BLE.
2. **Discover Services:** The app finds out what features the device supports (like power, color, brightness).
3. **Send Commands:** The app writes data to specific handles using ATT packets.
4. **Device Reacts:** The device receives the packet and changes its state (turns on, changes color, etc.).

**Most commands are sent as “Write Command” packets**—these are ATT Send packets that tell the device what to do.

---

### Why Is This Important for Reverse Engineering?

When you log Bluetooth packets (like with PacketLogger), you see all the ATT Send packets going from your app to the device.  
By studying these, you can figure out:
- What commands the app sends for each action.
- How the data is structured.
- Which handles control which features.

This helps you build your own app or add support for new devices!

---

**Summary:**  
- **ATT Send** packets are the main way apps control Bluetooth devices.
- They carry commands and data to specific features on the device.
- Understanding these packets lets you customize or extend device control.

---

## How to Research Neewer Phone App

0. Download the latest APK package from [apkcombo](https://apkcombo.com/neewer/neewer.nginx.annularlight/download/apk).

1. Unpack the APK file:
    ```
    unzip Neewer_5.0.5_Apkpure.apk
    ```

2. Unpack dex files and use [jadx](https://github.com/skylot/jadx) to get Java code:
    ```
    brew install jadx
    jadx classes.dex
    jadx classes2.dex
    jadx classes3.dex
    jadx classes4.dex
    jadx classes5.dex
    ```

---

## How to Do Bluetooth Packet Logging on Neewer iOS App

- Install the Neewer iOS app and connect your iPhone to your MacBook.
- Download and install [iOSBluetoothLogging.mobileconfig](https://tc-downloads.s3.amazonaws.com/support/iOSBluetoothLogging.mobileconfig) on your iPhone.
- Download PacketLogger.app from the Apple Developer portal.
- See [this guide](https://twocanoes.com/knowledge-base/capture-bluetooth-packet-trace-on-ios/) for details.
- Connect your iPhone to your MacBook via cable. Open PacketLogger.app and start logging Bluetooth packets.  
  Filter by Packet Type: **ATT Send**.
- Use the Neewer iOS app to control your light; you should see packet streams in PacketLogger.

---

## Example: CB60 RGB Command Reverse Engineering

### CCT + GM Command

```
Oct 24 21:16:33.567  ATT Send  Write Command - Handle:0x000E - Value: 7890 0BDF 243A B446 5D87 1D1B 0004 CE
Oct 24 21:16:49.551  ATT Send  Write Command - Handle:0x000E - Value: 7890 0BDF 243A B446 5D41 6404 F4
```

**Breakdown:**
- CMD TAG SIZE MAC (subTAG) (INT) CCT GM (DIMMINGCURVETYPE) (checksum)
- 78 90 0B (DF 24 3A B4 46 5D) 87 1D (2A) (5F) 04 D8

---

### SCENE Commands

Support 17 types of scene

```
Oct 25 01:41:40.143  ATT Send  Write Command - Handle:0x000E - Value: 7891 0BDF 243A B446 5D8B 1107 0103 4F
Oct 25 01:41:42.493  ATT Send  Write Command - Handle:0x000E - Value: 7891 0BDF 243A B446 5D8B 1107 0101 4D
```

**Breakdown:**
- CMD TAG SIZE MAC SCE_TAG SCE_ID(01~0C) (BRR 00~64) (COLOR 00~02) (Speed 00~0A) (checksum)
- 78 91 0B (DF 24 3A B4 46 5D) 8B 11 07 01 03 4F

**Scene Types:**
| Name            | ID | Parameters |
|-----------------|----|------------|
| Lighting        | 01 | BRR CTT SPEED |
| Paparazzi       | 02 | BRR CTT GM SPEED |
| Defective bulb  | 03 | BRR CTT GM SPEED |
| Explosion       | 04 | BRR CTT GM SPEED Sparks(01~0A) |
| Welding         | 05 | BRR_low BRR_high CTT GM SPEED |
| CCT flash       | 06 | BRR CTT GM SPEED |
| HUE flash       | 07 | BRR HUE (2Bytes LE 0000~6801) SAT (00~64) SPEED |
| CCT pulse       | 08 | BRR CTT GM SPEED |
| HUE pulse       | 09 | BRR HUE (2Bytes LE 0000~6801) SAT (00~64) SPEED |
| Cop Car         | 0A | BRR RED_AND_BLUE(00~05) SPEED |
| Candlelight     | 0B | BRR_low BRR_high CTT GM SPEED Sparks |
| HUE Loop        | 0C | BRR HUE_low HUE_high SPEED |
| CCT Loop        | 0D | BRR CCT_low CCT_high SPEED |
| INT loop        | 0E | BRR_low BRR_high HUE SPEED |
| TV Screen       | 0F | BRR CTT GM SPEED |
| Firework        | 10 | BRR COLOR(00,01,02) SPEED Sparks |
| Party           | 11 | BRR COLOR(00,01,02) SPEED |

---

## Example: RGB62 Light Command Reverse Engineering

**Power Off**
```
Jul 24 11:50:43.508  ATT Send  Write Command - Handle:0x000D - Value: 7881 0102 FC
```

**Power ON**
```
Jul 24 11:50:48.741  ATT Send  Write Command - Handle:0x000D - Value: 7881 0101 FB
```

**HSI mode changing color**
```
Jul 24 11:54:22.853  ATT Send  Write Command - Handle:0x000D - Value: 7886 040C 0132 3273
...
```

**CCT mode changing GM**
```
Jul 24 11:52:52.335  ATT Send  Write Command - Handle:0x000D - Value: 7887 0532 2115 0000 6C
...
```

**CCT mode changing CCT**
```
Jul 24 11:53:36.538  ATT Send  Write Command - Handle:0x000D - Value: 7887 0532 3315 0000 7E
...
```

**CCT mode changing BRR**
```
Jul 24 11:54:00.487  ATT Send  Write Command - Handle:0x000D - Value: 7887 0536 3E15 0000 8D
...
```

**FX CCD flash**
```
Jul 24 11:55:21.895  ATT Send  Write Command - Handle:0x000D - Value: 788B 0506 3237 3205 AE
```

**FX welding changing BRR upper bound**
```
Jul 24 11:55:41.712  ATT Send  Write Command - Handle:0x000D - Value: 788B 0605 0032 3732 05AE
...
```

**FX explosion**
```
Jul 24 11:57:02.697  ATT Send  Write Command - Handle:0x000D - Value: 788B 0604 3237 3205 05B2
```

---

## Summary

The command pattern subsystem makes your app flexible and future-proof.  
You can easily add, edit, or fix how commands are built for your lights—no coding required.  
Just write or tweak the pattern, and the app does the rest!

---

**For more examples and details, visit:**  
[NeewerLite Command Pattern Guide](https://github.com/xulian/NeewerLite/wiki/Command-Pattern-Guide)