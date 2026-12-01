# Air Gap Inspection Robot (Graduation Project, Siemens Energy)

A magnetic timing-belt crawler that drives inside the rotor-stator air gap of a large generator to inspect the stator without pulling the rotor.
Two belt-driven legs ride on the stator teeth, held on by 20 NdFeB N52 magnets (10 per leg), with cameras and electronics in the middle body.

Author: Ahmed Mohamed Hesham

## Key results

| Quantity | Value |
|---|---|
| Magnetic pull per leg (3.1 mm gap) | 59.4 N and 59.8 N (average 59.6 N) |
| Robot weight | 3.97 N (0.405 kg) |
| Hold safety factor, upside down (12 o'clock) | 30 |
| Drive force at 2 mm/s | 3.46 N |
| Torque per motor | 8.8 mN·m (motor rated 127.5 mN·m) |
| Motor safety factor | 14.5 |

## How the analysis was done

1. **Step 1, Ansys Maxwell:** one leg, 4.5 mm gap, N35 magnets: 11 N per leg.
2. **Step 2, COMSOL one leg:** 2.5 mm gap, N52 magnets: 73.9 N per leg.
3. **Step 3, COMSOL whole robot:** real SolidWorks assembly, 3.1 mm gap, magnetic study (Magnetic Fields, No Currents): 59.6 N per leg.
4. **Step 4, COMSOL multibody dynamics:** the magnetic pull from step 3 is applied as a load and the robot drives for 5 s at 2 mm/s to get the drive force and motor torque.

## Folder structure

```
01_CAD_SolidWorks/
  Comsol Multibody Assembly (latest design)/   Pack and Go of the current design (open Comsol Multibody Assembly.SLDASM)
  Robot Assembly (earlier design)/             Pack and Go of the earlier full robot
  Robot Assembly Multibody Study/              Assembly used for the multibody study
  Comsol Simulation Assembly (one leg)/        One-leg assembly used in step 2
  Library_Parts/                               Bearings and parts not used in the assemblies
  STEP_Exports/                                Neutral STEP files used to import into Ansys / COMSOL
02_Ansys_Maxwell_Step1/                        Ansys Electronics Desktop project and results (step 1)
03_COMSOL/
  Models/                                      Light COMSOL models (solutions and meshes cleared, re-run to get results)
  Results/                                     Force and torque tables (CSV) and plots
  Figures/                                     Field plots and free-body diagram used in the paper
04_Reports/                                    Simulation report and paper (PDF)
05_Docs/                                       System architecture, camera layout, SolidWorks macros
```

## Opening the files

- **SolidWorks 2026:** each assembly folder is self-contained (made with Pack and Go), so open the .SLDASM inside it.
- **COMSOL 6.4:** the models in `03_COMSOL/Models` have no stored solution to keep them small. Open the model, then Build All (mesh) and Compute. The full solved models (1 to 6 GB) are kept offline.
- **Ansys Electronics Desktop:** open `Ansys Magnetic Simulation.aedt` (keep the `.aedtresults` folder next to it).
