# Cantilever Beam Design Report

**Course:** Design of Machine Elements 
**Submitted by:** Raunak Yadav

## Problem Statement

Design and analyze a cantilever beam subjected to combined loading.
Perform hand calculations and compare with ANSYS results.

## Objectives

1.  Perform hand calculations for stress and factor of safety. 
2.  Use ANSYS software to simulate the problem. 
3.  Compare the hand-calculated and ANSYS results. 
4.  Analyze the error between the two methods.

## Analytical Solution

### Assumptions

1.  The material is homogeneous and isotropic, exhibiting linearly
    elastic behaviour up to failure. 
2.  Only bending and torsion are considered in the analysis. 
3.  The material is assumed to be steel with Young's modulus **29,000
    ksi** and Poisson's ratio **0.3**.

### Hand Calculation Results

-   **Bending stress:** 14713.56 psi 
-   **Torsional stress:** 3422.47 psi 
-   **Von Mises stress:** 15106.36 psi 
-   **Factor of safety:** 4.41

## ANSYS Model Setup

-   **Type of Analysis:** Structural 
-   **Element Type:** BEAM188 (2-node beam element) 
-   **Material Properties:**
    -   Modulus of Elasticity = 29,000,000 psi 
    -   Poisson's ratio = 0.3
-   **Section:** Solid circular section, radius = 0.25 in 
-   **Geometry:** Keypoints at (0,0,0), (15,0,0), (15,0,7) joined using
    line tool 
-   **Meshing:** 100 divisions per line, cylindrical rod with 0.5 in
    diameter meshed using BEAM188 
-   **Boundary Conditions:**
    -   Fully constrained at fixed end (0,0,0) --- all 6 DoFs
        restricted 
    -   Forces applied at free end (15,0,7): Fx = 9 lbf, Fy = -12 lbf
-   **Solving:** Linear static analysis 
-   **Post-processing:** Obtained von Mises stress and factor of safety

### ANSYS Results

-   **Maximum bending stress:** 14670.5 psi 
-   **Maximum torsional stress:** 3429.55 psi 
-   **Von Mises stress:** 15827.40 psi 
-   **Factor of safety:** 4.21

## Comparison of Results

  Parameter                Hand Calculations   ANSYS Results   Error (%)
  ------------------------ ------------------- --------------- -----------
  Bending stress (psi)     14713.56            14670.5         0.29
  Torsional stress (psi)   3422.47             3429.55         0.21
  Von Mises stress (psi)   15106.36            15827.4         4.77
  Factor of Safety         4.41                4.21            4.54

✅ Since the ANSYS results and hand calculations are within **5%
error**, they are consistent with each other.

## Stress Distribution Visuals

-   ![Isometric View of von Mises Stress](path/to/isometric_stress.png)

-   ![Top View of von Mises Stress](path/to/top_view_stress.png)

-   ![Magnified View of Critical Stress
    Element](path/to/magnified_stress.png)

-   ![Bending Stress Distribution](path/to/bending_stress.png)

-   ![Torsional Stress Distribution](path/to/torsional_stress.png)

## Conclusions

-   The hand calculations and ANSYS simulations both indicate a factor
    of safety (FoS) of approximately **4.3**, confirming that the
    cantilever beam has sufficient strength. 
-   Error between analytical and ANSYS results is within 5%, validating
    the approach. 
-   The ANSYS model accurately captured stress distribution, consistent
    with theoretical calculations. 
-   Further mesh refinement could improve precision in regions with high
    stress gradients. 
-   Both methods confirm that the design is safe, with potential to
    optimize weight (e.g., using a hollow section).

## Learning Outcomes

-   Learned to set up and solve structural problems using FEA software. 
-   Hands-on experience with ANSYS APDL: geometry creation, material
    properties, meshing, loading, and result interpretation. 
-   Learned to compare and validate analytical results with FEA. 
-   Understood the importance of correct boundary conditions for
    accurate results. 
-   Realized impact of mesh density on stress accuracy and convergence.
