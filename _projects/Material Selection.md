---
layout: project
title: Material Selection and Wrench Optimization
description: Mechanical design optimization through analytical calculations, material selection, CAD modeling and finite element analysis.
image: /assets/images/ANSYS_H900_Deflection.png
---

# Torque Wrench Design and Optimization

**MAE 3270 – Mechanics of Materials | Cornell University | Fall 2026**

**Tools:** MATLAB, Ansys Granta EduPack, Autodesk Fusion, ANSYS Mechanical

---

## Project Overview

The objective of this project was to improve the design of a non-ratcheting, 3/8-inch drive torque wrench rated for 600 in-lbf.

Unlike a conventional wrench, the deformation of the handle is used to indicate the applied torque. Therefore, the objective is not to maximize stiffness, but to obtain sufficient elastic deformation while preventing failure due to yielding, fracture and fatigue.

The original design was made of M42 steel. Analytical calculations, material screening, numerical optimization and finite element analysis were used to develop an improved design made of 15-5PH H900 stainless steel.

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:25px 0; text-align:center;">
  <div style="flex:1; min-width:140px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>+170.5%</h2>
    <p>Analytical sensitivity</p>
  </div>
  <div style="flex:1; min-width:140px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>−24.3%</h2>
    <p>Analytical material cost</p>
  </div>
  <div style="flex:1; min-width:140px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>4.64</h2>
    <p>Fracture safety factor</p>
  </div>
</div>

<p align="center">
  <img src="{{ '/assets/images/ANSYS_H900_Deflection.png' | relative_url }}" alt="Finite element simulation of the final H900 torque wrench" style="width:100%;">
  <br>
  <em>Finite element analysis of the improved torque wrench.</em>
</p>

### Design Requirements

| Parameter | Requirement |
|---|---:|
| Rated torque | 600 in-lbf |
| Minimum deflection | 1 in |
| Minimum static safety factor | 2 |
| Minimum fracture safety factor | 2 |
| Minimum fatigue safety factor | 1.5 |
| Fatigue life | 100,000 cycles |
| Stress ratio | R = −1 |
| Assumed crack depth | 0.04 in |

Additional objectives included minimizing material cost and weight, while selecting a recyclable, corrosion-resistant and machinable material.

---

# I – Baseline Design

## 1.1 – Analytical Results

### Mechanical model

The wrench handle was initially modeled as a rectangular cantilever beam subjected to a transverse force at a distance L from the drive.

The analytical model assumes linear elastic behavior, a uniform cross-section, small deformation and an ideal fixed support. Local stress concentrations at the drive are neglected.

The main geometric parameters are:

- L: distance between the drive and the applied force.
- h: cross-sectional dimension in the bending direction.
- b: cross-sectional dimension perpendicular to the bending direction.

### Governing equations

The applied force is obtained from the rated torque:

<p align="center">
  <strong>F = T / L</strong>
</p>

The second moment of area of the rectangular cross-section is:

<p align="center">
  <strong>I = bh<sup>3</sup> / 12</strong>
</p>

The maximum bending stress is obtained from the flexure formula:

<p align="center">
  <strong>σ<sub>max</sub> = Mc / I = 6T / (bh<sup>2</sup>)</strong>
</p>

The deflection at the load point is:

<p align="center">
  <strong>δ = FL<sup>3</sup> / (3EI) = 4TL<sup>2</sup> / (Ebh<sup>3</sup>)</strong>
</p>

The sensitivity of the wrench is defined as the deflection per unit applied torque:

<p align="center">
  <strong>S = δ / T</strong>
</p>

Three failure mechanisms were considered.

| Failure mechanism | Governing equation |
|---|---|
| Static yielding | X<sub>0</sub> = σ<sub>y</sub> / σ<sub>max</sub> |
| Crack propagation | K<sub>I</sub> = Yσ<sub>max</sub>√(πa) |
| Fracture safety factor | X<sub>K</sub> = K<sub>IC</sub> / K<sub>I</sub> |
| Fatigue | X<sub>S</sub> = σ<sub>f</sub> / σ<sub>a</sub> |

For fully reversed loading, the mean stress is zero and the stress amplitude is equal to the maximum nominal bending stress.

The fracture calculation includes a geometry correction factor Y and an assumed crack depth of 0.04 in.

