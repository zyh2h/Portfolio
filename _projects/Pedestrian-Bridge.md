---
layout: project
title: Pedestrian Truss Bridge Design
description: ENGRD 2020 Fall 2026 Portfolio Project
technologies:
  - Structural Mechanics
  - Truss Analysis
  - Engineering Design
featured: true
image: /assets/images/Proposed-Truss.jpg
imagealt: Three-dimensional Warren truss pedestrian bridge
permalink: /projects/pedestrian-truss-bridge/
---

## Summary
This project proposes a lightweight bridge spanning a 12 m gorge in Ithaca, New York. The structure is made of two symmetrical trusses each 2.5 m high and with a 2.0 m deck in between. Square hollow strucutral steel members were selected to provide strenght while minimizing mass.

Under the 30 kN pedestrian load and truss self-weight, the design has a minimum factor of safety of 2.78, a maximum vertical deflection of 2.12 mm, and a total longitudinal truss mass of 305.02 kg.

## 1. Design Objectives

The objective is to design a lightweight pedestrian bridge that safely supports pedestrian loading while minimizing material usage. The structure must be symmetrical and constructed using straight members connected by idealized pin joints.

![Proposed truss]({{ "/assets/images/Proposed-Truss.jpg" | relative_url }}){: style="width: 100%"}

*Figure 1. Proposed truss bridge.*

### Design Requirements

| Parameter | Requirement |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Pedestrian load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |
| Configuration | Planar, pin-jointed truss |
| Member self-weight | Included |

## 2. Initial Design and Truss Geometry

Alternating triangles were selected for the truss because their arrangement provides structural rigidity without requiring separate vertical members.

![Three-dimensional view]({{ "/assets/images/3D-view.jpg" | relative_url }}){: style="width: 100%"}

*Figure 2. Three-dimensional bridge configuration.*

![Front view]({{ "/assets/images/Front-view.jpg" | relative_url }}){: style="width: 65%"}

*Figure 3. Front view of the pedestrian bridge.*

| Parameter | Selected Value |
|---|---:|
| Bridge span | 12.0 m |
| Truss height | 2.5 m |
| Bridge width | 2.0 m |
| Panel length | 3.0 m |
| Diagonal length | 2.9155 m |
| Diagonal angle | 59.04° |

### Diagonal Geometry

L_d = sqrt(1.5² + 2.5²)

**L_d = 2.9155 m**

θ = tan⁻¹(2.5 / 1.5)

**θ = 59.04°**

sin θ = 0.857493

cos θ = 0.514496

### Static Determinacy

m + r = 2j

15 + 3 = 2(9)

18 = 18

The triangulated structure is stable in its plane and statically determinate.

## 3. Dimensioned Engineering Drawing

There are five lower joints and four upper joints. The lower joints are separated by 3.0 mThe overall height is 2.5 m and the horizontal distance between the supports is 12.0 m.

![Dimensioned drawing]({{ "/assets/images/Dimensioned-Drawing.jpg" | relative_url }}){: style="width: 100%"}

*Figure 4. Dimensioned engineering drawing.*

| Member Group | Members | Length (m) |
|---|---|---:|
| Bottom chord | AB, BC, CD, DE | 3.000 |
| Top chord | FG, GH, HI | 3.000 |
| Diagonals | AF, BF, BG, CG, CH, DH, DI, EI | 2.9155 |

## 4. Free-Body Diagrams

### Pedestrian Loading

The 30 kN pedestrian load is distributed equally between the two longitudinal trusses.

P_truss = 30 / 2 = 15 kN

w = 15 / 12 = 1.25 kN/m

Interior joint loads:

**P_B = P_C = P_D = 1.25(3) = 3.75 kN**

End joint loads:

**P_A = P_E = 1.25(1.5) = 1.875 kN**

![Pedestrian loading free-body diagram]({{ "/assets/images/FBD-pedetrian.jpg" | relative_url }}){: style="width: 100%"}

*Figure 5. Free-body diagram under pedestrian loading.*

### Support Reactions

ΣM_A = 0

