<div align="center">

# RNA Pair Explorer

**An interactive browser-based tool for exploring paired platelet and exosome-enriched RNA expression in lung adenocarcinoma.**

[Open the explorer](https://huaichao2018.github.io/RNAPairExplorer/)

</div>

---

## Overview

Platelets and circulating extracellular vesicle fractions provide complementary sources of RNA for liquid-biopsy research. RNA Pair Explorer is an interactive companion to a multilayer RNA network study of lung adenocarcinoma. It allows users to inspect relationships between selected RNAs within the same biological fraction and across paired platelet and exosome-enriched samples.

The explorer is designed for transparent, participant-level exploration. It brings the study expression matrices, analysis routines, and visualization interface together in a single HTML file, so it can be opened locally or hosted as a static website without a server, database, package installation, or build process.

## What you can do

- **Explore within-fraction relationships:** select two RNAs from the platelet or exosome-enriched fraction.
- **Explore cross-fraction relationships:** compare platelet RNA X with exosome-enriched RNA Y using matched participants.
- **Choose a correlation method:** Pearson, Spearman, or Kendall's tau-b.
- **Inspect study examples:** use the built-in shortcuts for the manuscript's selected RNA pairs, including the Table 3 examples.
- **View participant-level data:** inspect the paired expression values used in each calculation.
- **Export results:** save scatterplots as SVG and paired values/results as CSV.
- **Upload a local matrix:** imported matrices are processed in the browser and are not uploaded to a server or included in sharing links.

## Study data

The embedded study dataset contains two expression matrices:

| Fraction                  | miRNA |   mRNA | circRNA | lncRNA |  Total |
| ------------------------- | ----: | -----: | ------: | -----: | -----: |
| Platelets                 | 1,101 | 11,747 |     172 |  1,003 | 14,023 |
| Exosome-enriched fraction |   217 |  5,170 |       — |      — |  5,387 |

Six participants are represented in the paired data:

- **H01–H03:** healthy controls
- **L01–L03:** participants with lung adenocarcinoma (LAC)

The same participant codes are used across fractions to preserve the within-participant pairing required for cross-fraction analyses. The downloadable participant-level rows contain processed expression values on the study scales; they are not raw sequencing reads. Group means are displayed separately and should not be used for participant-level correlation analyses.

## Analysis and statistical notes

### Correlation analysis

For a selected RNA pair, the explorer calculates the requested correlation using the available participant-level observations:

- **Pearson's r** for linear association;
- **Spearman's ρ** for rank-based monotonic association;
- **Kendall's τ-b** for rank association with tie adjustment.

The interface reports the healthy-group, LAC-group, and pooled coefficients, together with the signed difference between the LAC and healthy coefficients. A coefficient that cannot be estimated is reported as `N/A`.

### Group comparison

The two-sided group-comparison procedure evaluates the absolute difference between the LAC and healthy correlation coefficients across the 20 possible assignments of six participants into two groups of three. When all assignments are valid, the minimum attainable P value is 0.10. If one or more assignments produce an undefined coefficient, the number of valid assignments should be considered when interpreting the result.

The pooled coefficient is descriptive and does not replace the group-specific estimates.

### Archived multiple-testing results

Archived Benjamini–Hochberg (BH)-adjusted P values and INDEED flags are available only for the predefined within-fraction Pearson analyses in the fixed, preselected networks:

| Analysis family          | Tested RNA pairs | Candidate pairs |
| ------------------------ | ---------------: | --------------: |
| Platelet network         |            5,995 |             326 |
| Exosome-enriched network |            1,770 |             114 |

The two analysis families were adjusted separately. These archived results do not extend to arbitrary user-selected pairs, other correlation methods, or cross-fraction analyses. Such additional analyses are exploratory and are not accompanied by multiple-testing adjustment.

## Important considerations

- Each study group contains only **three participants**. Correlation estimates are therefore highly sensitive to individual observations and should be interpreted cautiously.
- The exact group-comparison procedure has limited resolution: when all 20 assignments are valid, its minimum two-sided P value is 0.10.
- Exploratory correlations are not evidence of a regulatory relationship, causal interaction, or diagnostic performance.
- The explorer is intended for research exploration and visualization. Results should be independently checked and interpreted in the context of the study design.

## Run locally

No installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Select the RNA fraction, RNA pair, and correlation method.
4. Inspect the calculated coefficients, participant-level values, and plot.
5. Export the plot or result table when needed.

The application is self-contained. Its study matrices and JavaScript analysis code are embedded in `index.html`; it does not need to retrieve data or scripts from an external server.

## Deploy with GitHub Pages

This repository can be hosted as a static GitHub Pages site.

1. Keep `index.html`, `README.md`, and `.nojekyll` in the repository root.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and the `/(root)` folder, then save.
5. After deployment, open the Pages URL shown by GitHub.

No build step, backend service, or database is required.

> **Data-sharing notice:** A public GitHub Pages deployment also makes the participant-level expression data embedded in `index.html` publicly accessible. Confirm that the study's ethics approval, consent conditions, and data-sharing policy permit public distribution before publishing the repository.

## Repository contents

```text
RNA-Pair-Explorer/
├── index.html     # Self-contained application, study data, and analysis code
├── README.md      # Project overview and documentation
└── .nojekyll      # Disables Jekyll processing on GitHub Pages
```

## Citation

If you use this explorer or its embedded study data in academic work, please cite the associated study. Add the full bibliographic reference or DOI here when the publication details are finalized.

## Contact

For questions about the explorer, study data, or methodological details, please contact the corresponding study authors.