Finally, the analytical weight and material cost are calculated using:

<p align="center">
  <strong>W = ρLbh</strong>
  <br>
  <strong>C = W × C<sub>material</sub></strong>
</p>

These equations were implemented in MATLAB to evaluate the original design and subsequently investigate alternative materials and geometries.

### Baseline geometry and material properties

The original wrench was made of M42 steel.

| Parameter | Value |
|---|---:|
| Length, L | 16 in |
| Bending dimension, h | 0.45 in |
| Cross-sectional dimension, b | 0.50 in |
| Young's modulus | 32 × 10⁶ psi |
| Poisson's ratio | 0.29 |
| Strength used for static analysis | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength | 150 ksi |
| Density | 0.29 lb/in³ |
| Material price | $6.00/lb |

### Analytical calculations

For an applied torque of 600 in-lbf:

<p align="center">
  <strong>F = 600 / 16 = 37.5 lbf</strong>
</p>

The maximum normal stress is:

<p align="center">
  <strong>σ<sub>max</sub> = 6(600) / [0.50(0.45)<sup>2</sup>]</strong>
  <br>
  <strong>σ<sub>max</sub> = 35.556 ksi</strong>
</p>

The load-point deflection is:

<p align="center">
  <strong>δ = 4(600)(16)<sup>2</sup> / [(32 × 10<sup>6</sup>)(0.50)(0.45)<sup>3</sup>]</strong>
  <br>
  <strong>δ = 0.4214 in</strong>
</p>

<p align="center">
  <img src="{{ '/assets/images/MATLAB1.webp' | relative_url }}" alt="Baseline analytical MATLAB results" style="width:75%;">
  <br>
  <em>Figure 1 – Analytical evaluation of the original M42 steel wrench.</em>
</p>

| Parameter | Analytical result | Requirement | Status |
|---|---:|---:|---|
| Deflection | 0.4214 in | 1 in | FAIL |
| Static safety factor | 10.406 | 2 | PASS |
| Fracture safety factor | 1.138 | 2 | FAIL |
| Fatigue safety factor | 4.219 | 1.5 | PASS |
| Weight | 1.044 lb | Minimize | — |
| Material cost | $6.26 | Minimize | — |

The original design does not satisfy the deflection or fracture requirements. Its high static safety factor indicates that the material strength is not fully utilized.

The fracture safety factor differs slightly from the value of 1.06 provided in the assignment, reflecting a difference in the fracture calculation implementation. Both results indicate that the original design fails the fracture requirement.

---

## 1.2 – Baseline Finite Element Analysis

The original CAD model was analyzed in ANSYS Mechanical under a rated torque of 600 in-lbf.

The drive was constrained, and a transverse force of 37.5 lbf was applied at the load location.

<p align="center">
  <img src="{{ '/assets/images/ANSYS_Baseline_Setup.png' | relative_url }}" alt="Baseline finite element boundary conditions" style="width:100%;">
  <br>
  <em>Figure 2 – Loading and boundary conditions of the baseline design.</em>
</p>

<div style="display:flex; flex-wrap:wrap; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/ANSYS_Baseline_NormalStress.png' | relative_url }}" alt="Baseline normal stress contour" style="width:100%;">
    <em>Figure 3 – Normal stress distribution.</em>
  </div>
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/ANSYS_Baseline_Deflection.png' | relative_url }}" alt="Baseline displacement contour" style="width:100%;">
    <em>Figure 4 – Displacement distribution.</em>
  </div>
</div>

### Comparison of analytical and FEM results

| Parameter | Analytical | FEM | Difference |
|---|---:|---:|---:|
| Maximum normal stress | 35.556 ksi | 69.183 ksi | +94.58% |
| Displacement | 0.4214 in | 0.43307 in | +2.77% |
| Static safety factor | 10.406 | 3.980 | −61.75% |

The maximum von Mises stress obtained from the FEM analysis was 92.824 ksi.

The FEM static safety factor was evaluated using the von Mises stress, rather than only the normal bending stress.

---

## 1.3 – Baseline Discussion

### Question 1 – How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?

The maximum normal stress obtained from FEM is 69.183 ksi, compared with 35.556 ksi from the analytical model. This represents an increase of approximately 94.6%.

