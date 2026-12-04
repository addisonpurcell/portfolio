---
layout: project
title: Automobile Air-Conditioning System
description: Class project with Refrigeration Cycle Analysis
featured: true   # change to true to always show this project on your home page
image:  /assets/images/PartDrawing2.JPG 
imagealt: Technical Drawing of Assembled Truss Bridge 
---

**System Description and Assumptions:**

The system is a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator. 
<br>The refrigerant follows the sequence: 1 → 2 → 3 → 4 → 1

<p align="center">
![Cycle Schematic]({{ "/assets/images/CycleDiagram.jpg" | relative_url }}){: align="center" style="width: 400px"}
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
<br>

**Fixed Design Requirements:**
<br>
The following requirements apply to the original R-134a system and the replacement R-1234yf system.

<p align="center">
![Table of Design Requirements]({{ "/assets/images/Requirements.jpg" | relative_url }}){: p align="center" style="width: 400px"}
</p>

For this exercise, both saturation temperatures are held fixed during the refrigerant conversion. In an actual automobile, the condenser temperature is influenced by ambient temperature, condenser airflow, and heat-rejection rate. Holding it fixed here isolates the effects of changing refrigerant.

<br>
<br>

**R-1234yf Pressure Calculations:**

<p align="center">
![Pressure Calculations]({{ "/assets/images/Pressures.jpg" | relative_url }}){: align="center" style="width: 400px"}
</p>

<br>
<br>

**R-1234yf State Properties:**

<p align="center">
![R-1234yf State Properties Table]({{ "/assets/images/States.jpg" | relative_url }}){: p align="center" style="width: 800px"}
![R-1234yf State Properties Calculations]({{ "/assets/images/StateCalcs.jpg" | relative_url }}){: p align="center" style="width: 800px"}
</p>

<br>
<br>

**R-1234yf Performance Calculations:**

<p align="center">
![R-1234yf Performance Calculations]({{ "/assets/images/Performance.jpg" | relative_url }}){: p align="center" style="width: 700px"}
</p>

<br>
<br>

**Comparison of R-134a and R-1234yf Performance:** 

<p align="center">
![Performance Comparison Table]({{ "/assets/images/Comparison.jpg" | relative_url }}){: p align="center" style="width: 800px"}
</p>

Changing the system from R-134a to R-1234yf affects the refrigerant mass flow rate, the compressor inlet volumetric flow rate, the compressor displacement, the compressor power, the cooling coefficient of performance, the condenser heat-rejection requirement, and the operating pressures at the evaporator and condenser. Consequently, for the cooling capacity and evaporator temperature to remain unchanged, the condenser and expansion valve must be redesigned to compensate for these changes. For example, the compressor displacement increases by 14.50%, so the compressor in the system using the R-1234yf refrigerant may need to have a 14.50% larger displacement to maintain the required cooling capacity.


