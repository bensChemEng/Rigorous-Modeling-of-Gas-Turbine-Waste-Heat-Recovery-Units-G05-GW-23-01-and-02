[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Rigorous Modeling of the G05-GW-23-01 and 02 Waste Heat Recovery Units from Booster Gas Compressors (Excel), Rhourde-Nouss Natural Gas Central Processing Facility, Southeastern Algeria

**Rhourde-Nouss's Natural Gas Central Processing Facility, Southeastern Algeria**

<p align="center">
  <img src="Images/figure1_whru_schematic.png" alt="Schematic view of the G05-GW-23-01 and 02 Waste Heat Recovery Units" width="900">
  <br>
  <em>Figure 1: G05-GW-23-01 and 02 Waste Heat Recovery Units from Booster Gas Compressors, schematic view (not to scale).</em>
</p>

## Contents

- [Overview](#overview)
- [Process Context](#process-context)
- [Model Description](#model-description)
  - [1 - Gas Side](#gas-side)
  - [2 - Oil Side](#oil-side)
  - [3 - Thermal Model](#thermal-model)
- [Validation Against Vendor Design Data](#Validation-Against-Vendor-Design-Data)
- [Gas Released and Oil Reieved Thermal Duties comparison Against Vendor Design Data](#gas-released-and-oil-reieved-thermal-duties-comparison-against-vendor-design-data)
- [Results](#results)
- [Tools](#tools)
- [Skills](#skills)
- [Notes](#notes)

## Overview
First-principles ε-NTU thermal model of a 16-row industrial Waste Heat Recovery Unit (WHRU). The unit uses the exhaust gases of the booster gas compressor turbines to heat TORADA TC 32 (Therminol 55®) thermal oil, which feeds the convection section of the 480-FA-41-01 vertical cylindrical hot oil heating fired heater supplying the Acid Gas Removal Unit (AGRU) regenerator column reboilers.

The model combines Weierman/ESCOA serrated fin correlations on the gas side with Gnielinski internal film coefficients on the oil side, and was used to audit the heat transfer behavior of the unit against vendor design data.

## Process Context
- **Heat source:** exhaust gases of the booster gas compressor turbines.
- **Heated fluid:** TORADA TC 32 (Therminol 55®) thermal oil, flowing inside the tubes.
- **Destination:** convection section of the fired heater 480-FA-41-01, then the AGRU amine regenerator reboilers.

## Model Description

### Gas Side
- Estimation of the exhaust gas properties.
- Gas-side heat transfer coefficient modeled for each geometrical section of the exchange area, using the **Weierman/ESCOA serrated fin correlations**.

### Oil Side
- Internal film heat transfer coefficient for the oil flowing inside the tubes, estimated with the **Gnielinski correlation**.

### Thermal Model
- **ε-NTU method** applied row by row to the 16-row unit.
- Overall Extended (Finned) Exchange Area calculated from the tube and fin geometry.
- Total Thermal Duty, Exhaust Gas Exit Temperature, Oil Return Temperature and Overall Thermal Efficiency (η<sub>Th</sub>) predicted by the model.
- Two temperature profile cases compared: a **UA split** with row-specific UA, and a **linear temperature profile**.

## Validation Against Vendor Design Data
| Parameter | Model | Vendor design | Deviation (%) |
|---|---|---|---|
| Overall Finned (Extended) Area (m²) | 3241.75 | 3240 | 0.05 |
| Total Thermal Duty (MW) | 12,436 | 12.5 | 0,512 |
| Exhaust Gas Exit Temperature (°C) | 176,051 | 183 | 3,947 |
| Oil Return Temperature (°C) | 166,731 | 167 | 0,161 |

## Gas Released and Oil Received Thermal Duties comparison Against Vendor Design Data
### Gas Side Released Thermal Duty was calculated using the equation:
$$Q_{\text{gas}} = \dot{m}_{\text{gas}} \times C_{p,\text{gas}} \times \left(T_{\text{gas,In}} - T_{\text{gas,Out}}\right)$$
### Oil Side Received Thermal Duty was calculated using the equation:
$$Q_{\text{oil}} = \dot{m}_{\text{oil}} \times C_{p,\text{oil}} \times \left(T_{\text{oil,Out}} - T_{\text{oil,In}}\right)$$

### Variables
- $Q_{\text{gas}}, Q_{\text{oil}}$: Heat transfer rate for gas and oil
- $`\dot{m}_{\mathrm{gas}}, \dot{m}_{\mathrm{oil}}`$: Mass flow rate for gas and oil
- $C_{p,\text{gas}}, C_{p,\text{oil}}$: Specific heat capacity at constant pressure for gas and oil
- $T_{\text{gas,In}}, T_{\text{gas,Out}}$: Gas inlet and outlet temperatures
- $T_{\text{oil,In}}, T_{\text{oil,Out}}$: Oil inlet and outlet temperatures

| Parameter | Model | Vendor design | Deviation (%) |
|---|---|---|---|
| Exhaust Gas Released Thermal Duty (MW) | 12,43623035 | 12.5 | 0,5101 |
| Thermal Oil Received Thermal Duty (MW) | 12,43632836 | 12.5 | 0,5093 |


**Model result:** overall thermal efficiency **η<sub>Th</sub> = 72,284 %**.

## Results

<p align="center">
  <img src="Images/figure2_temperature_profiles.png" alt="Model temperature profiles of the G05-GW-23-01 and 02 Waste Heat Recovery Units" width="700">
  <br>
  <em>Figure 2: G05-GW-23-01 and 02 Waste Heat Recovery Units, model temperature profiles.</em>
</p>

<p align="center">
  <img src="Images/figure3_cumulative_thermal_efficiency.png" alt="Cumulative row-by-row thermal efficiency for the UA split and linear temperature profile cases" width="700">
  <br>
  <em>Figure 3: Cumulative row-by-row η<sub>Th</sub> thermal efficiency for the UA split and linear temperature profile cases.</em>
</p>

The plot in Figure 3 shows how the cumulative thermal efficiency builds up over each row until it reaches the overall thermal efficiency of **η<sub>Th</sub> = 72,284 %**.

## Tools
Microsoft Excel: Model Calculations

Veusz: Scientific Plots

## Skils
Waste Heat Recovery Unit - Heat Exchanger Modeling and Thermal Design - Process and Thermodynamic Analysis - Natural Gas Processing - Data Validation

## Notes

Inputs are sanitized; no confidential plant or vendor data is included.

*This repository is only a preview of some results from the model developed in Excel (no workbook is attached).*
