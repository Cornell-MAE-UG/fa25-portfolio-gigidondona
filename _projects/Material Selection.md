---
layout: project
title: Material Selection and Wrench Optimization
description: Mechanical design optimization using MATLAB, Granta EduPack, and finite element analysis.
image: /assets/images/material18.png
---

# Torque Wrench Design and Optimization

**MAE 3270 – Mechanics of Materials | Cornell University | Fall 2026**

**Tools:** MATLAB, Ansys Granta EduPack, ANSYS

## Project Overview

The objective of this project was to improve the design of a beam-type torque wrench by considering both its geometry and material selection. Since the deformation of the beam indicates the applied torque, the objective was to increase its sensitivity while preventing static, fracture and fatigue failure.

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:25px 0; text-align:center;">
  <div style="flex:1; min-width:120px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>+183%</h2>
    <p>Torque sensitivity</p>
  </div>
  <div style="flex:1; min-width:120px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>-64%</h2>
    <p>Material cost</p>
  </div>
  <div style="flex:1; min-width:120px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>4.19</h2>
    <p>Fracture safety factor</p>
  </div>
</div>

<p align="center">
  <img src="{{ '/assets/images/material18.png' | relative_url }}" alt="Final wrench design" style="width:100%;">
  <br>
  <em>Finite element simulation of the improved wrench design.</em>
</p>

### Design Requirements

| Parameter | Requirement |
|---|---:|
| Maximum applied torque | 600 in-lbf |
| Minimum deflection | 1 in |
| Minimum static safety factor | 2 |
| Minimum fracture safety factor | 2 |
| Minimum fatigue safety factor | 1.5 |
| Fatigue life | 100,000 cycles |
| Assumed crack depth | 0.04 in |
| Recyclability | Required |

Cost, weight, machinability and corrosion resistance were also considered. The fatigue analysis assumes fully reversed loading.

---

## I – Baseline Design

### 1.1 – Analytical Model

The torque wrench was modeled as a cantilever beam with a rectangular cross-section. One end is fixed while a transverse force is applied at the opposite end.

The main geometrical parameters are the length L, the bending height h and the cross-sectional width b.

The following equations were implemented in MATLAB:

| Parameter | Governing equation |
|---|---|
| Applied force | P = T/L |
| Second moment of area | I = bh³/12 |
| Maximum normal stress | σ = 6T/(bh²) |
| Load-point deflection | δ = 4TL²/(Ebh³) |
| Torque sensitivity | S = δ/T |
| Static safety factor | X₀ = σᵧ/σ |
| Fracture safety factor | Xₖ = Kᵢ꜀/(Fσ√(πa)) |
| Fatigue safety factor | Xₛ = σբ/σₐ |
| Weight | W = ρLbh |
| Material cost | C = W × material price |

Here, F represents the crack geometry correction factor, a is the crack depth, and the fatigue safety factor compares the fatigue strength to the alternating stress amplitude.

These equations show that increasing the length or decreasing the bending height increases the sensitivity of the wrench. However, reducing the cross-section also increases the bending stress.

### 1.2 – Original Design Results

The original wrench was made of M42 steel.

| Parameter | Original design |
|---|---:|
| Length | 16 in |
| Bending height | 0.45 in |
| Cross-sectional width | 0.50 in |
| Applied force | 37.5 lbf |

<p align="center">
  <img src="{{ '/assets/images/material1.png' | relative_url }}" alt="Baseline MATLAB results" style="width:85%;">
  <br>
  <em>Analytical evaluation of the original M42 steel wrench.</em>
</p>

| Parameter | Analytical result | Status |
|---|---:|---|
| Maximum normal stress | 35.56 ksi | — |
| Deflection | 0.4214 in | FAIL |
| Static safety factor | 10.41 | PASS |
| Fracture safety factor | 1.14 | FAIL |
| Fatigue safety factor | 4.22 | PASS |
| Weight | 1.044 lb | — |
| Material cost | $6.26 | — |

Although the original design has a high static safety factor, it does not satisfy the minimum deflection or fracture safety requirements. This suggests that a different material and geometry could provide a better balance between flexibility and mechanical resistance.

### 1.3 – Baseline FEM Analysis

