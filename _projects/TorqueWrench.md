---
layout: project
title: Torque Wrench
description: "Mechanics of Material: Creating a Torque Wrench"
technologies: Autodesk Fusion, Ansys
image: /assets/images/totDefTorqueF.png
---

For Cornell's Engineering Mechanics of Materials class, we learned how materials deflected, failed and how they're strong. This project tested my ability to select strong and cheap materials to create a torque wrench. 

This wrench has the goals of:<br>
-maximizing the wrench handle deflection relative to the torque wrench head at the rated torque(at least one inch at the rated torque of 600 in-lbf) <br>
<i> **Higher output will lead to more sensitivity and improve the usability of
the wrench </i>
- The constraints are that the wrench must not fail due to static loading, crack
growth or fatigue (fully reversed torque of T = ±600 in-lbf for 105 cycles) 
- Have a safety factor of Xo = 2 for yield or brittle failure
- Have a safety factor of XK = 2 for crack growth from an assumed crack of depth 0.04 inches (1 mm).
- Have a fatigue stress safety factor of XS = 1.5


---
**Baseline FEM Analysis**
<b>MATLAB Hand Calc [maximum normal stress (anywhere) and deflection of the load point]</b>

![MATLAB worksheet displaying handwritten-style equations and numerical calculations for maximum normal stress and load-point deflection of a torque wrench]({{ "/assets/images/MatMatlabHandCalcMat.png" | relative_url }}){: .center width="80%" }

<b>FEM Baseline Model</b>

![ANSYS baseline model of a torque wrench in a neutral analysis workspace, with a blue-to-red color contour plot showing normal stress across the wrench]({{ "/assets/images/normStressTorque.png" | relative_url }}){: .center width="80%" }

![ANSYS baseline model of a torque wrench in a neutral analysis workspace, with a color contour plot showing the total deformation produced by the applied torque]({{ "/assets/images/totDefTorque.png" | relative_url }}){: .center width="80%" }

--- 
<b>Analysis</b>
<br>
1 ) How do the FEM and hand calculated maximum normal stresses compare? If they
differ significantly, why?

The FEM peak stress (96.2 ksi in tension, −81.3 ksi in compression) is much higher than the hand calculation (35.56 ksi) because of the stress concentration at the drive/bar junction, which beam theory doesn't capture, while the bending stress away from the junction agrees with the hand value.

2 ) How do the FEM and hand calculated displacements compare? If they differ, why?

The FEM deflection (0.4667 in) is about 11% higher than the hand calculation (0.421 in) because the FEM includes the flexibility of the drive and the bar root, while the hand calc assumes a perfectly rigid clamp at the root of an ideal cantilever.

---
---

**Improved Design**
<b>Images of CAD model </b>
![CAD Dimensions]({{ "/assets/images/totCAD.png" | relative_url }}){: .center width="80%"}
<br>
![CAD Dimensions]({{ "/assets/images/dimF.png" | relative_url }}){: .center width="80%"}

L = 28 in<br>
h = 0.60 in<br>
b = 0.75 in<br>    

Material used: 6061-Aluminum
Relevant Mechanical properties:
- Young's Modulus = 10e6 psi
- Poisson's Ratio = 0.33
- Yield Strength = 40e3 psi
- Density = 0.098 lb/in^3

<b>Loads and Boundary Conditions Applied to the FEM model </b>
![Loads and BCS]({{ "/assets/images/BCTorqueF.png" | relative_url }}){: .center width="80%"}

<b>Contour Plot of Normal Stress</b>
![ANSYS final normal-stress contour plot of a torque wrench fixed against a modeled support, with a blue-to-red scale highlighting high and low stress concentrations across the component]({{ "/assets/images/normStressTorqueF.png" | relative_url }}){: .center width="80%"}

<b>Contour Plot of Displacement & True Deformation compared to Undeformed Torque Wrench</b>
![ANSYS final displacement contour plot comparing a deformed torque wrench in blue-to-red color with the outlined undeformed wrench shape against a neutral model background]({{ "/assets/images/totDefTorqueF.png" | relative_url }}){: .center width="80%" }

<b>Summary of the results from FEM calculation </b>
![Max Stress]({{ "/assets/images/maxFF.png" | relative_url }}){: .center width="80%" }
- Maximum normal stress: 12.762 ksi
- Load point deflection: 1.4075 in

<b>Design</b>

- Weight: 1.23 lbs (Light)
- Cost: $1.69 (Unit Price is Cheap)
- Recyclability: Good (Recycle + Functional Recycle)
- Machinability: Good (For Metal cold forming, hot forming, press forming, deep drawing and weldability)
- Corrosion Resistance: Good (Granta says Not Susceptible)

![Hand Calc]({{ "/assets/images/TestPassedF.png" | relative_url }}){: .center width="80%" }

---
---
<b>Reflection</b>
<br>
1 ) What other environmental, economic, safety or aesthetic factors would you consider in
a design that you were going to manufacture and sell?

I'd consider some factors like:
- environmentalal impact of making and disposing of wrench
- mass manufacturing cost at volume
- safety if it fails or is over-tightened, and how it feels and looks in the hand

2 ) What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?

I'd need to learn the calibration and accuracy standards for torque wrenches, how to manufacture and finish the parts, how to cost them at volume, and how to test the wrench for fatigue and accuracy in real use.


3 ) Beyond Google searching and AI queries, and if your job depended on it, how would
you go about acquiring the requisite knowledge and skills and where might you find needed information?

I would use formal databases like Granta or talk to experienced engineers/machinists, and tear down existing torque wrenches. I'd also build and test prototypes, since hands-on testing shows things calculations can't.

4 ) As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning
throughout your career?

Lifelong learning is important because tools, materials, and regulations constantly change. What I learn in school isn't necessarily all encompassing but learning the way to learn and adapt is important. I plan to keep learning in small steps and take on projects that challenge my problem solvign skills. I want to be able to find mentors and peers that can help me discuss, learn and work together to solve more problems.

