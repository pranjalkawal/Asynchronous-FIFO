# Asynchronous FIFO Design Using Verilog HDL

## Overview
This project implements an Asynchronous First-In First-Out (FIFO) memory using Verilog HDL. It enables data transfer between two independent clock domains.

## Features
- Independent read and write clock domains.
- Separate read and write pointers.
- Full and empty status flag generation.
- Pointer synchronization between clock domains.
- Parameterized FIFO depth and data width.

## Project Files
- fifo.v – Verilog RTL design.
- fifo_tb.v – Testbench for functional verification.

## Concepts Used
- Asynchronous FIFO architecture.
- Clock Domain Crossing (CDC).
- Pointer synchronization.
- Gray code counters.
- Full and empty detection.

## Tools
- Verilog HDL
