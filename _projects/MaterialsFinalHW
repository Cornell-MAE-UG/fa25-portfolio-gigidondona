
---
layout: project
title: Torque Wrench Design and Optimization
description: Material selection, mechanical analysis, numerical optimization and finite element validation of a torque wrench.
image: /assets/images/material18.png
---

# Torque Wrench Design and Optimization

**MAE 3270 – Mechanics of Materials | Cornell University | Fall 2026**

**Tools:** MATLAB, Ansys Granta EduPack, ANSYS, Finite Element Analysis

---

## I – Project Overview

The objective of this project was to improve the design of a beam-type torque wrench by considering both its geometry and material selection. Unlike a conventional wrench, the deformation of the beam is used to indicate the applied torque. Therefore, the objective is not simply to maximize stiffness, but to obtain sufficient elastic deformation while preventing mechanical failure.

The original design was made of M42 steel. Although this material has a high yield strength, its relatively low fracture toughness and high stiffness make it less suitable for this application.

The project was divided into four main steps:

- Analytical evaluation of the original design.
- Material selection using Ansys Granta EduPack.
- Numerical optimization of the material and geometry using MATLAB.
- Validation of the proposed design using finite element analysis.

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:20px; margin:25px 0; text-align:center;">
  <div style="flex:1; min-width:140px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>+183%</h2>
    <p>Torque sensitivity</p>
  </div>
  <div style="flex:1; min-width:140px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>-64%</h2>
    <p>Material cost</p>
  </div>
  <div style="flex:1; min-width:140px; padding:15px; border:1px solid #cccccc; border-radius:8px;">
    <h2>4.19</h2>
    <p>Fracture safety factor</p>
  </div>
</div>

<p align="center">
  <img src="{{ '/assets/images/material18.png' | relative_url }}" alt="Finite element simulation of the final torque wrench" style="width:100%;">
  <br>
  <em>Finite element simulation of the proposed torque wrench design.</em>
</p>

---

## II – Design Requirements

The wrench must withstand a maximum applied torque of 600 in-lbf while providing sufficient elastic deformation to allow the user to measure the applied torque.

The design must satisfy the following requirements:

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

The material must also provide acceptable corrosion resistance and machinability. Weight and material cost were considered when comparing the different feasible designs.

The fatigue analysis considers fully reversed loading between -600 and +600 in-lbf.

---

## III – Analytical Model

### 3.1 – Mechanical idealization

The torque wrench was modeled as a cantilever beam with a rectangular cross-section. One end is fixed, while a transverse force is applied at the opposite end.

The main geometrical parameters are:

- L: length of the wrench.
- h: cross-sectional dimension in the bending direction.
- b: cross-sectional width.
- E: Young's modulus of the material.

The applied force depends on the length of the wrench:

<p align="center">
  <strong>P = T / L</strong>
</p>

where T is the applied torque.

### 3.2 – Bending stress

The second moment of area of the rectangular cross-section is:

<p align="center">
  <strong>I = bh<sup>3</sup> / 12</strong>
</p>

The maximum bending stress occurs at the fixed end of the beam:

<p align="center">
  <strong>σ<sub>max</sub> = Mc / I</strong>
</p>

Since the maximum bending moment is equal to the applied torque:

<p align="center">
  <strong>σ<sub>max</sub> = 6T / (bh<sup>2</sup>)</strong>
</p>

For a constant applied torque, increasing the length of the wrench does not directly change the maximum bending stress. However, increasing either cross-sectional dimension reduces the stress.

### 3.3 – Deflection and sensitivity

Using Euler-Bernoulli beam theory, the maximum deflection at the free end is:

<p align="center">
  <strong>δ = PL<sup>3</sup> / (3EI)</strong>
</p>

Substituting the applied force and the second moment of area gives:

<p align="center">
  <strong>δ = 4TL<sup>2</sup> / (Ebh<sup>3</sup>)</strong>
</p>

The sensitivity of the wrench is defined as the displacement produced per unit of applied torque:

