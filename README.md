# Tumor-on-a-Chip Nanoparticle Transport Simulation

## COMSOL Multiphysics Modeling of Nanoparticle Drug Delivery in a Microfluidic Tumor Model

This repository presents an academic **mass-transfer and computational modeling project** focused on nanoparticle transport in a tumor-on-a-chip microfluidic device.

The system was modeled in **COMSOL Multiphysics** by coupling a steady-state laminar flow field with a time-dependent convection–diffusion model to investigate nanoparticle transport from microchannels toward a simplified tumor chamber.

The project was developed as a course-based computational study and reproduces selected aspects of the tumor-on-a-chip model reported by **Vidal-Meza et al. (2016)**.

---

## Project Motivation

Nanoparticle-based drug delivery is an important approach for targeted cancer therapy. Tumor vasculature differs significantly from normal vascular tissue and often contains irregular and permeable endothelial structures that can promote nanoparticle transport toward tumor regions.

Tumor-on-a-chip microfluidic devices provide a simplified platform for studying these transport mechanisms computationally and experimentally.

In this project, a two-dimensional COMSOL model was implemented to investigate the interaction between:

* fluid flow in microchannels,
* nanoparticle convection,
* nanoparticle diffusion,
* and transport through micro-scale openings surrounding a tumor chamber.

---

## Project Objectives

The main objectives of the project were to:

* Reconstruct a simplified tumor-on-a-chip microfluidic geometry.
* Model steady laminar fluid flow through the outer channels.
* Solve the transient nanoparticle concentration field.
* Couple the velocity field to the mass-transfer model.
* Investigate nanoparticle transport from the microchannels toward the tumor chamber.
* Analyze the role of convection and diffusion in particle delivery.
* Reproduce selected qualitative behaviors reported in the reference study.

---

## Physical System

The simulated device consists of a central tumor chamber surrounded by microchannels and micro-scale slits.

The outer channels represent the vascular flow supplying drug-carrying nanoparticles, while the central chamber represents the tumor region.

The narrow slits surrounding the tumor chamber mimic permeable regions in the tumor vasculature through which nanoparticles can diffuse into the tumor region.

Representative geometrical parameters are:

| Parameter                    |   Value |
| ---------------------------- | ------: |
| Outer channel width          |  100 µm |
| Inner channel width          |  100 µm |
| Tumor chamber inner diameter | 1200 µm |
| Pillar diameter              |   25 µm |
| Pillar spacing               |   50 µm |
| Slit width                   |    2 µm |
| Slit length                  |  100 µm |
| Channel depth                |  100 µm |
| Slit sector angle            |   3.84° |

---

### Model Geometry

The two-dimensional tumor-on-a-chip model consists of a central tumor chamber surrounded by microchannels and micro-scale slits. The outer channels represent the vascular flow region, while the narrow slits provide pathways for nanoparticle transport toward the tumor chamber.

<p align="center">
  <img src="assets/geometry.PNG" width="700">
</p>

<p align="center">
  <em>Two-dimensional geometry of the tumor-on-a-chip microfluidic model implemented in COMSOL Multiphysics.</em>
</p>

---

## Modeling Assumptions

The numerical model uses several simplifying assumptions:

* Two-dimensional geometry
* Newtonian fluid
* Constant fluid properties
* Dilute nanoparticle concentration
* Chemically inert nanoparticles
* Neutrally buoyant spherical particles
* Negligible particle–particle interactions
* Laminar flow
* No-slip conditions at solid walls
* No-flux mass-transfer conditions at non-inlet/outlet boundaries

Representative fluid and operating parameters include:

| Parameter                        |                     Value |
| -------------------------------- | ------------------------: |
| Fluid density                    |                1000 kg/m³ |
| Dynamic viscosity                |                0.001 Pa·s |
| Inlet velocity                   |                0.0001 m/s |
| Inlet nanoparticle concentration |                  1 mol/m³ |
| Temperature                      |                  293.15 K |
| Boltzmann constant               | 1.38 × 10⁻²³ m²·kg/(s²·K) |

---

## Governing Equations

### Fluid Flow

The fluid velocity field is obtained using the steady-state incompressible Navier–Stokes equations:

[
\rho(\mathbf{u}\cdot\nabla)\mathbf{u}
=====================================

\nabla\cdot
\left[
-p\mathbf{I}
+
\mu
\left(
\nabla\mathbf{u}
+
(\nabla\mathbf{u})^T
\right)
\right]
]

