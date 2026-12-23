# KakaoLens

KakaoLens is a computer vision application for assessing cocoa bean fermentation from smartphone photographs of cut-test samples. It combines classical image processing with a fine-tuned YOLO classifier to estimate the fermentation composition of a cocoa lot.

Developed for the **COMPFEST 18 AI Innovation Challenge** (2026), a national AI competition organized by Universitas Indonesia, KakaoLens **ranked 1st in the preliminary round and achieved the 4th-highest score among eight finalists** in a competition with 593 teams.

![KakaoLens demo: the fermentation summary for 120 beans across eight photographs, the sample-size warning, and individual bean classifications](docs/images/kakaolens-demo.png)

## Overview

Cocoa and chocolate producers use cut tests to assess the fermentation of incoming cocoa beans. The beans are sliced open, and their internal colour and structure are assessed visually. KakaoLens assists this process by automating bean detection, classification and counting across multiple photographs of a sampled lot.

Before classification, users can review detected beans, check sample sufficiency, and replace or retake unsuitable photographs. The system classifies individual beans as **well fermented** or **poorly fermented** and aggregates the results into sample-level counts and percentages. Excluded candidates are reported separately and do not contribute to the fermentation percentages. Analysis reports can also be accessed via QR code.

KakaoLens uses a project-specific binary classification scheme to provide an indication of fermentation composition rather than an official cocoa quality grade.

## Evaluation results

The final classifier was evaluated on a held-out set of 90 physical beans photographed under six acquisition conditions. All four classifiers were evaluated on the same 525 successfully segmented bean crops. Segmentation and classification performance were measured separately, and the final test was conducted only after model selection and preprocessing decisions had been finalized.

| Model | Balanced accuracy (canonical) | Balanced accuracy (all conditions) | Reported time per bean |
|---|---:|---:|---:|
| Base classifier (public training data only) | 51.6% | 49.4% | 4.8 ms |
| **KakaoLens (FT_E)** | **79.1%** | **60.7%** | **6.3 ms** |
| GPT-6 Sol | 47.5% | 47.8% | 2.60 s |
| Qwen3-VL 4B Instruct | 50.9% | 50.6% | 3.30 s |

Balanced accuracy measures the average recall across both classes, accounting for class imbalance. FT_E reduced the base classifier's bias toward poorly fermented beans, achieving recall of 60.4% for well-fermented beans and 60.9% for poorly fermented beans across all six conditions. Both vision-language model baselines instead favoured the well-fermented class, particularly Qwen3-VL.

**Robustness.** Compared with the canonical (controlled reference) condition, performance declined under more challenging acquisition conditions. Overexposure remains the most significant limitation, with balanced accuracy falling to 48.4%.

The YOLO timings represent amortized per-bean batch preparation and prediction time, while vision-language model timings include HTTP and retry overhead. These are observed benchmark results, not a hardware-controlled comparison or end-to-end application latency. GPT-6 Sol incurred an API cost of approximately $1.27 per 1,000 beans at the time of evaluation; the local models incurred no API cost.

Further reading: [Evaluation methodology and development report (Indonesian)](docs/evaluation-report.pdf) · [Final benchmark results](eval/results/final/test_comparison.md).

## Dataset

### Public training data

