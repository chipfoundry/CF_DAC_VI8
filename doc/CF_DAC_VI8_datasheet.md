# CF_DAC_VI8 Datasheet

> 8-bit monotonic voltage and current DAC

**Status:** Preliminary.
**Process:** SkyWater 130 nm
**Cell:** `CF_DAC_VI8`, 338.06 × 353.59 µm (15 µm halo around analog leaf `CF_DAC_VI8_core`, 308.06 × 323.59 µm)
**Shuttle status:** Not yet shuttle-proven.

## Overview

`CF_DAC_VI8` is an 8-bit, guaranteed-monotonic DAC. It generates either a
voltage or a current, selected with `mode`. In voltage mode the output is
0 to 1.020 V or 0 to 4.080 V. In current mode the output is a source or sink
current of 31.875 µA, 255 µA, or 2.040 mA full scale.

The output range is set with `range[1:0]`. `cal[7:0]` corrects gain error of
up to ±25%. The `hs` input selects low-speed or high-speed operation.

The macro uses an SRAM-style power/ground wrap. Chip power is `vpwr` / `vgnd`.
The analog supplies `vpwra`, `vpump`, and `vhv`, plus the outputs and
references, are signal ports.

## Features

- Guaranteed monotonic 8-bit DAC, 255 steps
- Voltage output (`dac_vout`) with 1 V or 4 V full scale
- Current output (`dac_iout`) in 32 µA, 256 µA, or 2.04 mA ranges, source or sink
- Calibration bus `cal[7:0]` for gain error up to ±25%, corrected to 1 LSB
- High-speed mode `hs` (8 Msps current update)
- Power-down (`pd`) and power-gated sleep
- Ideal Verilog behavioral model under `verify/beh_model/` for functional sim

## Operating Conditions

| Parameter | Min | Max | Unit | Notes |
|---|---:|---:|---|---|
| High-voltage supply (`vhv`) | 1.65 | 5.6 | V | External. For the 4 V range, about 5.1 V minimum (4.08 V output + 1.0 V headroom; derived) |
| Core digital supply (`vpwr`; the wrap ties `vpwrd` to it) | 1.6 | 1.95 | V | Chip PDN |
| Core analog supply (`vpwra`) | 1.6 | 1.95 | V | Signal port |
| Junction temperature, industrial | −40 | 100 | °C | Characterized over this range |
| Reference voltage (`vref`) | 0.256 | — | V | From the bandgap or another voltage reference |
| Reference currents (`ibias`, `iref`) | 2.5 and 10 | — | µA | `ibias` 2.5 µA, `iref` 10 µA, nominal |
| Resistance, `VHV` to external pad | — | 5 | Ω | Required for 2 mA mode |
| Resistance, `VNB`, `VGND`, `VHV` to pads | — | 10 | Ω | Headroom |

## Output Ranges

Voltage mode steps are `M × vref / 256`, where M = 4 for the 1 V range and
M = 16 for the 4 V range. Current mode steps are `M / 256`.

| Mode | Range | Full scale | LSB | Load |
|---|---|---:|---:|---|
| Voltage (VDAC) | 1 V | 0 to 1.020 V | 4 mV | Output resistance 4 kΩ. Capacitive only. ≤ 15 pF |
| Voltage (VDAC) | 4 V | 0 to 4.080 V | 16 mV | Output resistance 16 kΩ. Capacitive only. ≤ 15 pF |
| Current (IDAC) | 32 µA | 31.875 µA | 0.125 µA | ≤ 15 pF, see note |
| Current (IDAC) | 256 µA | 255 µA | 1 µA | ≤ 15 pF, see note |
| Current (IDAC) | 2.04 mA | 2.040 mA at code 255 (range M = 2.048 mA) | 8 µA | 600 Ω if VHV > 2.7 V; 300 Ω if VHV < 2.7 V |

Current output is a source or a sink. Select with `iout_sel`.

The output-capacitance limit of 15 pF applies to `DAC_VOUT` and `DAC_IOUT`.

Voltage-mode headroom: `VHV` minus `VOUT` must be at least 1.0 V for outputs above 2 V, to keep INL below 1 LSB.

## Electrical Characteristics

Column key:
- **Spec**: design limit.
- **Characterized**: silicon characterization, worst-case range as reported.
- **Simulated**: pre-silicon simulation.

### Current Output (IDAC)

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| INL, 2 mA mode | ±2.0 | −1.65 to 1.65 | ±0.75 | LSB | Post calibration where applicable |
| INL, 256 µA sink | ±1.0 | −0.82 to 0.82 | ±0.75 | LSB | |
| INL, 256 µA source | ±1.5 | −1.32 to 1.32 | ±0.75 | LSB | |
| INL, 32 µA mode | ±2.0 | −1.72 to 1.72 | ±0.62 | LSB | |
| DNL, current mode | ±1.0 | −0.63 to 0.63 | ±0.1 | LSB | |
| Zero-scale error, current | ±1.0 | −0.9 to 0.9 | ±0.1 | LSB | |
| Gain error, current, industrial | ±5.2 | −3.18 to 3.18 | ±2.15 | % | Post calibration |