12E_y − 3(3.75) − 6(3.75) − 9(3.75) − 12(1.875) = 0

**E_y = 7.50 kN**

ΣF_y = 0

A_y + 7.50 − 15 = 0

**A_y = 7.50 kN**

ΣF_x = 0

**A_x = 0 kN**

### Loading Including Self Weight

The self weight of each member was distributed equally between its two end joints. The mass calculations are shown in Section 9.

| Joint | Pedestrian Load (kN) | Self-Weight (kN) | Total Load (kN) |
|---|---:|---:|---:|
| A, E | 1.875 | 0.0873 | 1.9623 |
| B, C, D | 3.750 | 0.1745 | 3.9245 |
| F, I | 0 | 0.1662 | 0.1662 |
| G, H | 0 | 0.2328 | 0.2328 |

Total load per truss:

P_total = 15 + 1.4961 = 16.4961 kN

Due to symmetry:

**A_y = E_y = 16.4961 / 2 = 8.2481 kN**

**A_x = 0 kN**

![Free-body diagram including self-weight]({{ "/assets/images/FBD-Weight.jpg" | relative_url }}){: style="width: 100%"}

*Figure 6. Final free-body diagram including truss self-weight.*

## 5. Member-Force Analysis

The method of joints was used to determine the axial forces. Positive forces represent tension, while negative forces represent compression.

### Joint A

ΣF_y = 0

8.2481 − 1.9623 + F_AF(0.857493) = 0

**F_AF = −7.330 kN (Compression)**

ΣF_x = 0

F_AB + (−7.330)(0.514496) = 0

**F_AB = 3.771 kN (Tension)**

### Joint F

ΣF_y = 0

−F_AF sin θ − F_BF sin θ − 0.1662 = 0

**F_BF = 7.137 kN (Tension)**

ΣF_x = 0

−F_AF cos θ + F_BF cos θ + F_FG = 0

**F_FG = −7.443 kN (Compression)**

The remaining forces were obtained through successive joint equilibrium and symmetry. The results include pedestrian loading and member self-weight.

| Member | Force (kN) | Type |
|---|---:|---|
| AB | +3.771 | Tension |
| BC | +8.760 | Tension |
| CD | +8.760 | Tension |
| DE | +3.771 | Tension |
| FG | −7.443 | Compression |
| GH | −9.938 | Compression |
| HI | −7.443 | Compression |
| AF | −7.330 | Compression |
| BF | +7.137 | Tension |
| BG | −2.560 | Compression |
| CG | +2.288 | Tension |
| CH | +2.288 | Tension |
| DH | −2.560 | Compression |
| DI | +7.137 | Tension |
| EI | −7.330 | Compression |

The largest tensile force occurs in members BC and CD, while the largest compressive force occurs in member GH.

## 6. Material and Cross-Section Selection

Structural steel was selected because of its high strength and elastic modulus. Square hollow sections were chosen because they provide a relatively large second moment of area while minimizing material usage.

### Assumed Material Properties

| Property | Value |
|---|---:|
| Young's modulus | 200 GPa |
| Yield strength | 250 MPa |
| Density | 7850 kg/m³ |
| Effective length factor, K | 1.0 |

### Cross-Sectional Properties

For a square hollow section:

A = b² − (b − 2t)²

I = [b⁴ − (b − 2t)⁴] / 12

Example calculation for the top chord:

A = 40² − 32² = 576 mm²

I = (40⁴ − 32⁴) / 12 = 125,952 mm⁴

| Member Group | Dimensions (mm) | A (mm²) | I (mm⁴) |
|---|---|---:|---:|
| Bottom chord | 30 × 30 × 3 | 324 | 39,852 |
| Top chord | 40 × 40 × 4 | 576 | 125,952 |
| Diagonals | 40 × 40 × 3 | 444 | 101,972 |

![Selected cross sections]({{ "/assets/images/Cross-Sections.jpg" | relative_url }}){: style="width: 100%"}

*Figure 7. Selected square hollow structural steel cross sections.*

## 7. Stress and Factor of Safety Analysis

The axial stress and factor of safety against yielding are calculated using:

