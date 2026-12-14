# CTQW as a Probe of the Mott Crossover in the 1D Fermi-Hubbard Model
A classical simulation study using continuous-time quantum walks on the 
one-body density matrix to probe the Mott crossover.

## Motivation
This work is motivated by a recent paper:
Shah Ishmam Mohtashim, Manas Sajjan, Sabre Kais (2026),
*Continuous-time quantum-walk centrality for protein residue interaction networks*

This study applies the CTQW centrality framework to a physically derived 
graph: the one-body density matrix (OBDM) of the Hubbard ground state
and shows how CTQW observables change as U/t varies.

## Methods
| Step | Tool | Key quantity |
|------|------|-------------|
| Exact diagonalization | QuSpin | Ground state \|GS⟩ |
| OBDM construction | QuSpin + NumPy | ρ_ij = ⟨GS\| c†_i c_j \|GS⟩ summed over spin |
| CTQW centrality | NumPy (spectral decomp.) | Long-time avg. occupation π_j |
| Classical eigenvector centrality | NumPy | Leading eigenvector of ρ |
| Spectral gap | NumPy | λ_1 − λ_2 of ρ |

## Key Results
L=6, half filling, open chain, U/t = 0.5-16:
- The nonzero off-diagonal OBDM elements decrease as U/t increases.
- The gap between the two largest OBDM eigenvalues peaks near U/t ≈ 6-8. It vanishes in both limits, so the peak alone is not a Mott signature.
- CTQW and eigenvector centrality both rank the central sites highest.

## Notebooks
- `ctqw_corrected.ipynb` — ED, OBDM construction, CTQW analysis, all plots

## Requirements
pip install quspin numpy scipy matplotlib

## References
Shah Ishmam Mohtashim, Manas Sajjan, Sabre Kais (2026),
*Continuous-time quantum-walk centrality for protein residue interaction networks*