The analytical model assumes a uniform rectangular cantilever beam and does not account for the detailed geometry of the drive or the three-dimensional stress distribution near the support.

The FEM model can capture local stress concentrations caused by geometric transitions and the constrained region. These effects can significantly increase the maximum stress without substantially changing the overall bending behavior of the wrench.

The difference demonstrates the limitations of using nominal bending stress alone to assess the safety of a detailed mechanical component.

### Question 2 – How do the FEM and hand-calculated displacements compare? If they differ, why?

The analytical displacement is 0.4214 in, while the FEM displacement is 0.43307 in, representing a difference of only 2.77%.

The close agreement indicates that the cantilever beam approximation provides a good estimate of the global deformation of the wrench.

The remaining difference can be attributed to the detailed geometry, shear deformation and differences between the idealized analytical support and the FEM boundary conditions.

Unlike the maximum stress, the overall displacement is less sensitive to localized stress concentrations.

---

# II – Improved Design

## 2.1 – CAD Model and Dimensions

The improved design was developed by modifying both the geometry and material of the original wrench.

Increasing the length and reducing the bending dimension increases the sensitivity of the wrench. The other cross-sectional dimension was increased to help maintain sufficient strength.

The final design uses 15-5PH H900 precipitation-hardened stainless steel.

| Dimension | Baseline | Improved design |
|---|---:|---:|
| Length, L | 16 in | 20 in |
| Bending dimension, h | 0.450 in | 0.3402 in |
| Cross-sectional dimension, b | 0.500 in | 0.7300 in |
| Applied force | 37.5 lbf | 30.0 lbf |
| Rated torque | 600 in-lbf | 600 in-lbf |

<div style="display:flex; flex-wrap:wrap; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/CAD_H900_Length.png' | relative_url }}" alt="Final CAD model length" style="width:100%;">
    <em>Figure 5 – Final wrench length.</em>
  </div>
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/CAD_H900_Width.png' | relative_url }}" alt="Final CAD cross-sectional width" style="width:100%;">
    <em>Figure 6 – Cross-sectional dimension b.</em>
  </div>
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/CAD_H900_Height.png' | relative_url }}" alt="Final CAD bending dimension" style="width:100%;">
    <em>Figure 7 – Bending dimension h.</em>
  </div>
</div>

The final CAD geometry provides a more detailed representation of the wrench than the uniform rectangular beam used for the analytical calculations.

The CAD model was imported into ANSYS to evaluate its actual deformation and local stress distribution.

---

## 2.2 – Material Selection and Mechanical Properties

### Material screening using Granta EduPack

Ansys Granta EduPack was used to identify materials providing a suitable combination of flexibility, strength, fracture resistance, fatigue resistance and cost.

The material selection process considered three screening indices:

| Material index | Objective |
|---|---|
| σ<sub>y</sub> / ρ | High strength relative to weight |
| K<sub>IC</sub> / E | High fracture resistance relative to stiffness |
| σ<sub>y</sub> / E | High elastic strain capacity |

These indices were used to guide material screening. The final selection was subsequently evaluated using the complete analytical design equations.

<p align="center">
  <img src="{{ '/assets/images/granta-density.png' | relative_url }}" alt="Yield strength versus density material selection chart" style="width:90%;">
  <br>
  <em>Figure 8 – Yield strength versus density.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/granta-fracture.png' | relative_url }}" alt="Fracture toughness versus Young's modulus chart" style="width:90%;">
  <br>
  <em>Figure 9 – Fracture toughness versus Young's modulus.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/granta-yield.png' | relative_url }}" alt="Yield strength versus Young's modulus chart" style="width:90%;">
  <br>
  <em>Figure 10 – Yield strength versus Young's modulus.</em>
</p>

Additional property limits were introduced to eliminate materials with insufficient mechanical performance.

Six materials were retained for the MATLAB comparison, including the original M42 steel.

### Comparison of candidate materials

Each material was initially evaluated using the original geometry to isolate the influence of material selection.

<p align="center">
  <img src="{{ '/assets/images/MATLAB2.webp' | relative_url }}" alt="Baseline FEM results and material comparison table" style="width:100%;">
  <br>
  <em>Figure 11 – Numerical comparison of the candidate materials.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/MATLAB3.webp' | relative_url }}" alt="Candidate material safety factors" style="width:90%;">
  <br>
  <em>Figure 12 – Static, fracture and fatigue safety factors.</em>
