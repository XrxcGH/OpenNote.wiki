# Chemistry and property tables

Balance equations, solve chemistry problems with steps, draw structures, and look up steam, gas, and material properties. Everything works offline and keeps your work on this computer.

![The chemistry calculators of the Chemistry and materials kit, with a balanced equation.](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-chemistry-dark.png)

*Light theme: [kit-chemistry-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-chemistry-light.png)*

![The Modern physics and astronomy kit on its quantum wells and barriers tab.](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-modern-physics-dark.png)

*Light theme: [kit-modern-physics-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-modern-physics-light.png)*

![The Biology tools kit on its DNA and RNA sequences tab, with a sequence and its details.](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-biology-dark.png)

*Light theme: [kit-biology-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-biology-light.png)*

![The chemistry calculators of the Chemistry and materials kit, with a balanced equation](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-chemistry-dark.png)

*Light theme: [kit-chemistry-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-chemistry-light.png)*

Open any of these from the Insert tab (Math group). The shortcuts are Ctrl+Alt+Y for the calculators, Ctrl+Alt+Z for the structure drawer, and Ctrl+Alt+U for the tables. You can also use the command palette (Ctrl+K) and search for the chemistry calculators, the chemical structure drawer, or the steam, gas, and materials tables. Each opens in a small window that you can move, pin, and pop out.

## Chemistry calculators

Each tab answers as you type and shows its steps. Press Insert answer to put the answer at the caret, or Insert with steps to add the working too.

- **Balance.** Type an equation with an arrow, such as `C3H8 + O2 -> CO2 + H2O`. It gives the smallest whole-number coefficients and the molar mass of each substance. Ions work with a charge: `MnO4-`, `Fe^3+`, and `e-`.
- **Molar mass.** Type a formula such as `Ca(OH)2` or `CuSO4.5H2O` for its molar mass and percent composition.
- **Stoichiometry.** Type a reaction and the mass of each reactant you have. It names the limiting reagent, gives the theoretical yield of each product, and says how much of each reactant is left over. Add an actual yield for percent yield.
- **Gas laws.** The ideal gas law, the combined gas law, Graham's law, and gas density. Leave exactly one box empty and that is the one it solves for. Pick any common unit; it converts inside.
- **Solutions.** Dilution (C₁V₁ = C₂V₂, with how much stock and water to mix), molarity from mass, the pH of a strong or weak acid or base, and a buffer by the Henderson–Hasselbalch equation.
- **Titration.** A titration curve for a strong or weak acid or base against a strong titrant, with the equivalence point marked and the pH there. A second form finds an unknown concentration from the titrant used.

The pH answers solve the exact equations, so a weak acid does not rely on the "x is small" shortcut. Expect them to differ from a hand calculation by a few hundredths of a pH unit.

## Chemical structures

Type a structure as SMILES text, or choose one from the list: rings, chains, functional groups, and small molecules.

- Letters are atoms. `=` and `#` make double and triple bonds. Round brackets start a branch. A digit marks the two ends of a ring. Lowercase `c`, `n`, `o`, and `s` are aromatic. Examples: `CCO` (ethanol), `CC(=O)O` (acetic acid), `c1ccccc1` (benzene).
- The picture is a skeletal formula. Carbon is a corner, hydrogens on carbon are left out, and other atoms show as letters with their hydrogens. A molecule's formula and molar mass show below the picture.
- **Put on page as ink** draws it on the page you are writing on. Each bond is its own line, and each atom label is its own text box, so you can move, reshape, restyle, or retype any of them. Bonds use your current pen color and width.
- **Save as SVG** makes a sharp picture for slides and documents.
- **Insert formula** adds the formula and molar mass as text.

The drawer lays out chains and single or fused rings. A crowded molecule can need a nudge after it is on the page, which is why every part stays editable.

## Property tables

- **Steam.** Saturated water by temperature or by pressure, from 0.01 to 370 °C and 1 to 20 000 kPa. Type a temperature or pressure to read the values between two rows by straight-line interpolation. The values come from the IAPWS-95 formulation of water.
- **Ideal gases.** Molar mass, gas constant, cp, cv, and k for common gases at a temperature from 250 to 1000 K.
- **Materials.** Density, Young's modulus, yield strength, thermal conductivity, and specific heat for common metals, plastics, ceramics, and wood. Values are typical for the stated condition. Check the named source before using one for a design.

