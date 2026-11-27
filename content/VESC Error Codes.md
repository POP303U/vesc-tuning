---
title: VESC Error Codes
date: 2026-10-08
description: Custom VESC dashboard with configurable gauges, presets and an FOC diagnostic view.
tags:
  - vesc
  - qml
  - dashboard
---

List of Error Codes VESC throws, in numerical order, most useful for custom screens and bridges.

| Code | VESC Fault Code | Meaning |
| :--- | :--- | :--- |
| 0 | FAULT_CODE_NONE | No fault |
| 1 | FAULT_CODE_OVER_VOLTAGE | Battery voltage too high |
| 2 | FAULT_CODE_UNDER_VOLTAGE | Battery voltage too low |
| 3 | FAULT_CODE_DRV | Gate driver / MOSFET hardware fault |
| 4 | FAULT_CODE_ABS_OVER_CURRENT | Phase current spike above abs max |
| 5 | FAULT_CODE_OVER_TEMP_FET | Controller MOSFETs overheating |
| 6 | FAULT_CODE_OVER_TEMP_MOTOR | Motor overheating |
| 7 | FAULT_CODE_GATE_DRIVER_OVER_VOLTAGE | Gate driver voltage too high |
| 8 | FAULT_CODE_GATE_DRIVER_UNDER_VOLTAGE | Gate driver voltage too low |
| 9 | FAULT_CODE_MCU_UNDER_VOLTAGE | Microcontroller 3.3V rail too low |
| 10 | FAULT_CODE_BOOTING_FROM_WATCHDOG_RESET | Controller rebooted after crash/hang |
| 11 | FAULT_CODE_ENCODER_SPI | SPI encoder communication error |
| 12 | FAULT_CODE_ENCODER_SINCOS_BELOW_MIN_AMPLITUDE | Sin/Cos encoder signal too weak |
| 13 | FAULT_CODE_ENCODER_SINCOS_ABOVE_MAX_AMPLITUDE | Sin/Cos encoder signal too strong |
| 14 | FAULT_CODE_FLASH_CORRUPTION | General flash memory corruption |
| 15 | FAULT_CODE_HIGH_OFFSET_CURRENT_SENSOR_1 | Current sensor 1 offset out of range |
| 16 | FAULT_CODE_HIGH_OFFSET_CURRENT_SENSOR_2 | Current sensor 2 offset out of range |
| 17 | FAULT_CODE_HIGH_OFFSET_CURRENT_SENSOR_3 | Current sensor 3 offset out of range |
| 18 | FAULT_CODE_UNBALANCED_CURRENTS | Phase currents unbalanced |
| 19 | FAULT_CODE_BRK | Brake resistor / hardware fault |
| 20 | FAULT_CODE_RESOLVER_LOT | Resolver loss of tracking |
| 21 | FAULT_CODE_RESOLVER_DOS | Resolver degradation of signal |
| 22 | FAULT_CODE_RESOLVER_LOS | Resolver loss of signal |
| 23 | FAULT_CODE_FLASH_CORRUPTION_APP_CFG | App configuration corrupted |
| 24 | FAULT_CODE_FLASH_CORRUPTION_MC_CFG | Motor configuration corrupted |
| 25 | FAULT_CODE_ENCODER_NO_MAGNET | Encoder magnet missing/too far |
| 26 | FAULT_CODE_ENCODER_MAGNET_TOO_STRONG | Encoder magnet too close/strong |
| 27 | FAULT_CODE_PHASE_FILTER | Phase filter hardware/sensor fault |