# Dental CV: image model and visit model (CV-01)

The computer-vision part of the Multimodal Dental Assistant: a ResNet18 that reads a dental photograph and scores 11 checkup-level conditions, plus a visit-level model that pools several photographs from the same visit.

## Files

| File | What it is |
|---|---|
| `dental_cv_image_model.ipynb` | the notebook: download the dataset, split without patient leakage, train both models, choose per-label thresholds on validation, evaluate on the held-out test split, Grad-CAM, export |
| `dental_cv_module.py` | the inference module. `CVAnalyzer` (one image), `CVVisitAnalyzer` (one visit), `predict()` (loads a checkpoint and returns findings) |
| `dental_image_model_config.json` | labels, per-label thresholds, validation and test metrics per label, preprocessing, dataset and environment provenance |

Everything is prefixed `dental_` on purpose: the repository already holds `chatbotipynb.ipynb` and `complete_dataset.csv`, and a bare `cv_model.pt` would be overwritten by the next person who commits one.

## The weights are not here

`dental_image_model_resnet18.pt` is produced by training and is about 45 MB, so it is not committed. To get it:

1. Open `dental_cv_image_model.ipynb` in Colab, `Runtime > Change runtime type > T4 GPU`, then `Runtime > Run all`. About 20 to 30 minutes; it downloads about 1 GB of data once.
2. Section 15 writes `cv_deliverables/` with the weights, both configs, the module and a short README, and section 15.6 zips it.
3. Section 17.5 copies that folder to Drive as `MyDrive/dental_cv_deliverables`, so it survives the session ending.

If the run stops with "Training needs a GPU", the accelerator is off. Nothing is faked in the meantime: no weights, no metrics.

## Using the module

```python
import dental_cv_module as cv_module

res = cv_module.predict("photo.jpg", artifact_dir="cv_deliverables")
res["status"]          # "ok" | "model_unavailable" | "invalid_input"
res["findings"]        # possible visual findings above their validation threshold
res["label_scores"]    # every label's score, for transparency
res["model_status"]    # which checkpoint was loaded, and what it is
```

The checkpoint carries its own class names, input size, normalisation and thresholds, so the `.pt` file is usable without the config next to it. The config adds the dataset and environment provenance.

## What the numbers are

From one recorded run of the notebook (`DEBUG_MAX_CHECKUPS = None`, 11 labels, 25,915 photographs, both models trained on a GPU):

- image-level, held-out test: macro AUROC 0.863
- visit-level, held-out test: macro AUROC 0.883
- strongest visit-level labels: Gingivitis 0.933, Dental Crowding 0.924, Convex Profile 0.923, Tooth Structure Loss 0.922
- weakest: Dental Caries 0.689 (95% CI 0.623-0.744)

Read these as what they are:

- scores are **uncalibrated model scores**, not probabilities or confidence
- labels are **checkup-level keywords matched from the dentist's text note**, not image annotations; a missing label means "not mentioned", not "healthy"
- photographs only; radiographs are in the dataset but out of scope for this model
- one dataset, no external test set
- nothing here is a diagnosis

Do not quote an accuracy for this model. The notebook explains why in section 13.

## Provenance

- `dental_image_model_config.json` was rebuilt from the recorded run's printed tables because the run's own config lived in a Colab session and was not saved. The `provenance` block in the file says which fields could not be recovered (the run's date and its exact environment). Every number in it comes from a printed table in that run. Re-running section 15 rewrites it with the live environment and a real timestamp.
- Dataset: COde (Casangels Oro-dental), DOI 10.57967/hf/6421, CC BY 4.0. Attribution is required. The Data Usage Agreement forbids any attempt to re-identify a patient and limits use to research, education and development.

## Patient images

No patient photographs are committed to this repository. The notebook displays a few of them when it runs, and section 8.7 pairs three held-out visits with the dentist's note that produced their labels. Those images stay in the run, not in git.