Every table is searchable. Each row has an Insert button, and "Insert table of the rows shown" adds a table to the page. Every row names its source, and the sources and licenses are listed at the bottom of the window and in [THIRD_PARTY_NOTICES.md](https://github.com/XrxcGH/OpenNote/blob/beta/THIRD_PARTY_NOTICES.md).

## Ion charges

Write ions the way a textbook does: Cu2+, Fe3+, SO42-, MnO4-, NH4+, or with a caret (Cu^2+). A digit before the sign is a subscript in a molecular ion (the 4 in MnO4-) and the charge on a single atom (Cu2+). If an equation has more than one valid balance, the balancer says so instead of picking one.

Bonds placed on the page are line shapes of one width, in the pen color, so you can drag their handles; labels are text boxes.

## Modern physics and astronomy tools

Nine calculators for quantum mechanics, atoms, molecules, solids, plasmas, stars, the sky, and cosmology share one tool window. They are new in Beta, so check the answers against your own work while you learn them.

![The Modern physics and astronomy kit on its quantum wells and barriers tab](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-modern-physics-dark.png)

*Light theme: [kit-modern-physics-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-modern-physics-light.png)*

### Open a tool

- Open the command palette and type the tool's name, such as "Open the atoms and spectra tool" or "spin". Each tool has its own command.
- In the window, the Tool list switches tools and the Calculation list picks what to work out. The window remembers both.
- Type numbers as 2.5, 1e18, 1.2×10^5, or 1,000. A unit list beside a field converts what you type; the answer is the same in any unit.
- A field that cannot be used says why under the form, such as "The density must be greater than zero."

### Read and insert an answer

- The first result is the answer. The table below it has every value, and Worked steps show each formula with the numbers put in.
- Plots draw in the window's colors. The text summary under a plot says what it shows.
- Insert answer puts the answer line on the page at the caret. More to insert gives the LaTeX equation, the result table, the answer with its worked steps, or the plot as a picture.
- Each tool names its constants and data sources under the answer. Physical constants are the CODATA 2022 values.

### The tools

#### Quantum mechanics

- **Quantum wells, barriers, and wave packets** finds the bound states of preset or typed potentials beside the exact levels, gives transmission through steps, barriers, and layered structures, and moves a wave packet in time.
- **Angular momentum, spin, and qubits** gives exact Clebsch-Gordan coefficients and tables, spin and Pauli or Dirac matrices with commutators, Stern-Gerlach analyzers, Larmor precession, and circuits of up to five qubits.

#### Atomic and molecular physics

- **Atoms, spectra, and X-rays** gives hydrogen-like lines and wavefunctions, fine structure, term symbols with Hund's rules, Zeeman patterns, selection rules, and Moseley's law.
- **Molecular spectra, mass spectra, and polymers** gives rotational and vibrational spectra, isotope patterns and exact masses from a formula, NMR multiplets, and polymer chain statistics.

#### Solid-state and plasma physics

- **Solids and semiconductor devices** covers the free-electron gas, Kronig-Penney bands, phonon chains, carriers and the Fermi level, p-n junctions, MOS capacitors, and solar cells.
- **Plasmas and space physics** gives plasma parameters, sheaths, a planet's dipole field, the magnetopause, and the fusion triple product.

#### Astronomy and cosmology

- **Stars, light, and exoplanets** works with magnitudes and distances, blackbodies, HR diagrams, the Saha equation, compact objects, and transits.
- **Sky positions and sun paths** gives Julian Dates and sidereal time, where the Sun and Moon are, coordinate conversions, rise and set times, sun-path diagrams, and shadows.
- **Cosmology, galaxies, and telescopes** gives distances and ages in an expanding universe, rotation curves, telescope numbers, and the CCD equation.

### Limits

- The sky tool has no star chart yet, and it does not place the planets.
- Finite-difference levels are accurate to about one part in ten thousand on the default grid. More grid points make them closer to exact.
- Semiconductor densities use Boltzmann statistics, so they are rough for very heavy doping.

## Biology tools

Work molecular biology, genetics, and evolution problems with worked steps, pictures, and tables you can put on the page. Everything works offline and keeps your work on this computer. The tools are for coursework and lab planning, not for clinical or diagnostic use.

![The Biology tools kit on its DNA and RNA sequences tab, with a sequence and its details](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-biology-dark.png)

*Light theme: [kit-biology-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-biology-light.png)*

Open the window from the command palette with **Open the biology tools**, or open one tool directly by its name, such as **Phylogenetic trees**. Each tab answers as you type. **Insert answer**, **Insert equation**, **Insert results table**, and **Insert steps** put that part at the caret, and each picture and table has its own Insert button. **Reset to the example** brings back the worked example.

### Molecular biology

- **DNA and RNA sequences.** Clean, complement, translate, and count a sequence, find open reading frames, motifs, GC windows, and CRISPR guides, and describe mutations.
- **Cloning, PCR, and gels.** Cut a linear or circular sequence with 56 common enzymes or your own, and see the fragments on a virtual gel and a plasmid map. Size bands from a ladder. Report a primer's melting temperatures by the Wallace, salt-adjusted, and nearest-neighbor methods. Find a PCR product and its annealing temperature, and work out oligo concentrations, ligation amounts, and copy numbers.
- **Proteins and peptides.** Mass, isoelectric point, charge curves, extinction coefficients, and hydropathy plots of a protein sequence.
- **Sequence alignment.** Global, local, and semi-global alignment of 2 DNA or protein sequences with the score matrix, and dot plots.

### Genetics

- **Genetic crosses and linkage.** Punnett squares for up to 3 genes, ratios and probabilities, chi-square tests, gene maps from 2- and 3-point crosses, LOD scores, and carrier risk.
- **Population genetics.** Allele frequencies and Hardy-Weinberg tests, selection, mutation, migration, seeded drift runs, effective size, linkage disequilibrium, and heritability.
- **Family, pedigree, and kinship charts.** Type a family as a list to draw a pedigree in the standard symbols and check which inheritance patterns fit. It also works genotype chances, sums relationship coefficients, reads kin types such as FBD (father's brother's daughter) from Ego, lists a line of succession, and draws genograms.

### Evolution

- **Phylogenetic trees.** Build trees from an alignment or a distance matrix by UPGMA or neighbor-joining, with every matrix shown. Score and search trees by parsimony, add seeded bootstrap support, and read, reroot, and ask questions of Newick trees.

### Good to know

- Seeded tools (drift and bootstrap) show their seed. The same seed gives the same result on any computer.
- Reference values name their source under the result, such as the SantaLucia (1998) nearest-neighbor parameters.
- The pattern check in the pedigree tool assumes one gene and no new mutations. Choose incomplete penetrance to let dominant traits skip a generation.

## Life science tools

Work physiology, pharmacology, neuroscience, lab, population, and ecology problems with units and worked steps, then insert the answer into your page.
These tools are new in Beta and are for coursework only: they never give clinical, dosing, or treatment advice.

![The Life science kit on its population dynamics tab, with a population curve](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-life-science-dark.png)

*Light theme: [kit-life-science-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/kit-life-science-light.png)*

### Open the tools

- Open the command palette and choose Open life science tools, or a single tool such as Open physiology calculators.
- The window has a tab for each tool. Use the arrow keys to move between tabs, and the Calculation list to pick a calculation.
- Most answers update as you type. Simulations show a Run button, and each stochastic one has a seed, so the same seed gives the same result.
- Insert puts the answer line, the worked steps, the equation as LaTeX, the result table, or a picture of the plot at the caret.

### Body systems and drugs

- **Physiology calculators**: heart and blood flow (including a beating pressure-volume loop and ventricular-arterial coupling), breathing and oxygen (including the oxygen profile around a capillary in a Krogh cylinder), the kidney, and acid and base. It also covers body fluids, energy use, growth z-scores, and plant water potential.
- **Neurons and excitable cells**: resting and ion potentials, and how a cell charges. Run the classic squid axon model, find a threshold, and test synapses, cables, and nerve speed.
- **Pharmacokinetics and drug response**: drug levels over time after one dose or many. It also finds the area under the curve, scales a dose, fits drug release, and models drug effect.
- **Binding, enzyme, and dose-response fits**: fit enzyme rates, inhibitors, and binding data. Read unknowns off a standard curve, and find an EC50 or a lethal dose.

### Lab and field

- **Bench calculations**: solutions and dilutions, buffers, centrifuge speed, cell counts, plate counts, MOI, growth rates, qPCR, microscopy, and calibration curves.
- **Biodiversity and field sampling**: diversity indices, richness estimates, rarefaction, similarity, quadrats and transects, and mark-recapture.

### Populations and models

- **Population dynamics**: growth models, harvesting, predator and prey, competition, metapopulations, island biogeography, and the logistic map.
- **Life tables and demography**: life tables, fertility rates, Leslie matrices, projections, and population pyramids.
- **Compartment, reaction, and agent models**: epidemic models (SIR and its relatives, and fitting β and γ to case counts), reaction networks, and agent models on grids and networks. Reaction networks run as equations and as seeded random runs.

### Sources and limits

- Each result names its source when it uses published values, such as the Hodgkin-Huxley (1952) rates or the Severinghaus (1979) equation.
- The growth z-score takes L, M, and S from the public-domain CDC 2000 tables, which you look up for the age and sex.
- Fits report standard errors, and the linear plots for enzymes and binding are shown for comparison only.
