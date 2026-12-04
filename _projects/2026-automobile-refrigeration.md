---
layout: project
title: Automobile Air-Conditioning System
description: Class project with Refrigeration Cycle Analysis
featured: true   # change to true to always show this project on your home page
image:  img src="assets/images/Comparison.jpg" alt="Comparison of R-134a and R-1234yf" width="500"
imagealt: Comparison of R-134a and R-1234yf
---

## System Description and Assumptions:
<br>
The system is a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator. 
<br>The refrigerant follows the sequence: 1 → 2 → 3 → 4 → 1

<p align="center">
  <img src="/portfolio/assets/images/CycleDiagram.jpg" alt="Cycle Schematic" width="400"> 
</p>

<br>
Use the following assumptions for both refrigerants:
<br>
- Steady-state operation.
<br>
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
<br>
- Saturated vapor enters the compressor (zero suction superheat).
<br>
- Saturated liquid leaves the condenser (zero liquid subcooling).
<br>
- The expansion valve is isenthalpic.
<br>
- Compressor isentropic efficiency is 75% for both refrigerants.
<br>
- Changes in kinetic and potential energy are negligible.

<br>

## Fixed Design Requirements:
<br>
The following requirements apply to the original R-134a system and the replacement R-1234yf system.

<p align="center">
  <img src="/portfolio/assets/images/Requirements.jpg" alt="Table of Design Requirements" width="400">
</p>

For this exercise, both saturation temperatures are held fixed during the refrigerant conversion. In an actual automobile, the condenser temperature is influenced by ambient temperature, condenser airflow, and heat-rejection rate. Holding it fixed here isolates the effects of changing refrigerant.

<br>

## R-1234yf Pressure Calculations:
<br>
<p align="center">
  <img src="/portfolio/assets/images/Pressures.jpg" alt="Pressure Calculations" width="400">
</p>

<br>

## R-1234yf State Properties:
<br>
<p align="center">
  <img src="/portfolio/assets/images/States.jpg" alt="R-1234yf State Properties Table" width="800">
  <img src="/portfolio/assets/images/StateCalcs.jpg" alt="R-1234yf State Properties Calculations" width="800">
</p>

<br>

## R-1234yf Performance Calculations:
<br>
<p align="center">
  <img src="/portfolio/assets/images/Performance.jpg" alt="R-1234yf Performance Calculations" width="700">
</p>

<br>

## Comparison of R-134a and R-1234yf Performance:
<br>
<p align="center">
  <img src="/portfolio/assets/images/Comparison.jpg" alt="Performance Comparison Table" width="800">
</p>

Changing the system from R-134a to R-1234yf affects the refrigerant mass flow rate, the compressor inlet volumetric flow rate, the compressor displacement, the compressor power, the cooling coefficient of performance, the condenser heat-rejection requirement, and the operating pressures at the evaporator and condenser. Consequently, for the cooling capacity and evaporator temperature to remain unchanged, the condenser and expansion valve must be redesigned to compensate for these changes. For example, the compressor displacement increases by 14.50%, so the compressor in the system using the R-1234yf refrigerant may need to have a 14.50% larger displacement to maintain the required cooling capacity.


