# Generic PWM generator in Verilog

When several PWM signals are used to control different loads, each output may require a different duty cycle even though all the loads operate at the same switching frequency. For this purpose, the [Generic_PWM module](Submodules/Generic_PWM.v) generates a common count enable and compares the count of each channel with its corresponding duty cycle.

The following diagram shows how the clock frequency and the required resolution determine the time available for each increment of the counter. As the number of bits increases, more increments are required to complete a period. Consequently, the maximum frequency that can be generated for a given system clock decreases.

<img width="919" height="807" alt="Generation of the common enable and comparison of the duty cycle for each PWM output" src="https://github.com/user-attachments/assets/c767ccd7-a4b6-4371-ae7c-d503981f1eab" />

## Selection of the frequency and duty cycle

For a resolution of eight bits, the counter goes through 256 values. If the duty cycle is set to 20, the output remains high while the count goes from 0 to 19. The resulting duty cycle is 20/256. Since the comparison is strict, the largest eight-bit value produces 255/256. The input is compared directly with the counter, so a change to the input during a period can affect that same period.

The [flag generator](Submodules/FlagGenerator.v) selects the frequency according to `FreqSel`.

| FreqSel | Frequency used to calculate the divisor |
|---|---|
| 00 | PWMFreq |
| 01 | 2 × PWMFreq |
| 10 | 1 kHz |
| 11 | 5 kHz |

For the [testbench](Submodules/GenericPWM_TB.v), the system clock is 100 MHz, the resolution is eight bits and the frequency selector is 11. Integer division gives 78. Since the divider counts from zero through 78, each increment takes 79 clock cycles. Therefore, a complete period takes 256 × 79 × 10 ns, or **202.24 µs**, corresponding to approximately **4.945 kHz**.

## Description of the hardware

The first RTL view corresponds to a single four-bit output. Increasing `NPWM` to five and `Resolution` to eight generates five counters and comparators. The five duty cycles are grouped in a 40-bit bus. Channel zero uses the least significant eight bits of `DC_bus`.

<img width="1461" height="363" alt="Single channel with a four-bit counter" src="https://github.com/user-attachments/assets/23ebfd81-ed62-498d-ae4a-c240f8019d3c" />
<img width="1156" height="714" alt="Five PWM channels with eight-bit resolution" src="https://github.com/user-attachments/assets/1925641d-e1b0-4750-b28c-52a931619c58" />

## Simulation

The following command checks that the design and its testbench elaborate with Icarus Verilog.

```sh
iverilog -g2012 -tnull -s GenericPWM_TB Submodules/*.v
```

To observe two complete periods in a waveform simulator, run the testbench for 420 µs. All counters use the same enable. The falling edges occur at different counts because each comparator receives its own duty cycle.

<img width="1150" height="395" alt="Simulated PWM outputs for five duty cycles" src="https://github.com/user-attachments/assets/2815b291-e143-42b9-9675-c58bc57c155e" />

## Hardware licence

Copyright © 2025 Rosnnel Moncada. This design is available under the [CERN Open Hardware Licence v2 — Strongly Reciprocal](LICENSE). The complete standard text matches the SPDX identifier in the HDL sources. Preserve the notices and follow the licence when distributing source or products.

The [earlier licence text](https://github.com/Rosnnel/GenericPWM-Verilog/blob/530f167c1100832d2245bac9f00d0b8fc155c348/LICENSE) remains in the project history. This clarification does not withdraw existing permissions. Separate terms on other projects do not change this repository’s licence.
