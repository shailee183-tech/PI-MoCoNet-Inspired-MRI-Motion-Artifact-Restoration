# Experiment 4 — MRI Motion-Artifact Restoration

A simplified PI-MoCoNet-inspired MRI restoration experiment implemented in PyTorch.

## Repository contents

- `notebooks/Experiment_4_PI_MoCoNet.ipynb` — executed Colab notebook.
- `reports/Experiment_4_MRI_Restoration_Report.docx` — technical research report.
- `results/Final_Five_Model_Comparison_Corrected.csv` — corrected five-method test summary (176 slices).
- `figures/` — metric comparison plots, training/validation loss plot, and visual comparison preview when available.
- `src/` — reserved for reusable Python modules extracted from the notebook.

## Experiment summary

- Input: single-channel 2D MRI slices, 64 × 96.
- Subject split: 14 training, 2 validation, 4 test subjects.
- Slice counts: 616 training, 88 validation, 176 test.
- PI-MoCoNet-inspired model: 1,032,898 parameters; 20 epochs.
- Best reported model in the five-way comparison: Direct U-Net.
- Metrics: RMSE, PSNR, SSIM.

## Final test-set results

| Method | RMSE ↓ | PSNR (dB) ↑ | SSIM ↑ |
|---|---:|---:|---:|
| Corrupted Input | 0.04683 | 28.24552 | 0.79154 |
| Direct U-Net | 0.02688 | 33.00281 | 0.95843 |
| Residual U-Net | 0.02694 | 32.67240 | 0.91502 |
| PI-MoCoNet | 0.05060 | 25.95792 | 0.58445 |
| PI-MoCoNet Blended | 0.04324 | 27.98402 | 0.66660 |

## Important research-scope note

This repository contains a **simplified PI-MoCoNet-inspired implementation**, not an exact reproduction of the published PI-MoCoNet paper. The report documents architectural, loss-function, motion-simulation, and evaluation-protocol differences. Do not describe these results as the original paper's results.

## Reproducibility

The notebook was developed in Google Colab and currently contains Google Drive paths. Update the project path and provide the required dataset files/checkpoints before rerunning it in another environment.

The notebook and report are included, but raw MRI datasets, patient-level data, trained checkpoint files, and full per-slice CSVs are intentionally not bundled. Add only data you are authorized to share. If model weights are to be shared, verify dataset/licensing and institutional privacy requirements first.

## Suggested environment

See `requirements.txt`. The exact CUDA/PyTorch build may need to be selected to match the runtime used for training.
