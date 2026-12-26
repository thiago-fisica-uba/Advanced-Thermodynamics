# Advanced Thermodynamics

Computational solutions in Python to the problem guides of *Temas avanzados de termodinámica y física estadística*
(Advanced Topics in Thermodynamics and Statistical Physics), Facultad de Ciencias Exactas y Naturales, Universidad
de Buenos Aires (FCEN-UBA), second semester of 2026.

The course goes from probability theory and path integrals to the thermodynamics of small and quantum systems:
available work, information entropy, fluctuation theorems, density matrices, quantum work and quantum heat engines.
The repository contains one notebook for each of the eight problem guides, saved with its outputs. The notebooks cover
the exercises that ask for a computation and those in which a simulation or a numerical calculation tests the
analytical result.

Each exercise has a short statement, the derivation, the code and a discussion of the output. The closed-form results are
compared with a calculation that does not use them, such as a simulation, a quadrature, the integration of the equations
of motion or an exact diagonalization. Monte Carlo results have fixed seeds and are reported with their standard errors.

## Problem guides

| Guide | Contents | Main result |
|---|---|---|
| [1. Probability](Guides/guide_1_probability.ipynb) | Scattering by a paraboloid, sums of random steps, inverse transform method, isotropic directions, law of large numbers and central limit theorem | The width of the average of N steps falls as N^(-1/2) for Gaussian steps and does not change for Cauchy steps. A uniform beam on a paraboloid gives the angular dependence of Rutherford scattering |
| [2. Path integrals](Guides/guide_2_path_integrals.ipynb) | Classical action from a discretized path, Feynman checkerboard, oscillator with variable frequency, perturbative expansion, influence functional | The formula for the number of checkerboard paths with a given number of corners agrees with the enumeration of all 32766 paths of up to 14 steps. At long times and low velocity the positive-energy combination of the kernels tends to the free propagator, up to the phase of the rest energy |
| [3. Entropy and available work](Guides/guide_3_entropy_and_available_work.ipynb) | Maximum work with reservoirs and finite bodies, engine with infinitesimal cycles, engines with several reservoirs, Otto cycle | An engine run cycle by cycle between two bodies with temperatures in the ratio 4:1 tends to an efficiency of 0.5, against 0.75 for reservoirs at the initial temperatures |
| [4. Entropy and information](Guides/guide_4_entropy_and_information.ipynb) | Entropies of three dice, value of information in roulette, Markov sources, entropy of English and Spanish texts, Landauer's principle | From single characters, pairs and triplets, English has 4.09, 3.32 and 2.72 bits per character, and Spanish 3.97, 3.03 and 2.57 |
| [5. Classical work relations and molecular motors](Guides/guide_5_work_relations_and_molecular_motors.ipynb) | Langevin and Fokker-Planck equations, thermal noise in an RLC circuit, Jarzynski and Crooks relations, flashing ratchet | The forward and reverse work distributions of a dragged mass cross at 3.750(3) k_BT, where the free energy difference is 3.75 k_BT |
| [6. Density matrix and von Neumann entropy](Guides/guide_6_density_matrix_and_von_neumann_entropy.ipynb) | Atom-field entanglement, strong subadditivity, thermal path integrals, anharmonic oscillator, two-mode squeezed state, Landauer erasure | Strong subadditivity holds for 60000 random three-qubit states. The excess heat of an erasure with N bath qubits falls as 1/N |
| [7. Quantum thermodynamics](Guides/guide_7_quantum_thermodynamics.ipynb) | Work statistics of a driven spin, work measurement with an ancilla, sudden quench, dissipated work and relative entropy | The dissipated work equals k_BT times a relative entropy. For a quench that turns the field by a right angle and keeps its strength, half of it comes from coherences at high temperature, and that fraction vanishes at low temperature |
| [8. Quantum engines](Guides/guide_8_quantum_engines.ipynb) | Otto cycle of an oscillator, efficiency at maximum power, quantum friction and shortcuts to adiabaticity, coupled spins, engine driven by measurement | Two coupled spins reach an efficiency of 0.650, above the value 0.5 of the uncoupled cycle and below the Carnot limit of 0.95 |

The text files used in Guide 4 are described in [Guides/data](Guides/data/README.md). The Spanish translation of
*Moby Dick* used in the course is not included, and *Don Quijote* takes its place as the Spanish text.

## Running the code

The notebooks were executed with Python 3.13 and the versions listed in `requirements.txt`. Each one runs in under a
minute.

```
pip install -r requirements.txt
jupyter notebook
```

## References

1. E. Calzetta, *Temas avanzados de termodinámica* [Advanced Topics in Thermodynamics], course text, FCEN-UBA.
2. H. B. Callen, *Thermodynamics and an Introduction to Thermostatistics*, 2nd ed., Wiley, 1985.
3. R. P. Feynman and A. R. Hibbs, *Quantum Mechanics and Path Integrals*, McGraw-Hill, 1965.
4. A. Peres, *Quantum Theory: Concepts and Methods*, Kluwer, 1993.
5. P. Strasberg, *Quantum Stochastic Thermodynamics*, Oxford University Press, 2022.

Further references are listed at the end of the notebooks that use them.

## Authorship

Author: Corte, Thiago. The exercise statements are course material, restated in English.
