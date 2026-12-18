# Classical 1D Ising Model (Metropolis Monte Carlo)

A simple Python simulation of the one-dimensional Ising model, checked against the exact analytic result. It is the first step of a project comparing classical Monte Carlo and quantum simulation of the Ising model.

![Energy per spin vs temperature](ising_1d_energy.png)

*Energy per spin against temperature for a ring of N = 20 spins (J = k_B = 1). Points: Metropolis Monte Carlo. Line: exact finite-size result.*

## The model

N spins `s_i = ±1` sit on a ring (the last spin is a neighbour of the first). The energy is

```
E = -J * Σ s_i * s_(i+1)
```

With `J > 0`, neighbouring spins prefer to point the same way. At low temperature the spins line up (energy per spin near `-J`); at high temperature heat makes them random (energy per spin near 0).

**Units:** `J = k_B = 1`, so temperature `T` is measured in units of `J/k_B`. It is not in kelvin.

## The method: Metropolis algorithm

1. Start from random spins.
2. Pick a random spin `i` and compute the energy change `dE` if it were flipped. Only its two neighbours matter: `dE = 2 J s_i (s_(i-1) + s_(i+1))`.
3. If `dE <= 0`, flip it. Otherwise flip it with probability `exp(-dE / T)`.
4. Repeat. `N` attempts make one *sweep*.
5. Discard the first sweeps (*warm-up*), while the system settles away from its random start, then average the energy over the remaining sweeps.

## Results

For N = 20, T = 3.0 (20,000 sweeps, first 1,000 discarded):

| | Energy per spin |
|---|---|
| Simulation | -0.3236 |
| Exact (N = 20 ring) | -0.3215 |
| Exact (N → ∞), `-J tanh(J/T)` | -0.3215 |

The temperature scan (T = 0.5 to 4.0) is shown in the figure above.

### Exact result used for comparison

For a ring of N spins, with `t = tanh(J/T)`:

```
E / N = -J * (t + t^(N-1)) / (1 + t^N)
```

As N → ∞ this tends to `-J tanh(J/T)`. At low temperature the finite-size ring differs visibly from the infinite-chain value, which is why the figure compares against the N = 20 formula.

## Files

| File | Description |
|---|---|
| `ising_classical_1D.py` | Commented script: simulation, exact comparison, plot |
| `ising_1d_energy.png` | Figure produced by the script |

## Run it

```bash
pip install numpy matplotlib
python ising_classical_1D.py
```

It prints the simulated and exact energies at the chosen `T`, then saves `ising_1d_energy.png`. Change `N`, `J`, `T`, `sweeps` and `warmup` at the top of the file.

## Notes

- A smooth energy curve is consistent with the known absence of a finite-temperature phase transition in 1D; the exact solution is what proves it.
- The random number generator is seeded (`default_rng(1)`), so results are reproducible.

## Next

- Classical 2D Ising model, which has a phase transition near `T ≈ 2.269 J/k_B`
- Quantum (transverse-field) Ising model with Qiskit