<p align="center">
  <strong>S = δ / T = 4L<sup>2</sup> / (Ebh<sup>3</sup>)</strong>
</p>

This equation shows that increasing the length or decreasing the bending height significantly increases the sensitivity of the wrench.

However, decreasing the cross-section also increases the bending stress. The main challenge is therefore to obtain sufficient deformation without compromising the mechanical safety of the design.

### 3.4 – Static failure

The static safety factor is calculated by comparing the yield strength of the material to the maximum bending stress:

<p align="center">
  <strong>X<sub>0</sub> = σ<sub>y</sub> / σ<sub>max</sub></strong>
</p>

A minimum static safety factor of 2 is required to prevent permanent deformation during normal operation.

### 3.5 – Fracture mechanics

The presence of a crack can significantly reduce the maximum load that a material can withstand.

The stress intensity factor is calculated using:

<p align="center">
  <strong>K<sub>I</sub> = Fσ<sub>max</sub>√(πa)</strong>
</p>

where:

- F is the crack geometry correction factor.
- a is the assumed crack depth.
- K<sub>I</sub> is the applied stress intensity factor.

The fracture safety factor is then:

<p align="center">
  <strong>X<sub>K</sub> = K<sub>IC</sub> / K<sub>I</sub></strong>
</p>

A material with a higher fracture toughness is therefore preferable when considering the possible presence of defects or cracks.

### 3.6 – Fatigue failure

Since the wrench is subjected to repeated loading, fatigue failure must also be considered.

For fully reversed loading, the fatigue safety factor is calculated using the fatigue strength at the specified number of cycles:

<p align="center">
  <strong>X<sub>S</sub> = σ<sub>f</sub> / σ<sub>a</sub></strong>
</p>

where σ<sub>a</sub> is the alternating stress amplitude and σ<sub>f</sub> is the fatigue strength used for the analysis.

### 3.7 – Weight and material cost

The weight of the beam is estimated using its volume and material density:

<p align="center">
  <strong>W = ρLbh</strong>
</p>

The material cost is calculated by multiplying the weight by the material price per unit weight:

<p align="center">
  <strong>C = W × C<sub>material</sub></strong>
</p>

These equations were implemented in MATLAB to evaluate the mechanical, economic and material performance of each design.

---

## IV – Evaluation of the Original Design

The original wrench was made of M42 steel with the following dimensions:

| Parameter | Original design |
|---|---:|
| Length | 16 in |
| Bending height | 0.45 in |
| Cross-sectional width | 0.50 in |
| Applied torque | 600 in-lbf |

Using the analytical equations previously developed, the mechanical performance of the original design was evaluated in MATLAB.

<p align="center">
  <img src="{{ '/assets/images/material1.png' | relative_url }}" alt="MATLAB baseline design results" style="width:95%;">
  <br>
  <em>Figure 1 – Analytical evaluation of the original M42 steel wrench.</em>
</p>

| Parameter | Result | Requirement | Status |
|---|---:|---:|---|
| Deflection | 0.4214 in | 1 in | FAIL |
| Static safety factor | 10.41 | 2 | PASS |
| Fracture safety factor | 1.14 | 2 | FAIL |
| Fatigue safety factor | 4.22 | 1.5 | PASS |

Although the original design has a very high static safety factor, it does not satisfy the minimum deflection or fracture safety requirements.

The high static safety factor also suggests that the yield strength of the material is not being fully utilized. A different material and geometry could therefore provide a better balance between flexibility, fracture resistance and mechanical strength.

The original material cost was estimated to be $6.26, with a weight of 1.044 lb.

---

## V – Material Selection

### 5.1 – Material selection using Ansys Granta EduPack

Ansys Granta EduPack was used to identify alternative materials that could improve the performance of the wrench.

The main material properties considered were:

- Young's modulus.
- Yield strength.
- Fracture toughness.
- Fatigue strength.
- Density.
- Material price.
- Corrosion resistance.
- Machinability.
- Recyclability.

A relatively low Young's modulus is desirable to increase the deformation of the wrench, while high fracture toughness is necessary to reduce the risk of crack propagation.