| Parameter | Analytical | FEM |
|---|---:|---:|
| Maximum normal stress (ksi) | 35.56 | TO COMPLETE |
| Load-point deflection (in) | 0.4214 | TO COMPLETE |

**Comparison of maximum normal stress:** TO COMPLETE after obtaining the baseline FEM stress results.

**Comparison of load-point deflection:** TO COMPLETE after obtaining the baseline FEM displacement results.

---

## II – Improved Design

### 2.1 – Material Selection

Ansys Granta EduPack was used to identify materials that could improve the performance of the wrench.

Three material screening indices were considered:

- Yield strength / density.
- Fracture toughness / Young's modulus.
- Yield strength / Young's modulus.

These indices allow materials to be compared based on their specific strength, fracture resistance relative to stiffness, and elastic strain capacity.

<p align="center">
  <img src="{{ '/assets/images/granta-density.png' | relative_url }}" alt="Yield strength versus density" style="width:90%;">
  <br>
  <em>Granta material selection: yield strength versus density.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/granta-fracture.png' | relative_url }}" alt="Fracture toughness versus Young's modulus" style="width:90%;">
  <br>
  <em>Granta material selection: fracture toughness versus Young's modulus.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/granta-yield.png' | relative_url }}" alt="Yield strength versus Young's modulus" style="width:90%;">
  <br>
  <em>Granta material selection: yield strength versus Young's modulus.</em>
</p>

Additional property limits were introduced to eliminate materials with insufficient mechanical properties.

Four alternative materials were selected:

- 24CrMo13-6 steel.
- AISI 301 stainless steel, 3/4 hard.
- 15-5PH H1025 stainless steel.
- 15-5PH H1075 stainless steel.

Each material was first evaluated using the original geometry to isolate the influence of material selection.

<p align="center">
  <img src="{{ '/assets/images/material2.png' | relative_url }}" alt="Candidate material safety factors" style="width:95%;">
  <br>
  <em>Comparison of the safety factors for the candidate materials.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/material3.png' | relative_url }}" alt="Candidate material deflection" style="width:75%;">
  <br>
  <em>Deflection of the candidate materials using the original geometry.</em>
</p>

The stainless steel alternatives provide significantly higher fracture safety factors than M42 steel. However, none of the materials satisfies the minimum deflection requirement with the original geometry. Therefore, both the material and geometry must be modified.

### 2.2 – MATLAB Optimization

A numerical model was developed in MATLAB to evaluate different combinations of materials and geometrical dimensions.

The optimization consisted of:

1. Defining a range of possible geometrical dimensions.
2. Calculating the mechanical performance of each configuration.
3. Eliminating designs that did not satisfy the requirements.
4. Comparing the remaining designs based on sensitivity, safety factors, weight and cost.

A total of 1,882 feasible designs were identified.

<p align="center">
  <img src="{{ '/assets/images/material7.png' | relative_url }}" alt="Cost versus deflection" style="width:90%;">
  <br>
  <em>Material cost versus deflection for the feasible designs.</em>
</p>

AISI 301 stainless steel provides a favorable combination of deflection, fracture resistance and material cost. The final design was selected to maintain a sufficient margin above the minimum deflection and safety requirements rather than simply maximizing sensitivity.

### 2.3 – Final Geometry

The selected material is AISI 301 stainless steel, 3/4 hard.

| Dimension | Inches | Millimeters |
|---|---:|---:|
| Length | 20 | 508 |
| Bending height | 0.3402 | 8.64 |
| Cross-sectional width | 0.7300 | 18.542 |

A simplified three-dimensional model of the wrench beam was created directly in ANSYS. The model does not include the drive head or the indicator assembly.

<p align="center">
  <img src="{{ '/assets/images/material16.png' | relative_url }}" alt="Beam length" style="width:90%;">
  <br>
  <em>Length of the improved design: 508 mm.</em>
</p>

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material17.png' | relative_url }}" alt="Cross-sectional width" style="width:100%;">
    <em>Cross-sectional width: 18.542 mm.</em>
  </div>
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material19.png' | relative_url }}" alt="Bending height" style="width:100%;">
    <em>Bending height: 8.64 mm.</em>
  </div>
</div>

