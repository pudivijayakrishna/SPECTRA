# SPECTRA: Spectral–Path Evidence Learning for Link Prediction

Code for the paper *"SPECTRA: Learning Complementary Local, Path, Role and Spectral Evidence for Link Prediction in Complex Networks"* (Vijaya Krishna Pudi, Hemantha Kumar Kalluri).

SPECTRA is a topology-based link prediction method. It describes each candidate node pair with 22 structural features in five groups:

- **Local:** CN, AA, RA, JC
- **Path:** L3 and walks of length 3
- **Roles:** degree, betweenness, PNEL brokerage, clustering
- **Diffusion:** lazy random walk at t = 1, 4, 16, 64
- **Spectral position:** cosine on leading eigenvectors

It combines them with gradient-boosted trees trained only on links hidden inside the training graph, so the test links are never seen during training. The repository also includes **PNEL** (Path–Neighbour Evidence Ladder) and a full re-implementation of the **AAB** baseline (betweenness-centrality-based Adamic–Adar similarity).

## Datasets

The ten networks used in the AAB study: karate, polbooks, netscience, celegans, polblogs, openflights, power, GrQc, dmela and LastFM.

They come from the [Network Repository](https://networkrepository.com) and [SNAP](https://snap.stanford.edu/data/) . Place the files in a `data/` folder next to the notebook:

```
data/
  soc-karate.mtx
  polbooks.mtx
  ca-netscience.mtx
  bio-celegans.mtx
  web-polblogs.mtx
  inf-openflights.edges
  power.mtx
  ca-GrQc.mtx
  bio-dmela.mtx
  lastfm_asia_edges.csv
```

## Requirements

Python 3.10 or later.

```bash
pip install numpy scipy pandas networkx python-igraph scikit-learn xgboost gensim joblib openpyxl torch torch_geometric
```

## Usage

1. Open `SPECTRA_complete_with_SEAL.ipynb`.
2. Set the options in the configuration cell (datasets, seeds, split ratios, number of parallel jobs).
3. Run all cells.
4. Results (CSV tables, per-split metrics and a summary report) are written to the output folder named in the configuration cell.

Evaluation:

- **Splits:** 80:20, 90:10 and 70:30 random edge splits, 30 seeds each.
- **Metrics:** AUROC and AUPR (trapezoidal).
- **Negative sampling:** three protocols — all non-edges, degree-corrected 1:10 and random 1:1.
- **Statistics:** paired Wilcoxon tests with Holm correction, and Friedman mean ranks.

## Main results (80:20, all non-edges)

| Method | AUROC range | 
|---|---|
| SPECTRA_auto | 0.809 – 0.990 | 
| AAB | 0.562 – 0.961 |

SPECTRA_auto is significantly better than AAB on the same splits on all ten networks, under both uniform and degree-corrected sampling.

## Base paper

Baswani, M.R. et al. *Betweenness centrality-based Adamic–Adar similarity for link prediction in complex networks.* Scientific Reports 16, 40505 (2026). https://doi.org/10.1038/s41598-026-69107-z

## License

MIT
