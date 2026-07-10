# FPGA Digital Oscilloscope

This repository contains the current VGA display portion of an FPGA-based digital oscilloscope for the Digilent Basys3 board. The project is still in progress, and the present implementation focuses on waveform visualization, grid generation, and voltage reference labeling, while ADC sampling and full system integration are still under development.

## Project Status

This project is currently a work in progress. At this stage, the repository contains the VGA controller and waveform display logic used to visualize a synthetic test waveform on a monitor. The ADC interface and live signal acquisition path have not yet been fully integrated.

## Current Functionality

The current design includes:

- 640x480 VGA output timing.
- 25 MHz pixel tick derived from the 100 MHz Basys3 clock.
- Oscilloscope-style grid with white division lines on a dark gray background.
- Three voltage reference lines labeled 0V, 1.65V, and 3.3V.
- Buffered waveform rendering using a 640-sample memory array.
- Synthetic sine-wave generation for display testing.
- Start/stop control using `btnU`.
- Reset control using `btnC`.

## Purpose

The goal of the larger project is to build a functional FPGA-based digital oscilloscope capable of sampling an analog input through an ADC, storing waveform samples in memory, and displaying the resulting time-domain signal on a VGA monitor. This repository currently represents the display subsystem of that project.

## Design Overview

The main display module combines several functions into a single oscilloscope-style output pipeline:

- Pixel clock division for VGA timing.
- Horizontal and vertical synchronization.
- Grid and reference-line drawing.
- Label rendering for voltage markers.
- Sample-buffer-based waveform drawing.
- Button-controlled waveform motion.

The current waveform is generated from a lookup-table-based sine pattern and written into a 640-entry sample buffer. This buffer-driven approach is intended to match the final oscilloscope architecture, where the synthetic waveform will later be replaced by real ADC sample data.


Depending on the final repository setup, the top-level module and sync module may be split into separate files or kept together in one Verilog source file.

## Hardware Platform

- Digilent Basys3 FPGA board
- VGA monitor
- Vivado design environment

## Planned Next Steps

- Complete the external ADC interface
- Connect live sampled data to the waveform buffer
- Replace the synthetic waveform with real signal samples
- Add adjustable time base and voltage scaling
- Integrate the full oscilloscope acquisition and display pipeline

## Notes

This repository currently focuses on the VGA display and waveform visualization stage of the digital oscilloscope project. It should be viewed as an intermediate implementation rather than a fully completed measurement system.
