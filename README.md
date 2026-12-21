# A point-evaluation obstruction to convergence and a finite part for a determinant integral on three copies of SL(2,C)

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · [Hexagon 2612.05489v1](https://hexagonmath.org/2612.05489v1)

Version 1.0.0 includes the submitted main.tex. See the manuscript for proofs and the disclosure of AI assistance. These checks do not establish the theorems.

[Zenodo archive v1.0.0](https://doi.org/10.5281/zenodo.25492694)

## Reproduction

Extract QSPACE-Foundations-P1-v1.0.0.zip. From the extracted directory first run `sha256sum -c SHA256SUMS`. Use Python 3.12 with assertions enabled.

In a fresh virtual environment run `python -m pip install -r requirements.txt` and then `python -EB run.py`. The runner executes nine scripts covering selected formulas, coordinates, quadrature and finite samples. It overwrites logs/, so copy that directory first for comparison. Floating-point output may vary across platforms. Check scripts do not certify convergence of the full integral or uniform estimates.

## License

© 2026 Atsuo Sadahiro. [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Credit the author, provide the license link and indicate changes.