The base classifier was developed using the [Image Datasets of Cocoa Beans for Taxonomy Nuances Evaluation](https://doi.org/10.17632/pcx7mj68yn.4) (Antunes, 2019), documented by [Santos et al. (2019)](https://doi.org/10.1016/j.dib.2019.104655). Each source dataset variant contains 1,400 images across 14 classes.

Eight classes were selected and mapped to two fermentation categories: brown beans as well fermented, and partially purple, purple and slaty beans as poorly fermented, regardless of cut morphology. White-bean and physical-defect classes were excluded.

Before class balancing, the selected dataset contained 800 images (200 well fermented, 600 poorly fermented), split into 560 training, 120 validation and 120 test images. The preliminary model was selected using a balanced 200:200 image subset and the preprocessing configuration described below.

### Locally collected data

Limited performance on locally captured smartphone photographs motivated the collection of a dataset more representative of the intended application.

- **300 dried cocoa beans**, cut by hand and split into 120 training, 90 validation and 90 final-test beans.
- The validation and final-test beans were photographed under six acquisition conditions: canonical, blur, low light, overexposure, rotation and warm lighting. Repeated captures of the same physical beans produced more than 1,000 labelled bean images. All conditions were captured physically rather than simulated through digital image manipulation.
- Reference labels were assigned independently by three team members using shared visual criteria. Predominantly dark-brown interiors with clearly developed internal cracks were classified as well fermented. Final labels were determined by majority vote and fixed before model predictions were examined.

![The same group of 15 validation beans photographed under canonical, blur, low-light, overexposed, rotated and warm-light conditions](docs/images/dataset-conditions.png)

*Example of the same validation sample photographed under all six acquisition conditions.*

## How it works

1. **Bean segmentation.** An OpenCV-based pipeline identifies the white paper background and separates the beans using colour distance and watershed segmentation. Beans should be photographed in a single layer on white paper with adequate spacing. In count-based validation, the pipeline produced 538 detections for 540 expected beans, with exact counts in 35 of 36 photographs.
2. **Fermentation classification.** Each segmented bean is prepared for a fine-tuned YOLO11n-cls model. Preprocessing masks the surrounding paper, pads the crop to a square, and applies colour correction using a green-channel adjustment and paper-based white balance. The classifier predicts one of the two fermentation classes.
3. **Lot-level aggregation and reporting.** Predictions from multiple photographs are aggregated into class counts and percentages for the sampled lot. A sample-size indicator uses the 300-bean cut-test reference from SNI 2323:2008, while recognizing that sample representativeness also matters.

The application uses **FastAPI** for its backend and a frontend built with HTML, CSS and JavaScript, served by nginx in the Docker setup. Reports are stored locally in SQLite. The image-processing pipeline is separated from the web framework, and the application can run on a CPU without a dedicated GPU.

## Experimentation and key findings

### Preliminary development

- **Class balancing and input preprocessing.** An initial evaluation on 121 locally collected beans compared six combinations of balanced and imbalanced models and three preprocessing variants. The balanced classifier with background masking and green-channel correction achieved the highest macro recall and was selected as the preliminary model.
- **Background and colour consistency.** White paper accounted for 28.6–37.6% of the original bean crops, unlike the black backgrounds in the training images. Masking the paper reduced this mismatch. Removing the green colour cast from the public training data decreased macro-F1 from 0.846 to 0.595, motivating colour correction at inference time instead.

### Final-round development

- **Fine-tuning strategy.** We compared full-model, classifier-head-only and partial-model fine-tuning. Partial fine-tuning achieved the highest canonical and aggregate balanced accuracy in the initial validation experiments.
- **Robustness improvements.** The selected model, FT_E, combines partial fine-tuning and augmentation with paper-based colour normalization, while retaining the original background masking and green-channel correction. It was selected for its overall validation performance and balance between the two classes, despite continued limitations under overexposure.

Evaluation runs record predictions, snapshots of the evaluation code, and hashes of model weights, labels and data. These artifacts make the reported final-round results traceable and auditable.

## Team

KakaoLens was developed by a three-person team.

- **Renata Lie** — ML pipeline, bean segmentation, model fine-tuning, evaluation suite and backend development. Co-designed the test conditions and contributed to dataset acquisition.
- **Chris Toper** — Frontend development, pitch deck, business model and financial planning. Co-authored the competition proposal and contributed to dataset acquisition.
- **Steve** — Lead author of the competition proposal, UI design, evaluation methodology and reporting. Co-designed the test conditions and contributed to the development of the robustness evaluation logic.

All three team members contributed to dataset annotation.

## Getting started

The recommended setup uses Docker and Docker Compose.

```bash
git clone https://github.com/renliee/cocoa_grader.git
cd cocoa_grader
docker compose up --build -d
```

- Application: `http://localhost:8080`
- API documentation: `http://localhost:8000/docs`

The initial build may take a few minutes while installing the CPU version of PyTorch. To stop the application, run `docker compose down`.

<details>
<summary>Run without Docker (Windows)</summary>

Start the API in the first terminal:

```powershell
py -m venv .venv
.\.venv\Scripts\python -m pip install -r backend/requirements.txt
.\.venv\Scripts\python backend/serve_local.py --port 8000
```

Start the frontend in a separate terminal:

```powershell
py frontend/serve.py --port 8081
```

Open `http://127.0.0.1:8081`. Application data is stored in `data/kakaolens.sqlite3`.

To access a report via QR code from a phone, connect both devices to the same Wi-Fi network and use the host computer's LAN address. If address detection fails, set `KAKAO_PUBLIC_BASE_URL` to the appropriate LAN URL before starting the application.

</details>

### Tests

```bash
python -m unittest discover -s backend/tests -v
node --test frontend/tests/*.mjs
```

### Evaluation suite

```bash
python -m eval.run --task seg --split val --run my_seg_run
python -m eval.run --task cls --split val --model backend/weights/best.pt --run my_cls_run
```

Use `--split test --final` only after model and preprocessing decisions have been finalized. Results are saved in `eval/results/`.

The full locally collected photographs and labels are not distributed with this repository. A fresh clone can inspect the saved evaluation artifacts but cannot rerun the original experiments without the dataset.

See the [evaluation documentation](eval/README.md) for further details.

## Repository structure

```text
backend/core/      Image segmentation, classification and aggregation pipeline
backend/main.py    FastAPI application
frontend/          HTML, CSS and JavaScript frontend
eval/              Evaluation suite and saved results
ml/                Base model training, fine-tuning and initial local evaluation
docs/              Supplementary evaluation report and README visuals
```

## Model version

Final model: `FT_E`

Model weights (SHA-256): `963200b87a498bff272d7ceecb79d2db67f28a7cfdf44feddb61b2ca13508e29`

The competition submission is tagged `final-submission`.