</p>

The precipitation-hardened stainless steels provide substantially higher fracture safety factors than the original M42 steel.

Although M42 has the highest static safety factor, its low fracture toughness makes it unsuitable for the specified crack-growth requirement.

<p align="center">
  <img src="{{ '/assets/images/MATLAB4.webp' | relative_url }}" alt="Candidate material deflections" style="width:85%;">
  <br>
  <em>Figure 13 – Deflection of each candidate using the original geometry.</em>
</p>

None of the candidate materials reaches the required deflection of 1 in with the original geometry. Therefore, changing the material alone is insufficient.

<div style="display:flex; flex-wrap:wrap; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/MATLAB5.webp' | relative_url }}" alt="Candidate material weights" style="width:100%;">
    <em>Figure 14 – Weight comparison.</em>
  </div>
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/MATLAB6.webp' | relative_url }}" alt="Candidate material costs" style="width:100%;">
    <em>Figure 15 – Material cost comparison.</em>
  </div>
</div>

The candidate materials have similar densities, resulting in relatively small differences in weight for the same geometry. Material cost, however, varies significantly.

### MATLAB geometry optimization

A parametric MATLAB study was developed to evaluate combinations of material, length, bending dimension and cross-sectional width.

For each combination, the program calculated:

- Maximum nominal bending stress.
- Load-point deflection and torque sensitivity.
- Static, fracture and fatigue safety factors.
- Weight and material cost.

A design was considered analytically feasible only if it satisfied all four mechanical requirements.

<p align="center">
  <img src="{{ '/assets/images/MATLAB7.webp' | relative_url }}" alt="Number of feasible designs" style="width:85%;">
  <br>
  <em>Figure 16 – Number of analytically feasible designs.</em>
</p>

The final optimization identified 1,804 feasible designs.

| Material | Feasible designs |
|---|---:|
| M42 steel | 0 |
| 24CrMo13-6 steel | 0 |
| AISI 301 stainless steel, 3/4 hard | 709 |
| 15-5PH H1025 | 306 |
| 15-5PH H1075 | 263 |
| 15-5PH H900 | 526 |
| **Total** | **1,804** |

<p align="center">
  <img src="{{ '/assets/images/MATLAB8.webp' | relative_url }}" alt="Feasible designs by material" style="width:90%;">
  <br>
  <em>Figure 17 – Distribution of feasible designs by material.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/MATLAB9.webp' | relative_url }}" alt="Cost versus deflection of feasible designs" style="width:95%;">
  <br>
  <em>Figure 18 – Relationship between material cost and deflection for feasible designs. The black star represents the selected H900 geometry evaluated analytically.</em>
</p>

AISI 301 provides the largest number of feasible designs and lower material costs. However, the final design was developed using 15-5PH H900 because of its higher yield strength, favorable fracture toughness and corrosion resistance.

The selected design represents a compromise between sensitivity, mechanical performance and cost rather than the absolute minimum-cost solution.

### Final material: 15-5PH H900

15-5PH H900 is a martensitic precipitation-hardened stainless steel. Its combination of high yield strength and fracture toughness makes it a suitable candidate for a component subjected to repeated mechanical loading.

The following properties were obtained from the Granta EduPack Level 3 database.

| Property | Granta range | Value used in MATLAB |
|---|---:|---:|
| Young's modulus | 28.6–30 × 10⁶ psi | 29.3 × 10⁶ psi |
| Yield strength | 170–188 ksi | 170 ksi |
| Ultimate tensile strength | 190–210 ksi | — |
| Poisson's ratio | 0.270–0.281 | — |
| Fracture toughness | 72.5–88.6 ksi√in | 72.5 ksi√in |
| Fatigue strength at 10⁵ cycles | 77–108 ksi | 77 ksi |
| Density | 0.282–0.284 lb/in³ | 0.284 lb/in³ |
| Material price | $2.99–3.36/lb | $3.36/lb |
| Rockwell C hardness | 42–47 HRC | — |
| Machining speed | 40 sfm | 40 sfm |

The lower bounds of yield strength, fracture toughness and fatigue strength were used to obtain conservative analytical safety factors. The upper bounds of density and material price were used for the economic estimates.

