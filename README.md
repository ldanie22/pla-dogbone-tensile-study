# Dynamic FEA of ASTM and ISO PLA Dog-Bones

**Leviathan Daniels · Engineering Design I · Community College of Philadelphia**

I ran separate dynamic finite element analysis (FEA) studies of ASTM D638 Type IV and ISO 527 PLA dog-bone specimens in Autodesk Fusion. Both studies tracked how stress, strain, and displacement changed under tensile loading.

## Specimen and simulation images

![Isometric CAD view of the ASTM Type IV dog-bone, rendered from the included STL](images/astm-specimen-cad.png)

![Isometric CAD rendering of the ISO 527 dog-bone based on nominal lab dimensions](images/iso-specimen-cad.png)

## Individual and team work

| Scope | Work |
| --- | --- |
| **Individual · Leviathan Daniels** | Ran the ASTM D638 Type IV dynamic-event study and a separate ISO 527 transient study in Autodesk Fusion. The repository includes my ASTM model and my simulation results for both geometries. |
| **Team · Fresh Meat** | The broader lab covered specimen design, PLA printing, tensile testing on a Mark-10 F505 frame, and interpretation of simulation and test results. The group used common material, mesh, loading, and failure settings for the dynamic comparison. |

The source files in this repository are from my individual work: my ASTM Fusion design, drawing and STL, and my Autodesk Fusion results for both the ASTM and ISO studies. The CSVs and ASTM summary graphs were prepared from my exports for this portfolio. The ASTM CAD preview uses my STL, and the ISO CAD preview was rendered from the nominal lab dimensions. The packaged repository excludes the team report and datasets and project files from other students. Team results mentioned below provide context.

## ASTM D638 Type IV simulation

- **Specimen geometry.** ASTM D638 Type IV, with a nominal 115 mm overall length, 6 mm reduced-section width, and 4 mm thickness.
- **Boundary conditions.** One grip fixed and a 1,400 N transient axial load applied to the opposite grip.
- **Model settings.** Bilinear printed PLA material, 3% model-based mesh size, and 75 result intervals. Element deletion used negative volume and a 10% principal-strain criterion.
- **Peak stress.** The exported results reached **58.1 MPa maximum von Mises stress at step 13**. At that step, the maximum equivalent strain was about **10.8%**. The equivalent-strain output and principal-strain deletion criterion describe different quantities.
- **Modeled separation.** The lab report identifies step 15 as the ASTM fracture step, with separation near the transition into the reduced section. The workbook export included here covers steps 0–14.

### ASTM stress, strain, and displacement

![Line graph of maximum von Mises stress by solver step, with the 58.1 MPa peak labeled at step 13](graphs/astm-dynamic-peak-stress.png)

![Line graphs of maximum equivalent strain and total displacement by solver step](graphs/astm-dynamic-strain-displacement.png)

The graphs show maximum values across the model at each solver step. The maxima can occur in different elements. The simulated response depends on the material model and deletion settings. The team's tensile tests provided experimental context, and the final report flagged one ASTM-labeled run for possible specimen mislabeling.

## ISO 527 simulation

I ran this ISO 527 transient study individually. For the final report, the team used a teammate's ISO simulation dataset for its comparison. The ISO graphs and data here come from my own Fusion files. The team report also used physical ISO tensile curves collected by another lab group.

![Autodesk Fusion screenshot of my ISO study's transient strain, stress, and displacement results](images/iso-fusion-results.png)

The Fusion screenshot shows the transient plot beyond the rows saved in the workbook. The numerical summary below uses the saved workbook. The three original graph images are also included as records of the study.

My workbook export covers solver steps **0–25**. The largest exported maximum von Mises stress was **44.3 MPa at step 25**, when maximum equivalent strain was **9.3%** and maximum total displacement was **8.23 mm**. Those are global simulation outputs at the same step. They can occur at different locations in the model.

| Maximum von Mises stress | Maximum equivalent strain | Maximum total displacement |
| --- | --- | --- |
| ![ISO von Mises stress by solver step](graphs/iso-stress.png) | ![ISO equivalent strain by solver step](graphs/iso-strain.png) | ![ISO total displacement by solver step](graphs/iso-displacement.png) |

## Files

| File | Contents |
| --- | --- |
| [Fusion design](cad/astm-type-iv.f3d) | ASTM Type IV design archive |
| [Fusion drawing](cad/astm-type-iv-drawing.f3z) | ASTM Type IV drawing archive |
| [STL](cad/astm-type-iv.stl) | Printable ASTM specimen mesh |
| [ASTM dynamic-event CSV](data/astm-dynamic-event.csv) | Maximum stress, equivalent strain, and total displacement by solver step |
| [ISO Fusion workbook](data/iso-transient-results.xlsx), [ISO transient-results CSV](data/iso-transient-results.csv) | Original workbook and a CSV aligning the three ISO result series by solver step |
