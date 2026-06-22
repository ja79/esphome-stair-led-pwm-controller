# ESPHome Staircase Lighting

Automatic LED staircase lighting controlled by an ESP32-S3 via two PIR motion sensors and up to 32 individual PWM channels. Each step fades in or out as a smooth wave, direction is detected automatically, and a fire-alarm integration forces full brightness from Home Assistant.

---

## How it works

Two PIR sensors — one at the bottom of the stairs, one at the top — detect motion. When triggered, a light wave sweeps up or down the staircase, illuminating each step with a configurable fade-in. All steps stay lit for a configurable hold period, then fade out in the direction the person walked. If both sensors fire simultaneously (someone on the stairs), the fade-out spreads outward from the centre toward both ends.

A Home Assistant `input_boolean.fire_alarm` entity overrides everything: when it turns on, all 32 channels jump to full brightness instantly and stay there regardless of any other state. When the alarm clears, the staircase fades out normally.

Every step has its own minimum and maximum brightness setting, so you can compensate for LED differences or keep a dim nightlight glow when the lights are nominally "off".

### State machine

```
        PIR triggered
[0: off] ────────────► [1: fade-in wave]
                              │
                       all steps at max
                              │
                              ▼
                       [2: hold / lit]
                              │
                       hold timer expires
                              │
                              ▼
                       [3: fade-out wave]
                              │
                        all steps at 0
                              │
                              ▼
                          [0: off]

fire_alarm ON → [4: alarm] (any state)
fire_alarm OFF → back to [2: hold], then normal fade-out
```

---

## Hardware

### Bill of materials

