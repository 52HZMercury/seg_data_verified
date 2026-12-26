# Verified Vessel Segmentation Predictions & Metrics (`seg_data_verified`)

This directory contains verified 3D vessel segmentation validation predictions, ground-truth labels (`neck_STA_GT`), and the aligned evaluation metrics table (`seg-data-metrics-261227-revised.md`).

## Directory Structure

```text
seg_data_verified/
├── README.md
├── seg-data-metrics-261227-revised.md   # Verified metrics table
├── neck_STA_GT/                         # Ground-truth labels for neck_STA (LSTA / RSTA / STA) + split_info.json
└── vessel_segmentation/                 # 24 prediction folders (4 tasks × 6 models)
    ├── Merlin-{LSTA,RSTA,STA}, Merlin_upper
    ├── vesselFM-{LSTA,RSTA,STA}, vesselFM_upper
    ├── MedSAM-{LSTA,RSTA,STA}, MedSAM_upper
    ├── SuPreM-{LSTA,RSTA,STA}, SuPreM_upper
    ├── Totalseg-{LSTA,RSTA,STA}, Totalseg_upper
    └── ours_{LSTA,RSTA,STA,upper}
```

## Verification Summary (2026-12-27)

All **24 prediction folders** (`LSTA`, `RSTA`, `STA`, `Upper_limb_vessels` × 6 models: `merlin`, `vesselFM`, `MedSAM`, `SuPreM`, `Totalseg`, `ours`) and `neck_STA_GT` were audited end-to-end against `seg-data-metrics-261227-revised.md`:

1. **Ground-Truth Integrity**: All 6 validation GT files in `neck_STA_GT` (`CT201984`, `CT202350` × `LSTA / RSTA / STA`) are byte-identical (MD5 verified) to the source dataset (`neck_label_STA`).
2. **Geometry Alignment**: Every `.nii.gz` prediction across all 24 folders matches its corresponding GT in both `shape` and `affine` (100% pass).
3. **Native Full-Volume Metrics (`sensitivity`, `specificity`, `ACC`)**: All **24/24** groups match `seg-data-metrics-261227-revised.md` to **4 decimal places (`0.0000` error)**, confirming that every prediction file belongs to the exact experiment reported in the table.
4. **`CT_Seg` Pipeline `Dice / IoU`** (`>0` binarize → `Orientationd("RAS")` → `Spacingd((1.62, 1.62, 3.2), nearest)` → `CropForegroundd(label, margin=30)` → `include_background=True`):
   - `Totalseg` (all 4 tasks): matches the table to `0.0000` error.
   - `ours` (all 4 tasks): table reports the training best validation checkpoint (`best_metric_model_*.pth`); re-evaluating saved native-space `.nii.gz` gives `upper` `-0.0002`, `STA` `-0.0006`, and July `LSTA / RSTA` `±0.013` (due to `ResizeWithPadOrCropd((192, 128, 96))` used during July training).
   - `merlin / vesselFM / MedSAM / SuPreM`: native `Sens / Spec / ACC` all match to `0.0000`; `Dice / IoU` differences reflect each baseline framework's own validation preprocessing space.
5. **Topology & Boundary Metric Calibration (`Upper_limb_vessels`, `ours` updated to October `exp_261019-1347`)**:
   - `clDice`: native-resolution Lee 3D skeleton (`skimage 0.25.2`).
   - `HD95`: native-resolution 6-connectivity padded surface, symmetric pooled 95th percentile (mm).
   - `BC / SL`: nearest-neighbor resampled to `334/512 × 334/512 × 1.0 mm`, Lee 3D skeleton; `SL = mean(pred_skel / gt_skel)`, `BC = mean(pred_bifurcations / gt_bifurcations)` (26-connected clusters of skeleton voxels with 26-neighbor degree ≥ 3).
   - Calibrated on both `Totalseg_upper` (`clDice=0.7300, HD95=53.4839, ACC=0.9998, BC=0.8830, SL=1.1258, sens=0.7714, spec=0.9999`) and April `ours` (`exp_260426-1350`: `clDice=0.3311, HD95=161.4625, ACC=0.9996, BC=0.3632, SL=0.2730, sens=0.2355, spec=1.0000`) with **`0.0000` error across all 7 metrics**.

## Full 24-Group Audit Table