σ = F / A

FS_yield = σ_y / |σ|

Compression members must also satisfy Euler buckling:

P_cr = π²EI / (KL)²

FS_buckling = P_cr / |F|

The smaller factor of safety governs compression members.

### Sample Calculation: Member BC

σ_BC = 8760.22 / 324

**σ_BC = 27.04 MPa**

FS_yield = 250 / 27.04

**FS_yield = 9.25**

### Sample Calculation: Member GH

σ_GH = −9937.58 / 576

**σ_GH = −17.25 MPa**

FS_yield = 250 / 17.25 = 14.49

P_cr = π²(200000)(125952) / (3000)²

P_cr = 27,624.36 N

FS_buckling = 27624.36 / 9937.58

**FS_buckling = 2.78**

### Sample Calculation: Member AF

σ_AF = −7330.42 / 444

**σ_AF = −16.51 MPa**

P_cr = π²(200000)(101972) / (2915.476)²

P_cr = 23,680.55 N

FS_buckling = 23680.55 / 7330.42

**FS_buckling = 3.23**

### Complete Stress and Factor of Safety Results

Symmetrical members have identical results.

| Members | Stress (MPa) | Failure Mode | Factor of Safety |
|---|---:|---|---:|
| AB, DE | +11.64 | Yielding | 21.48 |
| BC, CD | +27.04 | Yielding | 9.25 |
| FG, HI | −12.92 | Buckling | 3.71 |
| GH | −17.25 | Buckling | 2.78 |
| AF, EI | −16.51 | Buckling | 3.23 |
| BF, DI | +16.07 | Yielding | 15.55 |
| BG, DH | −5.77 | Buckling | 9.25 |
| CG, CH | +5.15 | Yielding | 48.51 |

The governing failure mode is Euler buckling of member GH.

**Minimum Factor of Safety = 2.78 > 2.0**

Therefore, the design satisfies the required factor of safety under the idealized loading and restraint assumptions.

## 8. Vertical Deflection Analysis

The unit-load method was used to calculate vertical deflection at the midpoint of the bridge, joint C.

δ_C = Σ(N_i n_i L_i / A_i E)

Where:

- N_i = actual member force
- n_i = member force coefficient due to unit loading
- L_i = member length
- A_i = cross-sectional area
- E = Young's modulus

A downward virtual load of 1 N is applied at joint C, resulting in virtual support reactions of 0.5 N each.

| Members | Actual Force (N) | Virtual Coefficient | Contribution per Member (mm) |
|---|---:|---:|---:|
| AB, DE | 3771.47 | 0.3000 | 0.05238 |
| BC, CD | 8760.22 | 0.9000 | 0.36501 |
| FG, HI | −7443.21 | −0.6000 | 0.11630 |
| GH | −9937.58 | −1.2000 | 0.31055 |
| AF, EI | −7330.42 | −0.5831 | 0.14033 |
| BF, DI | 7136.57 | 0.5831 | 0.13662 |
| BG, DH | −2559.82 | −0.5831 | 0.04901 |
| CG, CH | 2288.38 | 0.5831 | 0.04381 |

### Sample Calculation: Member GH

δ_GH = (−9937.58)(−1.20)(3000) / [(576)(200000)]

δ_GH = 0.31055 mm

Summing the contributions of all 15 members:

**δ_C = 2.11748 mm**

The maximum vertical joint displacement

**δ_max = 2.12 mm < 25 mm**

The deflection requirement is satisfied.

## 9. Structural Mass and Self-Weight

Member mass is calculated using:

m = ρAL

### Bottom Chord

m_bottom = 4(7850)(324 × 10⁻⁶)(3)

**m_bottom = 30.52 kg**

### Top Chord

m_top = 3(7850)(576 × 10⁻⁶)(3)

**m_top = 40.69 kg**

### Diagonal Members

m_diagonal = 8(7850)(444 × 10⁻⁶)(2.915476)

**m_diagonal = 81.29 kg**

### Total Mass

