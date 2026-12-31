# GenericPWM · Multichannel PWM generator in Verilog

GenericPWM is a parameterizable pulse width modulation (PWM) generator that produces synchronized signals with a common frequency and an independent duty cycle for each output. The [Verilog module](Submodules/Generic_PWM.v) allows the number of channels and the resolution of the duty cycle to be selected when the circuit is implemented. The frequency selection and the duty cycle of each channel can be changed during operation.

The duty cycle is the fraction of a period for which the output remains high. To adjust this interval, each period is divided into equal time increments. A counter identifies the current increment and a comparator determines whether the output should remain high. As shown in the diagram, all counters advance on the same enable signal, whereas each comparator receives its own reference value.

<img width="919" height="807" alt="Generation of the common enable and comparison of the duty cycle for each PWM output" src="https://github.com/user-attachments/assets/c767ccd7-a4b6-4371-ae7c-d503981f1eab" />

## Duty cycle and resolution

For an eight-bit resolution the counter takes 256 different values. If the reference is set to 20, the output is high for counts 0 through 19 and low for the remainder of the period. The resulting duty cycle is 20/256. A reference of 128 produces a duty cycle of 50%.

Since the reference must be greater than the count for the output to remain high, the largest eight-bit value produces a duty cycle of 255/256. The comparison is made directly with the input value. A change in the reference can therefore affect the pulse being generated during that same period.

## Selection of the switching frequency

The [enable generator](Submodules/FlagGenerator.v) determines how many system clock cycles elapse between two increments of the counters. For a given clock frequency, increasing the resolution increases the number of increments required to complete one period. This reduces the maximum switching frequency that can be obtained.

The two bits of `FreqSel` select the frequency used to calculate the comparison value of the clock divider.

| FreqSel | Frequency used to calculate the divisor |
|---|---|
| 00 | PWMFreq |
| 01 | 2 × PWMFreq |
| 10 | 1 kHz |
| 11 | 5 kHz |

In the [testbench](Submodules/GenericPWM_TB.v), the system clock frequency is 100 MHz, the resolution is eight bits and `FreqSel` is set to `11`. Dividing 100 MHz by the product of 5 kHz and 256 gives 78.125. The integer value used for comparison is 78. As the divider counts from zero through 78, each increment takes 79 clock cycles. A complete period therefore takes 256 × 79 × 10 ns, or **202.24 µs**, which corresponds to approximately **4.945 kHz**.

## Implementation of the channels

The first figure shows a single channel with a four-bit counter. In the second implementation, `NPWM` is set to five and `Resolution` to eight. The resulting circuit has five counters and five comparators, with a 40-bit input bus for the five reference values. The least significant eight bits of `DC_bus` correspond to channel zero.

<img width="1461" height="363" alt="Single channel with a four-bit counter" src="https://github.com/user-attachments/assets/23ebfd81-ed62-498d-ae4a-c240f8019d3c" />
<img width="1156" height="714" alt="Five PWM channels with eight-bit resolution" src="https://github.com/user-attachments/assets/1925641d-e1b0-4750-b28c-52a931619c58" />

## Simulation

The following command checks the elaboration of the generator and its testbench with Icarus Verilog.

```sh
iverilog -g2012 -tnull -s GenericPWM_TB Submodules/*.v
```

To observe two complete periods, run the testbench for 420 µs in a waveform simulator. The five comparison values are 127, 20, 200, 100 and 220. The second output is the first to go low, at count 20. At the beginning of the next period, all five outputs return to the high level at the same time.

<img width="1150" height="395" alt="Simulated PWM outputs for five duty cycles" src="https://github.com/user-attachments/assets/2815b291-e143-42b9-9675-c58bc57c155e" />

## Hardware licence

Copyright © 2025 Rosnnel Moncada. This design is available under the [CERN Open Hardware Licence v2 — Strongly Reciprocal](LICENSE). The complete standard text matches the SPDX identifier in the HDL sources. Preserve the notices and follow the licence when distributing source or products.

The [earlier licence text](https://github.com/Rosnnel/GenericPWM-Verilog/blob/530f167c1100832d2245bac9f00d0b8fc155c348/LICENSE) remains in the project history. This clarification does not withdraw existing permissions. Separate terms on other projects do not change this repository’s licence.
