# Variable Bench Power Supply

A 24 V / 6 A bench supply built around a bought CC/CV buck module. I made it so that I no longer had to wire up a battery and a buck converter for every test.

v1 in a wooden box: November 2025. v2 in a 3D-printed box: March–April 2026.

![Front of the supply](images/front.jpeg)

**Video:** https://youtu.be/nKwRiJEsXRk

## How it is connected

```
Mains -> rocker switch -> 24 V 6 A AC-DC supply (fused)
                            |-- 200 W CC/CV buck -> banana jacks (adjustable output)
                            |-- 12 V buck        -> fan, display, LEDs
```

![Inside the supply](images/inside.jpeg)

## Parts

| Part | Notes |
|---|---|
| AC-DC supply | 24 V, 6 A |
| CC/CV buck converter | 200 W, 20 A rated, for the output |
| Buck converter | 12 V, for the fan, display and LEDs |
| Voltage and current display | |
| Multi-turn potentiometers, 100 kΩ | 2, for voltage and current |
| Rocker switch | 1, for mains |
| Cooling fan, 12 V, with its own switch | 1 |
| Indicator LEDs | |
| 4 mm banana jacks | 1 pair, output |
| Capacitors and resistors | Output filtering and LEDs |
| Silicone wire | 14 and 16 AWG, for the high-current paths |
| Lever connectors and heat shrink | |
| Enclosure | v1 wood, v2 3D printed |

## What I did

- Chose the modules, wired them and assembled the supply.
- Cut the v1 box from wood with a drill and jigsaw.
- Designed the v2 box in Fusion 360 and 3D printed it.
- Checked the display against a multimeter.

## Results

| What | Value |
|---|---|
| Highest current tested | 3.8 A |
| Display error against a multimeter | 1.3–1.9% |
| Longest runs | 3–5 hours at about 1 A, with only mild warmth near the fan |

## Limitations

- The input gives at most 144 W, so the module's 20 A rating is not available at most voltages. At 12 V out the limit is under 12 A.
- It has not been tested above 3.8 A.
- The maximum output voltage has not been measured.
- Mains earth is not connected yet.

## What I learned

- A dedicated supply removes the battery and buck converter rewiring from every test.
- Wire gauge should match the current, with thicker wire on the high-current paths.