| Qty | Component | Notes | Link |
|-----|-----------|-------|------|
| 1× | **ESP32-S3 DevKitC-1** | Main controller; dual-core 240 MHz, Wi-Fi + BT, 4 MB Flash |  |[AliExpress](https://pl.aliexpress.com/item/1005006074762219.html)
| 2× | **PCA9685 16-channel PWM driver** | I²C, 12-bit resolution, 1 kHz PWM; two boards give 32 channels | [AliExpress](https://pl.aliexpress.com/item/1005009316028268.html)
| 32× | **N-channel MOSFET driver board** | One per step; switches LED strip current from the PCA9685 PWM signal | [AliExpress](https://pl.aliexpress.com/item/1005009419899759.html) |
| 2× | **PIR motion sensor** | Any 3.3 V-compatible module (e.g. HC-SR501); one at top, one at bottom | — |
| 1× | **LED strip / spot per step** | 12 V or 24 V DC single-colour; current draw depends on strip density | — |
| 1× | **Power supply** | 12 V or 24 V DC rated for total LED current; plus 5 V for ESP and PCA9685 | — |

> **Tip:** The MOSFET driver boards linked above accept a 3.3 V PWM signal directly from the PCA9685 and can switch 12–24 V LED loads without any additional level shifting.

### Wiring

```
ESP32-S3
  GPIO8  ──── SDA ──┬── PCA9685 #1 (addr 0x40, A0–A5 = GND)
  GPIO9  ──── SCL ──┘   PCA9685 #2 (addr 0x41, A0 = VCC, A1–A5 = GND)

  GPIO4  ──── PIR bottom (signal pin, 3.3 V logic, pull-down active)
  GPIO5  ──── PIR top    (signal pin, 3.3 V logic, pull-down active)

PCA9685 channels → MOSFET drivers → LED strips
  pca_1 CH0–CH15  → steps  1–16
  pca_2 CH0–CH15  → steps 17–32
```

> **Note:** PCA9685 outputs are open-drain PWM signals (0–3.3 V). Use an N-channel MOSFET or dedicated LED driver board on each channel to switch the actual LED current.

---

## Software requirements

- [ESPHome](https://esphome.io) ≥ 2024.6
- Home Assistant (optional but recommended for full integration)
- Python 3.9+ (for ESPHome CLI)

---

## Installation

### 1. Install ESPHome

```bash
pip install esphome
```

Or use the ESPHome add-on in Home Assistant.

### 2. Clone / copy the files

```
staircase/
├── staircase.yaml      ← main config (this repo)
├── secrets.yaml        ← your credentials (NOT committed, see below)

```

### 3. Create `secrets.yaml`

Copy `secrets.yaml.example` to `secrets.yaml` and fill in your values:

```yaml
wifi_ssid: "YourNetworkName"
wifi_password: "YourNetworkPassword"

# Generate with: esphome generate-key
api_encryption_key: "REPLACE_WITH_GENERATED_KEY"

# Strong random password for OTA
ota_password: "REPLACE_WITH_STRONG_PASSWORD"

# Web dashboard password (username: admin)
web_server_password: "REPLACE_WITH_STRONG_PASSWORD"
```

> **Important:** `secrets.yaml` is listed in `.gitignore`. Never commit it — it contains credentials.

To generate a fresh API encryption key:

```bash
esphome generate-key
```

### 4. Flash the device

Connect the ESP32-S3 via USB and run:

```bash
esphome run staircase.yaml
```

After the first flash, subsequent updates can be done over Wi-Fi (OTA).

### 5. Add to Home Assistant

Once the device is on the network, Home Assistant will discover it automatically via mDNS. Accept the integration prompt and enter the API encryption key from your `secrets.yaml`.

All tunable parameters (step count, fade speeds, per-step brightness, hold time, etc.) will appear as `number` entities in HA.

### 6. Create the fire alarm helper in Home Assistant

In Home Assistant go to **Settings → Devices & Services → Helpers → Create helper → Toggle** and set the Entity ID to:

```
input_boolean.fire_alarm
```

This boolean is polled by the ESPHome device every 20 ms. When turned on, all staircase lights jump to full brightness immediately. Wire this to your smoke detector automation, alarm panel, or any other HA trigger.

---

## Configuration reference

All parameters are exposed as Home Assistant `number` entities and persist across reboots.

| Entity | Default | Description |
|--------|---------|-------------|
| `Step count` | 32 | Number of active steps (1–32). Steps beyond this count stay off. |
| `Fade-in duration` | 200 ms | Time for a single step to reach full brightness. |
| `Fade-out duration` | 200 ms | Time for a single step to reach zero brightness. |
| `Wave overlap threshold` | 35 % | Step delay as a fraction of the fade duration. 0% = all steps fade together; 100% = next step starts only after the previous is fully lit. |
| `Hold time` | 60 s | How long all steps stay lit after the wave completes. |
| `Min brightness N` | 0 % | PWM floor for step N. Set > 0 for a permanent dim nightlight. |
| `Max brightness N` | 100 % | PWM ceiling for step N. Compensate for LED brightness differences. |

### Adjusting the number of steps

If your staircase has fewer than 32 steps, set `Step count` to the correct value. Only the first N channels will be driven; the rest stay off. You can also leave unused PCA9685 channels unwired.

### I²C addresses

The two PCA9685 boards are addressed by the hardware address pins (A0–A5):

| Board | A0 | A1–A5 | Resulting address |
|-------|----|-------|-------------------|
| pca_1 | GND | GND | `0x40` |
| pca_2 | VCC | GND | `0x41` |

To use different addresses, update the `address:` fields in `staircase.yaml` accordingly.

### GPIO pins

| Signal | Default GPIO | Change in |
|--------|-------------|-----------|
| I²C SDA | GPIO8 | `i2c: sda:` |
| I²C SCL | GPIO9 | `i2c: scl:` |
| PIR bottom | GPIO4 | `binary_sensor: pir_bottom: pin:` |
| PIR top | GPIO5 | `binary_sensor: pir_top: pin:` |

---

## Troubleshooting

**Device not found on the network**
Run with USB connected and check the serial log: `esphome logs staircase.yaml`. Verify Wi-Fi credentials in `secrets.yaml`.

**LEDs flicker or don't dim smoothly**
Lower the PCA9685 frequency from 1000 Hz to 500 Hz in both `pca9685` blocks. Some LED drivers work better at lower frequencies.

**PIR sensor fires constantly**
Most HC-SR501 sensors have a sensitivity trimmer. Reduce it, or add a `filters: delayed_on: 200ms` block to the binary sensor to debounce.

**`input_boolean.fire_alarm` entity not found**
The ESPHome log will show a warning every few seconds. Create the helper in HA as described in step 6 above.

**I²C scan finds no devices**
Check SDA/SCL wiring and confirm the PCA9685 boards are powered. Enable `scan: true` (already set) and check the ESPHome log for discovered addresses.

---

## License

MIT — do whatever you want with it.