Increasing the length and reducing the bending height increases the sensitivity, while increasing the cross-sectional width helps maintain sufficient mechanical strength.

### 2.4 – Material Properties

The existing AISI 301 stainless steel, 1/2 hard material entry in ANSYS was edited to match the analytical yield strength of the selected material.

| Material property | Value |
|---|---:|
| Density | 7,920 kg/m³ |
| Young's modulus | TO VERIFY |
| Poisson's ratio | 0.276 |
| Shear modulus | 77 GPa |
| Bulk modulus | 146 GPa |
| Yield strength | 855 MPa |
| Ultimate tensile strength | 1,020 MPa |
| Fracture toughness | TO COMPLETE |
| Fatigue strength | TO COMPLETE |

<p align="center">
  <img src="{{ '/assets/images/material21.png' | relative_url }}" alt="ANSYS material properties" style="width:90%;">
  <br>
  <em>Material properties assigned in ANSYS.</em>
</p>

### 2.5 – FEM Analysis

#### Loads and Boundary Conditions

One end of the beam was fixed to reproduce the cantilever boundary conditions used in the analytical model.

<p align="center">
  <img src="{{ '/assets/images/material20.png' | relative_url }}" alt="Fixed support" style="width:90%;">
  <br>
  <em>Fixed support applied at one end of the beam.</em>
</p>

A remote distributed force of 133 N was applied at the opposite end, corresponding to an applied torque of approximately 598 in-lbf.

<p align="center">
  <img src="{{ '/assets/images/material18.png' | relative_url }}" alt="Applied force and displacement contour" style="width:100%;">
  <br>
  <em>Applied force and displacement distribution of the improved design.</em>
</p>

#### Maximum Normal Stress

TO COMPLETE: Insert the maximum normal stress contour and corresponding numerical result.

The maximum Von Mises stress currently obtained from ANSYS is 302 MPa, or 43.80 ksi. This is a different stress quantity from the maximum normal stress calculated analytically.

#### Analytical and FEM Results

| Parameter | Analytical | FEM |
|---|---:|---:|
| Applied torque (in-lbf) | 600 | 597.99 |
| Maximum normal stress (ksi) | 42.62 | TO COMPLETE |
| Maximum Von Mises stress (ksi) | — | 43.80 |
| Load-point deflection (in) | 1.1933 | 1.0512 |
| Sensitivity (in/in-lbf) | 0.001989 | 0.001758 |
| Static safety factor | 2.91 | 2.83 |
| Fracture safety factor | 4.19 | Not evaluated |
| Fatigue safety factor | 1.82 | Not evaluated |

<p align="center">
  <img src="{{ '/assets/images/material15.png' | relative_url }}" alt="Analytical versus FEM deflection" style="width:75%;">
  <br>
  <em>Comparison of analytical and FEM displacement.</em>
</p>

The FEM displacement is approximately 11.9% lower than the analytical prediction. This difference may be associated with the elastic properties assigned in ANSYS, the numerical discretization or the representation of the applied load.

Both methods predict a deflection greater than 1 in and a static safety factor greater than 2. The fracture and fatigue safety factors remain based on the analytical calculations.

### 2.6 – Comparison with the Baseline Design

| Parameter | Baseline | Improved |
|---|---:|---:|
| Material | M42 steel | AISI 301 |
| Length (in) | 16 | 20 |
| Bending height (in) | 0.45 | 0.3402 |
| Cross-sectional width (in) | 0.50 | 0.73 |
| Applied force (lbf) | 37.5 | 30 |
| Maximum normal stress (ksi) | 35.56 | 42.62 |
| Deflection (in) | 0.4214 | 1.1933 |
| Sensitivity (in/in-lbf) | 0.000702 | 0.001989 |
| Static safety factor | 10.41 | 2.91 |
| Fracture safety factor | 1.14 | 4.19 |
| Fatigue safety factor | 4.22 | 1.82 |
| Weight (lb) | 1.044 | 1.420 |
| Material cost ($) | 6.26 | 2.24 |

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material11.png' | relative_url }}" alt="Deflection comparison" style="width:100%;">
    <em>Deflection comparison.</em>
  </div>
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material12.png' | relative_url }}" alt="Safety factor comparison" style="width:100%;">
    <em>Safety factor comparison.</em>
  </div>
