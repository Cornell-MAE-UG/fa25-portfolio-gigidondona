---
layout: project
title: Material Selection and Wrench Optimization
description: Torque wrench optimization through material selection, analytical mechanics and finite element analysis.
image: /assets/images/21.png
---

<style>
.wrench-report {
  font-size: 15px;
  line-height: 1.65;
}
.wrench-report h2 {
  font-size: 21px !important;
  font-weight: 600;
  margin: 30px 0 14px;
}
.wrench-report h3 {
  font-size: 17px !important;
  font-weight: 600;
  margin: 22px 0 10px;
}
.wrench-report figure {
  margin: 18px auto;
  text-align: center;
  min-width: 0;
}
.wrench-report img {
  display: block;
  max-width: 100%;
  height: auto;
  margin: auto;
  border-radius: 4px;
}
.wrench-report figcaption {
  font-size: 12px;
  opacity: .8;
  margin-top: 7px;
}
.wrench-report .pair {
  display: grid;
  grid-template-columns: repeat(2,minmax(0,1fr));
  gap: 16px;
  align-items: start;
}
.wrench-report table {
  font-size: 13px;
  width: 100%;
}
.wrench-report details {
  margin: 16px 0;
  padding: 12px;
  border: 1px solid #aaa;
  border-radius: 5px;
}
.wrench-report summary {
  cursor: pointer;
  font-weight: 600;
}
@media(max-width:650px) {
  .wrench-report .pair {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="wrench-report" markdown="1">

**MAE 3270 — Mechanics of Materials | Fall 2026**

MATLAB · Granta EduPack · CAD · Finite Element Analysis

## Project overview

The objective of this project was to improve a non-ratcheting, 3/8-inch drive torque wrench rated for 600 in-lbf. Since the deformation of the handle indicates the applied torque, the design must provide sufficient flexibility while preventing yielding, fracture, and fatigue failure.

The original M42 steel wrench was evaluated analytically and numerically; then we developed an improved design using 15-5PH H900 stainless steel.

<figure>
  <img src="{{ site.baseurl }}/assets/images/21.png">
  <figcaption>Finite element analysis of the final design.</figcaption>
</figure>

**Design requirements**

| Requirement | Target |
|---|---:|
| Rated torque | 600 in-lbf |
| Minimum deflection | 1 in |
| Static safety factor | ≥ 2 |
| Fracture safety factor | ≥ 2 |
| Fatigue safety factor | ≥ 1.5 |
| Fatigue life | 100,000 cycles |
| Stress ratio | −1 |
| Assumed crack depth | 0.04 in |

Additional objectives also included minimizing weight and cost while selecting a recyclable, machinable, and corrosion-resistant material.

---

## 5.1 — Baseline design

### 5.1.1 — Analytical and FEM results

**Analytical model**

The wrench was modeled as a rectangular cantilever beam subjected to a transverse force. The model assumes linear elastic behavior, a uniform cross-section, and an ideal fixed support.

We then implemented the following equations in our MATLAB model.

| Parameter | Governing equation |
|---|---|
| Applied force | F = T/L |
| Second moment of area | I = bh³/12 |
| Maximum bending stress | σ = 6T/(bh²) |
| Load-point deflection | δ = 4TL²/(Ebh³) |
| Torque sensitivity | S = δ/T |
| Static safety factor | X₀ = σᵧ/σ |
| Stress intensity factor | Kᵢ = Yσ√(πa) |
| Fracture safety factor | Xₖ = Kᵢ꜀/Kᵢ |
| Fatigue safety factor | Xₛ = σf/σa |
| Weight | W = ρLbh |
| Material cost | C = W × material price |

The fracture geometry correction factor Y accounts for the ratio between crack depth and bending dimension. Under fully reversed loading, the nominal stress amplitude equals the maximum bending stress.

**Baseline parameters**

| Parameter | Value |
|---|---:|
| Material | M42 steel |
| Length L | 16 in |
| Bending dimension h | 0.45 in |
| Width b | 0.50 in |
| Young's modulus | 32 × 10⁶ psi |
| Yield strength used | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength used | 150 ksi |
| Density | 0.29 lb/in³ |
| Material price | $6.00/lb |

<details>
<summary>Baseline geometry measurements</summary>

<figure>
  <img src="{{ site.baseurl }}/assets/images/22.png">
  <figcaption>Baseline length.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/23.png">
    <figcaption>Cross-sectional width.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/24.png">
    <figcaption>Bending dimension.</figcaption>
  </figure>
</div>

</details>

**Hand calculations**

For a rated torque of 600 in-lbf:

<p align="center">
F = 600/16 = <strong>37.5 lbf</strong>
</p>

<p align="center">
σ = 6(600)/[0.50(0.45)²]
<br>
<strong>σ = 35.556 ksi</strong>
</p>

<p align="center">
δ = 4(600)(16)²/[(32 × 10⁶)(0.50)(0.45)³]
<br>
<strong>δ = 0.4214 in</strong>
</p>

<figure style="max-width:80%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB1.png">
  <figcaption>Baseline analytical results.</figcaption>
</figure>

| Requirement | Analytical result | Status |
|---|---:|---|
| Deflection | 0.4214 in | Fail |
| Static safety factor | 10.406 | Pass |
| Fracture safety factor | 1.138 | Fail |
| Fatigue safety factor | 4.219 | Pass |

The original design fails the deflection and fracture requirements despite its high static safety factor.

**Finite element analysis**

The original CAD model was constrained at the drive and subjected to a transverse force of 37.5 lbf. So it is the same torque as provided before.

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/28.png">
    <figcaption>Maximum tensile principal stress: 477 MPa.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/26.png">
    <figcaption>Maximum displacement: 11 mm.</figcaption>
  </figure>
</div>

<details>
<summary>Additional baseline FEM results</summary>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/25.png">
    <figcaption>Von Mises stress: 640 MPa.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/27.png">
    <figcaption>Simulation summary.</figcaption>
  </figure>
</div>

</details>

| Parameter | Analytical | FEM | Difference |
|---|---:|---:|---:|
| Maximum normal stress | 35.556 ksi | 69.183 ksi | +94.58% |
| Displacement | 0.4214 in | 0.4331 in | +2.77% |
| Static safety factor | 10.406 | 3.980 | −61.75% |

### 5.1.2 — Discussion

**1. How do the FEM and hand-calculated maximum normal stresses compare? Why do they differ?**

The FEM maximum tensile principal stress is approximately 94.6% higher than the analytical bending stress. The analytical model assumes a uniform rectangular beam and neglects local stress concentrations. FEM captures the detailed drive geometry and three-dimensional stresses near the constrained region. A mesh convergence study would help determine the influence of the fixed support on the maximum stress.

**2. How do the FEM and hand-calculated displacements compare? Why do they differ?**

The displacement results differ by only 2.77%, demonstrating that the cantilever approximation provides a good estimate of global bending behavior. The remaining difference can be attributed to geometric details, shear deformation and the representation of the support.

---

## 5.2 — Improved design

### 5.2.1 — Results

**1. CAD model and dimensions**

The improved design increases the handle length and reduces the bending dimension to increase sensitivity. The cross-sectional width was increased to maintain sufficient mechanical strength.

| Dimension | Baseline | Improved |
|---|---:|---:|
| Length L | 16 in | 20 in |
| Bending dimension h | 0.450 in | 0.3402 in |
| Width b | 0.500 in | 0.7300 in |
| Applied force | 37.5 lbf | 30 lbf |

<figure>
  <img src="{{ site.baseurl }}/assets/images/10.png">
  <figcaption>Final CAD geometry — length of 508 mm.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/11.png">
    <figcaption>Width: 18.542 mm.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/12.png">
    <figcaption>Bending dimension: 8.641 mm.</figcaption>
  </figure>
</div>

<details>
<summary>Additional CAD dimensions</summary>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/13.png">
    <figcaption>Drive geometry.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/14.png">
    <figcaption>Drive dimension.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/15.png">
    <figcaption>Additional geometric measurement.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/16.png">
    <figcaption>Detailed geometry.</figcaption>
  </figure>
</div>

</details>

**2. Material selection and mechanical properties**

Granta EduPack was used to screen materials according to their mechanical performance, density, and stiffness.

Three material indices guided my selection:

| Material index | Objective |
|---|---|
| σᵧ/ρ | High strength relative to weight |
| Kᵢ꜀/E | High fracture resistance relative to stiffness |
| σᵧ/E | High elastic strain capacity |

<figure style="max-width:90%">
  <img src="{{ site.baseurl }}/assets/images/material22.png">
  <figcaption>Yield strength versus density.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/material23.png">
    <figcaption>Fracture toughness screening.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/material24.png">
    <figcaption>Yield strength screening.</figcaption>
  </figure>
</div>

**Candidate material comparison**

Six materials were evaluated using the original geometry to isolate the influence of material selection.

<figure>
  <img src="{{ site.baseurl }}/assets/images/MATLAB2.png">
  <figcaption>Candidate material comparison.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB3.png">
    <figcaption>Candidate safety factors.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB4.png">
    <figcaption>Candidate deflections.</figcaption>
  </figure>
</div>

The stainless steel candidates provide significantly better fracture resistance than M42. However, none achieves the required deflection with the original geometry, demonstrating the need for geometric optimization.

<details>
<summary>Candidate weight and cost comparison</summary>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB5.png">
    <figcaption>Material weight comparison.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB6.png">
    <figcaption>Material cost comparison.</figcaption>
  </figure>
</div>

</details>

**MATLAB optimization**

A parametric study evaluated different materials and geometric combinations.

| Parameter | Range | Increment |
|---|---:|---:|
| Length L | 16–20 in | 0.5 in |
| Bending dimension h | 0.25–0.60 in | 0.01 in |
| Width b | 0.40–0.80 in | 0.01 in |

Each combination was evaluated using the analytical equations. Designs were retained only when they satisfied all four mechanical requirements.

The MATLAB program was divided into three components:

- **materialDatabase.mlx:** material properties.
- **wrenchAnalysis.mlx:** mechanical and economic calculations.
- **main.mlx:** parametric study, filtering and visualization.

<figure style="max-width:80%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB7.png">
  <figcaption>Number of feasible designs.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB8.png">
    <figcaption>Feasible designs by material.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB9.png">
    <figcaption>Cost versus deflection. The black star represents the selected design.</figcaption>
  </figure>
</div>

The optimization identified **1,804 analytically feasible designs**, including 526 H900 configurations.

Although AISI 301 provides more feasible and less expensive configurations, H900 was selected for its higher yield strength, favorable fracture toughness and corrosion resistance.

The selected design represents a compromise between mechanical performance, sensitivity and cost rather than an absolute minimum-cost solution. The fatigue properties of the other candidates would require verification at the same cycle count for a fully consistent comparison.

**Selected material — 15-5PH H900 stainless steel**

| Property | Granta range | Selected value |
|---|---:|---:|
| Young's modulus | 28.6–30 Mpsi | 29.3 Mpsi |
| Yield strength | 170–188 ksi | 170 ksi |
| Tensile strength | 190–210 ksi | — |
| Poisson's ratio | 0.270–0.281 | 0.2755 |
| Fracture toughness | 72.5–88.6 ksi√in | 72.5 ksi√in |
| Fatigue strength at 10⁵ cycles | 77–108 ksi | 77 ksi |
| Density | 0.282–0.284 lb/in³ | 0.284 lb/in³ |
| Material price | $2.99–3.36/lb | $3.36/lb |
| Hardness | 42–47 HRC | — |

Conservative lower bounds were used for the mechanical strength properties, while upper bounds were used for density and material cost.

The fatigue strength was obtained from the Granta fatigue model at 100,000 cycles and a stress ratio of −1.

**Final analytical results**

<figure style="max-width:70%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB10.png">
  <figcaption>Final H900 analytical results.</figcaption>
</figure>

| Requirement | Minimum | Result | Status |
|---|---:|---:|---|
| Deflection | 1 in | 1.1400 in | Pass |
| Static safety factor | 2 | 3.990 | Pass |
| Fracture safety factor | 2 | 4.638 | Pass |
| Fatigue safety factor | 1.5 | 1.807 | Pass |

The final geometry satisfies all four analytical mechanical requirements.

---

**3. FEM loading and boundary conditions**

The drive was constrained using a fixed support, and a transverse force of 30 lbf (133.45 N) was applied at a distance of 20 in, producing the required torque of 600 in-lbf.

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/7.png">
    <figcaption>Boundary conditions.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/8.png">
    <figcaption>Applied loading.</figcaption>
  </figure>
</div>

<details>
<summary>Simulation material definition</summary>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/2.png">
    <figcaption>Material definition.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/4.png">
    <figcaption>Additional material properties.</figcaption>
  </figure>
</div>

<figure style="max-width:70%">
  <img src="{{ site.baseurl }}/assets/images/3.png">
  <figcaption>Elastic modulus.</figcaption>
</figure>

</details>

**4. FEM maximum normal stress**

<figure>
  <img src="{{ site.baseurl }}/assets/images/19.png">
  <figcaption>Maximum tensile principal stress: 501 MPa (72.664 ksi).</figcaption>
</figure>

The maximum tensile principal stress is 70.53% higher than the analytical nominal bending stress, primarily due to local stress concentrations and the detailed drive geometry.

**5. FEM results and validation**

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/20.png">
    <figcaption>Von Mises stress: 598 MPa.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/21.png">
    <figcaption>Maximum displacement: 29.5 mm.</figcaption>
  </figure>
</div>

<figure style="max-width:85%">
  <img src="{{ site.baseurl }}/assets/images/9.png">
  <figcaption>Simulation static safety factor: 2.13.</figcaption>
</figure>

| Parameter | Analytical | FEM |
|---|---:|---:|
| Maximum normal stress | 42.611 ksi | 72.664 ksi |
| Maximum displacement | 1.1400 in | 1.1614 in |
| Sensitivity | 0.0018999 | 0.0019357 |
| Conservative static safety factor | 3.990 | 1.960 |

The displacement results differ by only 1.88%, confirming good agreement in global bending behavior. The reported maximum displacement occurs near the loaded end; a load-point probe would confirm its exact value.

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB17.png">
    <figcaption>Analytical versus FEM displacement.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB18.png">
    <figcaption>Analytical versus FEM stress.</figcaption>
  </figure>
</div>

**Design limitations**

Although the simulation reports a static safety factor of 2.13, using the conservative Granta yield strength gives:

<p align="center">
<strong>X₀ = 170/86.733 = 1.960</strong>
</p>

This is slightly below the required value of 2. A guaranteed yield strength of at least 173.47 ksi or a reduction in local stress concentration would be necessary to satisfy this requirement.

Fracture and fatigue requirements were verified analytically but would require further local analysis before manufacturing.

<details>
<summary>Additional FEM results and requirement assessment</summary>

<figure>
  <img src="{{ site.baseurl }}/assets/images/MATLAB12.png">
  <figcaption>FEM and material requirement assessment.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/1.png">
    <figcaption>Simulation summary.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/5.png">
    <figcaption>Additional stress distribution.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/6.png">
    <figcaption>Additional displacement results.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/18.png">
    <figcaption>Additional principal stress results.</figcaption>
  </figure>
</div>

</details>

**6. Weight, cost and environmental considerations**

The final CAD model has a mass of 688.31 g, corresponding to 1.517 lb.

<figure style="max-width:75%">
  <img src="{{ site.baseurl }}/assets/images/17.png">
  <figcaption>Final CAD mass and volume.</figcaption>
</figure>

| Parameter | Baseline analytical | Final analytical | Final CAD |
|---|---:|---:|---:|
| Weight | 1.044 lb | 1.411 lb | 1.517 lb |
| Material cost | $6.26 | $4.74 | $5.10 |

The estimated material cost of the final CAD geometry is:

<p align="center">
<strong>C = 1.517 × 3.36 = $5.10</strong>
</p>

The estimate excludes machining, heat treatment, labor and assembly.

| Property | Assessment |
|---|---|
| Machinability | Machining speed of 40 sfm. High hardness may increase tool wear. |
| Corrosion resistance | Excellent fresh-water resistance, with limitations in aggressive chloride environments. |
| Recyclability | Recyclable, although the original alloy properties may not be preserved. |

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB15.png">
    <figcaption>Analytical weight comparison.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB16.png">
    <figcaption>Analytical material cost comparison.</figcaption>
  </figure>
</div>

---

**Overall design comparison**

| Parameter | Baseline | Improved | Change |
|---|---:|---:|---:|
| Deflection | 0.4214 in | 1.1400 in | +170.52% |
| Static safety factor | 10.406 | 3.990 | −61.66% |
| Fracture safety factor | 1.138 | 4.638 | +307.61% |
| Fatigue safety factor | 4.219 | 1.807 | −57.17% |
| Analytical weight | 1.044 lb | 1.411 lb | +35.11% |
| Analytical material cost | $6.26 | $4.74 | −24.34% |

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB13.png">
    <figcaption>Improvement in deflection.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB14.png">
    <figcaption>Comparison of safety factors.</figcaption>
  </figure>
</div>

The improved design increases torque sensitivity by 170.5% and significantly improves nominal fracture resistance. Although the design is heavier, its estimated material cost is lower.

<details>
<summary>Complete numerical comparison</summary>

<figure>
  <img src="{{ site.baseurl }}/assets/images/MATLAB11.png">
  <figcaption>Complete baseline and improved design comparison.</figcaption>
</figure>

</details>

---

### 5.2.2 — Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider before manufacturing and selling the wrench?**

I would consider manufacturing costs, machining waste, energy consumption, and heat treatment. I would also investigate accidental overloading, torque accuracy, long-term durability, handle ergonomics, and surface finish.

**2. What additional information, knowledge and skills would you need?**

I would need a better understanding of machining tolerances, manufacturing processes, and heat treatment. I would also investigate torque calibration, industry standards and experimental fatigue testing. Further FEM analysis would be necessary to evaluate local stresses and mesh convergence.

**3. Beyond Google searching and AI queries, how would you acquire this knowledge?**

I would consult engineering handbooks, material supplier datasheets, technical publications, and industry standards. I would also collaborate with experienced engineers and machinists, and manufacture prototypes to compare experimental results with analytical predictions.

**4. Why is lifelong learning essential for engineers, and how would you approach it throughout your career?**

This project demonstrated that engineering requires more than applying equations. It also requires understanding materials, manufacturing and the limitations of numerical models. I would continue developing my skills through practical projects, technical literature, experimentation, and collaboration with experienced engineers.

---

## Conclusion

The combination of analytical mechanics, material screening, MATLAB optimization, and FEM led to an improved 15-5PH H900 torque wrench.

The final design achieves approximately 2.7 times the original analytical sensitivity while reducing estimated material cost. All analytical mechanical requirements are satisfied, although the conservative FEM static safety factor requires further investigation.

This project showed me the importance of combining analytical calculations with detailed numerical simulations when making engineering design decisions.

### References

- Cornell University, MAE 3270, Fall 2026. Torque Wrench Design Project.
- MAE 3270 lecture notes and Homework on bending, fracture mechanics, and fatigue.
- Ansys Granta EduPack, MaterialUniverse database.
- Granta 15-5PH H900 material record and fatigue strength model.
- MATLAB analytical calculations and parametric optimization.
- CAD modeling and finite element simulations performed for this project.

</div>