The fatigue strength was obtained from the Granta fatigue strength model at 100,000 cycles and a stress ratio of −1, corresponding to the fully reversed loading specified in the assignment.

<details>
<summary><strong>View Granta material database and supporting screenshots</strong></summary>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_1.png' | relative_url }}" alt="H900 price density and Young's modulus" style="width:100%;">
  <br>
  <em>Material price, density and elastic modulus.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_2.png' | relative_url }}" alt="H900 mechanical properties" style="width:100%;">
  <br>
  <em>Mechanical properties, strength and hardness.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_3.png' | relative_url }}" alt="H900 fracture toughness" style="width:100%;">
  <br>
  <em>Fracture toughness and thermal properties.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_4.png' | relative_url }}" alt="H900 processing properties" style="width:100%;">
  <br>
  <em>Processing properties and machining speed.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_5.png' | relative_url }}" alt="H900 durability" style="width:100%;">
  <br>
  <em>Durability and environmental resistance.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_6.png' | relative_url }}" alt="H900 corrosion resistance" style="width:100%;">
  <br>
  <em>Detailed corrosion resistance properties.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_7.png' | relative_url }}" alt="H900 recyclability" style="width:100%;">
  <br>
  <em>Environmental indicators and recyclability.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/Granta_H900_Fatigue.png' | relative_url }}" alt="H900 fatigue strength at 100000 cycles and stress ratio minus one" style="width:100%;">
  <br>
  <em>Fatigue strength for the specified loading conditions: 77–108 ksi.</em>
</p>

</details>

### Final analytical results

Using the selected geometry and H900 material properties, the applied force becomes:

<p align="center">
  <strong>F = 600 / 20 = 30 lbf</strong>
</p>

The resulting maximum nominal bending stress and deflection are:

<p align="center">
  <strong>σ<sub>max</sub> = 42.611 ksi</strong>
  <br>
  <strong>δ = 1.1400 in</strong>
</p>

The fatigue safety factor is:

<p align="center">
  <strong>X<sub>S</sub> = 77 / 42.611 = 1.807</strong>
</p>

<p align="center">
  <img src="{{ '/assets/images/MATLAB10.webp' | relative_url }}" alt="Final H900 analytical results" style="width:75%;">
  <br>
  <em>Figure 19 – Analytical evaluation of the final H900 design.</em>
</p>

| Requirement | Minimum | Analytical result | Status |
|---|---:|---:|---|
| Deflection | 1 in | 1.1400 in | PASS |
| Static safety factor | 2 | 3.990 | PASS |
| Fracture safety factor | 2 | 4.638 | PASS |
| Fatigue safety factor | 1.5 | 1.807 | PASS |

The final geometry satisfies all four mechanical requirements within the assumptions of the analytical model.

---

## 2.3 – FEM Loading and Boundary Conditions

The final CAD model was imported into ANSYS Mechanical for a static structural analysis.

The drive was constrained using a fixed support. A transverse force of 30 lbf, approximately 133.45 N, was applied at a distance of 20 in from the drive.

This loading corresponds to the rated torque of 600 in-lbf.

<p align="center">
  <strong>T = FL = 30 × 20 = 600 in-lbf</strong>
</p>

<div style="display:flex; flex-wrap:wrap; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/ANSYS_H900_FixedSupport.png' | relative_url }}" alt="Fixed support applied to the final wrench" style="width:100%;">
    <em>Figure 20 – Fixed support at the drive.</em>
  </div>
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/ANSYS_H900_Force.png' | relative_url }}" alt="Applied transverse force" style="width:100%;">
    <em>Figure 21 – Application of the transverse force.</em>
  </div>
</div>

<p align="center">
  <img src="{{ '/assets/images/ANSYS_H900_Material.png' | relative_url }}" alt="H900 material properties in ANSYS" style="width:90%;">
  <br>
  <em>Figure 22 – Material properties used in the FEM model.</em>
</p>

The FEM model allows the detailed stress distribution to be investigated beyond the assumptions of the analytical beam model.

---

## 2.4 – FEM Normal Stress Distribution

<p align="center">
  <img src="{{ '/assets/images/ANSYS_H900_NormalStress.png' | relative_url }}" alt="Normal stress contour of the final H900 wrench" style="width:100%;">
  <br>
  <em>Figure 23 – Normal stress distribution of the improved design.</em>
