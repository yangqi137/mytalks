# Correlated Topology — annual project report (2026)

English backup edition. The main edition is the Chinese version (`correlated-topology-2026.pdf` / `.tex`).

English Beamer slides, 16:9, 21 pages, designed for a 20-minute talk to a strongly correlated experimental audience. Pages 11–13 contain the complete classification tables (I and II) and can be shown on demand.

## Build

Run XeLaTeX twice (or use LaTeXmk):

```bash
xelatex correlated-topology-2026-en.tex
xelatex correlated-topology-2026-en.tex
```

The included English PDF is already compiled. The deck uses Fira Sans for text and Fira Math for all mathematics (fully sans-serif), with a custom clean theme.

## Timing guide

- Overview: 1.5 min
- Diagnosis (fidelity strange correlators): 4 min
- Classification (average crystalline topological superconductors): 4 min
- Computation (real-space free-fermion topology / materials search): 4 min
- Certification (NGA bootstrap: algorithm, iteration, benchmark): 4.5 min
- References: 2 min

## Notes

- The NGA paper is **arXiv:2609.25834** (Xu-Cheng Wang and Yang Qi). The arXiv identifier 2608.08042 is a different paper.
- `assets/fsc-dw.png` is adapted from J.-H. Zhang, Y. Qi, and Z. Bi, Sci. Bull. **71**, 688 (2026). The table images are cropped from S. Srinivasan, J.-H. Zhang, Y. Qi, and Z. Bi, Phys. Rev. B **114**, 014202 (2026). All other diagrams are original TikZ drawings, apart from the Fudan University logo.
- Talk source: `correlated-topology-2026-en.tex`.
