# Week 9 Homework: ARIA v6.0 Validated Auditor

**Student:** 陳冠嘉  
**Course:** Remote Sensing & Spatial Information Analysis  
**Case study:** Matai'an Barrier Lake, Taiwan  
**Main notebook:** `scripts/Week9_ARIA_v60_陳冠嘉.ipynb`

This homework upgrades the Week 8 eyewitness-style impact audit into a validated ARIA v6.0 workflow. The notebook computes cloud-masked Sentinel-2 change layers, tunes a detection threshold against instructor-corrected validation points, reports accuracy metrics, builds confidence zones, documents an AI advisor assessment, and compares Week 9 validation against the Week 8 impact table.

## Folder Structure

```text
HW9/
├── .env
├── .gitignore
├── Homework-Week9.md
├── README.md
├── requirements.txt
├── data/
│   ├── validation_points.geojson
│   ├── week8_impact_table.csv
│   ├── week8_summary.json
│   └── sentinel_cache/
├── output/
│   ├── task1_change_detection_panel.png
│   ├── task1_difference_stats.csv
│   ├── task2_threshold_metrics.png
│   ├── task2_threshold_sweep.csv
│   ├── task3_confusion_matrix.png
│   ├── task3_accuracy_metrics.csv
│   ├── task4_phantom_water_comparison.png
│   ├── task4_confidence_map.png
│   ├── task4_confidence_area_stats.csv
│   ├── task6_ai_advisor_log.csv
│   └── task7_week8_week9_comparison.csv
└── scripts/
    └── Week9_ARIA_v60_陳冠嘉.ipynb
```

## How To Run

Use the requested conda environment:

```powershell
cd "D:\Nitro\桌面\遙測與空間資訊之分析與應用\HW\HW9"
C:\Users\Nitro\anaconda3\envs\gis\python.exe -m jupyter lab
```

Open `scripts/Week9_ARIA_v60_陳冠嘉.ipynb` and run all cells. The notebook reads `.env`, uses cached Sentinel-2 bbox clips when present, and writes all products to `output/`.

## Data And Reproducibility

The notebook reads scene IDs and study settings from `.env`:

- `PRE_ITEM_ID=S2A_MSIL2A_20250615T023141_R046_T51QUG_20250615T070417`
- `MID_ITEM_ID=S2C_MSIL2A_20250911T022551_R046_T51QUG_20250911T055914`
- `POST_ITEM_ID=S2C_MSIL2A_20251001T022551_R046_T51QUG_20251001T055313`
- `MATAIAN_BBOX=121.28,23.56,121.52,23.76`
- `THRESHOLD_BEST=-0.05`

Missing Week 9 validation data was copied into `data/validation_points.geojson` from the Week 9 exercise folder. Week 8 comparison inputs were copied into `data/week8_impact_table.csv` and `data/week8_summary.json`.

## Task Results

### Task 1: Quantitative Change Detection

Cloud masking was applied using Sentinel-2 SCL clear classes `[2, 4, 5, 6, 7, 11]`. NDVI, NDWI, and BSI were computed for Pre, Mid, and Post scenes, then differenced against the Pre-event baseline.

Key outputs:

- `output/task1_change_detection_panel.png`
- `output/task1_difference_stats.csv`

The difference statistics show Mid-Pre mean changes of NDVI `-0.0709`, NDWI `0.0588`, and BSI `0.00335`, consistent with vegetation loss and increased water signal during the barrier lake phase.

### Task 2: Threshold Optimization

Six Delta NDVI thresholds were tested: `-0.05`, `-0.10`, `-0.15`, `-0.20`, `-0.25`, `-0.30`.

Best threshold:

```text
THRESHOLD_BEST = -0.05
F1 = 0.722
PA = 0.867
UA = 0.619
```

The best threshold is `-0.05` because it gives the highest F1 score, balancing omission and commission errors better than stricter thresholds.

Key outputs:

- `output/task2_threshold_metrics.png`
- `output/task2_threshold_sweep.csv`

### Task 3: Confusion Matrix And Accuracy Assessment

Using the best threshold and 60 instructor-corrected validation points:

```text
TN = 37
FP = 8
FN = 2
TP = 13
```

Metrics:

