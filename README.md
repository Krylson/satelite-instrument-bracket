# Satellite Instrument Mounting Bracket

Design, finite element analysis and prototype testing of a lightweight aluminium bracket that holds a **2 kg instrument/sensor on a satellite structure**. The bracket cantilevers the instrument off the spacecraft's primary structure and must survive launch loads while staying as light and stiff as possible.

The project follows the full engineering loop: requirements → concept sketches → CAD iterations (V1–V7) → FEA in Autodesk Fusion and Ansys Mechanical → 3D-printed prototype load test → lessons learned.

📄 Full process log with all iterations and results: [`docs/Process_Flow_Bracket.pdf`](docs/Process_Flow_Bracket.pdf)

---

## Context

During launch, every component on a spacecraft is shaken and accelerated far beyond anything it sees in orbit. A secondary structure such as an instrument bracket has to:

- carry the instrument's inertial loads in all three axes (quasi-static launch load),
- be stiff enough that its natural frequency stays well above the launcher's low-frequency excitation (so it does not couple with the launch vehicle or the primary structure),
- weigh as little as possible, because every gram to orbit costs money.

## Requirements

| ID | Requirement |
|----|-------------|
| Req1 | Support a 2 kg sensor at least 5 cm from the main structure |
| Req2 | Mount to the satellite structure with four M6 bolts |
| Req3 | No plastic deformation under a ±25 g quasi-static load, with a safety factor of 1.5 |
| Req4 | First natural frequency ≥ 140 Hz, with the bracket fixed at the mounting interface and the sensor modelled as a 2 kg point mass at the mounting plate |
| Req5 | Sized for aluminium 6061-T6 |
| Req6 | Mass-optimised design |

Design load: 2 kg × 25 g ≈ **490 N** per axis.
Allowable stress: 6061-T6 yield ≈ 276 MPa ÷ 1.5 SF ≈ **184 MPa**.

## Design evolution

| Version | Concept | Key finding |
|---------|---------|-------------|
| V1 | Solid T-plate with a triangular gusset | Baseline. First FEA checks the setup and confirms the stress peak at the bracket's inner corner |
| V2 | Fillet at the corner, bolt holes modelled as fixed supports | Stress concentrations appear around the bolt holes. Load paths suggest thinking of it as a truss |
| V3 | Truss-like arms with separate bolt bosses | Much lighter, but a peak at a sharp joint. Need to check whether it is a mesh singularity or a real failure point |
| V4 | Closed rectangular mounting frame + top arm + diagonal strut, fillets added | Bottom load path removes the earlier concentration. Combined X+Z load raises the peak to ~159 MPa at a bolt hole. Worst-case 3-axis load reaches ~420 MPa at the top arm root, so the design is **not sufficient** |
| V5 | Wide side gusset/ribs | Clear load paths. Peak at a sharp edge near the instrument plate, not at the bolts. Fix with a fillet or a mesh convergence study |
| V6 | Frame + twin diagonal struts + lightening cut-outs | Fusion minimum SF ≈ 4.6–5.2 against yield |
| V7 | A-frame truss, instrument plate on a central post | Final iteration, used for the prototype |

## Analysis

**Autodesk Fusion**: fast design-iteration FEA (von Mises stress, safety factor) for each version.

**Ansys Mechanical** (V6): verification with a controlled mesh:
- body sizing 2 mm (6 mm was too coarse to resolve the angled struts),
- face sizing 0.6 mm on bolt holes and their fillets,
- edge sizing 0.6 mm where the fillets join the structure,
- face sizing 1 mm on the short arm where a stress peak was seen before.

| Load case | Peak von Mises | Location |
|-----------|---------------|----------|
| Single axis, −Z, 490 N (25 g) | 51.6 MPa | Lower bolt hole |
| −X, +Z combined | 126 MPa (−83 MPa compression in top rib) | Top rib |
| +X, −Z combined (worst case) | **135.5 MPa** | Opposite top bolt hole |

The worst case stays below the 184 MPa allowable (margin ≈ +0.36), so **Req3 is met**.
Most likely failure mode: **bolt-hole shear-out**, driven mainly by the Y-direction force.

## Prototype test

A 3D-printed (FDM) scale prototype of V7 was bolted to a wooden test fixture and loaded with hanging masses in −Y.
Fixture limits: one load axis only, and **2 of the 4 bolts**.

| # | Mass | Result |
|---|------|--------|
| 1 | 1 kg | Passed |
| 2 | 3 kg | Passed |
| 3 | 5 kg | Passed |
| 4 | 7 kg | Passed |
| 5 | 8 kg | Inconclusive: cracking heard in the **wooden fixture** around the front bolt |

A notch formed at the frame next to the bolt hole, which matches the bolt-region failure mode predicted by FEA.

## Lessons learned

- Treating the bracket as a truss and following the load paths gave the biggest mass savings.
- Fillets at load-path junctions removed most stress concentrations. Sharp edges always need a mesh convergence check (singularity or real stress?).
- Side supports carry little static load but add stiffness, which matters for the modal requirement.
- "Mass-optimised" (Req6) is under-specified: without a target mass or a stiffness-to-mass objective it cannot be verified.

## Status and future work

- [x] Req1, Req2, Req5: met by design
- [x] Req3: verified by FEA (Ansys, worst-case combined load)
- [ ] **Req4: modal analysis (first natural frequency ≥ 140 Hz) not yet performed**
- [ ] Mesh refinement with hexahedral/quadrilateral elements
- [ ] Thermal stress analysis (orbital thermal cycling)
- [ ] Aluminium prototype and a 4-bolt, multi-axis test fixture

## Repository structure

```
├── README.md
├── docs/
│   └── Process_Flow_Bracket.pdf   # full design log (iterations, FEA, test)
├── cad/
│   └── BracketV9.stl              # final geometry (V7 in the design log = file version 9)
├── fea/
│   └── FEMBracketAnsys.wbpj       # Ansys Workbench project (static structural)
└── images/                        # renders and FEA screenshots
```

> Note: Ansys Workbench needs the `.wbpj` file together with its `FEMBracketAnsys_files/` folder to reopen the model, mesh and results.

## Tools

Autodesk Fusion (CAD + FEA) · Ansys Mechanical (static structural) · FDM 3D printing
