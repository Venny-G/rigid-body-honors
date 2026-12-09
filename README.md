# Shape, symmetry, and rotational stability

A notebook-first PHY 221 Honors investigation.

## Start
Create and activate a Python virtual environment, install requirements.txt with pip, and open rotational_stability.ipynb in VS Code or JupyterLab. Select that environment as the notebook kernel and run all cells.

Example commands for macOS/Linux:

    python -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt
    jupyter lab rotational_stability.ipynb

For Windows PowerShell, activate with .venv\Scripts\Activate.ps1.

Trust the notebook to enable interactive animation output. All numerical results and static plots are also included. The notebook is self-contained and contains the model and animation code.

## Investigation
1. Cube with equal moments.
2. Stretched block with two equal moments.
3. Asymmetric block with three distinct moments.
4. Compare full equations with early linear predictions.
5. Check symmetry invariants, conservation, and solver refinement.
6. Animate all nine geometry/axis combinations beside their spin graphs.

Geometry, mass, and initial conditions are explicit. Constant mass with changing dimensions means changing density. Initial spin speed and tilt are equal, while initial kinetic energies may differ.

## Next step
Vary the third side length continuously to split the stretched block's equal moments and investigate how intermediate-axis growth emerges.

## Report and results
- [Technical report](docs/report.md)
- [Formatted report (PDF)](docs/Physics_Honors_Report.pdf)
- [Editable report (Word)](docs/Physics_Honors_Report.docx)

The asymmetric block uses moments `(0.136667, 0.173333, 0.203333)` kg m². For a 4 rad/s initial spin tilted by 0.25°, the predicted intermediate-axis growth rate is **0.795823 s⁻¹**. The linear transverse prediction first differs from the full model by more than 1% at the sampled time **4.840 s**. The two extreme-axis runs have bounded small oscillations.

The investigation demonstrates local rotational instability. Exponential growth near an unstable principal-axis spin does not alone establish chaos. The cube and stretched block supply analytical checks before the asymmetric case is interpreted.

The notebook includes checks of energy, laboratory angular momentum, quaternion norm, cube and stretched-block symmetry, and solver refinement. Its 0.02 s output spacing is independent of DOP853's adaptive integration steps. Interactive playback uses the computed trajectories.

## Sources and development
The report cites MIT OpenCourseWare's Euler-equation lecture, SciPy's solver documentation, and Joan Solà's quaternion-kinematics reference. The dimensions are illustrative inputs. AI assistance was used to develop code, clarify the mathematics, and draft the report.

The private student reflection, student ID, grades, and faculty evaluation are excluded from this repository.
