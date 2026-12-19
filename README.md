# Integrated Photonic Source and CNOT Circuit (Si₃N₄)

Integrated photonics challenge, exchange semester at Tecnológico de Monterrey (Aug–Dec 2025).
**Author:** Kenet Adrián Martínez Moya (Universidad de los Andes)

## Summary

The project designs the two building blocks of a photonic quantum processor on a Si₃N₄-on-SiO₂
platform:

1. **A heralded photon-pair source.** An inverse-design algorithm searches the waveguide
   cross-section (height × width) for which spontaneous four-wave mixing (SFWM) produces
   signal–idler pairs at a target frequency, with the signal in the telecom C-band (~1.55 µm).
   Candidates must satisfy phase matching and group-delay matching at once; the selected
   geometry is then characterized through its joint spectral amplitude (JSA) and Schmidt
   decomposition.
2. **A linear-optics CNOT gate built from directional couplers.** A six-mode interferometer of
   directional couplers with splitting ratios 1/3 and 1/2 implements a post-selected CNOT in
   dual-rail encoding (success probability 1/9). The network is modeled analytically and its
   couplers and Mach–Zehnder stages are sized and simulated in Ansys Lumerical.

## 1. SFWM source: geometry search

**Mode solving.** `Scripts/Geometria/PRINCIPAL.lsf` sweeps the Si₃N₄ core height, width and
wavelength with Lumerical's FDE solver and stores the fundamental-mode effective index n_eff and
effective area A_eff in HDF5.

| Parameter | Range | Points |
|---|---|---|
| Si₃N₄ height | 0.4 – 0.6 µm | 10 |
| Si₃N₄ width | 0.5 – 1.0 µm | 10 |
| Wavelength | 0.72 – 0.89 µm | 32 |

**Search (`Reto.ipynb`).** For every geometry:

- n_eff(λ) is fitted with a polynomial, giving k(λ) = 2π n_eff / λ and the group delay
  τ(λ) ∝ dk/dω.
- Degenerate-pump SFWM fixes the idler by energy conservation, 1/λ_i = 2/λ_p − 1/λ_s, with the
  pump in 0.72–0.89 µm and the signal in 1.53–1.57 µm.
- The algorithm finds the intersections of the two conditions

```
Δk = 2 k_p − k_s − k_i = 0          (phase matching)
τ_s = −τ_i                          (group-delay matching, relative to the pump)
```

  Their intersection selects a geometry and a pump wavelength that emit at the target signal
  frequency with a nearly separable spectrum.

**Two-photon state.** For the selected point, the JSA is computed to first order as the pump
spectral envelope times the phase-matching function, f(ω_s, ω_i) ≈ α(ω_s + ω_i) · φ(Δk).
An SVD of the normalized JSA gives the Schmidt decomposition: **K = 1.32**, with a leading Schmidt
coefficient of 0.86, close to the single-mode (K = 1) limit needed for heralding pure photons.

## 2. CNOT gate from directional couplers

**Logical design.** The gate acts on two dual-rail qubits (control and target) plus two ancilla
modes: six optical paths in total. Each directional coupler is a 2 × 2 unitary

```
U_BS(η) = [[ √η, i√(1−η) ], [ i√(1−η), √η ]]
```

and the full network is the product of couplers with η = 1/3 (control–target interaction and
ancilla taps) and η = 1/2 (target Hadamard stages). The notebook builds the 6 × 6 mode unitary,
maps two-photon input states through it using matrix permanents, and projects onto the
computational subspace (one photon per qubit). The result reproduces the CNOT truth table with
success probability 1/9; its action on the target is shown on the Bloch sphere. A further cell
propagates the full spectral (Schmidt-mode) state from the source through the network.

**Device design (Lumerical).**

- `Scripts/Acoplador direccional/Principal_AcopladorDireccional.lsf`: FDE even and odd supermodes
  of two coupled guides (width 0.789 µm, height 0.433 µm, gap 0.3 µm) at the pump, signal and
  idler wavelengths. The supermode index difference sets the coupling length L_c and the length
  needed for each splitting ratio η.
- `Scripts/Acoplador direccional/Principal_AD_prop.lsf`: varFDTD propagation at 1.561 µm with
  L = 0.67 × (17.21/2) µm.
- `Scripts/MZI/Principal_MZI_prop.lsf`: Mach–Zehnder built from two couplers, with the arm length
  difference set by the target phase,

```
ΔL = λ φ / (2π Δn),     Δn = 1.6043 − 1.5196
```

  It exports the power in each arm and the output power versus phase.

## Results

**Circuit layout.** Perspective view of the Lumerical design: the waveguide paths and the
directional couplers of the CNOT network on the Si₃N₄/SiO₂ stack.

![Perspective view of the circuit design](resultados/Diseno/Vista_Perspectiva.png)

**Directional coupler, field intensity (varFDTD, λ = 1.561 µm).** Normalized |E|² along the
propagation direction for two coupler lengths.

50:50 splitter (L = 0.5 × 17.21 µm): the input power divides equally between the two output arms.

![Directional coupler as a 50:50 splitter](resultados/Acoplador%20direccional/ampl_1.561_17.21-0.5.png)

Full cross-coupling (gap 0.3 µm, L = 23.262 µm): the power transfers completely to the second
waveguide.

![Directional coupler with full power transfer](resultados/Acoplador%20direccional/ampl_1.561_0.3_23.262-0.74.png)

Power in each arm along the coupler:

![Directional coupler power](resultados/Acoplador%20direccional/pot_separador_1.561_17.21-0.5-0.67.png)

**Mach–Zehnder, field intensity (varFDTD).** |E|² through the MZI built from two 50:50
couplers (η = 1/2): the first coupler splits the input, the arms accumulate the phase difference,
and the second coupler recombines them.

![MZI field intensity with 50:50 couplers](resultados/Mach%20Zehnder/eta_0.5_exp_Long.png)

Output power per arm at φ = π:

![MZI power at phase pi](resultados/Mach%20Zehnder/Comparador%20Potencia%20Pi.png)

`resultados/` also holds propagation videos of the coupler and of the MZI (φ = π, 2π) and plots
for several splitting ratios η (1, 1/2, 1/3).

## Repository layout

```
Reto.ipynb                      SFWM search, JSA and Schmidt decomposition, CNOT network model
Scripts/                        Lumerical scripts (.lsf)
├── Geometria/                  Waveguide cross-section sweep (FDE)
├── Acoplador direccional/      Coupler supermodes (FDE) and propagation (varFDTD)
└── MZI/                        Mach–Zehnder propagation (varFDTD)
resultados/                     Figures, videos and circuit layout (Diseno/)
```

## Requirements and notes

- Python 3 with `numpy`, `scipy`, `matplotlib`, `pandas`, `h5py`.
- Ansys Lumerical MODE (FDE and varFDTD solvers).
- Lumerical project files (`.lms`) and data files (`.h5`) are not included. The scripts expect
  objects named `NUCLEO_Si3N4`, `SiO2`, `Silicio`, `AD`, `FDE` and `varFDTD`.
- The notebook reads data from `Datos_reto/`; one cell uses an absolute path to update.
- All script units are micrometers.
