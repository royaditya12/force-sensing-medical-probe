# Miniature 3-Axis Force-Sensing Medical Probe

Mechanical design, 3D finite element analysis (FEA), and linear decoupling calibration of a miniature 3-axis ($F_x, F_y, F_z$) flexure-based force sensor for robot-assisted microsurgery.

> **Full Project Report:** [doc/Report-Force-sensing-probe.pdf](doc/Report-Force-sensing-probe.pdf) (BTP-1, Department of Mechanical Engineering, IIT Kharagpur)

---

## Abstract

Robot-assisted microsurgery offers high kinematic precision, yet the absence of haptic feedback leaves delicate tissues vulnerable to trauma and cellular damage from forces below human tactile perception. External force sensors placed outside the body cavity suffer from trocar friction, linkage inertia, and lateral cannula disturbances that mask true tip interaction forces.

This project models a miniature **double-cross flexure force sensor** integrated directly at the surgical instrument tip to capture sub-millinewton 3-axis interaction forces. Using 3D Finite Element Analysis in Abaqus CAE, structural safety under multi-axis loading is verified, optimal outer-root strain gauge mounting locations are identified for maximum signal fidelity, and a linear $3 \times 8$ decoupling calibration matrix is derived to reconstruct 3D tip force vectors from eight flexure strain channels.

---

## Sensor Architecture & Geometry

The sensor connects a fixed outer hollow cylinder (mounted to the instrument handle) to a movable central inner cylinder carrying the probing shaft via **eight ultra-thin radial flexure beams** arranged in two parallel planar crosses (four upper beams, four lower beams).

| Parameter | Value |
| :--- | :--- |
| Outer housing diameter | `12.5 mm` |
| Overall housing height | `15.0 mm` |
| Extended probing tip length | `40.0 mm` |
| Number of flexure beams | `8` (double-cross: 4 upper, 4 lower) |
| Flexure beam dimensions ($L \times W \times t$) | `3.0 mm` radial $\times$ `0.5 mm` wide $\times$ `0.125 mm` thick |

<p align="center">
  <img src="pics/Model2.png" alt="CAD model of the miniature 3-axis force-sensing medical probe" width="480" />
</p>

---

## Methods Implemented

1. **3D CAD Modeling (SolidWorks)**
   - Modeled individual parts (`OuterCylinder`, `InnerCylinder`, `FlexureBeam`, `Tip`) and full assemblies in `cad/` (`.SLDPRT`, `.SLDASM`, and neutral `.STEP` exports).
2. **Finite Element Formulation & Meshing (Abaqus CAE)**
   - Discretized the geometry using **10-node quadratic tetrahedral elements** with `0.05 mm` element size in the flexure beams and localized refinement at the beam-root fillets (mesh verification: `0` analysis errors, `0` warnings).
   - Fixed all translational and rotational degrees of freedom on the base and outer cylinder wall.
   - Applied spatial tip loads through a **Continuum Distributing Coupling** constraint from a centralized reference node to the tip end surface to prevent artificial point-load stress singularities.
3. **Strain Gauge Placement & Half-Bridge Topology**
   - Evaluated axial bending strain distributions along the flexures to place semiconductor strain gauges on the top surfaces near the outer beam roots (~`0.5 mm` from the edge), maximizing strain sensitivity while pairing upper/lower gauges in half-bridge configurations to double lateral sensitivity and reject common-mode thermal drift.
4. **Linear Multi-Axis Force Calibration**
   - Simulated eight linearly independent orthogonal and oblique tip-loading cases and extracted nodal elastic strains $\mathbf{S}_{8 \times n}$ from the eight outer-root gauge locations.
   - Computed the $3 \times 8$ decoupling calibration matrix $\mathbf{C}$ via Moore–Penrose pseudoinverse:

   $$\mathbf{F}_{3 \times 1} = \mathbf{C}_{3 \times 8}\mathbf{S}_{8 \times 1}, \qquad \mathbf{C}_{3 \times 8} = \mathbf{F}_{3 \times n}\mathbf{S}_{8 \times n}^{T}\left(\mathbf{S}_{8 \times n}\mathbf{S}_{8 \times n}^{T}\right)^{-1}$$

<p align="center">
  <img src="pics/ErrorAnalysis.png" alt="Abaqus 0.05 mm quadratic tetrahedral mesh verification on a flexure beam" width="560" />
</p>

---

## Results

### Structural Safety Under $1.0\text{ N}$ Nominal Load ($\sigma_y = 230\text{ MPa}$)

| Structural Component | Max Principal Strain ($\mu\varepsilon$) | Max Von Mises Stress ($\text{MPa}$) | Factor of Safety |
| :--- | :---: | :---: | :---: |
| Flexure Beams (Root Layer) | 518.1 | 137.9 | 1.66 |
| Inner Central Cylinder | 354.9 | 161.8 | 1.42 |
| Shaft | 856.9 | 193.5 | 1.20 |

### Strain Field & Multi-Axis Decoupling

Under a $1.0\text{ N}$ tip load, the outer flexure roots reach ~`500` $\mu\varepsilon$ while keeping localized stresses within the elastic limit. Symmetric and anti-symmetric strain patterns across the upper and lower crosses clearly separate lateral bending ($F_x, F_y$) from axial thrust ($F_z$).

<p align="center">
  <img src="pics/Strain_distribution.png" alt="Axial strain distribution on flexure beams under lateral loading" width="560" />
</p>

| Lateral Load ($F_x$) — Axial Strain $E_{11}$ | Axial Load ($F_z$) — Axial Strain $E_{11}$ |
| :---: | :---: |
| ![E11 under Fx](pics/E11_Fx.png) | ![E11 under Fz](pics/E11_Fz.png) |

| Lateral Load ($F_x$) — Von Mises Stress | Axial Load ($F_z$) — Von Mises Stress |
| :---: | :---: |
| ![Von Mises stress under Fx](pics/Mises_Fx.png) | ![Von Mises stress under Fz](pics/Mises_Fz.png) |

### Derived $3 \times 8$ Linear Decoupling Calibration Matrix $\mathbf{C}$

$$\mathbf{C} = \begin{bmatrix} 10.21 & -2277.51 & -587.12 & 935.79 & 1020.65 & -314.30 & 1607.06 & -480.88 \\ -1.60 & 129.03 & 580.23 & 783.78 & 398.20 & -830.37 & -2083.96 & 1007.89 \\ -10.02 & 894.73 & 243.67 & 1659.26 & -902.38 & 204.08 & -707.26 & 1026.29 \end{bmatrix}$$

---

## Repository Structure

```text
force-sensing-medical-probe/
├── cad/        # SolidWorks parts (.SLDPRT), assemblies (.SLDASM), and STEP files
├── doc/        # Project report PDF and extracted nodal calibration data (.xlsx)
├── pics/       # CAD renders, mesh verification, and Abaqus strain/stress contour plots
└── src/        # Abaqus/CAE model database (.cae) and replay journal (.jnl)
```
