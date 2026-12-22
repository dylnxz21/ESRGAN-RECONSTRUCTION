# Brain MRI Super-Resolution using ESRGAN

This repository contains an experimental pipeline for brain MRI super-resolution using a simulated low-resolution acquisition and an ESRGAN-style refinement network.

The work was developed as part of a research internship at the University of Messina on synthetic MRI generation and super-resolution techniques.

> **Research scope:** The final reported experiment used one simulated T1-weighted BrainWeb volume. It is a technical feasibility experiment, not a clinical validation study.

## Objective

Investigate whether a deep-learning refinement model can improve the similarity of a degraded brain MRI volume to its high-resolution reference, compared with bicubic interpolation.

## Data and degradation

- **Dataset:** BrainWeb simulated brain MRI.
- **Modality in the final reported experiment:** T1-weighted MRI.
- **Reference volume shape:** 181 × 217 × 181 voxels.
- **Simulated through-plane degradation:** voxel scaling (1, 1, 4), producing a low-resolution volume of 181 × 217 × 45 voxels.
- **Noise standard deviation:** 30.
- The UniRes forward model was used to simulate the low-resolution acquisition.
- The final experiment generated 181 paired 2D slices.

The T2 and proton-density modalities were explored in earlier project work, but the final quantitative results below refer to the T1 experiment only.

## Reconstruction method

The pipeline first resizes the low-resolution slices to the reference dimensions using bicubic interpolation. A scale-1 RRDBNet then refines the interpolated images; it does not perform a direct 4× spatial upsampling.

The generator uses:
- 8 Residual-in-Residual Dense Blocks (RRDBs)
- 64 feature channels
- 32 growth channels

Training configuration for the final reported experiment:
- 50 epochs of generator L1 pretraining
- 200 epochs of adversarial fine-tuning
- Pixel loss weight: 1.0
- GAN loss weight: 0.005
- Perceptual loss weight: 0.05
- VGG19 features for perceptual loss
- Google Colab with an NVIDIA T4 GPU

## Final reported quantitative results

Metrics were calculated on normalized images in the range [0, 1]. PSNR used a data range of 1. SSIM was calculated slice-by-slice and averaged across the 181 slices.

| Method | MSE ↓ | PSNR (dB) ↑ | SSIM ↑ |
|---|---:|---:|---:|
| Bicubic interpolation | 0.009644982 | 20.15699 | 0.392599 |
| ESRGAN refinement | 0.002297341 | 26.38775 | 0.846002 |

Compared with bicubic interpolation, the ESRGAN-refined result achieved:
- **76.2% lower MSE**
- **6.23 dB higher PSNR**
- **0.4534 higher SSIM**

These results indicate improved numerical similarity and structural similarity to the reference volume in this experiment. They do not establish improved diagnostic accuracy or clinical benefit.

## Important limitations

- The final experiment used a single simulated subject/volume.
- Training patches and evaluation slices came from the same volume; there was no independent subject-level test set. The reported metrics therefore do not demonstrate generalization to unseen subjects.
- The model processes 2D slices and does not explicitly enforce consistency between adjacent slices.
- VGG19 perceptual features were developed for natural images and may not fully represent MRI-specific anatomical fidelity.
- Adversarial methods can generate plausible-looking details that are not supported by the acquired data (hallucinations). Visual sharpness alone is not evidence of anatomical correctness.
- The data are simulated, not real clinical scans, and no radiologist or downstream diagnostic evaluation was performed.

## Future work

1. Build subject-level training, validation, and independent test splits using multiple MRI volumes.
2. Validate on real MRI data from appropriately governed datasets.
3. Investigate 3D or 2.5D architectures to improve inter-slice consistency.
4. Compare against additional interpolation and deep-learning baselines.
5. Explore MRI-specific perceptual objectives and assess hallucination risk.
6. Conduct expert review and downstream-task evaluation before making any clinical claims.

## Repository structure

```text
.
├── images/
├── notebooks/
├── README.md
└── requirements.txt
```

See the notebook in `notebooks/` for the implementation currently tracked in this repository. Ensure that the notebook is synchronized with the final reported run before treating it as an exact reproduction of the metrics above.

## References

- Wang, X. et al. (2018). *ESRGAN: Enhanced Super-Resolution Generative Adversarial Networks.*
- BrainWeb. *Simulated Brain Database.*

## Author

Shami Robin Dylan  
University of Messina, Italy
