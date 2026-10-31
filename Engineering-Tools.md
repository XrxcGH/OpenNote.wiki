# Engineering tools

OpenNote has a set of calculating tools for engineering subjects. Each tool works from typed values with units. It shows the answer, the steps, the assumptions, and a plot or table where that helps. Any result can go into a page.

Status: every tool below is **Built, untested by hand**. Agents built them and checked each one against closed-form or reference values. The tools are on in Beta.

## How to open a tool

- Press Ctrl+K and type "Open the" and the subject, for example "Open the solid mechanics tools".
- Or type the tool's name, for example "Lamé", "Bode", or "Linkage analyzer".
- Each tool window has an SI or US units switch, an Example menu, and an Insert menu.
- The Insert menu puts the answer line, a LaTeX equation, a result table, worked steps, or a picture into the page.

## Shared behavior

- Every tool uses the same layout. Values have units, and a unit of the wrong kind is marked on its field.
- Switching SI and US keeps the values.
- Worked steps show typeset math. Steps are in SI.
- Errors name the problem, such as a negative length or an impossible input.

## Mathematics

Eight tools sit in one window, "Engineering mathematics". Status: Built, untested by hand. Flag `kits.math`.

- Series and convergence.
- Complex analysis.
- Systems of ODEs with phase portraits.
- Fourier series and boundary value problems.
- Numerical methods, with 12 methods.
- A matrix console in the style of MATLAB.
- A linear algebra workbench, with 15 operations.
- Vector calculus and optimization, with 12 operations.

## Circuits and energy

Nine tools sit in one window. Status: Built, untested by hand. Flag `kits.electrical`.

- Transients for RC, RL, and RLC circuits.
- A SPICE-style simulator. It runs DC, AC, and transient analysis, and finds the Thevenin and Norton equivalents.
- Op-amp circuits, such as inverting, summing, and integrator circuits.
- Filters and other electronics tools.
- Power and energy, and lab instrument data fitting.

## Fluids and heat transfer

Eleven tabs sit in one window, "Fluids and heat transfer". Status: Built, untested by hand. Flag `kits.fluidheat`.

- Fluid statics, Bernoulli, and flow measurement, such as pitot and venturi meters.
- Pipe flow and pumps, with pump and system curves and a Hardy Cross network.
- Dimensional analysis and scaling by Reynolds, Froude, or Mach number.
- External flow, drag, and boundary layers.
- Heat transfer and mass transfer tools.

## Solid mechanics

Eleven tools, one per tab. Status: Built, untested by hand. Flag `kits.solids`.

- Columns and buckling.
- Stress and strain transformation, with failure checks.
- Section properties.
- Axial, torsion, bending, and combined loading.
- Other tools for shafts, pressure vessels, and fatigue.

## Aerospace

Ten tools sit in one window. Status: Built, untested by hand. Flag `kits.aero`.

- Standard atmosphere.
- Compressible flow relations and nozzle and diffuser flow.
- Rocket nozzle performance.
- Finite wings and airfoils.
- Aircraft performance, static stability, and dynamic modes.
- Potential flow.
- Jet engine cycle analysis.

## Chemistry and materials

Ten tools sit in one window. Status: Built, untested by hand. Flag `kits.chemmat`.

- Thermochemistry, equilibrium, acid-base, electrochemistry, and kinetics.
- Solutions, with freezing and boiling points, osmotic pressure, and calorimetry.
- Crystal structures and diffraction.
- Diffusion, with doping and drive-in calculations.
- Phase diagrams and atoms.

## Thermodynamics and combustion

Nine tools sit in one window, grouped by subject. Status: Built, untested by hand. Flag `kits.thermo`.

- Statistical thermodynamics.
- Ideal gases and processes.
- Steam and water, using the IAPWS-IF97 formulas.
- Psychrometrics, for moist air.
- R-134a refrigerant properties.
- Combustion and thermal physics.

## Mechanisms and dynamics

Eleven tools sit in one window. Status: Built, untested by hand. Flag `kits.mechdyn`.

- Linkage analyzer, with position, velocity, and acceleration.
- Cam designer.
- Gears and gear trains.
- Compliant mechanisms.
- Particle and planar rigid-body dynamics.
- 3D rigid bodies and rotations.
- Vibrations and robotics tools.

## Dynamics and control

Tools sit in one window, "Dynamics and control". Status: Built, untested by hand. Flag `kits.control`.

- System models and responses, with transfer functions and physical models.
- Root locus and Routh-Hurwitz.
- Frequency response with Bode and Nyquist plots.
- Compensator and PID design.
- State-space design.
- Probability, reliability, and stochastic processes.

## Drafting and design

The design window has these tabs. Status: Built, untested by hand. Flag `kits.design`.

- Drafting sheet. It has lines, shapes, dimensions with tolerances, a scale, and a title block.
- Orthographic views, with three views and an isometric view.
- Tolerances and fits, with worst case, RSS, and Monte Carlo.
- Machining calculations, such as turning and drilling.
- Programming foundations for manufacturing.

## More subject kits

Fourteen more subject kits are in Beta 7. Each kit is one window with a tab per tool. Open a kit from Ctrl+K by its subject name. Status: every kit is **Built, untested by hand**.

- Economics
- Statistical inference
- Statistical models
- Psychology and behavior
- Molecular biology
- Life systems
- Civil engineering
- Physics
- Modern physics
- Signals
- Earth science
- Humanities
- Reasoning
- Music and studio

## Related pages

- [Math and study tools](Math-and-Study-Tools) for the study tools and the math solvers.
- [Productivity and study tools](Productivity-and-Study-Tools) for timers and the calculator.
- [Tables and charts](Tables-and-Charts) for the formula engine.
