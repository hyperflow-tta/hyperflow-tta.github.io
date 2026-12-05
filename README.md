# HyperFlow project page

Research project page for **HyperFlow: Gradient-Free Test-Time Adaptation for Cross-Domain Few-Shot Classification** (NeurIPS 2026).

Authors: Donggyun Kim, Chanwoo Kim, Seunghoon Hong · KAIST School of Computing.

## Website

This repository is a buildless static site for GitHub Pages. Publish from the `main` branch, `/ (root)`. `.nojekyll` preserves the static assets without Jekyll processing.

- `index.html`: paper metadata, abstract, method, results and citation
- `style.css`: responsive styles
- `app.js`: figure enlargement and BibTeX copy
- `assets/`: vector figures, equation source and the supplied poster PDF

Preview with `python3 -m http.server 8766` from the repository root.

The separate Cross-Domain Few-Shot Classification benchmark section has been removed. Accuracy–compute, memory, ODE ablation, and backbone/PEFT results remain.

The Poster button links to the supplied `HyperFlow_NeurIPS2026_Poster_v2.pdf`, unchanged. The integral equation uses the LaTeX source of workflow panel 4. Intermediate FLOPs-budget accuracies are digitized to approximately 0.1 percentage point; endpoints and costs follow the paper tables.

The arXiv button links to https://arxiv.org/abs/2504.15323. The adjacent PDF button serves the supplied `arXiv_NeurIPS2026.pdf` unchanged.

The arXiv button uses the official dark-background SVG wordmark from https://arxiv.org/static/base/1.0.1/images/arxiv-logo-primary-light.svg.