The ratio of fracture toughness to Young's modulus was considered as a material screening index:

<p align="center">
  <strong>M = K<sub>IC</sub> / E</strong>
</p>

Materials with a high value of this index provide a favorable combination of flexibility and fracture resistance.

Additional property limits were introduced in Granta to eliminate materials with insufficient yield strength, fracture toughness or fatigue strength.

The screening process allowed the number of candidate materials to be reduced before performing a more detailed numerical analysis.

### 5.2 – Comparison of candidate materials

Four alternative materials were selected for comparison with the original M42 steel:

- 24CrMo13-6 steel.
- AISI 301 stainless steel, 3/4 hard.
- 15-5PH H1025 stainless steel.
- 15-5PH H1075 stainless steel.

The material properties were introduced into a MATLAB database. Each material was first evaluated using the original geometry to isolate the influence of material selection.

<p align="center">
  <img src="{{ '/assets/images/material2.png' | relative_url }}" alt="Safety factors for candidate materials" style="width:100%;">
  <br>
  <em>Figure 2 – Comparison of static, fracture and fatigue safety factors for the candidate materials.</em>
</p>

The results show that the stainless steel alternatives provide significantly higher fracture safety factors than the original M42 steel.

However, their static and fatigue safety factors are lower. This illustrates the importance of considering multiple failure mechanisms rather than selecting a material based only on its yield strength.

<p align="center">
  <img src="{{ '/assets/images/material3.png' | relative_url }}" alt="Deflection comparison for candidate materials" style="width:80%;">
  <br>
  <em>Figure 3 – Deflection of each candidate material using the original geometry.</em>
</p>

None of the candidate materials satisfies the minimum deflection requirement when using the original geometry. Therefore, changing the material alone is not sufficient, and the geometry must also be modified.

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material4.png' | relative_url }}" alt="Weight comparison" style="width:100%;">
    <em>Figure 4 – Weight comparison.</em>
  </div>
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material5.png' | relative_url }}" alt="Material cost comparison" style="width:100%;">
    <em>Figure 5 – Material cost comparison.</em>
  </div>
</div>

While the weight remains relatively similar for all materials, the material cost varies significantly.

AISI 301 stainless steel provides an interesting compromise between fracture resistance, flexibility and material cost. The precipitation-hardened stainless steels provide higher fracture safety factors but are more expensive.

---

## VI – Geometry and Material Optimization

### 6.1 – Development of the MATLAB model

A numerical model was developed in MATLAB to evaluate different combinations of materials and geometrical dimensions.

The model was organized into separate files to make it easier to modify the material properties, design requirements and geometrical parameters.

The optimization process consisted of:

1. Defining a range of possible geometrical dimensions.
2. Evaluating the mechanical performance of each combination.
3. Eliminating designs that did not satisfy the minimum requirements.
4. Comparing the remaining designs based on deflection, safety factors, weight and material cost.
5. Selecting a design that provides a sufficient margin above the minimum requirements.

This approach allows a large number of possible designs to be evaluated without manually repeating the analytical calculations.

### 6.2 – Feasible designs

A total of 1,882 feasible designs were identified during the numerical optimization.

Only three of the five materials produced feasible designs within the investigated geometrical ranges.

<p align="center">
  <img src="{{ '/assets/images/material6.png' | relative_url }}" alt="MATLAB optimization results" style="width:100%;">
  <br>
  <em>Figure 6 – Feasible designs and proposed optimized configuration.</em>
</p>

The results show that AISI 301 stainless steel can provide greater deflection at a lower material cost than the two precipitation-hardened stainless steels.

<p align="center">
  <img src="{{ '/assets/images/material7.png' | relative_url }}" alt="Cost versus deflection for feasible designs" style="width:90%;">
  <br>
  <em>Figure 7 – Material cost versus deflection for the feasible designs.</em>
</p>

Although some configurations provide a higher deflection, they operate closer to the minimum fatigue safety factor.

The final design was therefore selected to provide a more balanced mechanical performance rather than simply maximizing the deflection.