</p>

The maximum normal stress obtained from ANSYS was:

<p align="center">
  <strong>σ<sub>max,FEM</sub> = 72.664 ksi</strong>
</p>

This is approximately 70.53% higher than the nominal analytical bending stress of 42.611 ksi.

The difference is consistent with the baseline analysis and demonstrates the importance of considering local stress concentrations near geometric transitions and constrained regions.

### Equivalent stress

<p align="center">
  <img src="{{ '/assets/images/ANSYS_H900_VonMises.png' | relative_url }}" alt="Von Mises stress contour" style="width:100%;">
  <br>
  <em>Figure 24 – Equivalent von Mises stress distribution.</em>
</p>

The maximum von Mises stress was 86.733 ksi.

Since H900 is a metallic material with appreciable ductility, the von Mises stress was used to assess yielding under the multiaxial stress state obtained from FEM.

---

## 2.5 – FEM Results and Design Validation

### Displacement

<p align="center">
  <img src="{{ '/assets/images/ANSYS_H900_Deflection.png' | relative_url }}" alt="Total deformation of the final wrench" style="width:100%;">
  <br>
  <em>Figure 25 – Displacement distribution of the final wrench under the rated torque.</em>
</p>

The reported FEM displacement is 1.1614 in, exceeding the minimum deflection requirement of 1 in.

The corresponding torque sensitivity is:

<p align="center">
  <strong>S<sub>FEM</sub> = 1.1614 / 600</strong>
  <br>
  <strong>S<sub>FEM</sub> = 0.0019357 in/(in-lbf)</strong>
</p>

### Static safety factor

<p align="center">
  <img src="{{ '/assets/images/ANSYS_H900_SafetyFactor.png' | relative_url }}" alt="Static safety factor distribution" style="width:100%;">
  <br>
  <em>Figure 26 – Static safety factor obtained from ANSYS.</em>
</p>

ANSYS reported a minimum static safety factor of 2.130, satisfying the specified minimum value of 2 for the material properties assigned in the simulation.

However, using the conservative lower-bound yield strength obtained from Granta gives:

<p align="center">
  <strong>X<sub>0,FEM</sub> = 170 / 86.733 = 1.960</strong>
</p>

This is slightly below the required safety factor. The difference illustrates the influence of material property variability on the validation of a mechanical design.

### Analytical versus FEM comparison

| Parameter | Analytical | FEM | Difference |
|---|---:|---:|---:|
| Applied torque | 600 in-lbf | 600 in-lbf | 0% |
| Maximum normal stress | 42.611 ksi | 72.664 ksi | +70.53% |
| Displacement | 1.1400 in | 1.1614 in | +1.88% |
| Sensitivity | 0.0018999 | 0.0019357 | +1.88% |
| Static safety factor, conservative | 3.990 | 1.960 | −50.87% |

<p align="center">
  <img src="{{ '/assets/images/MATLAB16.webp' | relative_url }}" alt="Analytical versus FEM deflection" style="width:90%;">
  <br>
  <em>Figure 27 – Comparison of analytical and FEM displacement for both designs.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/MATLAB17.webp' | relative_url }}" alt="Analytical versus FEM normal stress" style="width:90%;">
  <br>
  <em>Figure 28 – Comparison of analytical and FEM maximum normal stress.</em>
</p>

The analytical and FEM displacement results differ by only 1.88%, indicating that the analytical model accurately predicts the global bending behavior of the improved wrench.

The larger difference in stress results highlights the limitations of the uniform beam approximation when evaluating local failure.

### Final requirement assessment

| Requirement | Minimum | Result | Status |
|---|---:|---:|---|
| Analytical deflection | 1 in | 1.1400 in | PASS |
| FEM displacement | 1 in | 1.1614 in | PASS |
| Analytical static safety factor | 2 | 3.990 | PASS |
| ANSYS static safety factor | 2 | 2.130 | PASS |
| FEM static safety factor using Granta lower bound | 2 | 1.960 | FAIL |
| Analytical fracture safety factor | 2 | 4.638 | PASS |
| Analytical fatigue safety factor | 1.5 | 1.807 | PASS |