with the continuity equation:

[
\nabla\cdot\mathbf{u}=0
]

where:

* (\rho) is the fluid density,
* (\mathbf{u}) is the velocity field,
* (p) is pressure,
* (\mu) is dynamic viscosity.

---

## Nanoparticle Mass Transfer

Nanoparticle concentration is modeled using the transient convection–diffusion equation:

[
\frac{\partial c}{\partial t}
+
\mathbf{u}\cdot\nabla c
=======================

D\nabla^2 c
]

where:

* (c) is nanoparticle concentration,
* (\mathbf{u}) is the velocity field obtained from the laminar-flow solution,
* (D) is the nanoparticle diffusion coefficient.

The model therefore combines both **convective transport** through the microchannels and **diffusive transport** toward the tumor chamber.

---

## Nanoparticle Diffusivity

Nanoparticle diffusivity is estimated using the Stokes–Einstein relation:

[
D =
\frac{k_B T}
{6\pi\mu r}
]

where:

* (k_B) is the Boltzmann constant,
* (T) is absolute temperature,
* (\mu) is dynamic viscosity,
* (r) is particle radius.

This relationship demonstrates that increasing particle size reduces the diffusion coefficient and therefore influences transport toward the tumor chamber.

---

## COMSOL Multiphysics Implementation

The simulation was developed using two coupled COMSOL studies.

### Study 1 — Stationary Laminar Flow

The first study solves the steady-state velocity field using:

**Physics**

`Laminar Flow`

The outer microchannels are used as the primary fluid inlet and outlet regions.

The resulting velocity field is subsequently used as an input to the mass-transfer simulation.

---

### Study 2 — Time-Dependent Species Transport

The second study uses:

**Physics**

`Transport of Diluted Species`

and solves the transient nanoparticle concentration distribution.

The velocity field obtained from Study 1 is used in the convection term of the species-transport equation.

The nanoparticle diffusion coefficient is defined using the Stokes–Einstein equation.

The outer-channel inlet concentration is specified as:

[
c_{in}=1;mol/m^3
]

while outflow conditions are applied at the outlet boundaries.

No-flux conditions are imposed on the remaining boundaries.

---

## Computational Workflow

The overall numerical workflow is:

```text
Geometry Construction
        ↓
Material and Physical Parameters
        ↓
Mesh Generation
        ↓
Stationary Laminar Flow
        ↓
Velocity Field
        ↓
Transport of Diluted Species
        ↓
Transient Convection–Diffusion Simulation
        ↓
Nanoparticle Concentration Distribution
        ↓
Interpretation of Transport toward Tumor Chamber
```

This sequential coupling allows the steady velocity field to drive the transient mass-transfer calculation.

---

## Simulation Results

### Steady-State Velocity Field

The stationary simulation shows fluid transport through the outer microchannels surrounding the tumor chamber.

The flow remains concentrated primarily inside the microchannels, while the velocity inside the central tumor chamber is substantially lower.

This behavior suggests that direct convective penetration into the tumor chamber is limited and that diffusion through the narrow slits becomes an important transport mechanism.

---

<p align="center">
  <img src="assets/velocity_field.PNG" width="700">
</p>

<p align="center">
  <em>Steady-state velocity magnitude obtained from the stationary Laminar Flow simulation in COMSOL Multiphysics.</em>
</p>

---

### Time-Dependent Nanoparticle Concentration

After obtaining the stationary velocity field, the nanoparticle concentration field was solved using the **Transport of Diluted Species** interface.

The concentration initially propagates through the outer microchannels primarily through convection. As nanoparticles reach the regions surrounding the tumor chamber, concentration gradients across the narrow slits promote diffusive transport toward the central tumor region.

<p align="center">
  <img src="assets/concentration.PNG" width="700">
</p>

<p align="center">
  <em>Representative time-dependent nanoparticle concentration distribution obtained from the COMSOL convection–diffusion simulation.</em>
</p>

The concentration field illustrates the progressive transport of nanoparticles around the tumor chamber. Since fluid velocity inside the tumor region is relatively low compared with the surrounding microchannels, transport through the slit regions becomes increasingly diffusion-controlled.
---

## Physical Interpretation

The model illustrates two distinct transport regimes.

### Convection-Dominated Transport