An additional margin above the minimum deflection requirement was retained to account for possible differences between the analytical model and the finite element simulation.

### 6.3 – Final proposed design

The selected material is AISI 301 stainless steel, 3/4 hard.

| Parameter | Final design |
|---|---:|
| Length | 20 in |
| Bending height | 0.3402 in |
| Cross-sectional width | 0.7300 in |
| Applied force | 30 lbf |
| Applied torque | 600 in-lbf |

<p align="center">
  <img src="{{ '/assets/images/material8.png' | relative_url }}" alt="Final design MATLAB results" style="width:65%;">
  <br>
  <em>Figure 8 – Mechanical, economic and environmental evaluation of the final design.</em>
</p>

Increasing the length and reducing the bending height allowed the sensitivity of the wrench to be significantly increased.

At the same time, increasing the cross-sectional width helped maintain sufficient mechanical strength.

The higher fracture toughness of AISI 301 stainless steel also compensates for the increase in bending stress associated with the new geometry.

---

## VII – Comparison of the Original and Improved Designs

The final design was compared with the original M42 steel wrench to evaluate the improvements obtained through material selection and geometry optimization.

| Parameter | Original design | Improved design |
|---|---:|---:|
| Material | M42 steel | AISI 301 stainless steel |
| Length (in) | 16 | 20 |
| Bending height (in) | 0.45 | 0.3402 |
| Cross-sectional width (in) | 0.50 | 0.73 |
| Applied force (lbf) | 37.5 | 30 |
| Maximum stress (ksi) | 35.56 | 42.62 |
| Deflection (in) | 0.4214 | 1.1933 |
| Sensitivity (in/in-lbf) | 0.000702 | 0.001989 |
| Static safety factor | 10.41 | 2.91 |
| Fracture safety factor | 1.14 | 4.19 |
| Fatigue safety factor | 4.22 | 1.82 |
| Weight (lb) | 1.044 | 1.420 |
| Material cost ($) | 6.26 | 2.24 |

### 7.1 – Mechanical performance

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material11.png' | relative_url }}" alt="Baseline versus improved deflection" style="width:100%;">
    <em>Figure 9 – Improvement in deflection.</em>
  </div>
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material12.png' | relative_url }}" alt="Baseline versus improved safety factors" style="width:100%;">
    <em>Figure 10 – Comparison of safety factors.</em>
  </div>
</div>

The deflection and sensitivity of the wrench increased by approximately 183%, allowing the improved design to satisfy the minimum deflection requirement.

The fracture safety factor increased from 1.14 to 4.19, corresponding to an improvement of approximately 268%.

Although the static and fatigue safety factors decreased, both remain above their minimum requirements. The improved design therefore makes better use of the mechanical properties of the material.

### 7.2 – Economic and environmental considerations

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material13.png' | relative_url }}" alt="Baseline versus improved weight" style="width:100%;">
    <em>Figure 11 – Weight comparison.</em>
  </div>
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material14.png' | relative_url }}" alt="Baseline versus improved material cost" style="width:100%;">
    <em>Figure 12 – Material cost comparison.</em>
  </div>
</div>

The weight of the wrench increased by approximately 36%. This is mainly due to the increase in length and cross-sectional width.

However, despite the increase in weight, the material cost decreased by approximately 64% due to the lower price of AISI 301 stainless steel.

The selected material is also recyclable and provides excellent fresh water corrosion resistance.

The material cost calculated here only considers the raw material and does not include machining, manufacturing or assembly costs.

---


## VIII – Finite Element Analysis

### 8.1 – Geometry and boundary conditions

A three-dimensional model of the improved wrench was created in ANSYS to evaluate the validity of the analytical results.

The dimensions of the model were converted from inches to millimeters.

| Dimension | Inches | Millimeters |
|---|---:|---:|
| Length | 20 | 508 |
| Bending height | 0.3402 | 8.64 |
| Cross-sectional width | 0.73 | 18.542 |

<p align="center">
  <img src="{{ '/assets/images/material16.png' | relative_url }}" alt="Length of the finite element model" style="width:100%;">
  <br>
  <em>Length of the proposed wrench in ANSYS.</em>