<p align="center">
  <img src="{{ '/assets/images/MATLAB12.webp' | relative_url }}" alt="Final FEM and material requirement assessment" style="width:95%;">
  <br>
  <em>Figure 29 – Final FEM and material requirement assessment.</em>
</p>

Although the design satisfies all analytical requirements and the ANSYS-reported static safety factor requirement, the conservative FEM static safety factor remains approximately 2% below the target.

A yield strength of at least 173.47 ksi would be required to satisfy the static safety factor of 2 at the calculated maximum von Mises stress.

This value is within the Granta material range of 170–188 ksi. However, the minimum guaranteed yield strength would need to be confirmed before manufacturing.

Alternatively, the geometry near the drive could be refined to reduce local stress concentrations while maintaining sufficient handle flexibility.

Fracture and fatigue safety factors were evaluated analytically. A more detailed local fracture and fatigue analysis would be required before the design could be considered fully validated.

---

## 2.6 – Economic and Environmental Considerations

### Weight and material cost

The analytical weight was calculated using the rectangular beam volume and material density.

The CAD weight includes the additional volume associated with the detailed geometry.

| Parameter | Original design | Improved analytical design | Improved CAD design |
|---|---:|---:|---:|
| Weight | 1.044 lb | 1.411 lb | 1.517 lb |
| Material cost | $6.26 | $4.74 | $5.10 |

The analytical weight increased by 35.11%, while the analytical material cost decreased by 24.34%.

Using the CAD weight provides a more representative material cost estimate for the final geometry:

<p align="center">
  <strong>C<sub>CAD</sub> = 1.517 × 3.36 = $5.10</strong>
</p>

The estimated CAD material cost remains approximately 19% lower than the original analytical material cost.

<div style="display:flex; flex-wrap:wrap; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/MATLAB15.webp' | relative_url }}" alt="Analytical weight comparison" style="width:100%;">
    <em>Figure 30 – Analytical weight comparison.</em>
  </div>
  <div style="flex:1; min-width:280px; text-align:center;">
    <img src="{{ '/assets/images/MATLAB15_Cost.webp' | relative_url }}" alt="Analytical material cost comparison" style="width:100%;">
    <em>Figure 31 – Analytical material cost comparison.</em>
  </div>
</div>

These estimates represent raw material costs only and do not include machining, heat treatment, labor or assembly.

### Machinability

Granta reports a machining speed of 40 surface feet per minute for H900.

The material can be machined, although its high hardness may increase machining time and tool wear. The manufacturing process and heat-treatment sequence should therefore be considered when estimating the actual production cost.

### Corrosion resistance

H900 has excellent resistance to fresh water and humidity, making it suitable for typical workshop conditions.

However, the database indicates limitations in pitting and crevice corrosion resistance, as well as slight susceptibility to stress corrosion cracking. Its performance in aggressive chloride environments would therefore require additional consideration.

### Recyclability

The Granta database identifies H900 as recyclable. This allows the metallic material to be recovered at the end of the product's life.

The database does not identify it as functionally recyclable, meaning that recycling does not necessarily preserve the original material grade and properties.

---

# III – Overall Design Comparison

The final design was compared with the original M42 wrench to evaluate the effect of modifying both the material and geometry.

<p align="center">
  <img src="{{ '/assets/images/MATLAB11.webp' | relative_url }}" alt="Complete baseline versus improved design comparison" style="width:100%;">
  <br>
  <em>Figure 32 – Complete comparison of the original and improved designs.</em>
</p>

| Parameter | Original M42 | Improved H900 | Change |
|---|---:|---:|---:|
| Length | 16 in | 20 in | +25.0% |
| Bending dimension | 0.450 in | 0.3402 in | −24.4% |
| Cross-sectional dimension | 0.500 in | 0.7300 in | +46.0% |
| Applied force | 37.5 lbf | 30.0 lbf | −20.0% |
| Nominal bending stress | 35.556 ksi | 42.611 ksi | +19.84% |
| Analytical deflection | 0.4214 in | 1.1400 in | +170.52% |
| Analytical sensitivity | 0.0007023 | 0.0018999 | +170.52% |
| Static safety factor | 10.406 | 3.990 | −61.66% |
| Fracture safety factor | 1.138 | 4.638 | +307.61% |
| Fatigue safety factor | 4.219 | 1.807 | −57.17% |
| Analytical weight | 1.044 lb | 1.411 lb | +35.11% |
| Analytical material cost | $6.26 | $4.74 | −24.34% |

