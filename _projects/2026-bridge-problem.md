---
layout: project
title: Pedestrian Truss Bridge
description: Class project with Stress Analyses
technologies:
  - SolidWorks
  - Google Sheets
featured: true   # change to true to always show this project on your home page
image:  /assets/images/PartDrawing2.JPG 
imagealt: Technical Drawing of Assembled Truss Bridge 
---

<p align="center">
  <img src="/portfolio/assets/images/PartDrawing1.JPG" alt="Technical Drawing of Individual Bridge Pieces" width="800">
</p>

## Requirements/Objectives:

As part of a class project, I constructed a pedestrian bridge that could withstand the specified uniformly distributed vertical load, while maintaining the required factor of safety and minimizing the amount of material used to construct the bridge. The self-weight of the truss members was included in the final design verification. Additionally, the design was required to be rigid, symmetric about the centerline of the bridge, and constructed from straight members connected by idealized pin joints.

<p align="center">
  <img src="/portfolio/assets/images/RequirementsObjectives.jpeg" alt="Bridge Requirements" width="500">
</p>

<br>
<br>

## Comparison of Designs:

<p align="center">
  <img src="/portfolio/assets/images/DesignComparisons.jpeg" alt="Comparison of Truss Designs" width="800">
</p>

![Method of Joints Example]({{ "/assets/images/MethodofJoints.jpg" | relative_url }}){: .inline-image-r style="width: 150px"}

I used the method of joints to determine the force in each member of my first truss, then translated these equations into a spreadsheet to use for other truss designs. Increasing the number of panels, as represented in Truss Bridge II, increased the maximum tensile force by 26.9% and increased the maximum compressive force by 1.26%, when compared to Truss Bridge I. Decreasing the height of the bridge, as represented by Truss Bridge III, increased the maximum tensile force by 50% and increased the maximum compressive force by 41.5%, when compared to Truss Bridge I.

<br>
<br>

## Comparison of Materials:

<p align="center">
  <img src="/portfolio/assets/images/MaterialComparisons.jpeg" alt="Comparison of Truss Materials" width="500">
  <img src="/portfolio/assets/images/Areas.jpeg" alt="Comparison of Member Areas" width="500">
</p>

Since wood is much less dense than metal, wooden bridges have a much smaller weight than metal bridges. The larger of the two areas (tension vs. compression) governs the area of each truss member. The required area for each floor beam is due to the stress in shear. Since the area required for Ponderosa Pine is greater than the area required for Sitka Spruce, but both materials have the same density, Sitka Spruce is the lighter choice. The area required for Sitka Spruce is 28.1% larger than for Douglas Fir and Western Hemlock, but the density is only 5.68% smaller. Since the density of Douglas Fir is greater than that of Western Hemlock, Western Hemlock is the lightest choice.

<br>
<br>

## Final Design Values:
<p align="center">
   <img src="/portfolio/assets/images/FinalValues.jpeg" alt="Final deflection, Factors of Safety, and Total Mass" width="800">
</p>

Since the truss bridge and loads are symmetric about the center of the bridge, the greatest deflection occurs in the middle of the bridge. Thus, I performed the unit-load method at point D.

<br>
<br>

## Comments:
<br>
<br>
I chose wood for my design because it is much lighter than metals and more environmentally-friendly than plastic. After calculating the minimum possible area for the truss members and floor beams, I rounded the areas up to the nearest standard lumber size: 19mm x 38 mm for the truss members and 19mm x 114mm for the floor beams. This should allow for more efficient construction of the bridge, as no specially sized lumber needs to be ordered. Additionally, all of the wood should be treated to survive the damp Ithaca weather. The effects of snow and ice should also be considered to ensure the bridge will not fail under typical winter weather conditions.
