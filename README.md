# Fruit-Aware Acoustic Classification of Durian Ripeness from Single Knocks

Code, out-of-fold predictions and experiment notebooks for our paper. We classify
durian ripeness (unripe / ripe / overripe) from a single knock with a compact CNN
(~0.32 M parameters). Under 5-fold cross-validation grouped by fruit (3 seeds),
macro-F1 rises from 0.584 to 0.624 over the baseline.

## Contents
- `baseline.ipynb`: baseline CNN
- `improvement_1_loss.ipynb` … `improvement_4_zoom_negative_weighting.ipynb`: cumulative ablation
- `cnn10_head_only.ipynb`, `cnn10_blocks_3_4.ipynb`, `cnn10_all_blocks.ipynb`: pretrained CNN10 comparison
- `data_analysis.ipynb`: dataset analysis