Inside the main microchannels, nanoparticle transport is primarily associated with bulk fluid motion.

### Diffusion-Dominated Transport toward the Tumor

Because the velocity inside the tumor chamber is very small, transport across the porous/slit regions is primarily controlled by molecular or Brownian diffusion.

The characteristic nanoparticle size is therefore particularly important because the Stokes–Einstein relation predicts:

[
D\propto\frac{1}{r}
]

meaning that smaller nanoparticles have larger diffusivities and can more readily diffuse toward the tumor region.

---

## Comparison with the Reference Study

This project is based on the COMSOL study:

> Vidal-Meza, M. P., Zhou, R., Barua, S., Wang, C., & Park, J.
> *Simulation of Interstitial Nanoparticle Flow for Development of Tumor-on-a-Chip Device.*
> Proceedings of the 2016 COMSOL Conference in Boston.

The present course project reproduces selected elements of the reported computational methodology, including:

* tumor-on-a-chip geometry,
* stationary laminar-flow modeling,
* transient convection–diffusion modeling,
* and nanoparticle concentration visualization.

The reference study additionally investigated nanoparticle radii of **10 nm, 100 nm, and 1000 nm** and quantified:

* total nanoparticles entering the tumor region,
* normalized nanoparticle transport,
* and particle flux.

These extended particle-size comparisons are discussed as findings of the **reference study** unless independently reproduced in the accompanying COMSOL model.

---

## Reference-Study Findings

The original study reported that nanoparticle transport decreases as particle size increases.

This behavior is consistent with the Stokes–Einstein relationship because larger particles have smaller diffusion coefficients.

The reference study also reported that after nanoparticles reach the vicinity of the tumor chamber, transport through the micro-scale slits is largely diffusion controlled.

As the concentration inside the slit and tumor regions increases, the concentration gradient decreases, reducing the transport rate over time.

---

## Limitations

The model is intended as an academic mass-transfer simulation rather than a direct representation of clinical drug delivery.

Important simplifications include:

* two-dimensional geometry,
* simplified tumor vasculature,
* Newtonian fluid properties,
* dilute particle concentration,
* spherical and chemically inert nanoparticles,
* no explicit particle–particle interaction,
* no cell growth or biological uptake,
* and simplified boundary conditions.

Consequently, the simulation should be interpreted primarily as a computational study of coupled fluid flow and mass transfer.

---

## Future Work

Possible extensions of this project include:

* simulation of multiple nanoparticle sizes,
* quantitative calculation of nanoparticle flux,
* calculation of total nanoparticle accumulation inside the tumor chamber,
* sensitivity analysis of slit dimensions,
* investigation of particle shape,
* three-dimensional modeling,
* use of more realistic blood and tumor properties,
* and experimental validation using tumor-on-a-chip devices.

---

## Skills Demonstrated

This project demonstrates experience with:

* COMSOL Multiphysics
* Computational mass transfer
* Microfluidic modeling
* Laminar flow simulation
* Navier–Stokes equations
* Convection–diffusion modeling
* Transport of Diluted Species
* Stokes–Einstein diffusion
* Multiphysics coupling
* Transient numerical simulation
* Biomedical transport phenomena
* Scientific model reproduction
* Technical reporting

---

## Repository Contents

```text
Tumor-on-Chip-Nanoparticle-Transport-COMSOL/
│
├── README.md
├── Tumor_on_Chip_Nanoparticle_Transport_Report.pdf
│
└── assets/
    ├── geometry.png
    ├── velocity_field.png
    └── concentration.png
```
### `Tumor_on_Chip_Nanoparticle_Transport_Report.pdf`

**Academic report containing the problem definition, governing equations, modeling assumptions, COMSOL implementation, results, interpretation, and comparison with the reference study.**

**Note: The original COMSOL .mph model is not included because the fully solved time-dependent model is approximately 100 GB. Representative simulation outputs, model configuration, governing equations, and the complete academic report are provided to document the computational workflow.**
---

## Academic Context

**Course:** Mass Transfer
**Department:** Chemical Engineering
**Software:** COMSOL Multiphysics

---

## Author

**Niki Naghibi**


---

## Keywords

`COMSOL Multiphysics` · `Mass Transfer` · `Tumor-on-a-Chip` · `Nanoparticle Transport` · `Drug Delivery` · `Microfluidics` · `Convection–Diffusion` · `Laminar Flow` · `Biomedical Engineering`
