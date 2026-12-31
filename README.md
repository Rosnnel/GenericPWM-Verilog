# Generic PWM generator in Verilog

The brightness of an LED can be varied by changing the length of time the LED remains on during each repetition of a pulse. For instance, if the period is 1 ms and the LED is turned on for 250 µs, it conducts for one fourth of the period. Extending the pulse to 500 µs doubles the time the LED remains on without changing the frequency at which the pulses are generated.

The ratio of the time a signal remains high to its period is called the **duty cycle**. In the example, the duty cycle changes from 25% to 50%. This way of controlling the duration of a pulse is known as pulse width modulation (PWM).

To generate the pulse with a digital circuit, the period can be divided into a number of equal time intervals. A counter identifies the current interval and a comparator determines whether the output should remain high. The number of intervals available in a period determines how finely the pulse width can be adjusted.

When several outputs are required, each one may have a different duty cycle while operating at the same frequency. In the [Verilog description of the generator](Submodules/Generic_PWM.v), a common enable signal determines when the counters advance. As shown in the following diagram, the comparison is performed separately for each output, allowing the pulses to start together and end at different instants.

<img width="919" height="807" alt="Generation of the common enable and comparison of the duty cycle for each PWM output" src="https://github.com/user-attachments/assets/c767ccd7-a4b6-4371-ae7c-d503981f1eab" />

## Selection of the frequency and duty cycle

With an eight-bit counter, each period is divided into 256 intervals. To obtain the two duty cycles considered in the LED example, the comparison values would be 64 and 128. For a comparison value of 20, as used in one of the channels of the testbench, the output remains high for counts 0 through 19. The duty cycle in this case is 20/256.

For an output to remain high, the comparison value must be greater than the count. Consequently, the largest eight-bit value produces a duty cycle of 255/256. The input is compared directly with the counter, so a change to the input during a period can affect that same period.

For a given clock frequency, increasing the number of intervals reduces the maximum frequency that can be obtained at the output. The [flag generator](Submodules/FlagGenerator.v) determines the number of system clock cycles between successive increments of the counters. The target frequency used in this calculation is selected by `FreqSel` as indicated in the table.

| FreqSel | Frequency used to calculate the divisor |
|---|---|
| 00 | PWMFreq |
| 01 | 2 × PWMFreq |
| 10 | 1 kHz |
| 11 | 5 kHz |

For the [testbench](Submodules/GenericPWM_TB.v), the system clock is 100 MHz, the resolution is eight bits and the frequency selector is 11. Dividing 100 MHz by the product of 5 kHz and 256 gives 78.125. The integer divisor used in the circuit is 78. Since the divider counts from zero through 78, each increment takes 79 clock cycles. Therefore, a complete period takes 256 × 79 × 10 ns, or **202.24 µs**, corresponding to approximately **4.945 kHz**.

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