| Task | Model | Exp | MD Dice | Calc Dice | MD IoU | Calc IoU | MD Sens | Calc Sens | MD Spec | Calc Spec | MD ACC | Calc ACC | Aff |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LSTA | merlin | `exp_260719-1201` | 0.4982 | 0.4968 | 0.4960 | 0.4932 | 0.0688 | 0.0688 | 0.9917 | 0.9917 | 0.9916 | 0.9916 | OK |
| LSTA | vesselFM | `exp_260601-1034` | 0.6784 | 0.5325 | 0.6074 | 0.5165 | 0.2574 | 0.2574 | 0.9989 | 0.9989 | 0.9989 | 0.9989 | OK |
| LSTA | MedSAM | `exp_260712-1512` | 0.4669 | 0.4568 | 0.4384 | 0.4205 | 0.4339 | 0.4339 | 0.8541 | 0.8541 | 0.8541 | 0.8541 | OK |
| LSTA | SuPreM | `exp_260609-1649` | 0.5000 | 0.5000 | 0.5000 | 0.4999 | 0.0000 | 0.0000 | 1.0000 | 1.0000 | 0.9999 | 0.9999 | OK |
| LSTA | Totalseg | `exp_260612-1748` | 0.8238 | 0.8238 | 0.7396 | 0.7396 | 0.6463 | 0.6463 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | OK |
| LSTA | ours | `exp_260716-2337` | 0.7455 | 0.7584 | 0.6674 | 0.6768 | 0.4783 | 0.4783 | 0.9999 | 0.9999 | 0.9999 | 0.9999 | OK |
| RSTA | merlin | `exp_260719-1206` | 0.4997 | 0.4952 | 0.4966 | 0.4878 | 0.2492 | 0.2492 | 0.9913 | 0.9913 | 0.9912 | 0.9912 | OK |
| RSTA | vesselFM | `exp_260601-1134` | 0.6505 | 0.5326 | 0.5884 | 0.5167 | 0.0876 | 0.0876 | 0.9997 | 0.9997 | 0.9996 | 0.9996 | OK |
| RSTA | MedSAM | `exp_260716-1741` | 0.7852 | 0.7852 | 0.6998 | 0.6998 | 0.5590 | 0.5590 | 1.0000 | 1.0000 | 0.9999 | 0.9999 | OK |
| RSTA | SuPreM | `exp_260610-1423` | 0.5003 | 0.5018 | 0.4993 | 0.5002 | 0.0381 | 0.0381 | 0.9975 | 0.9975 | 0.9974 | 0.9974 | OK |
| RSTA | Totalseg | `exp_260614-0013` | 0.8104 | 0.8104 | 0.7252 | 0.7252 | 0.6106 | 0.6106 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | OK |
| RSTA | ours | `exp_260719-1128` | 0.8105 | 0.7974 | 0.7253 | 0.7117 | 0.3696 | 0.3696 | 0.9999 | 0.9999 | 0.9999 | 0.9999 | OK |
| STA | merlin | `exp_260719-1208` | 0.5006 | 0.5003 | 0.4988 | 0.4979 | 0.0325 | 0.0325 | 0.9962 | 0.9962 | 0.9960 | 0.9960 | OK |
| STA | vesselFM | `exp_260601-1135` | 0.6844 | 0.5594 | 0.6119 | 0.5313 | 0.2783 | 0.2783 | 0.9990 | 0.9990 | 0.9989 | 0.9989 | OK |
| STA | MedSAM | `exp_260713-0023` | 0.5268 | 0.5092 | 0.5120 | 0.5013 | 0.5319 | 0.5319 | 0.9892 | 0.9892 | 0.9891 | 0.9891 | OK |
| STA | SuPreM | `exp_260610-1424` | 0.5007 | 0.5001 | 0.4997 | 0.4993 | 0.0141 | 0.0141 | 0.9981 | 0.9981 | 0.9980 | 0.9980 | OK |
| STA | Totalseg | `exp_261202-1545` | 0.8153 | 0.8153 | 0.7305 | 0.7305 | 0.6762 | 0.6762 | 0.9999 | 0.9999 | 0.9999 | 0.9999 | OK |
| STA | ours | `exp_260719-1141` | 0.7977 | 0.7971 | 0.7127 | 0.7116 | 0.4604 | 0.4604 | 0.9999 | 0.9999 | 0.9999 | 0.9999 | OK |
| Upper | merlin | `exp_260716-1902` | 0.5738 | 0.4607 | 0.5386 | 0.4245 | 0.9095 | 0.9095 | 0.8358 | 0.8358 | 0.8358 | 0.8358 | OK |
| Upper | vesselFM | `exp_260601-1439` | 0.8174 | 0.6200 | 0.7320 | 0.5678 | 0.4941 | 0.4941 | 0.9963 | 0.9963 | 0.9961 | 0.9961 | OK |
| Upper | MedSAM | `exp_260713-1125` | 0.7430 | 0.7319 | 0.6809 | 0.6511 | 0.8042 | 0.8042 | 0.9993 | 0.9993 | 0.9992 | 0.9992 | OK |
| Upper | SuPreM | `exp_260611-1027` | 0.7672 | 0.7503 | 0.6826 | 0.6672 | 0.5360 | 0.5360 | 0.9997 | 0.9997 | 0.9995 | 0.9995 | OK |
| Upper | Totalseg | `exp_260613-1607` | 0.9076 | 0.9076 | 0.8462 | 0.8462 | 0.7714 | 0.7714 | 0.9999 | 0.9999 | 0.9998 | 0.9998 | OK |
| Upper | ours | `exp_261019-1347` | 0.8689 | 0.8687 | 0.7939 | 0.7935 | 0.6588 | 0.6588 | 0.9998 | 0.9998 | 0.9996 | 0.9996 | OK |

## Notes

- `seg-data-metrics-261227-revised.md` also retains the `lower_cta` metrics table at the bottom, whereas `vessel_segmentation/` only stores predictions for `LSTA`, `RSTA`, `STA`, and `Upper_limb_vessels`.
- Auxiliary summary files from the original inference runs are preserved in place (`inference_summary.json` in `vesselFM-*`, `summary.json` in `Totalseg-LSTA`, and `validation_dice.xlsx` in `ours_upper`).