</p>

<div style="display:flex; flex-wrap:wrap; justify-content:center; gap:15px; margin:20px 0;">
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material17.png' | relative_url }}" alt="Cross-sectional width" style="width:100%;">
    <em>Cross-sectional width of 18.542 mm.</em>
  </div>
  <div style="flex:1; min-width:250px; text-align:center;">
    <img src="{{ '/assets/images/material19.png' | relative_url }}" alt="Bending height" style="width:100%;">
    <em>Bending height of 8.64 mm.</em>
  </div>
</div>

One end of the beam was fixed to reproduce the cantilever boundary conditions used in the analytical model.

<p align="center">
  <img src="{{ '/assets/images/material20.png' | relative_url }}" alt="Fixed support boundary condition" style="width:100%;">
  <br>
  <em>Fixed support applied at one end of the wrench.</em>
</p>

A remote distributed force of 133 N was applied at the opposite end, corresponding approximately to the analytical force of 30 lbf.

The resulting applied torque was 597.99 in-lbf, which is approximately 0.33% lower than the required torque of 600 in-lbf.

<p align="center">
  <img src="{{ '/assets/images/material18.png' | relative_url }}" alt="Applied force and displacement distribution" style="width:100%;">
  <br>
  <em>Remote distributed force applied at the free end of the wrench.</em>
</p>

### 8.2 – Material properties

The selected material for the improved design is AISI 301 stainless steel, 3/4 hard.

The existing AISI 301 stainless steel, 1/2 hard material entry in ANSYS was edited for the simulation. The assigned yield strength corresponds to the value used in the analytical calculations.

<p align="center">
  <img src="{{ '/assets/images/material21.png' | relative_url }}" alt="Edited stainless steel material properties in ANSYS" style="width:100%;">
  <br>
  <em>Material properties assigned to the finite element model.</em>
</p>

| Material property | ANSYS value |
|---|---:|
| Density | 7,920 kg/m³ |
| Poisson's ratio | 0.276 |
| Shear modulus | 77 GPa |
| Bulk modulus | 146 GPa |
| Tensile yield strength | 855 MPa |
| Ultimate tensile strength | 1,020 MPa |

The material entry is still labeled 1/2 hard in ANSYS. Although the assigned yield strength agrees with the analytical model, differences in the elastic properties may affect the predicted displacement.

### 8.3 – Simulation results

The finite element simulation shows the expected deformation of a cantilever beam, with the maximum displacement occurring at the free end.

The main results obtained from the simulation were:

| Parameter | FEM result |
|---|---:|
| Applied force | 133 N |
| Maximum displacement | 26.7 mm |
| Maximum displacement | 1.0512 in |
| Maximum Von Mises stress | 302 MPa |
| Maximum Von Mises stress | 43.80 ksi |
| Static safety factor | 2.83 |

The simulation confirms that the proposed design satisfies both the minimum deflection and static safety requirements.

### 8.4 – Analytical versus numerical results

The results obtained in ANSYS were compared with the analytical results calculated in MATLAB.

| Parameter | Analytical | FEM | Difference |
|---|---:|---:|---:|
| Applied torque (in-lbf) | 600 | 597.99 | -0.33% |
| Maximum deflection (in) | 1.1933 | 1.0512 | -11.9% |
| Sensitivity (in/in-lbf) | 0.001989 | 0.001758 | -11.6% |
| Static safety factor | 2.91 | 2.83 | -2.7% |

<p align="center">
  <img src="{{ '/assets/images/material15.png' | relative_url }}" alt="Analytical versus FEM displacement" style="width:80%;">
  <br>
  <em>Comparison of analytical and finite element deflection.</em>
</p>

The displacement obtained from the finite element simulation is approximately 11.9% lower than the analytical prediction.

This difference may be associated with the material properties assigned in ANSYS, the simplifications introduced in the analytical beam model, the numerical discretization and the representation of the applied load.

The small difference in applied torque is not sufficient to explain the entire displacement difference.

