# Phantom Organs: Measuring and Flagging Hallucinated Segmentations in Low-Label Abdominal CT

Organ segmentation models are usually judged by Dice. Dice is mostly computed on slices where the organ is present, so it says little about a different kind of error: the model drawing the organ on a slice where it does not exist. In this project I call these masks **phantom organs** and measure them directly.

The study uses spleen segmentation on abdominal CT and asks three questions:

1. **How often does a segmentation model hallucinate the organ**, and does this change when only a few labelled scans are available?
2. **Can the model's own uncertainty flag these phantom masks** (Monte Carlo dropout entropy and variance, softmax confidence)?
3. **Does a simple organ-presence check reduce them**, and what does it cost in Dice?

## Data

[Medical Segmentation Decathlon](http://medicaldecathlon.com/), Task09 Spleen: 41 labelled portal-venous abdominal CT volumes (3,650 axial slices, 1,050 of them containing spleen). CT intensities are clipped to an abdominal window (-200 to 250 HU) and slices are resized to 160 x 160.

The split is at patient level. 10 patients are held out for testing and never used in training. The other 31 form the training pool.

## Method

* **Model.** A 2D U-Net (4 levels, 32 base channels, about 1.9M parameters) with dropout in the decoder. A small **presence head** on the bottleneck predicts whether the slice contains spleen. Mask and presence are trained together (Dice + BCE for the mask, BCE for presence).
* **Label budgets.** 2, 5, 10 or all 31 labelled training volumes, with 3 seeds each (12 runs). Every run uses the same number of updates (2,500 steps, batch 16), so smaller budgets see their slices more often. Slices are sampled uniformly, so organ-free slices appear in their natural proportion.
* **Two readings of the same model.** *Plain* ignores the presence head. *Gated* blanks any slice whose presence probability is below 0.5. Because both come from the same trained model, the comparison is not affected by training noise.
* **Test-time uncertainty.** 8 Monte Carlo dropout passes per slice. The mean gives the prediction; the spread gives entropy and variance.

### Metrics

| Metric | What it measures |
|---|---|
| 3D Dice | overlap with the true spleen, per test patient |
| Hallucination rate | share of organ-free slices where the model predicts a mask of at least 10 pixels |
| Phantom components | 3D connected pieces of the prediction that never touch the true spleen |
| Missed organ slices | share of spleen-containing slices where the model predicts nothing |
| Detection AUROC | among slices with a predicted mask, how well a score separates phantom slices from real ones |

Confidence intervals are 95% bootstrap intervals over the 10 test patients (seeds averaged per patient first).

## Results

### Accuracy and hallucination

| Labelled scans | Model | Dice | Hallucination rate | Phantom components / patient | Missed organ slices |
|---:|:--|:--|:--|:--|:--|
| 2 | plain | 0.651 [0.557, 0.740] | 7.9% [4.2, 12.1] | 2.63 [1.33, 4.40] | 20.6% [11.2, 30.2] |
| 2 | gated | 0.590 [0.492, 0.693] | 3.4% [1.8, 5.3] | 1.43 [0.93, 2.00] | 35.7% [24.7, 45.2] |
| 5 | plain | 0.833 [0.755, 0.897] | 8.2% [3.8, 13.5] | 1.63 [0.93, 2.47] | 8.8% [3.1, 16.9] |
| 5 | gated | 0.776 [0.684, 0.850] | 3.0% [0.7, 6.1] | 0.80 [0.40, 1.27] | 26.1% [14.7, 38.2] |
| 10 | plain | 0.898 [0.873, 0.923] | 3.1% [1.2, 5.4] | 1.30 [0.73, 1.93] | 9.1% [5.3, 12.8] |
| 10 | gated | 0.787 [0.691, 0.868] | 1.2% [0.2, 2.9] | 0.93 [0.53, 1.40] | 27.7% [17.0, 39.5] |
| 31 | plain | 0.932 [0.908, 0.952] | 3.8% [1.4, 6.8] | 1.23 [0.53, 2.23] | 5.4% [2.6, 9.1] |
| 31 | gated | 0.934 [0.913, 0.951] | 2.2% [0.5, 4.7] | 0.80 [0.27, 1.57] | 7.8% [4.0, 11.8] |

![Dice, hallucination rate and phantom components against the number of labelled scans](figures/dice_vs_hallucination.png)

### Effect of the presence gate (gated minus plain, paired per patient)

| Labelled scans | Dice | Hallucination rate | Phantom components |
|---:|:--|:--|:--|
| 2 | -0.062 [-0.108, -0.020] | -4.5 pts [-7.6, -1.7] | -1.20 [-2.53, -0.33] |
| 5 | -0.058 [-0.099, -0.016] | -5.2 pts [-8.0, -2.9] | -0.83 [-1.33, -0.40] |
| 10 | -0.111 [-0.198, -0.043] | -1.9 pts [-3.7, -0.6] | -0.37 [-0.67, -0.13] |
| 31 | +0.002 [-0.003, +0.006] | -1.6 pts [-3.3, -0.4] | -0.43 [-0.73, -0.13] |

### Detecting phantom slices (AUROC, plain model)

| Labelled scans | Confidence | MC entropy | MC variance | Presence head | Phantom / predicted slices |
|---:|:--:|:--:|:--:|:--:|:--:|
| 2 | 0.792 | 0.807 | 0.730 | 0.812 | 144 / 681 |
| 5 | 0.840 | 0.845 | 0.777 | 0.807 | 129 / 724 |
| 10 | 0.878 | 0.889 | 0.803 | 0.797 | 58 / 690 |
| 31 | 0.896 | 0.928 | 0.854 | 0.917 | 74 / 738 |

### Examples

Organ-free slices from one test patient where the 2-scan model drew a spleen. The red outline is the predicted mask; the bottom row shows the mean probability. The presence head gave these slices a probability of 0.00, so the gate removes them.

![Phantom spleen masks on organ-free slices](figures/phantom_examples.png)

## Findings

1. **Good Dice does not mean no hallucination.** Dice rose from 0.651 with 2 labelled scans to 0.932 with all 31. Even the best model still drew spleen on 3.8% of organ-free slices and left about 1.2 phantom components per patient.
2. **Fewer labels mean more phantoms.** Phantom components fell from 2.63 per patient (2 scans) to 1.23 (31 scans). The hallucination rate was about 8% with 2 or 5 scans and 3 to 4% with 10 or more.
3. **Uncertainty can flag phantom slices.** MC-dropout entropy separated phantom slices from real ones with AUROC 0.807 (2 scans) to 0.928 (31 scans). Entropy was slightly higher than plain confidence at every budget, but the gap was small (0.005 to 0.032) and was not tested for significance. Variance was the weakest score.
4. **The presence gate helps, but not for free.** It lowered hallucination and phantom components at every label budget (all intervals below zero). With all 31 scans it did so with no Dice cost. With 2 to 10 scans it also removed real organ slices (missed organ slices rose by 15 to 19 points), so Dice dropped by 0.06 to 0.11.

## Limitations

* One organ, one public dataset from a single source, and a 2D network rather than 3D.
* Only 10 test patients, so the confidence intervals are wide.
* A phantom mask smaller than 10 pixels is not counted.
* MC dropout is one of several uncertainty methods; ensembles or test-time augmentation were not tested.
* The gate threshold (0.5) was fixed in advance and not tuned.

## How to run

Open `Phantom_Organs_CT_Segmentation_Hallucination.ipynb` in Google Colab, select a T4 GPU and run all cells. The notebook downloads the dataset (about 1.5 GB, no login needed), runs all 12 experiments (about 3 minutes each on a T4) and writes the tables, figures and `results.md`. Results are saved after every run, so the experiment cell can be re-run after a disconnect and it will continue where it stopped.

```
├── Phantom_Organs_CT_Segmentation_Hallucination.ipynb
├── README.md
└── figures/
    ├── dice_vs_hallucination.png
    └── phantom_examples.png
```

**Tools:** Python, PyTorch, NiBabel, SciPy, scikit-learn, Matplotlib

## Dataset citation

Antonelli, M. et al. The Medical Segmentation Decathlon. *Nature Communications* 13, 4128 (2022).
Simpson, A. L. et al. A large annotated medical image dataset for the development and evaluation of segmentation algorithms. arXiv:1902.09063 (2019).