<p align="center">
  <img src="{{ '/assets/images/MATLAB13.webp' | relative_url }}" alt="Baseline versus improved deflection" style="width:90%;">
  <br>
  <em>Figure 33 – Improvement in analytical deflection.</em>
</p>

<p align="center">
  <img src="{{ '/assets/images/MATLAB14.webp' | relative_url }}" alt="Baseline versus improved safety factors" style="width:90%;">
  <br>
  <em>Figure 34 – Comparison of analytical safety factors.</em>
</p>

The improved design increases analytical torque sensitivity by approximately 170.5% and significantly improves fracture resistance.

The reduction in static and fatigue safety factors is a consequence of designing a more flexible wrench and utilizing more of the material's available strength.

The improved design is heavier, but its estimated material cost remains lower than that of the original wrench.

The main remaining limitation is the conservative FEM static safety factor near the drive. Further local geometric optimization and material verification would be necessary to fully satisfy this requirement.

---

# IV – Reflection

## Question 1 – What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

In addition to material cost, I would consider machining time, heat-treatment costs, manufacturing waste and the possibility of producing the wrench at a larger scale.

From a safety perspective, I would investigate accidental overloading, repeated use, corrosion and the accuracy of the torque indication. I would also consider the ergonomics of the handle, its surface finish and the overall appearance of the product.

The environmental impact of material production and manufacturing should also be considered, rather than only the recyclability of the final product.

## Question 2 – What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

I would need a better understanding of manufacturing processes, machining tolerances, heat treatment and the mechanical properties of the material after manufacturing.

I would also need to study the design and calibration of the torque indication mechanism, relevant industry standards and the experimental methods used to verify fatigue life and torque accuracy.

A more detailed FEM analysis, including mesh convergence and local stress concentrations, would also be necessary before manufacturing.

## Question 3 – Beyond Google searching and AI queries, how would you acquire the requisite knowledge and skills, and where might you find the needed information?

I would consult engineering handbooks, material supplier datasheets, technical publications and relevant manufacturing standards.

I would also discuss the design with experienced mechanical engineers, machinists and material specialists to understand practical limitations that are not necessarily represented in an analytical model.

Finally, I would manufacture and experimentally test prototypes to compare the actual mechanical behavior with the analytical and numerical predictions.

## Question 4 – Why is lifelong learning essential for engineers, and how do you envision yourself approaching continuous learning throughout your career?

This project demonstrated that solving an engineering problem requires more than applying equations. It also requires understanding materials, manufacturing methods, numerical tools and the limitations of each modeling approach.

Engineering technologies and design methods continuously evolve. I therefore believe that engineers must remain curious and willing to develop new skills throughout their careers.

I envision continuing to learn through practical projects, technical literature, collaboration with experienced engineers and experimentation. I particularly value the opportunity to connect theoretical knowledge with the design and testing of physical systems.

---

# V – Conclusion

This project combined analytical mechanics, material selection, numerical optimization, CAD modeling and finite element analysis to develop an improved torque wrench.

The final 15-5PH H900 design achieves an analytical deflection of 1.1400 in and a FEM displacement of 1.1614 in. Its analytical sensitivity is approximately 2.7 times that of the original design, while its estimated material cost is reduced.

All analytical mechanical requirements are satisfied. The FEM results also demonstrate good agreement with the analytical displacement predictions, although local stress concentrations reduce the conservative static safety factor to 1.960.

The project highlights the importance of combining analytical calculations with detailed numerical simulations and understanding the limitations of both approaches when making engineering design decisions.

---

## References

1. Cornell University, MAE 3270, Fall 2026. Last Homework – Torque Wrench Design Project.
2. MAE 3270 lecture notes and homework assignments on beam bending, fracture mechanics and fatigue.
3. Ansys Granta EduPack 2026 R1, Level 3 MaterialUniverse database.
4. Ansys Granta EduPack, Stainless steel, martensitic, 15-5PH, H900 material datasheet.
5. MATLAB – Analytical calculations and parametric design optimization.
6. Autodesk Fusion – CAD modeling of the improved torque wrench.
7. ANSYS Mechanical – Static structural finite element analysis.