```text
Overall Accuracy = 83.3%
Producer's Accuracy = 86.7%
User's Accuracy = 61.9%
Kappa = 0.608
F1 = 0.722
```

Interpretation: PA `86.7%` means the method detected most actual change points. UA `61.9%` means some mapped change pixels are false positives, which is acceptable for a screening map but should be checked before irreversible operational decisions.

Key outputs:

- `output/task3_confusion_matrix.png`
- `output/task3_accuracy_metrics.csv`
- `output/task3_validation_predictions.csv`

### Task 4: Phantom Water And Confidence Map

The phantom-water panel compares raw Delta NDWI, SCL-masked Delta NDWI, and artifacts removed by the cloud mask. Without cloud masking, cloud and shadow pixels can create artificial water signals. Applying SCL masks removes these artifacts and produces a more defensible inundation map.

Confidence zone areas:

```text
High confidence = 94.59 km2
Low confidence = 18.65 km2
No detection = 441.47 km2
```

High confidence zones cover `94.59 km2`, representing the core impact signal under the selected Delta NDVI threshold. Low confidence zones should be prioritized for reinspection with UAV, field GPS, or very-high-resolution imagery.

Key outputs:

- `output/task4_phantom_water_comparison.png`
- `output/task4_confidence_map.png`
- `output/task4_confidence_area_stats.csv`

### Task 5: Validated Disaster Report

The notebook contains a markdown section titled `## 5. ARIA v6.0 Report`. It summarizes the event, change detection results, threshold choice, validation metrics, confidence zones, ground truth source, and operational recommendations.

### Task 6: AI Advisor Input

The notebook includes the exact AI advisor prompt, response, and my interpretation. The log is also saved as:

- `output/task6_ai_advisor_log.csv`

Summary of the AI diagnostic conclusion: the metrics support high confidence for screening-level prioritization in high-confidence zones, but not a final field declaration. Additional UAV imagery, GPS field checks, NCDR reports, and newer post-event imagery would improve confidence.

### Task 7: Week 8 vs Week 9 Comparison

The notebook reads Week 8's impact table and summary, then writes:

- `output/task7_week8_week9_comparison.csv`

Validation generally confirms Week 8's visual interpretation, especially the barrier lake and vegetation-change signal. The main uncertainty is debris mapping: BSI supports exposed soil or sediment interpretation, but cannot independently distinguish debris flow from other bare surfaces. Week 9 improves confidence by adding SCL masking, threshold tuning, and point-based validation.

## AI Diagnostic Log

### Diagnostic 1: Matplotlib figure rendering

All required maps and charts are rendered with matplotlib. The notebook sets Microsoft JhengHei for Chinese text and disables Unicode minus rendering issues:

```python
plt.rcParams["font.sans-serif"] = ["Microsoft JhengHei"]
plt.rcParams["axes.unicode_minus"] = False
```

Resolution: use shared matplotlib helper functions in the notebook: `save_panel_png`, `save_array_png`, and `save_line_plot_png`, so every figure is saved to `HW9/output` and displayed inline.

### Diagnostic 2: Remote Sentinel-2 tile access

Direct remote tile streaming can be fragile for classroom notebooks. I reused the Week 8 approach: Planetary Computer bbox GeoTIFF clips are downloaded or read from `data/sentinel_cache`, then processed with `rasterio`.

Resolution: `ensure_clip()` caches each band and SCL layer, while `load_scene_cube()` builds a reproducible local cube.

### Diagnostic 3: Cloud-mask requirement

Raw NDWI change can be contaminated by clouds and shadows. This is visible in `task4_phantom_water_comparison.png`.

Resolution: SCL masks are applied per scene, and the intersection mask is used for difference maps and threshold analysis.

### Diagnostic 4: Accuracy interpretation

The best threshold has strong PA but moderate UA. This means the map is useful for screening hazards, but some predicted changes require follow-up checks.

Resolution: the final recommendations treat high-confidence zones as priority review areas and low-confidence zones as revalidation targets.

## Submission Checklist

- Notebook named `Week9_ARIA_v60_陳冠嘉.ipynb`
- All seven homework tasks completed
- Captain's Log markdown cells before each code block
- `.env` values used for reproducibility
- Output files written to `HW9/output`
- README updated with AI diagnostic log
- requirements.txt updated for the notebook environment
