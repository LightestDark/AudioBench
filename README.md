# AudioBench

A desktop audio measurement bench for comparing DACs, headphone amplifiers and digital audio players.

![AudioBench enclosure CAD render](Prototype-CAD.jpg)

*Revision A enclosure concept. This is a CAD render, not a photograph of a fabricated instrument.*

**Status: virtual engineering prototype (software v0.2.0, December 2026).** The analysis application, synthetic test pipeline and candidate PCB/enclosure have been developed and checked digitally. Hardware has not been fabricated or calibrated; no commercial audio product has been measured. The project is not approved for fabrication or connection to equipment.

[Technical report](Engineering-Review.pdf) · [Software demonstration](Virtual-Demo.mp4) · [Supporting data and verification logs](Supporting-Evidence.zip)

## Why I started this

While building my [Raspberry Pi-based digital audio player](https://wase.is-a.dev/#mp3), I became interested in how to compare audio equipment without relying entirely on listening impressions. A DAC can appear different simply because its output level, filter, load or gain setting has changed. I wanted a way to keep those conditions consistent and see whether a difference was actually detectable.

AudioBench is my investigation into a low-cost approach. The idea is to use a dedicated resistive load fixture, an external audio interface and a local analysis application instead of trying to build a precision ADC from scratch. I used AI-assisted development to explore and test the design virtually before committing to a physical build.

## How it works

The proposed fixture presents separate loads to the two channels of a verified common-ground output: 16, 32, 80, 150 or 300 Ω, plus a high-impedance mode. A passive sensing network feeds an external stereo line-input interface. The Python application generates known test signals, processes captured files, fits the fundamental and calculates frequency response, harmonic distortion, THD+N, noise, crosstalk and output impedance.

The virtual workflow exercises those calculations using generated stereo recordings. It can derive calibration factors, inspect each test segment, compare responses and export results. Real audio input and output are deliberately disabled.

![AudioBench comparison screen](Software-Comparison.png)

*The actual running application's comparison view. A, B and C are three synthetic filter models, not brands.*

## Findings from the virtual bench

### 1. Can the analysis tell two signals apart?

I started with two synthetic paths programmed to have the same response, then introduced known bass and treble changes. At 48 kHz and a 0.25 V RMS reference, five paired repeats were evaluated across 18 frequencies.

| Synthetic control | Maximum absolute error in mean difference |
| --- | ---: |
| Identical programmed responses | 0.00474 dB |
| Imposed bass lift | 0.00611 dB |
| Imposed treble cut | 0.00361 dB |

![Paired synthetic control study](Synthetic-Control-Study.png)

All 18 pointwise 95% intervals for the identical-path comparison stayed within the illustrative ±0.03 dB tolerance. Both deliberately imposed changes were recovered. That is a useful check that the comparison method can return a null result as well as a difference. The tolerance is an engineering demonstration, not an audibility threshold; the intervals describe synthetic repeat scatter, not physical measurement uncertainty.

### 2. The sensing network is more sensitive to the ADC than I initially expected

The proposed HIGH range has a nominal divider gain of 0.21886 V/V with a 60 kΩ termination. The circuit model was checked against an independent complex-network calculation in 12 configurations; the agreement was within 7.37 × 10⁻¹⁰ V/V. At 20 kHz relative to 1 kHz, the model predicts 0.028 dB loss in LOW and 0.062 dB in HIGH with an assumed 200 pF input capacitance.

![Simulated divider response](Divider-Response.png)

A 24,000-case tolerance and loading study exposed a more important issue. For HIGH at 300 Ω, the simulated gain error ranged from −8.55% to +2.19% under the selected assumptions. A nominal divider ratio is not enough to establish voltage accuracy. The actual input termination and calibration reference need to be checked before physical measurements are meaningful.

### 3. Calibration and replay work offline

In v0.2, calibration derives both channel scales from a generated 0.5 V RMS reference, then checks them using a separate 0.2 V RMS file. LOW and HIGH were checked at 44.1, 48 and 96 kHz. Four archived runs replayed successfully. The software rejects certain out-of-range configurations; this is a software check, not a hardware protection certification.

| Verification | Recorded result |
| --- | --- |
| Linux automated tests | 31 passed |
| Combined line coverage (DSP, safety and reference modules only) | 99.34% |
| Archived v0.2 run replays | 4 passed |
| Simulated circuit conditions | 12 |
| Known output-impedance cases | 60, recovered within 10⁻⁶ Ω in the model |
| KiCad ERC/DRC | Zero reported violations under the documented check settings |
| Revised wiring study | 292 nominal clearance checks; minimum wire-to-object clearance 0.825 mm |

The findings and original test logs are available in [Supporting-Evidence.zip](Supporting-Evidence.zip). Figures and tabular data retain their original simulation labels. The review records the tests that were run and those still outstanding.

## Mechanical and electrical concept

![Exploded AudioBench CAD assembly](Exploded-CAD.jpg)

The project includes a candidate two-channel PCB and a parametric enclosure. The alternate A2 layout rotates the PCB to shorten wiring routes, with a matching channel map. The CAD screening was useful for spotting potential fit issues: an 18 mm tool envelope left only 0.5 mm to the tray. Cable bends, connector tolerances, component verification, protection performance and real fit still need work.

## Where I would take it next

The most interesting product-specific questions for me are the selectable ESS and AKM paths on the [AMPAPA Q1](https://doukaudio.com/products/ampapa-q1), and the PURE bypass compared with the tone-control settings on the [Douk K5](https://doukaudio.com/products/douk-audio-k5-usb-dac-headphone-amplifier-opt-digital-to-analog-converter-dsd256).

For the Q1, I would compare the two paths through the same output, with the same source, gain, filter where available, load and matched voltage. For the K5, I would first compare PURE with centre-position tone controls, then change bass and treble individually. Both studies need repeat recordings, a verified measurement floor and an uncertainty budget. The aim is to establish what actually changes, including reporting a null result if the measurement cannot distinguish the modes.

The existing PCM5102A, FiiO M11S, FiiO KA13, Q1 and K5 virtual profiles are test-planning references only. They do not establish product ownership, verified connection limits, or a measured response.

Before any physical testing: resolve the fixture protection and harness, verify the real line-input impedance and instrument limits, and calibrate against an independent reference. Native Windows execution and independent engineering review also remain pending.

## Files

- [Engineering-Review.pdf](Engineering-Review.pdf): the 10-page v0.2 engineering review, including the original revision A findings.
- [Supporting-Evidence.zip](Supporting-Evidence.zip): selected raw synthetic control arrays, CSV data, circuit simulation tables, thirteen figure datasets and plots, KiCad check reports, CAD clearance evidence and actual software test/replay logs.
- [Virtual-Demo.mp4](Virtual-Demo.mp4): recorded virtual software workflow.
- CAD renders and plots: the images embedded above.

This is a curated engineering findings repository, not a manufacturing release. It does not distribute the complete candidate fabrication pack or promise that the instrument is ready for bench use.

**Project lead:** Abdul Wase Khawar · General Engineering, King's College London · [Portfolio](https://wase.is-a.dev/)