| Member Group | One Truss (kg) | Both Trusses (kg) |
|---|---:|---:|
| Bottom chord | 30.52 | 61.04 |
| Top chord | 40.69 | 81.39 |
| Diagonals | 81.29 | 162.59 |
| Total | 152.51 | 305.02 |

Using unrounded values:

**Total Mass = 305.02 kg**

W = mg

W = 305.016(9.81)

**W = 2.992 kN**

Total pedestrian load and self-weight:

P_total = 30 + 2.992

**P_total = 32.992 kN**

## 10. Design Iterations and Optimization

Different cross sectional dimensions were investigated while maintaining the same truss geometry. The objective was to minimize mass while achieving a preferred factor of safety of approximately 2.5.

| Iteration | Bottom Chord (mm) | Top Chord (mm) | Diagonals (mm) | Mass (kg) | Min. FS | Deflection (mm) |
|---|---|---|---|---:|---:|---:|
| 1 | 40×40×3 | 40×40×3 | 40×40×3 | 308.97 | 2.25 | 2.05 |
| 2 | 30×30×3 | 40×40×3 | 40×40×3 | 286.36 | 2.27 | 2.26 |
| 3 | 30×30×3 | 40×40×4 | 40×40×3 | 305.02 | 2.78 | 2.12 |
| 4 | 40×40×3 | 50×50×3 | 50×50×3 | 369.87 | 4.52 | 1.78 |

Iteration 1 uses uniform cross sections. Iteration 2 reduces the bottom chord dimensions because those members experience tension.

Iteration 3 increases the top chord wall thickness to improve buckling resistance. Iteration 4 uses larger compression members but requires significantly more material.

Iteration 3 was selected because it is the lightest of the tested designs that achieves the preferred factor of safety of 2.5.

Compared with Iteration 4:

Mass reduction = 369.87 − 305.02 = 64.85 kg

**Percentage reduction = 17.5%**

## 11. Final Design

The final design consists of two identical four-panel Warren trusses constructed from square hollow structural steel members.

![Final engineering drawing]({{ "/assets/images/Final%20Engineering%20Drawing.jpg" | relative_url }}){: style="width: 100%"}

*Figure 8. Final Warren truss engineering drawing.*

### Final Design Specifications

| Parameter | Final Design |
|---|---|
| Span | 12.0 m |
| Height | 2.5 m |
| Width | 2.0 m |
| Panel length | 3.0 m |
| Material | Structural steel |
| Bottom chord | 30 × 30 × 3 mm |
| Top chord | 40 × 40 × 4 mm |
| Diagonals | 40 × 40 × 3 mm |
| Members per truss | 15 |
| Total longitudinal members | 30 |
| Critical member | GH |
| Governing failure mode | Euler buckling |
| Total truss mass | 305.02 kg |

### Verification of Design Requirements

| Requirement | Result | Status |
|---|---|---|
| Span: 12 m | 12 m | Pass |
| Height: 2–3 m | 2.5 m | Pass |
| Width: 2 m | 2 m | Pass |
| Pedestrian load: 30 kN | 30 kN | Included |
| Minimum FS: 2.0 | 2.78 | Pass |
| Maximum deflection: 25 mm | 2.12 mm | Pass |
| Member self-weight | 2.992 kN | Included |
| Pin and roller supports | Included | Pass |
| Structural symmetry | Symmetrical | Pass |

## 12. Conclusion and Engineering Recommendations

The proposed truss satisfies the numerical design requirements under the idealized planar model. The final design has a minimum factor of safety of 2.78, a maximum vertical deflection of 2.12 mm, and a total longitudinal truss mass of 305.02 kg.

Euler buckling of the central top chord governs the design. Using smaller tension members and larger compression members allows material usage to be reduced while maintaining structural safety.

Further analysis should include asymmetric loading and the current design assums restraint at compression joints and exclues mass of the deck, connection, and other beams.

## References

- Cornell University, ENGRD 2020 Fall 2026 Portfolio Problem.
- ENGRD 2020 course materials on trusses, axial stress, and Euler buckling.
- Unit-load method and virtual work for truss deflection.
- AI assistance documentation and independent calculation verification.
