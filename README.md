# Coupled Thermal-Structural Analysis of a Rocket Nozzle

This repository contains the mid-term progress for the **Computational Fluids and Structures** project by **Team G.O.A.T.**. The project focuses on the design and analysis of a 2D axisymmetric **De Laval nozzle** using the **Method of Characteristics (MOC)** and **Prandtl-Meyer expansion theory**.

---

## Project Overview
The objective is to perform a coupled fluid-thermal-structural analysis of a rocket nozzle. This involves:
* **Contour Design:** Using compressible flow theory to achieve a specific exit Mach number.
* **CFD Simulation:** Determining pressure and temperature distributions.
* **Structural Evaluation:** Analyzing nozzle wall stress and deformation based on CFD loads.


---

##  Methodology

###  1. Theoretical Formulation
The nozzle contour is designed using the **Method of Characteristics**, which transforms governing partial differential equations into ordinary differential equations along characteristic lines ($C^+$ and $C^-$).
* **Prandtl-Meyer Function:** Relates the Mach number to the expansion angle.
* **Area-Mach Relation:** Determines the required exit area ratio via isentropic flow relations.

###  2. MATLAB Implementation
A MATLAB script was developed to automate the design process:
* Calculates the Prandtl-Meyer function and exit area ratio.
* Generates discrete coordinate points for the divergent contour.
* Exports coordinates for geometry creation in CAD software like **ANSYS DesignModeler**.

###  3. Mesh Generation
A structured computational mesh was generated to prepare the geometry for CFD analysis:
* **Type:** Axisymmetric 2D structured grid.
* **Element Size:** 1 mm along the nozzle wall and 0.5 mm at the inlet/outlet.
* **Density:** 3,492 elements for efficient simulation.

---

##  Project Status

###  Completed (Mid-Term) 
*  Theoretical formulation of compressible supersonic flow.
*  Generation of theoretical nozzle contour via MATLAB.
*  Construction of 2D axisymmetric nozzle geometry.
*  Generation of a structured computational mesh.

###  Future Work 
* **CFD Simulations:** Verify that the nozzle expansion is shock-free and reaches the target Mach number.
* **Coupled Analysis:** Apply pressure and thermal loads to the structural model.
* **Structural Integrity:** Evaluate stress distribution, deformation, and thermal limits of the nozzle material.

---

##  Team G.O.A.T. 
* **Jairaj Lad:** Design and CFD analysis 
* **Shivam Bajaj:** Theoretical calculations and MATLAB coding 
* **Monik Dodiya:** Structural Analysis
* **Dishank:** Structural Analysis 