</div>

The improved design increases the analytical sensitivity by approximately 183% and the fracture safety factor by approximately 268%. Although the static and fatigue safety factors decrease, both remain above their minimum requirements.

### 2.7 – Economic and Environmental Considerations

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material13.png' | relative_url }}" alt="Weight comparison" style="width:100%;">
    <em>Weight comparison.</em>
  </div>
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material14.png' | relative_url }}" alt="Cost comparison" style="width:100%;">
    <em>Material cost comparison.</em>
  </div>
</div>

Despite a 36% increase in weight, the estimated material cost decreases by approximately 64%.

| Material requirement | Improved design |
|---|---|
| Recyclability | Yes |
| Fresh water corrosion resistance | Excellent |
| Machining speed | 42 (database units) |

The material cost only considers the raw material and does not include manufacturing or assembly costs.

### 2.8 – Final Design Validation

| Mechanical requirement | Minimum | Analytical result | Status |
|---|---:|---:|---|
| Deflection (in) | 1 | 1.1933 | PASS |
| Static safety factor | 2 | 2.91 | PASS |
| Fracture safety factor | 2 | 4.19 | PASS |
| Fatigue safety factor | 1.5 | 1.82 | PASS |

The improved design satisfies all mechanical requirements evaluated analytically. The FEM analysis also predicts sufficient displacement and static resistance for the simplified beam geometry.

Further analysis of the complete wrench geometry and physical testing would be necessary before manufacturing the product.

---

## III – Reflection

### 3.1 – Additional Design Considerations

Before manufacturing and selling the wrench, I would consider the ergonomics of the handle, the readability of the indicator and the accuracy of the torque measurement. I would also consider manufacturing waste, production costs, durability and the safety of the user in case of overloading.

### 3.2 – Additional Knowledge and Skills

I would need to better understand the manufacturing processes associated with stainless steel, the required tolerances and the calibration of a torque wrench. I would also need to develop a more detailed design of the connection between the beam and the drive, and experimentally validate its mechanical performance.

### 3.3 – Acquiring Additional Knowledge

Beyond Google and AI, I would consult engineering standards and technical handbooks, and discuss the design with experienced engineers and machinists. Building and testing a prototype would also allow me to better understand the limitations of my design.

### 3.4 – Lifelong Learning

This project showed me that understanding the theory is only one part of designing a mechanical component. Engineers constantly encounter new materials, technologies and manufacturing methods. Throughout my career, I would like to continue learning through new projects, discussions with other engineers and practical experimentation.

---

## References

- MAE 3270 – Mechanics of Materials, Cornell University, Fall 2026. Final Design Project.
- MAE 3270 course notes: beam bending, fracture mechanics and fatigue.
- Ansys Granta EduPack 2026 R1, Level 3 MaterialUniverse database.
- MATLAB, MathWorks.
- ANSYS finite element simulation software.

---

## Appendix – Additional Numerical Results

<details>
<summary><strong>MATLAB optimization results</strong></summary>

<p align="center">
  <img src="{{ '/assets/images/material6.png' | relative_url }}" alt="Optimization results" style="width:100%;">
</p>

</details>

<details>
<summary><strong>Final design calculations</strong></summary>

<p align="center">
  <img src="{{ '/assets/images/material8.png' | relative_url }}" alt="Final design calculations" style="width:75%;">
</p>

</details>

<details>
<summary><strong>Complete numerical comparison</strong></summary>

<p align="center">
  <img src="{{ '/assets/images/material9.png' | relative_url }}" alt="Complete numerical comparison" style="width:100%;">
</p>

</details>

<details>
<summary><strong>Candidate material weight and cost</strong></summary>

<p align="center">
  <img src="{{ '/assets/images/material4.png' | relative_url }}" alt="Candidate material weight" style="width:75%;">
</p>

<p align="center">
  <img src="{{ '/assets/images/material5.png' | relative_url }}" alt="Candidate material cost" style="width:75%;">
</p>

</details>

<details>
<summary><strong>Final requirement validation</strong></summary>

<p align="center">
  <img src="{{ '/assets/images/material10.png' | relative_url }}" alt="Final requirement validation" style="width:85%;">
</p>

</details>
