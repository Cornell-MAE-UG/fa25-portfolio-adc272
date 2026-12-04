---
layout: project
title: Torque Wrench
description: "Mechanics of Material: Creating a Torque Wrench"
technologies: Autodesk Fusion, Ansys
image: /assets/images/CounterFlowSetupPicture.jpg
---

For Cornell's Engineering Mechanics of Materials class, we learned how materials deflected, failed and how they're strong. This project tested my ability to select strong and cheap materials to create a torque wrench. 

This wrench has the goals of:<br>
-maximizing the wrench handle deflection relative to the torque wrench head at the rated torque(at least one inch at the rated torque of 600 in-lbf) <br>
<i>**Higher output will lead to more sensitivity and improve the usability of
the wrench </i>
- The constraints are that the wrench must not fail due to static loading, crack
growth or fatigue (fully reversed torque of T = ±600 in-lbf for 105 cycles) 
- Have a safety factor of Xo = 2 for yield or brittle failure
- Have a safety factor of XK = 2 for crack growth from an assumed crack of depth 0.04 inches (1 mm).
- Have a fatigue stress safety factor of XS = 1.5


---

<b>MATLAB Hand Calc [maximum normal stress (anywhere) and deflection of the load point]</b>

![Photo of MATLAB Hand Calc]({{ "/assets/images/MatMatlabHandCalcMat.png" | relative_url }}){: .center width="60%" }

--- 
<b>FEM Baseline Model</b>

![Photo of Ansys Model with Normal Stress]({{ "/assets/images/normStressTorque.png" | relative_url }}){: .center width="60%" }

![Photo of Ansys Model with total Deformation]({{ "/assets/images/totDefTorque.png" | relative_url }}){: .center width="60%" }

--- 
<b>Analysis</b>
1. How do the FEM and hand calculated maximum normal stresses compare? If they
differ significantly, why?


2. How do the FEM and hand calculated displacements compare? If they differ, why?

---

1. Image(s) of CAD model. Must show all key dimensions.


Material used: 6061-Aluminum
Relevant Mechanical properties:
- Young's Modulus = 10e6 psi
- Poisson's Ratio = 0.33
- Yield Strength = 40e3 psi
- Density = 0.098 lb/in^3

3. Diagram communicating how loads and boundary conditions were applied to your FEM
model.

<b>Contour Plot of Normal Stress</b>
![Photo of Ansys Model with Normal Stress]({{ "/assets/images/normStressTorqueF.png" | relative_url }}){: .center width="80%"}

![Photo of Max Normal Stress]({{ "/assets/images/maxStressF.png" | relative_url }}){: .center width="60%" }
<i> Close up of Max & Min Normal Stress</i>

<b>Contour Plot of Displacement & True Deformation compared to Undeformed Torque Wrench</b>
![Photo of Ansys Model with total Deformation]({{ "/assets/images/totDefTorqueF.png" | relative_url }}){: .center width="60%" }

Summary of the results from FEM calculation
Maximum normal stress:
Load point deflection:


Weight: 0.91 lbs
Cost: $1.36
Recyclability:
Machinability: 
Corrosion Resistance: 

---
<b>Reflection</b>
1. What other environmental, economic, safety or aesthetic factors would you consider in
a design that you were going to manufacture and sell?

2. What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?

3. Beyond Google searching and AI queries, and if your job depended on it, how would
you go about acquiring the requisite knowledge and skills and where might you find
needed information?

4. As you consider the above questions, why do you think that lifelong learning is es-
sential for engineers? How do you envision yourself approaching continuous learning
throughout your career?