The analytical maximum normal stress was 42.62 ksi, while the maximum Von Mises stress obtained from ANSYS was 43.80 ksi. Although these values are relatively close, they represent different stress quantities.

Most importantly, both methods predict a displacement greater than 1 in and a static safety factor greater than 2.

The additional deflection margin introduced during the MATLAB optimization was therefore useful, as it allowed the final design to satisfy the minimum deflection requirement even with the lower displacement predicted by ANSYS.

The fracture and fatigue safety factors remain based on the analytical calculations and were not independently validated through finite element analysis.

---


## IX – Final Design Validation

The final analytical results were compared with the initial design requirements.

| Requirement | Minimum | Final result | Status |
|---|---:|---:|---|
| Deflection (in) | 1 | 1.1933 | PASS |
| Static safety factor | 2 | 2.91 | PASS |
| Fracture safety factor | 2 | 4.19 | PASS |
| Fatigue safety factor | 1.5 | 1.82 | PASS |

<p align="center">
  <img src="{{ '/assets/images/material10.png' | relative_url }}" alt="Final mechanical and material requirements" style="width:85%;">
  <br>
  <em>Figure 18 – Final mechanical and material requirement validation in MATLAB.</em>
</p>

The proposed design satisfies all the mechanical requirements evaluated in MATLAB.

The finite element analysis additionally confirms the static safety and deflection requirements. Fracture and fatigue safety factors remain based on the analytical calculations and material database properties.

The final material also provides recyclability and excellent fresh water corrosion resistance.

---

## X – Limitations and Further Improvements

The analytical model assumes a uniform rectangular cross-section, linear elastic material behavior and ideal cantilever boundary conditions.

The actual geometry of a torque wrench may include additional features such as a handle, a connection to the wrench head and local changes in cross-section. These features could introduce stress concentrations that are not considered in the current model.

The finite element simulation was performed on the simplified beam geometry. A more detailed analysis could include the complete wrench assembly, a mesh convergence study and an explicit representation of the assumed crack.

Additionally, the fatigue analysis relies on material database properties rather than experimental fatigue testing of the final component.

Although the final design is heavier than the original design, further geometry optimization could potentially reduce the weight without compromising the required deflection and safety factors.

Physical testing would also be necessary to confirm the accuracy of the torque measurement and the mechanical performance of the manufactured wrench.

---

## XI – Conclusion and Personal Reflection

This project allowed me to combine different concepts introduced throughout the Mechanics of Materials course, including beam bending, fracture mechanics, fatigue and material selection.

The original M42 steel wrench had a high static safety factor but did not provide sufficient deformation or fracture resistance.

By combining material selection in Ansys Granta EduPack with numerical optimization in MATLAB, I was able to identify a more suitable material and geometry.

The final design, made of AISI 301 stainless steel, 3/4 hard, increased the sensitivity of the wrench by approximately 183% while reducing its estimated material cost by approximately 64%.

The finite element simulation confirmed that the proposed design satisfies the minimum deflection and static safety requirements.

One of the main things I learned from this project is that selecting the strongest material does not necessarily lead to the best mechanical design. The performance of a component depends on the interaction between its material properties, geometry, loading conditions and intended function.

This project also allowed me to develop a more systematic approach to mechanical design, starting from analytical equations, exploring different configurations numerically and finally validating the proposed solution through simulation.

---

## XII – References

- MAE 3270 – Mechanics of Materials, Cornell University, Fall 2026. Final Design Project.
- MAE 3270 course lecture notes: beam bending, fracture mechanics and fatigue.
- Ansys Granta EduPack 2026 R1, Level 3 MaterialUniverse database.
- MATLAB, MathWorks.
- ANSYS finite element simulation software.

---

## Appendix – Additional Numerical Results

<p align="center">
  <img src="{{ '/assets/images/material9.png' | relative_url }}" alt="Complete comparison of baseline, improved and FEM results" style="width:100%;">
  <br>
  <em>Complete numerical comparison of the original design, improved design and finite element simulation.</em>
</p>

