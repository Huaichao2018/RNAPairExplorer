# RNA Pair Explorer

An English-language companion to the multilayer RNA network study of lung adenocarcinoma. Open index.html directly or use the hosted page. All data and calculations are included in this file.

## Study data

The page includes the two complete expression matrices used by this explorer. H01–H03 are healthy controls and L01–L03 are participants with lung adenocarcinoma. Each code links the same individual across fractions. The six participant rows are publicly downloadable. These are processed expression values on the study scales, not raw sequencing reads. Group means are provided separately and are unsuitable for individual-level correlation.

| Fraction | miRNA | mRNA | circRNA | lncRNA | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Platelets | 1,101 | 11,747 | 172 | 1,003 | 14,023 |
| Exosome-enriched fraction | 217 | 5,170 | — | — | 5,387 |

## Analysis

Select two RNAs in one fraction, or compare platelet X with exosome-enriched Y for matching participants. Choose Pearson, Spearman or Kendall tau-b. Use Pearson and the Table 3 shortcuts for the six manuscript pairs. Export the scatterplot as SVG or the paired values and results as CSV. Imported matrices are processed locally and excluded from sharing links.

Coefficients and group differences have explicit signs, e.g. r = −0.971094 and r = +0.927200. N/A indicates an undefined estimate.

The two-sided test compares the absolute difference between the LAC and healthy coefficients over 20 possible assignments. The minimum P is 0.10 when all assignments are valid. When a coefficient is undefined, inspect the reported number of valid assignments. The pooled coefficient is descriptive. Each group contains only three participants.

Archived BH-adjusted P values and INDEED flags are available only for within-fraction Pearson tests in the fixed preselected networks, covering 5,995 platelet pairs (326 candidates) and 1,770 exosome-enriched pairs (114 candidates). The two families were adjusted separately. Other queries, including cross-fraction analyses, are exploratory with no multiple-testing adjustment. Associations do not establish regulation or diagnostic performance.

## GitHub Pages

Extract this package. Put index.html, .nojekyll and README.md in the root of the publishing branch. Under Settings → Pages choose Deploy from a branch, select main and /(root), then save. No build step or external services are required. A public deployment distributes the embedded participant-level expression data.