### Voltage Output (VDAC)

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| INL, 1 V range | ±2.5 | −1.97 to 1.97 | ±1.16 | LSB | |
| INL, 4 V range | ±2.0 | −1.66 to 1.66 | ±1.26 | LSB | |
| DNL, 1 V range | ±1.0 | −0.39 to 0.39 | ±0.1 | LSB | |
| Zero-scale error, voltage | ±1.0 | −0.86 to 0.86 | ±0.2 | LSB | |
| Gain error, voltage FSR | ±2.5 | −1.28 to 1.28 | ±2.5 | % | |
| Output noise, voltage | ≤ 0.33 | ≤ 0.28 | ≤ 0.25 | LSB | Typical simulation 0.15 LSB |
| Output noise, 256 µA or 2 mA current | ≤ 0.33 | ≤ 0.13 | ≤ 0.25 | LSB | |
| Output noise, 32 µA current | ≤ 1.0 | ≤ 0.63 | ≤ 0.6 | LSB | |

### Timing

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| Update rate, current, `hs` = 1 | ≥ 8 | — | 8 | Msps | Design metric |
| Update rate, voltage, 1 V range | ≥ 1.0 | — | ≤ 1.11 | Msps | |
| Update rate, voltage, 4 V range | ≥ 0.25 | — | ≤ 0.42 | Msps | |
| Settling to 0.5 LSB, current, `hs` = 1 | ≤ 125 | ≤ 102 | ≤ 87 | ns | Excludes codes 0 to 15 |
| Settling to 0.5 LSB, voltage 1 V, `hs` = 1 | ≤ 1000 | ≤ 812 | ≤ 899 | ns | Any code to any code |
| Settling to 0.5 LSB, voltage 4 V, `hs` = 1 | ≤ 4000 | ≤ 2134 | ≤ 2400 | ns | Any code to any code |

### Supply Current

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| Current increment, low-speed (`hs` = 0), code 0 | ≤ 100 | ≤ 43.6 | ≤ 41 | µA | Enable block and measure increment at chip supply |
| Current increment, high-speed (`hs` = 1), code 0 | ≤ 500 | ≤ 308.6 | ≤ 385 | µA | Same |

### Sleep Current

| Parameter | Spec | Simulated | Unit | Conditions |
|---|---:|---:|---|---|
| Sleep, typical | ≤ 5 | 3.2 | nA | tt, 25 °C, 1.95 V, 5.6 V |
| Sleep, 85 °C | report | ≤ 81 | nA | Worst case |
| Sleep, 150 °C | report | ≤ 859 | nA | Worst case |

### Compliance

| Parameter | Spec | Simulated | Unit | Notes |
|---|---:|---:|---|---|
| Minimum `VHV` − `VOUT` | report | 1.0 | V | |

## Operating Modes

| Mode | Control | Behavior |
|---|---|---|
| Normal, low speed | `pd` = 0, `enable` = 1, `hs` = 0 | Lowest static current. Current glitches when unit cells switch on |
| Normal, high speed | `pd` = 0, `enable` = 1, `hs` = 1 | Constant mirror current for fast, glitch-free updates |
| Disabled | `pd` = 0, `enable` = 0 | Low current. Quick recovery. Power is not removed |
| Sleep | `pd` = 1 | Lowest current. Power-gated |

`enable_hv` must be high before the block is used. It ensures the block is usable only after high-voltage power-good.

Reset clears the row and column thermometer decoders. The output is zero current
(IDAC) or zero voltage (VDAC) until the first valid code.

## Calibration

`cal[7:0]` cancels gain error. The default is `1000_0000`. Resolution is 0.5 LSB.
Calibration corrects gain error of up to ±25% to 1 LSB.

## Pinout

The pinout shows the integration cell only.

![CF_DAC_VI8 pinout](generated/CF_DAC_VI8_pinout.svg)

Full pin list, directions, and widths: see the Pin Description in the package
`README.md`. The package README is the reference for pin names.

## Integration Requirements

- Data is sampled on the rising edge of `clk`. Thermometer decoding happens during the high phase. The output starts to settle on the falling edge.
- No dynamic `met3` routing over the block.
- Shield `VREF`, `IREF`, and `IBIAS` with analog ground. Shield `DAC_VOUT` with analog ground. `DAC_IOUT` does not need shielding, but keep it away from high-speed switching.
- Keep `VHV` to `VDAC` resistance under 5 Ω when the bus carries the 2 mA current. The same applies to `VGND` for the current sink.
- `vpump` supplies the transfer gates for transient response. When `vhv` is 3.6 V or more, tie `vpump` to `vhv`. No separate pump supply is needed in that case. When `vhv` is below 3.6 V, `vpump` must be 3.6 V and needs its own supply.
- Outputs need an ESD series resistor at chip level. The block has no ESD clamp on the outputs.
- No timing constraints on the block.

## Limitations

- Functional simulation uses the ideal DAC model in `verify/beh_model/`. It is not SPICE.
- Liberty is the STA view for `CF_DAC_VI8`. Liberty may list `vpwra`, `vpump`, and `vhv` as power/ground pins. P&R uses the wrap LEF, where they are signal ports.
- The chip-level integration top with public PIN PORTs is not shipped in this package.
- In voltage mode the load must be capacitive. There is no output buffer.

## Revision History

| Version | Date | Notes |
|---|---|---|
| Draft 0.1 | 2026-12-03 | First draft. |
