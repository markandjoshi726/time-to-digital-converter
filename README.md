# Time-to-digital converter

**Markand Vipul Joshi and Harsh Bharatbhai Modi** · Nirma University · Minor Project MP7 · November 2024

We designed a time-to-digital converter in Cadence Virtuoso to represent the interval between a start edge and a stop edge. A 20-bit counter tracks whole clock cycles. A separate path captures the state of a delay chain and encodes it into a five-bit word.

[Download the Cadence source archive](cadence-source.zip) · [Setup and missing dependencies](CADENCE.md) · [SHA-256 checksums](SHA256SUMS)

## Native design files

The archive contains **16 schematics, 10 symbols and two physical views**. Start with `TDC/TDC/schematic` and the `TDC/TDC_test/schematic` testbench. The transistor schematics reference the Cadence `gpdk180` library. The physical views belong to the separate 8-to-3 encoder.

**Before simulation**, restore the missing `counter/counter/symbol` view and configure the local device models. The [setup guide](CADENCE.md) lists the available cells and external libraries.

## Transient response

![Cadence Spectre transient response showing start, stop and counter signals](figures/start-stop.jpg)

*Figure 12 · Start and stop inputs appear at the bottom. The counter outputs above them use different vertical scales. Open the [full-size trace](figures/start-stop.jpg) to inspect each axis.*

## Two ways of measuring the same interval

| Circuit | Function | Original schematic |
|---|---|---|
| Ring oscillator | Generates the clock for counting elapsed cycles | [Figure 2](figures/oscillator.jpg) |
| 20-bit counter | Records the coarse component of the interval | [Figure 5](figures/counter.jpg) |
| Delay stages and latches | Capture how far a transition has propagated at the sampling instant | [Figure 11](figures/converter.jpg) |
| 16-to-5 thermometer-to-binary encoder | Converts the captured pattern into a compact fine code | [Figure 9](figures/encoder.jpg) |

![Top-level converter schematic with the coarse counter above the delay stages and encoder](figures/converter.jpg)

*Figure 11 · Top-level converter in Cadence Virtuoso.*

## Reading the simulation

The [counter traces](figures/counter-traces.jpg) show the lower-order outputs switching more frequently than the higher-order outputs. The [encoder traces](figures/encoder-traces.jpg) show the five B outputs alongside the upper counter bits. The two captures share a time axis in microseconds.

| Counter outputs · Figure 13 | Encoder and upper counter outputs · Figure 14 |
|---|---|
| ![Counter waveforms](figures/counter-traces.jpg) | ![Encoder waveforms](figures/encoder-traces.jpg) |

A 16-input thermometer code can represent 17 ideal states, from zero through sixteen asserted inputs. Five bits are sufficient to represent those states. The time represented by each step depends on the circuit delays. To determine the achieved resolution, sweep the start-to-stop interval and measure the spacing between successive code transitions.

## Scope and credits

The seven figures come from Chapter 4 of our report, *Time To Digital Converter*, pages 17 to 23. The project was supervised by Prof. Purvi Patel in the Department of Electronics and Communication Engineering at Nirma University.

The archived transient plots document the original simulation. The native files have been checked against the supplied archive. No new Virtuoso or Spectre run has been performed. The report does not establish an achieved timing resolution or measured silicon performance.
