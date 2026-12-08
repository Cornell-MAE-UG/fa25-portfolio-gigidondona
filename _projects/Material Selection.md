---
layout: project
title: Material Selection and Wrench Optimization
description: Analytical mechanics, material selection, MATLAB optimization and finite element analysis of a torque wrench.
image: /assets/images/21.webp
---

<style>
.wrench-report {
  font-size: 15px;
  line-height: 1.65;
}
.wrench-report h2 {
  font-size: 21px !important;
  margin: 30px 0 12px;
  font-weight: 600;
}
.wrench-report h3 {
  font-size: 17px !important;
  margin: 22px 0 10px;
  font-weight: 600;
}
.wrench-report figure {
  margin: 18px auto;
  text-align: center;
  min-width: 0;
}
.wrench-report img {
  display: block;
  width: 100%;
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
  padding: 10px;
  border: 1px solid #aaa;
  border-radius: 5px;
}
.wrench-report summary {
  cursor: pointer;
  font-weight: 600;
}
@media(max-width: 650px) {
  .wrench-report .pair {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="wrench-report" markdown="1">

**MAE 3270 · Mechanics of Materials · Cornell University · Fall 2026**

MATLAB · Granta EduPack · CAD · Finite Element Analysis

## Project overview

The objective of this project was to improve the design of a non-ratcheting, 3/8-inch drive torque wrench rated for 600 in-lbf.

Unlike a conventional wrench, the deformation of the handle is used to indicate the applied torque. Therefore, the objective is not to maximize stiffness, but to obtain sufficient elastic deformation while preventing failure due to yielding, fracture and fatigue.

The original M42 steel design was compared with a redesigned 15-5PH H900 stainless steel wrench through analytical calculations, material screening, numerical optimization and finite element analysis.

<figure>
  <img src="{{ site.baseurl }}/assets/images/21.webp">
  <figcaption>Finite element analysis of the final H900 torque wrench.</figcaption>
</figure>

**Design requirements**

| Design requirement | Target |
|---|---:|
| Rated torque | 600 in-lbf |
| Minimum load-point deflection | 1 in |
| Minimum static safety factor | 2 |
| Minimum fracture safety factor | 2 |
| Minimum fatigue safety factor | 1.5 |
| Fatigue life | 100,000 cycles |
| Stress ratio | R = −1 |
| Assumed crack depth | 0.04 in |

Additional objectives included minimizing material cost and weight while selecting a recyclable, corrosion-resistant and machinable material.

---

## 5.1 — Baseline design

### 5.1.1 — Analytical and FEM results

**Analytical model**

The wrench handle was modeled as a rectangular cantilever beam subjected to a transverse force at a distance L from the drive.

The analytical model assumes linear elastic behavior, a uniform cross-section, small deformation and an ideal fixed support. Local stress concentrations are neglected.

The main geometric parameters are:

- L: distance between the drive and the applied force.
- h: cross-sectional dimension in the bending direction.
- b: cross-sectional dimension perpendicular to the bending direction.

**Governing equations**

The applied force is obtained from the rated torque:

<p align="center">
<strong>F = T / L</strong>
</p>

The second moment of area is:

<p align="center">
<strong>I = bh³ / 12</strong>
</p>

The maximum nominal bending stress is obtained from the flexure formula:

<p align="center">
<strong>σ = Mc / I = 6T / (bh²)</strong>
</p>

The load-point deflection is:

<p align="center">
<strong>δ = FL³ / (3EI) = 4TL² / (Ebh³)</strong>
</p>

The sensitivity of the wrench is defined as the deflection per unit applied torque:

<p align="center">
<strong>S = δ / T</strong>
</p>

Three failure mechanisms were considered.

| Failure mechanism | Governing equation |
|---|---|
| Static yielding | X₀ = σᵧ / σ |
| Stress intensity factor | Kᵢ = Yσ√(πa) |
| Fracture safety factor | Xₖ = Kᵢ꜀ / Kᵢ |
| Fatigue safety factor | Xₛ = σf / σa |

The fracture geometry correction factor Y depends on the ratio a/h. The assumed crack depth is 0.04 in.

Under fully reversed loading, the mean stress is zero and the nominal stress amplitude is equal to the maximum bending stress.

Finally, the analytical weight and material cost are calculated using:

<p align="center">
<strong>W = ρLbh</strong>
</p>

<p align="center">
<strong>C = W × material price per lb</strong>
</p>

These equations were implemented in MATLAB to evaluate the original design and investigate alternative materials and geometries.

**Baseline geometry and material properties**

The original wrench was made of M42 steel.

| Parameter | Value |
|---|---:|
| Length L | 16 in |
| Bending dimension h | 0.45 in |
| Cross-sectional dimension b | 0.50 in |
| Young's modulus | 32 × 10⁶ psi |
| Poisson's ratio | 0.29 |
| Strength used for static analysis | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength used | 150 ksi |
| Density | 0.29 lb/in³ |
| Material price | $6.00/lb |

<details>
<summary>Baseline geometry measurements</summary>

<figure>
  <img src="{{ site.baseurl }}/assets/images/22.webp">
  <figcaption>Baseline length measurement.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/23.webp">
    <figcaption>Baseline cross-section: 12.7 mm.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/24.webp">
    <figcaption>Baseline cross-section: 11.43 mm.</figcaption>
  </figure>
</div>

</details>

**Hand calculations**

For an applied torque of 600 in-lbf:

<p align="center">
<strong>F = 600 / 16 = 37.5 lbf</strong>
</p>

The maximum normal bending stress is:

<p align="center">
σ = 6(600) / [0.50(0.45)²]
</p>

<p align="center">
<strong>σ = 35.556 ksi</strong>
</p>

The load-point deflection is:

<p align="center">
δ = 4(600)(16)² / [(32 × 10⁶)(0.50)(0.45)³]
</p>

<p align="center">
<strong>δ = 0.4214 in</strong>
</p>

<figure style="max-width:85%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB1.webp">
  <figcaption>Analytical evaluation of the original M42 steel wrench.</figcaption>
</figure>

| Parameter | Analytical result | Requirement |
|---|---:|---|
| Deflection | 0.4214 in | 1 in — Fail |
| Static safety factor | 10.406 | 2 — Pass |
| Fracture safety factor | 1.138 | 2 — Fail |
| Fatigue safety factor | 4.219 | 1.5 — Pass |
| Weight | 1.044 lb | Minimize |
| Material cost | $6.26 | Minimize |

The original design does not satisfy the deflection or fracture requirements. Its high static safety factor indicates that the material strength is not fully utilized.

**Baseline finite element analysis**

The original CAD model was analyzed under a rated torque of 600 in-lbf. The drive was constrained and a transverse force of 37.5 lbf was applied at the load location.

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/28.webp">
    <figcaption>Maximum tensile principal stress: 477 MPa.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/26.webp">
    <figcaption>Maximum displacement: 11 mm.</figcaption>
  </figure>
</div>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/25.webp">
    <figcaption>Equivalent von Mises stress: 640 MPa.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/27.webp">
    <figcaption>Simulation summary and static safety factor.</figcaption>
  </figure>
</div>

**Comparison of analytical and FEM results**

| Parameter | Analytical | FEM | Difference |
|---|---:|---:|---:|
| Maximum normal stress | 35.556 ksi | 69.183 ksi | +94.58% |
| Displacement | 0.4214 in | 0.43307 in | +2.77% |
| Static safety factor | 10.406 | 3.980 | −61.75% |

The maximum von Mises stress obtained from FEM was 92.824 ksi.

The FEM static safety factor was evaluated using the von Mises stress rather than only the nominal bending stress.

### 5.1.2 — Discussion

**1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?**

The maximum tensile principal stress obtained from FEM is 69.183 ksi, compared with 35.556 ksi from the analytical model. This represents an increase of approximately 94.6%.

The analytical model assumes a uniform rectangular cantilever beam and does not account for the detailed geometry of the drive or the three-dimensional stress distribution near the support.

The FEM model captures local stress concentrations caused by geometric transitions and the constrained region. These effects can significantly increase the maximum stress without substantially changing the overall bending behavior of the wrench.

A mesh convergence study would help determine whether the maximum stress is a physical stress concentration or is influenced by the numerical representation of the fixed support.

**2. How do the FEM and hand-calculated displacements compare? If they differ, why?**

The analytical displacement is 0.4214 in, while the reported FEM displacement is 0.43307 in, representing a difference of only 2.77%.

The close agreement indicates that the cantilever beam approximation provides a good estimate of the global deformation of the wrench.

The remaining difference can be attributed to the detailed geometry, shear deformation and differences between the idealized analytical support and the FEM boundary conditions.

Unlike the maximum stress, the overall displacement is less sensitive to localized stress concentrations.

---

## 5.2 — Improved design

### 5.2.1 — Results

**1. CAD model and dimensions**

The improved design was developed by modifying both the geometry and material of the original wrench.

Increasing the length and reducing the bending dimension increases the sensitivity of the wrench. The other cross-sectional dimension was increased to help maintain sufficient strength.

The final design uses 15-5PH H900 precipitation-hardened stainless steel.

| Dimension | Baseline | Improved design |
|---|---:|---:|
| Length L | 16 in | 20 in |
| Bending dimension h | 0.450 in | 0.3402 in |
| Cross-sectional dimension b | 0.500 in | 0.7300 in |
| Applied force | 37.5 lbf | 30.0 lbf |
| Rated torque | 600 in-lbf | 600 in-lbf |

<figure>
  <img src="{{ site.baseurl }}/assets/images/10.webp">
  <figcaption>Final CAD model — length of 508 mm.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/11.webp">
    <figcaption>Cross-sectional width: 18.542 mm.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/12.webp">
    <figcaption>Bending dimension: 8.641 mm.</figcaption>
  </figure>
</div>

<details>
<summary>Additional CAD dimensions</summary>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/13.webp">
    <figcaption>Drive geometry measurement.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/14.webp">
    <figcaption>Additional drive dimension.</figcaption>
  </figure>
</div>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/15.webp">
    <figcaption>Additional geometric measurement.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/16.webp">
    <figcaption>Detailed geometry measurement.</figcaption>
  </figure>
</div>

</details>

The final CAD geometry provides a more detailed representation of the wrench than the uniform rectangular beam used for the analytical calculations.

---

**2. Material selection and mechanical properties**

Granta EduPack was used to identify materials providing a suitable combination of flexibility, strength, fracture resistance, fatigue resistance and cost.

Three material screening indices were considered.

| Material index | Objective |
|---|---|
| σᵧ / ρ | High strength relative to weight |
| Kᵢ꜀ / E | High fracture resistance relative to stiffness |
| σᵧ / E | High elastic strain capacity |

These indices were used to guide material screening. The final selection was subsequently evaluated using the complete analytical design equations.

<figure style="max-width:90%">
  <img src="{{ site.baseurl }}/assets/images/material22.png">
  <figcaption>Granta material screening chart — strength and density.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/material23.png">
    <figcaption>Fracture toughness material screening.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/material24.png">
    <figcaption>Yield strength material screening.</figcaption>
  </figure>
</div>

Additional property limits were introduced to eliminate materials with insufficient mechanical performance.

Six materials were retained for the MATLAB comparison, including the original M42 steel.

**Comparison of candidate materials**

Each material was initially evaluated using the original geometry to isolate the influence of material selection.

<figure>
  <img src="{{ site.baseurl }}/assets/images/MATLAB2.webp">
  <figcaption>Numerical comparison of the candidate materials.</figcaption>
</figure>

<figure style="max-width:90%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB3.webp">
  <figcaption>Static, fracture and fatigue safety factors of candidate materials.</figcaption>
</figure>

The precipitation-hardened stainless steels provide substantially higher fracture safety factors than the original M42 steel.

Although M42 has the highest static safety factor, its low fracture toughness makes it unsuitable for the specified fracture requirement.

<figure style="max-width:85%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB4.webp">
  <figcaption>Deflection of each candidate using the original geometry.</figcaption>
</figure>

None of the candidate materials reaches the required deflection of 1 in with the original geometry. Therefore, changing the material alone is insufficient.

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB5.webp">
    <figcaption>Candidate material weights.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB6.webp">
    <figcaption>Candidate material costs.</figcaption>
  </figure>
</div>

The candidate materials have similar densities, resulting in relatively small differences in weight for the same geometry. Material cost, however, varies significantly.

**MATLAB geometry optimization**

A parametric MATLAB study was developed to evaluate combinations of material, length, bending dimension and cross-sectional width.

The following geometric ranges were investigated.

| Parameter | Minimum | Maximum | Increment |
|---|---:|---:|---:|
| Length L | 16 in | 20 in | 0.5 in |
| Bending dimension h | 0.25 in | 0.60 in | 0.01 in |
| Width b | 0.40 in | 0.80 in | 0.01 in |

For each combination, MATLAB calculated:

- Maximum nominal bending stress.
- Load-point deflection and torque sensitivity.
- Static, fracture and fatigue safety factors.
- Weight and material cost.

A design was considered analytically feasible only if it satisfied all four mechanical requirements.

The MATLAB analysis was organized into three main components:

| MATLAB component | Function |
|---|---|
| materialDatabase.mlx | Stores material properties obtained from Granta. |
| wrenchAnalysis.mlx | Calculates mechanical performance, weight and cost for a given design. |
| main.mlx | Evaluates the baseline, performs the parametric study and compares the final results. |

<figure style="max-width:85%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB7.webp">
  <figcaption>Number of analytically feasible designs.</figcaption>
</figure>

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

<figure style="max-width:90%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB8.webp">
  <figcaption>Distribution of feasible designs by material.</figcaption>
</figure>

<figure>
  <img src="{{ site.baseurl }}/assets/images/MATLAB9.webp">
  <figcaption>Material cost versus deflection. The black star represents the final H900 CAD geometry evaluated analytically.</figcaption>
</figure>

AISI 301 provides the largest number of feasible designs and lower material costs. However, the final design was developed using 15-5PH H900 because of its higher yield strength, favorable fracture toughness and corrosion resistance.

The selected design represents a compromise between sensitivity, mechanical performance and cost rather than the absolute minimum-cost solution.

The feasibility counts are based on the material properties entered in MATLAB. H900 fatigue strength was specifically evaluated at the required 100,000 cycles; the fatigue data for the other candidates should be checked at the same cycle count for a fully consistent comparison.

**Final material: 15-5PH H900**

15-5PH H900 is a martensitic precipitation-hardened stainless steel. Its combination of high yield strength and fracture toughness makes it a suitable candidate for a component subjected to repeated mechanical loading.

The following properties were obtained from Granta EduPack.

| Property | Granta range | Value used in MATLAB |
|---|---:|---:|
| Young's modulus | 28.6–30 × 10⁶ psi | 29.3 × 10⁶ psi |
| Yield strength | 170–188 ksi | 170 ksi |
| Ultimate tensile strength | 190–210 ksi | — |
| Poisson's ratio | 0.270–0.281 | 0.2755 |
| Fracture toughness | 72.5–88.6 ksi√in | 72.5 ksi√in |
| Fatigue strength at 10⁵ cycles | 77–108 ksi | 77 ksi |
| Density | 0.282–0.284 lb/in³ | 0.284 lb/in³ |
| Material price | $2.99–3.36/lb | $3.36/lb |
| Rockwell C hardness | 42–47 HRC | — |
| Machining speed | 40 sfm | 40 sfm |

The lower bounds of yield strength, fracture toughness and fatigue strength were used to obtain conservative analytical safety factors. The upper bounds of density and material price were used for the economic estimates.

The fatigue strength was obtained from the Granta fatigue strength model at 100,000 cycles and a stress ratio of −1, corresponding to the fully reversed loading specified in the assignment.

**Final analytical results**

Using the selected geometry and H900 material properties, the applied force becomes:

<p align="center">
<strong>F = 600 / 20 = 30 lbf</strong>
</p>

The resulting maximum nominal bending stress and deflection are:

<p align="center">
<strong>σ = 42.611 ksi</strong>
</p>

<p align="center">
<strong>δ = 1.1400 in</strong>
</p>

The fatigue safety factor is:

<p align="center">
<strong>Xₛ = 77 / 42.611 = 1.807</strong>
</p>

<figure style="max-width:75%">
  <img src="{{ site.baseurl }}/assets/images/MATLAB10.webp">
  <figcaption>Analytical evaluation of the final H900 design.</figcaption>
</figure>

| Requirement | Minimum | Analytical result | Status |
|---|---:|---:|---|
| Deflection | 1 in | 1.1400 in | Pass |
| Static safety factor | 2 | 3.990 | Pass |
| Fracture safety factor | 2 | 4.638 | Pass |
| Fatigue safety factor | 1.5 | 1.807 | Pass |

The final geometry satisfies all four mechanical requirements within the assumptions of the analytical model.

---

**3. FEM loading and boundary conditions**

The final CAD model was analyzed using finite element analysis.

The drive was constrained using a fixed support. A transverse force of 30 lbf, approximately 133.45 N, was applied at a distance of 20 in from the drive.

This loading corresponds to the rated torque of 600 in-lbf.

<p align="center">
<strong>T = FL = 30 × 20 = 600 in-lbf</strong>
</p>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/7.webp">
    <figcaption>Final simulation boundary conditions.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/8.webp">
    <figcaption>Final simulation loading conditions.</figcaption>
  </figure>
</div>

**Material definition**

The H900 material properties were defined in the simulation environment to represent the mechanical behavior of the selected stainless steel.

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/2.webp">
    <figcaption>Simulation material definition.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/4.webp">
    <figcaption>Additional simulation material properties.</figcaption>
  </figure>
</div>

<figure style="max-width:65%">
  <img src="{{ site.baseurl }}/assets/images/3.webp">
  <figcaption>Elastic modulus in the simulation material model.</figcaption>
</figure>

---

**4. FEM maximum normal stress contour**

<figure>
  <img src="{{ site.baseurl }}/assets/images/19.webp">
  <figcaption>Maximum tensile principal stress distribution of the improved design.</figcaption>
</figure>

The maximum tensile principal stress obtained from FEM was:

<p align="center">
<strong>σmax = 501 MPa = 72.664 ksi</strong>
</p>

This is approximately 70.53% higher than the nominal analytical bending stress of 42.611 ksi.

The difference is consistent with the baseline analysis and demonstrates the importance of considering local stress concentrations near geometric transitions and constrained regions.

**Equivalent von Mises stress**

<figure>
  <img src="{{ site.baseurl }}/assets/images/20.webp">
  <figcaption>Equivalent von Mises stress distribution.</figcaption>
</figure>

The maximum von Mises stress was:

<p align="center">
<strong>σVM = 598 MPa = 86.733 ksi</strong>
</p>

The von Mises stress was used to assess yielding under the multiaxial stress state obtained from FEM.

---

**5. FEM results and design validation**

**Displacement**

<figure>
  <img src="{{ site.baseurl }}/assets/images/21.webp">
  <figcaption>Displacement distribution of the final wrench under the rated torque.</figcaption>
</figure>

The reported maximum FEM displacement is 29.5 mm, corresponding to 1.1614 in and exceeding the minimum deflection requirement of 1 in.

The maximum appears near the loaded end. A load-point displacement probe would confirm the exact displacement at the point of force application.

The corresponding estimated torque sensitivity is:

<p align="center">
S = 1.1614 / 600
</p>

<p align="center">
<strong>S = 0.0019357 in/(in-lbf)</strong>
</p>

**Static safety factor**

<figure>
  <img src="{{ site.baseurl }}/assets/images/9.webp">
  <figcaption>Static safety factor obtained from the simulation.</figcaption>
</figure>

The simulation reported a minimum static safety factor of 2.130, satisfying the specified minimum value of 2 for the material properties assigned in the simulation.

However, using the conservative lower-bound yield strength obtained from Granta gives:

<p align="center">
<strong>X₀ = 170 / 86.733 = 1.960</strong>
</p>

This is slightly below the required safety factor. The difference illustrates the influence of material property variability on the validation of a mechanical design.

**Analytical versus FEM comparison**

| Parameter | Analytical | FEM | Difference |
|---|---:|---:|---:|
| Applied torque | 600 in-lbf | 600 in-lbf | 0% |
| Maximum normal stress | 42.611 ksi | 72.664 ksi | +70.53% |
| Displacement | 1.1400 in | 1.1614 in | +1.88% |
| Sensitivity | 0.0018999 | 0.0019357 | +1.88% |
| Static safety factor, conservative | 3.990 | 1.960 | −50.87% |

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB17.webp">
    <figcaption>Analytical versus FEM displacement.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB18.webp">
    <figcaption>Analytical versus FEM maximum normal stress.</figcaption>
  </figure>
</div>

The analytical and FEM displacement results differ by only 1.88%, indicating that the analytical model provides a good prediction of the global bending behavior of the improved wrench.

The larger difference in stress results highlights the limitations of the uniform beam approximation when evaluating local failure.

**Final requirement assessment**

| Requirement | Minimum | Result | Status |
|---|---:|---:|---|
| Analytical deflection | 1 in | 1.1400 in | Pass |
| FEM maximum displacement | 1 in | 1.1614 in | Pass |
| Analytical static safety factor | 2 | 3.990 | Pass |
| Simulation static safety factor | 2 | 2.130 | Pass |
| FEM static SF using Granta lower bound | 2 | 1.960 | Fail |
| Analytical fracture safety factor | 2 | 4.638 | Pass |
| Analytical fatigue safety factor | 1.5 | 1.807 | Pass |

<figure>
  <img src="{{ site.baseurl }}/assets/images/MATLAB12.webp">
  <figcaption>Final FEM and material requirement assessment.</figcaption>
</figure>

Although the design satisfies all analytical requirements and the simulation-reported static safety factor requirement, the conservative FEM static safety factor remains approximately 2% below the target.

A yield strength of at least 173.47 ksi would be required to satisfy the static safety factor of 2 at the calculated maximum von Mises stress.

This value is within the Granta material range of 170–188 ksi. However, the minimum guaranteed yield strength would need to be confirmed before manufacturing.

Alternatively, the geometry near the drive could be refined to reduce local stress concentrations while maintaining sufficient handle flexibility.

Fracture and fatigue safety factors were evaluated analytically. A more detailed local fracture and fatigue analysis would be required before the design could be considered fully validated.

<details>
<summary>Additional finite element simulation results</summary>

<figure>
  <img src="{{ site.baseurl }}/assets/images/1.webp">
  <figcaption>Equivalent stress and simulation summary.</figcaption>
</figure>

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/5.webp">
    <figcaption>Additional equivalent stress distribution.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/6.webp">
    <figcaption>Displacement and simulation summary.</figcaption>
  </figure>
</div>

<figure>
  <img src="{{ site.baseurl }}/assets/images/18.webp">
  <figcaption>Additional principal stress simulation view.</figcaption>
</figure>

</details>

---

**6. Weight, cost and environmental considerations**

**Weight and material cost**

The analytical weight was calculated using the rectangular beam volume and material density.

The CAD weight includes the additional volume associated with the detailed geometry.

| Parameter | Baseline analytical | Final analytical | Final CAD |
|---|---:|---:|---:|
| Weight | 1.044 lb | 1.411 lb | 1.517 lb |
| Material cost | $6.26 | $4.74 | $5.10 |

The CAD mass is 688.31 g, corresponding to approximately 1.517 lb.

<figure style="max-width:75%">
  <img src="{{ site.baseurl }}/assets/images/17.webp">
  <figcaption>Final CAD mass and volume.</figcaption>
</figure>

The estimated material cost of the final CAD geometry is:

<p align="center">
<strong>C = 1.517 × 3.36 = $5.10</strong>
</p>

The analytical weight increased by 35.11%, while the analytical material cost decreased by 24.34%.

Using the CAD weight provides a more representative material cost estimate for the final geometry. The estimated CAD material cost remains approximately 19% lower than the original analytical material cost.

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB15.webp">
    <figcaption>Analytical weight comparison.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB16.webp">
    <figcaption>Analytical material cost comparison.</figcaption>
  </figure>
</div>

These estimates represent raw material costs only and do not include machining, heat treatment, labor or assembly.

**Machinability**

Granta reports a machining speed of 40 surface feet per minute for H900.

The material can be machined, although its high hardness may increase machining time and tool wear. The manufacturing process and heat-treatment sequence should therefore be considered when estimating the actual production cost.

**Corrosion resistance**

H900 has excellent resistance to fresh water, making it suitable for typical workshop conditions.

However, the database indicates limitations in pitting resistance, as well as slight susceptibility to stress corrosion cracking. Its performance in aggressive chloride environments would therefore require additional consideration.

**Recyclability**

The Granta database identifies H900 as recyclable. This allows the metallic material to be recovered at the end of the product's life.

However, recycling does not necessarily preserve the original alloy grade and mechanical properties.

---

**Overall design comparison**

The final design was compared with the original M42 wrench to evaluate the effect of modifying both the material and geometry.

<figure>
  <img src="{{ site.baseurl }}/assets/images/MATLAB11.webp">
  <figcaption>Complete comparison of the original and improved designs.</figcaption>
</figure>

| Parameter | Original M42 | Improved H900 | Change |
|---|---:|---:|---:|
| Length | 16 in | 20 in | +25.0% |
| Bending dimension | 0.450 in | 0.3402 in | −24.4% |
| Width | 0.500 in | 0.7300 in | +46.0% |
| Applied force | 37.5 lbf | 30.0 lbf | −20.0% |
| Nominal bending stress | 35.556 ksi | 42.611 ksi | +19.84% |
| Analytical deflection | 0.4214 in | 1.1400 in | +170.52% |
| Analytical sensitivity | 0.0007023 | 0.0018999 | +170.52% |
| Static safety factor | 10.406 | 3.990 | −61.66% |
| Fracture safety factor | 1.138 | 4.638 | +307.61% |
| Fatigue safety factor | 4.219 | 1.807 | −57.17% |
| Analytical weight | 1.044 lb | 1.411 lb | +35.11% |
| Analytical material cost | $6.26 | $4.74 | −24.34% |

<div class="pair">
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB13.webp">
    <figcaption>Improvement in analytical deflection.</figcaption>
  </figure>
  <figure>
    <img src="{{ site.baseurl }}/assets/images/MATLAB14.webp">
    <figcaption>Comparison of analytical safety factors.</figcaption>
  </figure>
</div>

The improved design increases analytical torque sensitivity by approximately 170.5% and significantly improves nominal fracture resistance.

The reduction in static and fatigue safety factors is a consequence of designing a more flexible wrench and utilizing more of the material's available strength.

The improved design is heavier, but its estimated material cost remains lower than that of the original wrench.

The main remaining limitation is the conservative FEM static safety factor near the drive. Further local geometric optimization and material verification would be necessary to fully satisfy this requirement.

---

### 5.2.2 — Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

In addition to material cost, I would consider machining time, heat-treatment costs, manufacturing waste and the possibility of producing the wrench at a larger scale.

From a safety perspective, I would investigate accidental overloading, repeated use, corrosion and the accuracy of the torque indication. I would also consider the ergonomics of the handle, its surface finish and the overall appearance of the product.

The environmental impact of material production and manufacturing should also be considered, rather than only the recyclability of the final product.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

I would need a better understanding of manufacturing processes, machining tolerances, heat treatment and the mechanical properties of the material after manufacturing.

I would also need to study the design and calibration of the torque indication mechanism, relevant industry standards and the experimental methods used to verify fatigue life and torque accuracy.

A more detailed FEM analysis, including mesh convergence and local stress concentrations, would also be necessary before manufacturing.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

I would consult engineering handbooks, material supplier datasheets, technical publications and relevant manufacturing standards.

I would also discuss the design with experienced mechanical engineers, machinists and material specialists to understand practical limitations that are not necessarily represented in an analytical model.

Finally, I would manufacture and experimentally test prototypes to compare the actual mechanical behavior with the analytical and numerical predictions.

**4. Why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

This project demonstrated that solving an engineering problem requires more than applying equations. It also requires understanding materials, manufacturing methods, numerical tools and the limitations of each modeling approach.

Engineering technologies and design methods continuously evolve. I therefore believe that engineers must remain curious and willing to develop new skills throughout their careers.

I envision continuing to learn through practical projects, technical literature, collaboration with experienced engineers and experimentation. I particularly value the opportunity to connect theoretical knowledge with the design and testing of physical systems.

---

## Conclusion

This project combined analytical mechanics, material selection, numerical optimization, CAD modeling and finite element analysis to develop an improved torque wrench.

The final 15-5PH H900 design achieves an analytical deflection of 1.1400 in and a reported FEM displacement of 1.1614 in. Its analytical sensitivity is approximately 2.7 times that of the original design, while its estimated material cost is reduced.

All analytical mechanical requirements are satisfied. The FEM results also demonstrate good agreement with the analytical displacement predictions, although local stress concentrations reduce the conservative static safety factor to 1.960.

The project highlights the importance of combining analytical calculations with detailed numerical simulations and understanding the limitations of both approaches when making engineering design decisions.

### References

- Cornell University, MAE 3270, Fall 2026. Last Homework — Torque Wrench Design Project.
- MAE 3270 lecture notes and homework assignments on beam bending, fracture mechanics and fatigue.
- Ansys Granta EduPack, MaterialUniverse database.
- Ansys Granta EduPack, Stainless steel, martensitic, 15-5PH H900 material record and fatigue strength model.
- MATLAB analytical calculations and parametric design optimization.
- CAD modeling and static structural finite element analysis performed for this project.

</div>
